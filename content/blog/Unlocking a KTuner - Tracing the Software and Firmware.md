---
title: Unlocking a KTuner - Tracing the Software and Firmware
draft: false
tags:
  - reverse-engineering
  - embedded
  - hardware-hacking
---

## How I Ended Up With a Locked KTuner

I used to have a Honda Accord 2.0T and decided to tune it. I bought a KTuner V1.2, which plugs into the OBD-II port and lets you flash a different calibration onto the car's engine control unit (ECU).

When I sold the Accord, I flashed it back to stock. I figured that would unlock the KTuner and I could sell it separately. Turns out there's a button for that, and you need the car to use it.

I reached out to KTuner and showed them proof that the ECU had been flashed back to stock. They refused to unlock the unit and said my only option was to purchase a new one. At that point, I wanted to figure out how the locking actually worked. Was it a desktop setting, something stored on a server, or enforced by the device itself? What did the unlock button actually do?

I started with `KTuner.exe` in Ghidra. I could follow the unlock button far enough to see a TCP request followed by a USB command. Both were encrypted and I was getting pretty tired of trying to follow a packed Xojo application. Surely it'd be easier to just dump the firmware, right?

I originally planned to dump the firmware from the physical board instead. However, the enclosure is ultrasonically welded and doesn't have a normal seam to pry apart. While opening it with a razor blade, I apparently damaged a connection or shorted something. The unit stopped working and, well, that ended the first version of this project.

Fast forward a bit and I remembered there's an "Update Device" option in KTuner. Where does the software get the firmware for a device I just broke? Turns out I had it the entire time.

I looked at KTuner 1.0.14.3 and the V1.2 firmware. I checked the network exchange against the service and ran individual firmware routines in an emulator. I never got to try a full unlock on the hardware.

## The Binary

### Binary Protections

`KTuner.exe` is a 32-bit x86 Windows application built with Xojo/REALbasic. I found references to Enigma Protector, a small import table and a pretty substantial overlay. Most of the 414 MB file sits outside the mapped PE image.

The executable I analyzed was KTuner 1.0.14.3:

```text
SHA-256: 19d251ee3d593ba05d6e7baafc4b7524c8cdf7ccc80c19f276079f56a41c5007
```

### Getting the Code Into Ghidra

Starting it directly under a debugger produced an anti-debugging message. However, starting it normally and attaching x32dbg after initialization worked. The actual application code lived in a large private executable allocation instead of the original PE sections, with a few other allocations holding Xojo strings, globals and embedded resources.

I dumped the code, strings, globals and resources and put them into a PE at their original runtime addresses. This way, when Ghidra sees a pointer in the code dump, it actually has something to point to.

One weird thing with Xojo is that a reference to a string points to the object header. In this build the text starts 25 bytes later. Once I accounted for that, I could follow references to the firmware update messages back to the updater.

Xojo's saved-stack-pointer behavior also confused Ghidra's stack analysis. For a few functions, I made separate analysis copies and replaced the confusing stack reloads with equivalent frame-relative calculations. This made the decompiler output readable, but I still checked everything against the original instructions whenever something looked suspicious.

### Finding the Firmware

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

| Resource | Target | Bytes |
| --- | --- | ---: |
| `KTunerF` | Older V1 path | 27,936 |
| `KTUr1` | Older V1 path | 36,704 |
| `SWKTV1UPD1028` | V1.2 | 68,758 |
| `SWKTUPD1028` | V2 | 126,326 |
| `SWBETAV2` | Alternate V2 | 126,536 |

The V1 updater runs the resource through `FDecrypt`, pads it to a 16-byte boundary and encrypts the USB transfer with AES-ECB.

The V1.2 and V2 updater splits the resource into 256-byte chunks and sends them over USB as-is. There’s an XOR loop in the desktop code, but the counters and increments are all zero. My guess is that the bootloader handles the decoding.

I noticed the same blocks of data repeating 512 bytes apart. The transform uses two interleaved XOR streams, one for even offsets and one for odd offsets. Once decoded, the V1.2 image had AVR reset vectors and readable KTuner strings. I loaded it into Ghidra as AVR8 code starting at flash address zero.

### FEncrypt and FDecrypt

I expected to find the decryption logic in `FDecrypt` itself. Following its dispatch table at runtime eventually led to a separately mapped Xojo plugin called `EHEncrypt.dll`.

For every byte in the password, `FDecrypt` makes a pass over the entire buffer. The position `i` starts at 1 on each pass. Every third byte in a group of four uses the first password byte `p0` instead of the current byte `c`. All of the arithmetic is modulo 256.

```text
i % 4 == 1: byte -= offset + i + c
i % 4 == 2: byte += c - offset - i
i % 4 == 3: byte += p0 - offset - i
i % 4 == 0: byte += c - 3 - offset - i
```

`FEncrypt` reverses the additions and subtractions.

I ended up seeing these same functions again when I started looking at the account information KTuner saves on your PC.

## Registering and Locking a Unit

When you first open KTuner with the unit plugged in, you can register an account. If you've already got one and you're setting up a new PC, you enter the same email and password and click **Update**. [Account Registration](https://www.ktuner.com/KTunerHelp/account_registration.htm)

Once you plug the unit into the car, KTuner asks you to add it to your account. After that, you get a second prompt asking if you want to lock it to the ECU. Both steps require internet access. I used KTuner's instructions for the prompts and followed the pairing code to see where the ECU information ends up. [V1.2 Locking and Unlocking](https://www.ktuner.com/KTunerHelp/v1_2_locking_to_unlocking_from_an_ecu.htm)

### KTuner's Network Protocol

I wanted to see what KTuner was sending over the network, so I started with `SuperSock`.

`SuperSock` gets the server address from `/gaddress` and opens a TCP connection. KTuner uses its own protocol over TCP. Requests are encrypted and the server can respond with either an encrypted or a plaintext message.

**Encrypted request**

```mermaid
---
config:
  packet:
    bitsPerRow: 32
    bitWidth: 26
    rowHeight: 48
---
packet-beta
0-7: "5A (1 B)"
8-15: "Request type (1 B)"
16-31: "Length (2 B)"
32-63: "Ciphertext (length − 3 bytes) …"
```

**Encrypted response**

```mermaid
---
config:
  packet:
    bitsPerRow: 32
    bitWidth: 26
    rowHeight: 48
---
packet-beta
0-7: "5A (1 B)"
8-23: "Length (2 B)"
24-31: "Ciphertext …"
```

**Plaintext response**

```mermaid
---
config:
  packet:
    bitsPerRow: 32
    bitWidth: 26
    rowHeight: 48
---
packet-beta
0-7: "5B (1 B)"
8-23: "Length (2 B)"
24-31: "Message …"
```

Length is a two-byte big-endian integer. It counts everything *after* the first byte of the frame (`5A` or `5B`) through the end of the frame. So, the entire packet is `length + 1` bytes. The ciphertext is `length - 3` bytes for a request and `length - 2` bytes for a response. For a plaintext response, the message is `length - 2` bytes.

**Decrypted ciphertext**

```mermaid
---
config:
  packet:
    bitsPerRow: 128
    bitWidth: 7
    rowHeight: 48
---
packet-beta
0-23: "Random (3 B)"
24-31: "5A"
32-127: "Random padding (first 12 B)"
128-255: "Random padding (next 16 B)"
256-295: "Padding (5 B)"
296-383: "Message + trailing padding …"
```

Both encrypted frames have a second `5A` inside the ciphertext. Once we decrypt it, the first 37 bytes are always laid out the same way. The message starts at byte 37, followed by more random padding. The length of the message depends on the opcode.

**Encrypting the traffic**

KTuner uses a hardcoded eight-byte key and a feedback byte to start the cipher. For each byte, KTuner XORs the plaintext with the previous ciphertext byte. It then goes through the key one byte at a time, alternating between addition and XOR. To decrypt, we work backwards through the key, subtracting where KTuner added, then XOR with the previous ciphertext byte. The USB protocol uses the same cipher with separate keys.

### A Login Exchange

**Desktop → Server**

`SuperSock.Update` pulls the registration fields from the plist. Xojo sends each string as a PString, which is just a length byte followed by the string. For example, `ABC` would be `03 41 42 43`. Here's the 80-byte login payload from my capture, with the account data labeled by field.

```mermaid
---
config:
  packet:
    bitsPerRow: 128
    bitWidth: 7
    rowHeight: 48
---
packet-beta
0-7: "02"
8-15: "01"
16-23: "0C"
24-119: "Email (12 B)"
120-127: "0B"
128-215: "Password (11 B)"
216-223: "0F"
224-255: "Name (4 B)"
256-343: "Name (11 B)"
344-351: "20"
352-383: "ID (4 B)"
384-511: "Registration ID (16 B)"
512-607: "Registration ID (12 B)"
608-639: "Client version"
```

The first two bytes identify the login request. The email, password and name are already encrypted at this point. KTuner also transforms the cached MachineID before sending it. The last four bytes are the client version in little endian.

Next, KTuner adds the 37-byte prefix and, in this case, 60 bytes of random padding at the end.

```mermaid
---
config:
  packet:
    bitsPerRow: 256
    bitWidth: 4
    rowHeight: 40
---
packet-beta
0-255: "Prefix (first 32 B)"
256-295: "Last 5 B"
296-511: "Login payload (first 27 B)"
512-767: "Login payload (next 32 B)"
768-935: "Login payload (last 21 B)"
936-1023: "Padding (11 B)"
1024-1279: "Padding (32 B)"
1280-1415: "Padding (17 B)"
```

KTuner encrypts all 177 bytes together and sticks the four-byte header in front. The headers and lengths below are from the capture. The ciphertext prefixes are made up to show where the encrypted bytes go.

```mermaid
---
config:
  packet:
    bitsPerRow: 32
    bitWidth: 26
    rowHeight: 48
---
packet-beta
0-7: "5A"
8-15: "02"
16-31: "00 B4"
32-63: "BE EF 13 37 … (177 B total)"
```

**Server → Desktop**

```mermaid
---
config:
  packet:
    bitsPerRow: 32
    bitWidth: 26
    rowHeight: 48
---
packet-beta
0-7: "5A"
8-23: "00 82"
24-31: "CA"
32-63: "FE 42 19 … (128 B total)"
```

KTuner decrypts the 128 bytes after the header. In the example above, that starts with `CA`. At offset 37 in the decrypted buffer we get the login result.

```mermaid
---
config:
  packet:
    bitsPerRow: 24
    bitWidth: 34
    rowHeight: 48
---
packet-beta
0-7: "Family 01"
8-15: "Opcode 02"
16-23: "Status 01"
```

That's it. `01 02 01` tells us the login was successful. The remaining 88 bytes are padding.

### Registering the Unit

Here's how I pieced together the registration process from KTuner's instructions and the code.

```mermaid
sequenceDiagram
    participant PC as KTuner.exe
    participant Lookup as /gaddress
    participant Server as KTuner server
    participant Unit as V1.2
    participant ECU
    PC->>Lookup: HTTP GET /gaddress
    Lookup-->>PC: Address encoded as ASCII hex
    PC->>Server: 5A · type · length · encrypted account request
    Server-->>PC: Frame · length · account result
    PC->>Unit: USB · marker · length · read unit info
    Unit->>ECU: Read identity
    ECU-->>Unit: VIN, ECU type and part number
    Unit-->>PC: Unit and vehicle profiles
    PC->>Server: 5A · type · length · encrypted unit registration
    Server-->>PC: Frame · length · registration result
    Note over PC: User confirms ECU lock
    PC->>Server: 5A · type · length · encrypted pairing request
    Server-->>PC: Frame · length · pairing response
    PC->>Unit: USB · marker · length · commit pairing
    Note over Unit: Save ECU profile in EEPROM
```

## KTuner Prefs.plist

At this point, I had another problem: after selling the car and breaking the hardware, I no longer remembered the ECU or KTuner serial numbers. Fortunately, I still had an old `%APPDATA%\KTuner Prefs.plist` file from the PC I originally used with the unit.

Despite the `.plist` extension, this isn't a normal XML property list. The file starts with a short encrypted header followed by an encrypted XML document. Both layers use the same `FDecrypt` routine from earlier, just with different fixed passwords.

### Plist Schema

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

### What's Encrypted?

I figured once I had the XML I could just search for my VIN. Nope. The unit and ECU strings are base64 encoded, and even after decoding them I was still looking at garbage.

Remember how `FEncrypt` makes one pass over the data for every byte in the password? We can combine those passes into a single addition per byte. The position term gets added once per pass, so the length here is the **password length**, even if we're looking at a 17-byte VIN.

```text
encoded[i] = (original[i] + password_length * (i + 1) + delta[i % 4]) % 256
```

For example, let's use `AB` as the password and `ABCDE` as the input. The password bytes are 65 and 66, so the first addition is `65 + 66 = 131`. The four values in `delta` are `[131, -131, -130, -125]` with the offset set to zero.

| Input | Calculation | Encoded byte |
| --- | --- | ---: |
| A | 65 + 2 × 1 + 131 | 198 |
| B | 66 + 2 × 2 − 131 | 195 |
| C | 67 + 2 × 3 − 130 | 199 |
| D | 68 + 2 × 4 − 125 | 207 |
| E | 69 + 2 × 5 + 131 | 210 |

The second result is negative, so we wrap it around to 195. By the time we get to `E`, we're back to the first addition. To get the original bytes back, we subtract the same amounts modulo 256.

The registration fields use `FEncrypt` with the MachineID saved in `PRP` as the password for the email, password and name.

## Unlocking the Unit

Once you've flashed the car back to stock, you have 30 seconds after connecting to click **Unlock Unit from ECU**. You need internet access and the unit plugged into the car with the ignition on and the engine off. [KTuner V1.2 instructions](https://www.ktuner.com/KTunerHelp/v1_2_locking_to_unlocking_from_an_ecu.htm)

I worked backwards from the message KTuner displays after a successful unlock. This led me to `SuperSock`, which handles the TCP connection, and `KTuner.Commit`, which talks to the unit over USB.

### What Gets Sent to the Server?

The login uses the MachineID cached in the plist. For the next request, KTuner calculates it again on the current PC. On Windows, that's `uppercase_hex(MD5("MachineID" || disk_serial || cpu_brand))`. The disk serial is the first `Win32_PhysicalMedia.SerialNumber` converted to UTF-8. The CPU brand comes from CPUID, up to the first null byte. KTuner concatenates the three values without separators.

The desktop generates an eight-byte `StoreKey` for the unit and ECU fields and uses it again to read the returned records. I could follow where KTuner uses the key, but I didn't identify the generator. I can't say whether it's a CSPRNG.

**Unit request**

Here's the 127-byte payload from one request. Each PString has a one-byte length prefix. For example, `11` in hex is 17, so the VIN takes up 18 bytes on the wire including the length byte.

| Field | Length prefix (hex) | Data bytes |
| --- | --- | ---: |
| Opcode | — | 1 |
| StoreKey | — | 8 |
| Current MachineID | `20` | 32 |
| Unit serial + FTDI ID | `13` | 19 |
| VIN | `11` | 17 |
| ECU type | `0E` | 14 |
| Part number | `0B` | 11 |
| Software identifier | `0E` | 14 |
| Reserved string | `00` | 0 |
| Calibration | — | 4 |

The reserved string is empty, so all we get is the `00` length byte right before the calibration value. The request uses little endian for the calibration. The reply uses big endian.

**Unit reply**

```mermaid
---
config:
  packet:
    bitsPerRow: 128
    bitWidth: 7
    rowHeight: 48
---
packet-beta
0-7: "Fam"
8-15: "Op"
16-23: "Stat"
24-87: "Double (8 B)"
88-95: "Len"
96-127: "Unit ID …"
```

The unit identity is a PString. After it, the server sends the following fields and repeats the ECU record for each entry in the count.

```mermaid
---
config:
  packet:
    bitsPerRow: 128
    bitWidth: 7
    rowHeight: 48
---
packet-beta
0-7: "Type"
8-15: "Limit"
16-23: "Flag"
24-55: "ID (4 B)"
56-71: "Allow"
72-87: "Count"
88-127: "ECU records …"
```

Each ECU record contains five PStrings (VIN, ECU type, part number, software and a reserved string) followed by a four-byte calibration value.

| Request | MachineID |
| --- | --- |
| Account authentication | Cached registration ID from `PRP` |
| Unit and ECU lookup | Current PC's MachineID |

I wanted to see if the server cared about the difference, so I tried sending a different MachineID in the unit request. The server accepted it. In the desktop code, a successful reply with exactly one ECU record gets us to `KTuner.Commit(True)`.

### From the Desktop to the ECU

```mermaid
sequenceDiagram
    autonumber
    participant PC as Desktop
    participant Lookup as /gaddress
    participant Server as KTuner server
    participant KT as KTuner V1.2
    participant ECU as Connected ECU

    Note over KT: Load provisioned device key at startup
    PC->>KT: Session challenge
    KT-->>PC: New session key and challenge proof
    PC->>KT: USB · marker · length · read unit info
    KT-->>PC: USB · type · length · current · pairing · flags
    PC->>Lookup: HTTP GET /gaddress
    Lookup-->>PC: Server address
    PC->>Server: 5A · type · length · encrypted login
    Server-->>PC: 5A · length · encrypted login result
    PC->>Server: 5A · type · length · encrypted unit request
    Server-->>PC: 5A · length · encrypted unit reply
    PC->>KT: USB · marker · length · encrypted commit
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

The desktop and unit start with a device-specific key tied to the FTDI chip. The desktop sends a 16-byte challenge. The unit replies with an eight-byte session key and the last four bytes of the challenge. Once the desktop checks those four bytes, it uses the session key for the rest of the USB connection. I didn't identify the generators for the desktop challenge or the firmware's session key.

### Reading Unit Information

The desktop asks for two sets of ECU information. The first comes from the car that's plugged in right now. The second is what the KTuner saved in EEPROM when you locked it to the car.

Here's the USB exchange for that read. The request length counts the command itself. The reply length counts the two blocks and the flags byte.

**Request**

```mermaid
---
config:
  packet:
    bitsPerRow: 48
    bitWidth: 18
    rowHeight: 48
---
packet-beta
0-15: "Frame marker"
16-31: "02 00"
32-47: "Read command"
```

**Response**

```mermaid
---
config:
  packet:
    bitsPerRow: 128
    bitWidth: 7
    rowHeight: 48
---
packet-beta
0-7: "Type"
8-23: "87 00"
24-519: "Current (62 B)"
520-1095: "Pairing (72 B)"
1096-1103: "Flags"
```

USB lengths are little endian, so `87 00` is 135 bytes. That's 62 bytes for the current ECU, 72 for the saved pairing and one for the flags. The flags tell us which layout we're looking at. Here's the normal layout after decrypting the two blocks separately.

| Field | Current (62 B) | Pairing (72 B) |
| --- | --- | --- |
| ECU type | 2–15 | 58–71 |
| VIN | 16–32 | 10–26 |
| Part number | 33–43 | 45–55 |
| Software identifier | 44–57 | 29–42 |
| Calibration (little endian) | 58–61 | 4–7 |

The offsets start at zero in each block and include both endpoints. The VIN is 17 bytes in both blocks. It starts at byte 16 in the current block and byte 10 in the saved one. The pairing block starts with two random bytes. I didn't identify the remaining bytes at offsets 2–3, 8–9, 27–28, 43–44 and 56–57, or the first two bytes of the current block.

### Commit and Verification

Here's where I expected to see some sort of authorization token from the server. The commit carries neither a server token nor a PC MachineID. The firmware reads the ECU again and compares its identity against the saved pairing.

On a match, `ClearPairing` erases the saved ECU profile and tune metadata. It also tries to delete the associated files. Even if deleting a file fails, the metadata still gets cleared.

The desktop reads the pairing block one more time. If the saved calibration value is erased, you finally get the success message.

### Validating With avr8js

Since I no longer had a working unit, I wanted some way to verify that the decompiler output actually matched what the firmware would do. Rewriting the routine in Python and testing my own rewrite wouldn't prove much, so I used [`avr8js`](https://github.com/wokwi/avr8js) to execute the original decoded AVR instructions instead.

I loaded the original AVR instructions into the emulator and set up two fake ECU profiles in memory. With matching profiles, the handler reached `ClearPairing` and erased the pairing and tune metadata. With a mismatch, the saved pairing stayed intact.

## What Do You Actually Need to Unlock It?

So, what do you need? An account the server accepts, an internet connection and the KTuner plugged into the original car after flashing it back to stock.

The server returns a record of the unit and its paired ECU. My guess is that the server-side unlock frees up the unit for registration again. I didn't test that part. What I could verify was that the KTuner keeps its own copy of the pairing in EEPROM. The firmware clears it after checking the connected ECU.

So, back to my Accord. I had flashed the car back to stock, which made the unlock option available. I still needed to click it while I had the car. By the time I went to sell the KTuner, the one thing it wanted to check was sitting in somebody else's driveway.

## Legal Disclaimer

This article documents interoperability and repair research performed on lawfully acquired hardware and software. It is provided for informational and educational purposes, without warranties and without affiliation with or endorsement by KTuner. It does not include proprietary firmware, operational credentials, cryptographic keys or a tool for modifying a device. Do not use this information to access systems, accounts, vehicles or devices without the owner's authorization, or to defeat emissions, safety or other legal requirements. Laws and license terms vary by jurisdiction; obtain qualified legal advice before reproducing this work or applying it to a device.

## Credits

Most of this research was done with help from OpenAI models for both static and dynamic analysis. I also used Ghidra, x64dbg, WinDbg and Wireshark/TShark, along with [pyghidra-mcp](https://github.com/clearbluejar/pyghidra-mcp), [x64dbg-automate](https://github.com/dariushoule/x64dbg-automate-pyclient), [mcp-windbg](https://github.com/svnscha/mcp-windbg) and [Wireshark-MCP](https://github.com/bx33661/Wireshark-MCP) to help automate parts of the analysis.
