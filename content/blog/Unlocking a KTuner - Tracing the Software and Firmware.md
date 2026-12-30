---
title: Unlocking a KTuner - Tracing the Software and Firmware
draft: false
tags:
  - reverse-engineering
  - embedded
  - hardware-hacking
---
For some background context: I previously had a Honda Accord 2.0T, which I decided to tune. For those unfamiliar with the car-modding scene, in computer science terms it is basically uploading custom firmware to the car's ECU. For the Honda platform, one of the popular tools for doing this is KTuner.

I bought a KTuner, flashed the car, and that was it. Some time later, I decided to sell the car. I flashed the ECU back to stock, sold it and forgot about the KTuner. I assumed unlocking the unit would amount to checking whether the last flash was a factory calibration. It did not: the unlock process expected the unit to be connected to the original vehicle's OBD-II port. Since I no longer had the car, I was left with a unit I could not reuse or resell.

I reached out to KTuner and showed them proof that the ECU had been flashed back to stock. They refused to unlock the unit and said my only option was to purchase a new one. At that point, I wanted to figure out how the locking actually worked. Was it a desktop setting, something stored on a server, or enforced by the device itself? What did the unlock button actually do?

My first attempt at answering those questions was mostly static analysis of `KTuner.exe`. The TL;DR of what I found was that unlocking was both server and device controlled: the program contacted a service and, depending on the response, sent a command over USB. Both protocols used custom encryption, and following them statically through a packed Xojo application was... not fun.

I originally planned to dump the firmware from the physical board instead. However, the enclosure is ultrasonically welded and doesn't have a normal seam to pry apart. While opening it with a razor blade, I apparently damaged a connection or shorted something. The unit stopped working and, well, that ended the first version of this project.

This time, I went back to the Windows application. There is an "Update Device" option in the software, so the firmware either had to be downloaded or bundled somewhere inside `KTuner.exe`. It turns out it was bundled. After recovering it, we can follow the unlock operation all the way from the button handler to the firmware routine that clears the pairing data. The intended flow has two separate checks: the desktop gets approval from a KTuner service, and then the device verifies that it is connected to the ECU it was originally paired with.

This research covers **KTuner 1.0.14.3 and its V1.2 firmware**. I observed the network exchange against the real service and validated the original AVR firmware instructions in an emulator. However, I wasn't able to test a full physical unlock since my original unit was no longer usable.

## Getting Into the Application

`KTuner.exe` is a 32-bit x86 Windows application built with Xojo/REALbasic. A quick look at the binary also shows that it's packed: there are references to `Enigma Protector`, a tiny import table, and most of the 414 MB file sits outside the mapped PE image. So, the PE we see on disk is mostly a loader which unpacks the real application at runtime.

The executable I analyzed was KTuner 1.0.14.3:

```text
SHA-256: 19d251ee3d593ba05d6e7baafc4b7524c8cdf7ccc80c19f276079f56a41c5007
```

Starting it directly under a debugger produced an anti-debugging message. However, starting it normally and attaching x32dbg after initialization worked. The actual application code lived in a large private executable allocation instead of the original PE sections, with a few other allocations holding Xojo strings, globals and embedded resources.

After attaching, I ended up with four regions that were useful for analysis:

| Region | Approximate captured size | Purpose |
| --- | ---: | --- |
| Native application code | 48 MB | Relocated Xojo methods and runtime stubs |
| String objects | 1.6 MB | Xojo object headers followed by string data |
| Globals and metadata | 1.2 MB | Type information, dispatch tables and global objects |
| Embedded resources | 337 MB | Firmware, UI assets and other application data |

One weird Xojo detail is that code references the string object, not the first printable character. In this build, the actual text starts 25 bytes into the object. So, if we find an interesting string, we can subtract 25 bytes and search for references to that object pointer instead. This found a lot of callers that a normal string-reference search missed.

Next, I dumped those allocations and recreated their virtual layout in an analysis-only PE for Ghidra. Importing the packed executable by itself only gives us the loader, while importing the code dump by itself loses all of the references into the string, global and resource allocations. Combining them preserves those cross-references. This wasn't a runnable unpacked copy of KTuner; it was just a nicer way to analyze the process memory.

Xojo's saved-stack-pointer behavior also confused Ghidra's stack analysis. For a few functions, I made separate analysis copies and replaced the confusing stack reloads with equivalent frame-relative calculations. This made the decompiler output readable, but I still checked everything against the original instructions whenever something looked suspicious.

## Embedded Updater Resources

Initially, I expected the updater to download firmware from some external server. Instead, it selects named resources embedded directly in the Windows executable. Each resource contains a type, flags, name length, data length, the actual data and a null-terminated name:

```c
struct XojoResource {
    uint32_t type;                  // little endian
    uint16_t flags;
    uint32_t name_length;           // includes trailing NUL
    uint32_t data_length;
    uint8_t  data[data_length];
    char     name[name_length];
};
```

The important part here is to use the lengths instead of hardcoding file offsets, since these resources can move between releases. For sanity sake, I also checked that each entry stayed inside the file, had a NUL-terminated name and produced the same hash every time it was extracted.

| Resource | Target | Encoded bytes | Encoded SHA-256 |
| --- | --- | ---: | --- |
| `KTunerF` | Older V1 path | 27,936 | `ca2ee26a3045d0aea66f0c154df1af975d26c8d1951de077bae5711639d13cd4` |
| `KTUr1` | Older V1 path | 36,704 | `8cc9dadb0f1ebf7d9b299de5b6458acaaa56387cb2cf042ea28476fb34f91a35` |
| `SWKTV1UPD1028` | V1.2 | 68,758 | `2d6f39357a8779dc1093e3140ad6ea38b61a772c7a5cf20c5753d90cf7f65c43` |
| `SWKTUPD1028` | V2 | 126,326 | `fc968f2ae53cb0db743638358e79bf6931d2984159ce547609ebd694f0ddc49b` |
| `SWBETAV2` | Alternate V2 | 126,536 | `f10d2a7a0f8788c843e8fb260911e8450bcfec1eab8af7b1b5033c7de25f898b` |

### V1 Updater

The older updater chooses one of two resources based on the device type and version. First, it passes the resource through the application's `FDecrypt` routine. Then, it pads the result to an AES block boundary and encrypts the USB transfer with AES-ECB. These are two separate layers: `FDecrypt` decodes the bundled resource, while AES protects the transfer to the device.

The desktop's `FDecrypt` wrapper didn't actually contain the transform. Following its dispatch table at runtime eventually led to a separately mapped Xojo plugin called `EHEncrypt.dll`.

Decompiling the plugin revealed a bytewise additive transform. For every byte in the password, it walks the entire input using a one-based position counter. The operation changes depending on the position modulo four, and all arithmetic wraps at 255. With `c` as the current password byte and `p0` as the first password byte, decryption looks like this:

```text
i % 4 == 1: byte -= offset + i + c
i % 4 == 2: byte += c - offset - i
i % 4 == 3: byte += p0 - offset - i
i % 4 == 0: byte += c - 3 - offset - i
```

Encryption just reverses those operations. So, this isn't really modern cryptography; it's a custom obfuscation transform with a fixed password supplied by each call site.

### V1.2 and V2 Updater

The V1.2 and V2 updater works differently. It checks the selected resource, splits it into 256-byte chunks and passes those bytes to the USB write path unchanged. There is an XOR loop in the desktop code, but its increments are initialized to zero, making the whole thing a no-op. So, unlike V1, the newer resources must be decoded by the device's update path.

The main clues were repeated ciphertext blocks 512 bytes apart and matching bytes at the same positions in both V2 images. This looked like a repeating, position-dependent mask. I tried all 65,536 possible increment pairs for two alternating byte lanes, ranked the results by entropy, and eventually recovered valid-looking AVR reset vectors and readable `KTuner` strings.

At a high level, the transform is just two interleaved XOR accumulator streams:

```python
# Illustrative values; each firmware family has its own constants.
counters = [0xBE, 0xEF]
steps = [0x13, 0x37]

for i, byte in enumerate(resource):
    lane = i & 1
    counters[lane] = (counters[lane] + steps[lane]) & 0xff
    decoded[i] = byte ^ counters[lane]
```

V1.2 and V2 use different hardcoded step values. Once decoded, the V1.2 image is clearly AVR8 code loaded at flash byte address zero.

| Resource | Decoded SHA-256 |
| --- | --- |
| `KTunerF` | `9fcaaa9831525ea612ef22a5857e413abfd2ac974a73fc07d0fa635413ec4384` |
| `KTUr1` | `02f98a0f186f84fededd4d70a07b46144479cb49dd182f5265fc2e39d3eae109` |
| `SWKTV1UPD1028` | `fef2aeb1a000368a061b60fe8a35dfc61b9b118e638eadff3b369e1aae8101e8` |
| `SWKTUPD1028` | `e091f8440f7a2e3c0106344880d85efc5b16972c46f74b25fbb61e15b916286b` |
| `SWBETAV2` | `2296be53d4068415978d377543148b03393e2352a06c41924d5cafa7e378c5ee` |

## Preferences and Activation State

At this point, I had another problem: after selling the car and breaking the hardware, I no longer remembered the ECU or KTuner serial numbers. Fortunately, I still had an old `%APPDATA%\KTuner Prefs.plist` file from the PC I originally used with the unit.

Despite the `.plist` extension, this isn't a normal XML property list. The file starts with a short encrypted header followed by an encrypted XML document. Both layers use the same `FDecrypt` routine from earlier, just with different fixed passwords.

A lot of the properties are just normal application settings, but it also caches some useful device and registration information:

- Unit profiles and their nineteen-byte identities.
- The KTuner serial and FTDI chip identifier.
- VIN, ECU type, part number and software identifier.
- Calibration and pairing state.
- Encrypted registration name, email, password and MachineID.

Several unit-profile values use another reversible byte transform:

```text
cipher[i] = plain[i] + length * (i + 1) + delta[i % 4]  (mod 256)
```

We can recover this transform without already knowing the VIN. KTuner serials, FTDI identifiers and VINs all have predictable lengths and character sets, while the ECU fields should be printable ASCII. Testing the possible length terms against those constraints leaves a single consistent transform for the recovered profiles.

The registration fields use `FEncrypt` with the cached MachineID as the password. One important detail is that this is the MachineID saved when the account was registered, not necessarily the freshly calculated MachineID of whatever PC is currently running KTuner.

## Software Unlock Sequence

Next, I wanted to figure out what actually happens when you click "Unlock Unit from ECU." Working backward from the success message leads to three main pieces:

- `SuperSock`, which handles the server exchange.
- `KTuner.Commit`, which handles the device operation over USB.
- A worker that reads the device again and verifies the result.

```text
Unlock button
  -> authenticate the cached registration
  -> submit the unit and current ECU profile
  -> parse the returned unit record
  -> when exactly one ECU record is accepted, call KTuner.Commit(True)
  -> query the device again and verify that pairing was erased
```

The important part here is that a successful server response does not produce the final success message. The desktop reads the unit again and checks that its pairing/calibration value was actually erased.

### Following SuperSock

`SuperSock` starts by fetching `http://www.HRTuning.com/gaddress`. The response contains an ASCII-hex encoded address, which the client decodes before connecting to the active service.

The traffic is encrypted, but it doesn't use TLS or AES. Instead, it uses another custom feedback cipher with a hardcoded eight-byte key and initial feedback byte. For each plaintext byte, it first XORs the byte with the previous ciphertext byte. Then, it runs eight alternating operations: add the even-indexed key bytes and XOR the odd-indexed ones. Decryption does the same thing in reverse.

More formally, if `p[i]` is the current plaintext byte, `prev` is the previous ciphertext byte and `k[0..7]` is the key:

```text
x = p[i] XOR prev

for j = 0..7:
    if j is even: x = (x + k[j]) mod 256
    if j is odd:  x = x XOR k[j]

c[i] = x
prev = c[i]
```

To decrypt, we walk those eight key operations backward, subtract at the even positions, XOR at the odd positions, and finally XOR with the previous ciphertext byte. This also means a damaged ciphertext byte corrupts itself and the next plaintext byte, but not the rest of the message.

There are two layers here: the frame we see on the wire and the actual message inside it. The encrypted envelope contains a random prefix, an internal marker, the logical message body and a random tail. After decrypting it, the receiver checks the marker and skips the prefix to get to the real message. The code also supports an unencrypted response frame.

Without including the actual marker bytes, the framing looks like this:

```text
encrypted request  = ENC_FRAME | REQUEST_KIND | be16(ciphertext_size + header) | ciphertext
encrypted response = ENC_FRAME | be16(ciphertext_size + header) | ciphertext
plaintext response = RAW_FRAME | be16(body_size + header) | logical_body

decrypt(ciphertext) = random_prefix | INNER_MARKER | random_padding |
                      logical_body | random_tail
```

One thing that originally confused me was the length field: it describes the entire encrypted envelope, not the logical message inside it. So, a three-byte response can appear as more than a hundred bytes on the wire because almost everything after decryption is random padding.

Once we strip off the framing, each logical response starts with a family byte, an opcode and a status byte. If authentication succeeds, the desktop sends the unit request next.

```mermaid
sequenceDiagram
    participant Desktop
    participant Bootstrap as /gaddress
    participant Service as KTuner service
    participant Unit as KTuner V1.2

    Desktop->>Bootstrap: Resolve current service address
    Bootstrap-->>Desktop: ASCII-hex encoded address
    Desktop->>Service: Encrypted authentication request
    Service-->>Desktop: Authentication result
    Desktop->>Service: Encrypted unit and ECU profile
    Service-->>Desktop: Unit record and authorization result
    Desktop->>Unit: Begin the device-local commit flow
    Unit-->>Desktop: Updated pairing state
```

The authentication body contains the cached encrypted email, password and name, followed by a transformed copy of the cached registration MachineID. Strings use Xojo's `PString` format, which is just a one-byte length followed by that many bytes of data.

If `P(x) = u8(len(x)) || x` and `F(x, k)` means the application-level `FEncrypt` transform, the authentication body looks like this after removing the outer envelope:

```text
AUTH_OPCODE | VERSION |
P(encrypted_email) |
P(encrypted_password) |
P(encrypted_name) |
P(F(cached_registration_machine_id, encrypted_email)) |
u32le(client_version)
```

The logical reply is only three bytes: a response-family byte, the matching opcode and a status byte. Everything else we see on the wire comes from the encrypted envelope and its random padding.

The next request introduces an eight-byte value called `StoreKey`. This is a new random key generated for each request, and it has nothing to do with the USB session key we'll see later. The request wraps `StoreKey` with a fixed application password, then uses it to encrypt the unit identity, VIN and ECU fields. The server uses the same `StoreKey` for the unit records in its response.

```text
UNIT_OPCODE |
F(StoreKey, STORE_KEY_PASSWORD) |
P(F(current_machine_id, MACHINE_ID_PASSWORD)) |
P(F(unit_identity, StoreKey)) |
P(F(vin, StoreKey)) |
P(F(ecu_type, StoreKey)) |
P(F(part_number, StoreKey)) |
P(F(software_identifier, StoreKey)) |
P(F(reserved, StoreKey)) |
u32le(calibration)
```

At this point, we have three completely separate things called a “key,” which can get confusing:

| Value | Lifetime | Purpose |
| --- | --- | --- |
| Network key | Fixed in the desktop | Protects the outer TCP envelope |
| StoreKey | Random per request | Protects fields inside one unit request/reply |
| USB SessionKey | Random per connection | Protects commands sent to the physical unit |

Recovering one of these does not automatically decrypt the other two layers.

The response contains an account/unit record followed by zero or more stored ECU profiles. During an unlock, a successful response containing exactly one ECU record causes the desktop to call `KTuner.Commit(True)`.

## Hardware Unlock Sequence

Now that we understand the server side, we can move onto what gets sent to the physical unit. The USB side has four stages: establish a session key, read the current and stored state, send the commit, and then read the state again to verify it worked.

```mermaid
sequenceDiagram
    autonumber
    participant PC as Desktop
    participant KT as KTuner V1.2
    participant ECU as Connected ECU

    Note over KT: Load provisioned device key at startup
    PC->>KT: Session challenge
    KT-->>PC: New session key and challenge proof
    PC->>KT: Read current ECU and saved pairing
    KT-->>PC: Encrypted current and paired profiles
    Note over PC: Complete the server exchange
    PC->>KT: Encrypted unlock commit
    KT->>ECU: Read current ECU identity
    ECU-->>KT: VIN, ECU type and part number

    alt Connected ECU matches the saved pairing
        KT->>KT: Clear pairing and tune metadata
        KT-->>PC: Success acknowledgment
        PC->>KT: Read pairing state again
        KT-->>PC: Erased pairing state
    else ECU does not match
        Note over KT: Preserve pairing state
    end
```

### Session Establishment

First, the desktop needs an eight-byte `UnitKey`. It starts with a hardcoded key template and mixes in the FTDI chip identifier from inside the KTuner. The firmware reconstructs the same personalized key from a provisioned EEPROM record during startup. This is device-specific and has nothing to do with the PC MachineID used by the server protocol.

The derivation is pretty simple: start with the fixed eight-byte template and replace every other byte with the four little-endian FTDI identifier bytes. The remaining bytes stay constant. So, this is more personalization than key derivation; the template and chip identifier are enough to recreate the `UnitKey`.

The desktop encrypts a random challenge with the `UnitKey`. The unit replies with a new random `SessionKey` and an echo of part of that challenge. If the echo matches, both sides must have derived the same `UnitKey`. The new `SessionKey` is then used for the rest of the USB connection.

The cipher itself is the same general feedback construction used by the network protocol, except with a different base key and different initial feedback values for each operation. These values are hardcoded and aren't sent as part of the packet.

### Reading Unit Information

Next, the desktop asks for the current ECU information and the pairing information stored on the unit. The response contains two independently encrypted blocks:

| Block | Contents |
| --- | --- |
| Current | ECU type, VIN, part number, software identifier and calibration value read from the attached ECU |
| Pairing | The unit's stored pairing information, including VIN and calibration value |

There is also a final unencrypted flags byte which describes the layout. Before building the server request, the desktop compares the expected VIN against both the live ECU and the pairing saved on the unit.

At the transport layer, each USB request contains a fixed frame marker, a little-endian body length and a command body. Without using the actual marker or opcode values, the layout is:

```text
request  = FRAME_MAGIC | u16le(body_length) | opcode | encrypted_payload
response = response_opcode | u16le(body_length) | response_payload
```

The current-ECU and saved-pairing blocks restart the cipher independently with different initial feedback values. If we treat them as one continuous ciphertext, the first block decrypts correctly and the second turns into garbage. That was a useful clue when reconstructing the parser.

### Commit and Verification

Finally, the desktop sends the commit. Its body contains some random bytes, a fixed validation marker and a selector for either pairing or unpairing, all encrypted with the current USB `SessionKey`. For an unpair request, the firmware reads the attached ECU again and compares its VIN, ECU type and part number against the saved pairing.

Only a matching ECU reaches `ClearPairing`. This function erases the saved calibration, VIN, software identifier, part number, ECU type and a few related status markers. It also clears any occupied tune metadata and tries to remove the associated flash files. Interestingly, the metadata is still erased even if deleting a file fails.

One important finding is that the device command does not contain a PC MachineID or any server-issued authorization token. The two checks are completely separate: the desktop checks with the service before sending the command, while the firmware only checks whether the attached ECU matches its saved pairing.

After receiving the acknowledgment, the desktop reads the pairing block one more time. If the calibration value is erased, it finally shows the unlock-success message.

### Firmware-Side Control Flow

The AVR handler makes a lot more sense as a simple state machine than as a wall of assembly addresses:

```text
USB dispatcher
  -> validate frame length and command family
  -> require an initialized provisioned key
  -> decrypt the commit under the current SessionKey
  -> validate the fixed marker
  -> branch on the commit selector
       pairing selector:
         require an empty saved-pairing record
         copy the live ECU identity into persistent storage
       unpair selector:
         refresh the live ECU identity
         compare it with the saved VIN/type/part tuple
         on match, call ClearPairing(0)
  -> return a success acknowledgment
```

`ClearPairing` writes erased values across the pairing record and tune metadata, then walks the occupied tune slots and requests deletion of their associated files. Again, the function never receives a server token or the PC MachineID. Its only authorization input is whether the caller's local ECU comparison succeeded.

### Validating With avr8js

Since I no longer had a working unit, I wanted some way to verify that the decompiler output actually matched what the firmware would do. Rewriting the routine in Python and testing my own rewrite wouldn't prove much, so I used [`avr8js`](https://github.com/wokwi/avr8js) to execute the original decoded AVR instructions instead.

The test harness loads the firmware, initializes SRAM and EEPROM with fake unit/ECU profiles, sets up the registers and stack expected by the target routine, and then steps the AVR until the function returns. This let me check three important cases:

1. A matching live and saved ECU profile reaches `ClearPairing`.
2. A mismatched ECU profile leaves the pairing data alone.
3. `ClearPairing` writes erased values across the expected pairing and tune-metadata fields.

All of the test data uses made-up VINs, identifiers and calibration values. This isn't the same as testing on a physical KTuner, but it does verify that our interpretation matches the instructions which would run on the device.

## What the Lock Actually Is

So, the lock isn't just a boolean stored on some server. It is a sequence of separate decisions:

1. The desktop authenticates cached account information.
2. The service accepts or rejects the submitted unit and ECU profile.
3. The desktop asks the hardware to commit the operation.
4. The firmware independently verifies the attached ECU against its saved pairing.
5. The desktop confirms that the hardware's pairing record was erased.

This explains why flashing the ECU back to stock isn't enough by itself, and why KTuner normally requires the original car to unlock the unit. The device checks the identity of the connected ECU, not just whether some server-side record says it can be unlocked. It also explains why moving to another PC isn't the main problem: the cached registration MachineID can still be used for the server exchange, but the check that actually clears the device is based on the live ECU identity.

## Legal Disclaimer

This article documents interoperability and repair research performed on lawfully acquired hardware and software. It is provided for informational and educational purposes, without warranties and without affiliation with or endorsement by KTuner. It does not include proprietary firmware, operational credentials, cryptographic keys or a tool for modifying a device. Do not use this information to access systems, accounts, vehicles or devices without the owner's authorization, or to defeat emissions, safety or other legal requirements. Laws and license terms vary by jurisdiction; obtain qualified legal advice before reproducing this work or applying it to a device.

## Credits

Most of this research was done with help from OpenAI models for both static and dynamic analysis. I also used Ghidra, x64dbg, WinDbg and Wireshark/TShark, along with [pyghidra-mcp](https://github.com/clearbluejar/pyghidra-mcp), [x64dbg-automate](https://github.com/dariushoule/x64dbg-automate-pyclient), [mcp-windbg](https://github.com/svnscha/mcp-windbg) and [Wireshark-MCP](https://github.com/bx33661/Wireshark-MCP) to help automate parts of the analysis.
