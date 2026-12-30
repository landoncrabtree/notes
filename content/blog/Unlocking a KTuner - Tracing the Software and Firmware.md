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

I started with `KTuner.exe` in Ghidra. I could follow the unlock button far enough to see a TCP request followed by a USB command. Both were encrypted and I was getting pretty tired of trying to follow a packed Xojo application. Surely it'd be easier to just dump the firmware, right?

I originally planned to dump the firmware from the physical board instead. However, the enclosure is ultrasonically welded and doesn't have a normal seam to pry apart. While opening it with a razor blade, I apparently damaged a connection or shorted something. The unit stopped working and, well, that ended the first version of this project.

Fast forward a bit and I remembered there's an "Update Device" option in KTuner. Where does the software get the firmware for a device I just broke? Turns out I had it the entire time.

I looked at KTuner 1.0.14.3 and the V1.2 firmware. I checked the network exchange against the service and ran individual firmware routines in an emulator. I never got to try a full unlock on the hardware.

## Registering and Locking a Unit

When you first open KTuner with the unit plugged in, you can register an account. If you've already got one and you're setting up a new PC, you enter the same email and password and click **Update**. [Account Registration](https://www.ktuner.com/KTunerHelp/account_registration.htm)

Once you plug the unit into the car, KTuner asks you to add it to your account. After that, you get a second prompt asking if you want to lock it to the ECU. Both steps require internet access. I used KTuner's instructions for the prompts and followed the pairing code to see where the ECU information ends up. [V1.2 Locking and Unlocking](https://www.ktuner.com/KTunerHelp/v1_2_locking_to_unlocking_from_an_ecu.htm)

```mermaid
sequenceDiagram
    participant PC as KTuner.exe
    participant Server as KTuner server
    participant Unit as V1.2
    participant ECU
    PC->>Server: Register or update account
    PC->>Unit: Read unit and ECU information
    Unit->>ECU: Read identity
    ECU-->>Unit: VIN, ECU type and part number
    Unit-->>PC: Unit and vehicle profiles
    PC->>Server: Register unit
    Server-->>PC: Registration result
    Note over PC: User confirms ECU lock
    PC->>Server: Request ECU pairing
    Server-->>PC: Pairing response
    PC->>Unit: Commit pairing
    Note over Unit: Save ECU profile in EEPROM
```

The part I was interested in was that last step. If I'd already flashed the car back to stock, what was still saved on the KTuner?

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

I used the lengths in the header to find the end of each resource. This gave me five firmware images.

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

For every byte in the password, `FDecrypt` makes a pass over the entire file. The position `i` starts at 1 on each pass. Every third byte in a group of four uses the first password byte `p0` instead of the current byte `c`. All of the arithmetic is modulo 256.

```text
i % 4 == 1: byte -= offset + i + c
i % 4 == 2: byte += c - offset - i
i % 4 == 3: byte += p0 - offset - i
i % 4 == 0: byte += c - 3 - offset - i
```

`FEncrypt` reverses the additions and subtractions.

### V1.2 and V2 Updater

The V1.2 and V2 updater splits the resource into 256-byte chunks and sends them over USB as-is. There’s an XOR loop in the desktop code, but the counters and increments are all zero. My guess is that the bootloader handles the decoding.

I noticed the same blocks of data repeating 512 bytes apart. The transform uses two interleaved XOR streams, one for even offsets and one for odd offsets. Once decoded, the V1.2 image had AVR reset vectors and readable KTuner strings. I loaded it into Ghidra as AVR8 code starting at flash address zero.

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

Most of the plist is stuff like gauge settings. The interesting part is that you can have multiple KTuners in one file, and each unit has its own list of ECU records. Here's the portion I was interested in.

| Key | Contents |
| --- | --- |
| `PRP` | Cached registration MachineID |
| `PRT`, `PR1`, `PR2` | Encrypted email, password and name, respectively |
| `PKacs[]` | Unit profiles |
| `PKacs[].PisA` | 11-character serial followed by the 8-character hex FTDI ID |
| `PKacs[].OE[]` | ECU records for that unit |
| `OE[].Oe1` | VIN |
| `OE[].Oe2` | ECU type |
| `OE[].Oe3` | Part number |
| `OE[].Oe4` | Software identifier |
| `OE[].Oe6` | Calibration value |

I figured once I had the XML I could just search for my VIN. Nope. The profile fields were base64 encoded and the decoded bytes still looked like garbage. The registration fields use `FEncrypt` with the cached MachineID. The unit and ECU strings use a separate additive transform.

## Following SuperSock

I worked backwards from the message KTuner displays after a successful unlock. This led me to `SuperSock`, which handles the TCP connection, and `KTuner.Commit`, which talks to the unit over USB.

`SuperSock` fetches an address from `/gaddress` and opens a TCP connection. The traffic uses a custom feedback cipher with a hardcoded eight-byte key. Each byte depends on the previous ciphertext byte, so a single corrupted byte affects two bytes of plaintext. The USB protocol uses the same type of cipher with separate keys.

For each byte, KTuner XORs the plaintext with the previous ciphertext byte. It then goes through the key one byte at a time, alternating between addition and XOR. To decrypt, we work backwards through the key, subtracting where KTuner added, then XOR with the previous ciphertext byte.

One thing that threw me off was a 128-byte encrypted response to the login request. How much data does the server need to send back to tell us we logged in?

```text
On the wire
  PC → Server   5A | Request type | Length (2 B) | Ciphertext
  Server → PC   5A | 00 82                       | Ciphertext (128 B)

Inside that 128-byte reply
  Random (3 B) | 5A | Random (33 B) | Login result (3 B) | Random (88 B)
                                      Family | Opcode | Status

Plaintext response
  Server → PC   5B | Length (2 B) | Message
```

Three bytes. The first `5A` tells us the frame is encrypted. The second one is a marker KTuner checks after decryption. The length is big endian and counts everything after the first byte, so `00 82` is 130 bytes including the two bytes we just read.

### Which MachineID?

`SuperSock.Update` sends the cached registration fields from the plist. Xojo calls these PStrings. For example, `ABC` is `03 41 42 43`. The first byte tells us to read three more.

The next request includes the unit identity, the current ECU profile and a freshly calculated MachineID. KTuner generates an eight-byte `StoreKey` for the unit and ECU fields and uses it again to read the returned records.

Here's how those two requests break down once we get to the message inside the frame. Each bracketed field is a PString.

```text
Account
  Opcode | Version | [Email] | [Password] | [Name] | [Registration ID] | Client version

Unit
  Opcode | StoreKey (8 B) | [Current PC ID] | [Unit identity] | [VIN]
         | [ECU type] | [Part number] | [Software] | [Reserved] | Calibration (4 B)
```

The reserved string is empty, so it takes up one byte for the length. The calibration and client version are little endian. The server uses big endian for the numbers in its reply.

```text
Unit reply
  Family | Opcode | Status | Double (8 B) | [Unit identity]
  Type | Limit | Enabled | ID (4 B) | Allow (2 B) | Record count (2 B)

For each ECU record
  [VIN] | [ECU type] | [Part number] | [Software] | [Reserved] | Calibration (4 B)
```

The record count is what I was looking for. KTuner uses it to decide whether to go ahead with the USB command.

| Request | MachineID |
| --- | --- |
| Account authentication | Cached registration ID from `PRP` |
| Unit and ECU lookup | Current PC's MachineID |

I couldn't tell from the exchange whether the server requires both IDs to match. What I could tell was that a successful reply with one ECU record led to `KTuner.Commit(True)`.

## Hardware Unlock Sequence

Once you've flashed the car back to stock, you have 30 seconds after connecting to click **Unlock Unit from ECU**. You need internet access and the unit plugged into the car with the ignition on and the engine off. [KTuner V1.2 instructions](https://www.ktuner.com/KTunerHelp/v1_2_locking_to_unlocking_from_an_ecu.htm)

```mermaid
sequenceDiagram
    autonumber
    participant PC as Desktop
    participant Server as KTuner server
    participant KT as KTuner V1.2
    participant ECU as Connected ECU

    Note over KT: Load provisioned device key at startup
    PC->>KT: Session challenge
    KT-->>PC: New session key and challenge proof
    PC->>KT: Read current ECU and saved pairing
    KT-->>PC: Encrypted current and paired profiles
    PC->>Server: Authenticate account
    Server-->>PC: Login result
    PC->>Server: Submit unit and ECU profile
    Server-->>PC: One ECU record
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

The desktop and unit start with a device-specific key tied to the FTDI chip. The desktop sends a random challenge and the unit sends back a session key along with part of the challenge. Once the desktop verifies the reply, it uses that session key for the rest of the USB connection.

### Reading Unit Information

Next, the desktop asks for the current ECU information and the pairing information stored on the unit. The response contains two independently encrypted blocks:

| Block | Contents |
| --- | --- |
| Current | ECU type, VIN, part number, software identifier and calibration value read from the attached ECU |
| Pairing | The unit's stored pairing information, including VIN and calibration value |

Here's the USB exchange for that read. The request length counts the command itself. The reply length counts the two blocks and the flags byte.

```text
PC → Unit   Frame marker (2 B) | 02 00 | Read command (2 B)
Unit → PC   Reply type (1 B)   | 87 00 | Current (62 B) | Pairing (72 B) | Flags (1 B)
```

USB lengths are little endian, so `87 00` is 135 bytes. The two blocks are encrypted separately. If you read them as one continuous stream, the first block looks fine and the second starts off with garbage.

### Commit and Verification

Here's where I expected to see some sort of authorization token from the server. The commit carries neither a server token nor a PC MachineID. The firmware reads the ECU again and compares its identity against the saved pairing.

On a match, `ClearPairing` erases the saved ECU profile and tune metadata. It also tries to delete the associated files. Even if deleting a file fails, the metadata still gets cleared.

The desktop reads the pairing block one more time. If the saved calibration value is erased, you finally get the success message.

### Validating With avr8js

Since I no longer had a working unit, I wanted some way to verify that the decompiler output actually matched what the firmware would do. Rewriting the routine in Python and testing my own rewrite wouldn't prove much, so I used [`avr8js`](https://github.com/wokwi/avr8js) to execute the original decoded AVR instructions instead.

I loaded the original AVR instructions into the emulator and set up two fake ECU profiles in memory. With matching profiles, the handler reached `ClearPairing` and erased the pairing and tune metadata. With a mismatch, the saved pairing stayed intact.

So, back to my Accord. I had flashed the car back to stock, which made the unlock option available. I still needed to click it while I had the car. By the time I went to sell the KTuner, the one thing it wanted to check was sitting in somebody else's driveway.

## Legal Disclaimer

This article documents interoperability and repair research performed on lawfully acquired hardware and software. It is provided for informational and educational purposes, without warranties and without affiliation with or endorsement by KTuner. It does not include proprietary firmware, operational credentials, cryptographic keys or a tool for modifying a device. Do not use this information to access systems, accounts, vehicles or devices without the owner's authorization, or to defeat emissions, safety or other legal requirements. Laws and license terms vary by jurisdiction; obtain qualified legal advice before reproducing this work or applying it to a device.

## Credits

Most of this research was done with help from OpenAI models for both static and dynamic analysis. I also used Ghidra, x64dbg, WinDbg and Wireshark/TShark, along with [pyghidra-mcp](https://github.com/clearbluejar/pyghidra-mcp), [x64dbg-automate](https://github.com/dariushoule/x64dbg-automate-pyclient), [mcp-windbg](https://github.com/svnscha/mcp-windbg) and [Wireshark-MCP](https://github.com/bx33661/Wireshark-MCP) to help automate parts of the analysis.
