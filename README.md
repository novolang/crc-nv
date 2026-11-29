# crc-nv

A cyclic redundancy check (CRC) is the remainder left when a message,
read as one long binary polynomial, is divided by a fixed generator
polynomial. It costs one table lookup and one exclusive-or per byte,
and it detects every burst of errors shorter than its own width. That
is why a lossy link carries one: a UART, a radio, a disk sector. This
package brings eleven named CRC algorithms to novo-lang, taken from the
[catalogue of parametrised CRC
algorithms](https://reveng.sourceforge.io/crc-catalogue/all.htm). Seven of
them also run on a microcontroller with no heap allocator.

## What a cyclic redundancy check is

A CRC algorithm is named by four parameters. Two programs agree on a
number only when all four agree.

The **polynomial** is the divisor. It is written as the coefficients of
a binary polynomial, one bit each, with the highest coefficient left
out because it is always 1. The **initial state** is the value the
remainder starts from, before the first byte of the message is folded
in. **Reflection** says which end of each byte enters the division
first. A reflected algorithm feeds the least significant bit first and
shifts its state right. A non-reflected one feeds the most significant
bit first and shifts left. The **final xor** is the value
exclusive-ored into the remainder once the last byte is in.

The **width** is how many bits the result has. It is 8, 16, 32 or 64
bits here. The width is also what bounds the check. A burst of errors shorter than the width is
always detected.

A catalogue entry also publishes a **check value**. That is the
algorithm's result over the nine ASCII bytes `123456789`. The check
value is what to compare against when a value computed here disagrees
with a value from another program. A disagreement is almost always the
wrong variant rather than a wrong implementation, and the check value
says which variant each side is running.

## Install

```
novo pkg add crc-nv
```

## Example

```novo
use crc
use std.bytes

fn main() [io]
    // Build the algorithm once. The constructor of a 32-bit algorithm
    // computes a 256-entry table.
    let algo = crc.crc32()
    // The check value of CRC-32, over the nine bytes the catalogue
    // quotes it for.
    println("${algo.checksum(bytes.from_str("123456789"))}")   // 3421780262
```

Build and test with `novo pkg build` and `novo test tests/crc_tests.nv`.

## What the package contains

| Module | Contents |
| --- | --- |
| `crc` | The `Crc` value, the eleven constructors that build one, and the calls a caller makes on it: `start`, `step`, `update`, `update_range`, `finish`, `checksum` and `verify`.  The three CRC-32C functions for a program with no heap allocator, `crc32c_start`, `crc32c_step` and `crc32c_finish`. |
| `crcbits` | The algorithms for a program with no heap allocator, each as `_start`, `_step` and `_finish` over an `Int` state, with no `Crc` value: CRC-32, CRC-32C, CRC-16/XMODEM, CRC-16/ARC, CRC-16/X-25, CRC-16/MCRF4XX and CRC-8/NRSC-5. |

The API reference is on
[the package's page](https://novo-lang.org/packages/crc-nv). `novo doc`
generates it from these sources: every `pub` declaration with its
signature, its effect row and the comment block written above it. Each
constructor's comment names its algorithm's four parameters and its
published check value, and an example beside it computes that value.

## How to choose an entry point

The algorithms, and the formats that name them:

| Constructor | Where the algorithm is used |
| --- | --- |
| `crc32` | zlib, gzip, PNG, ZIP and Ethernet. This is the one to reach for when a format says only "CRC-32". |
| `crc32c` | iSCSI, SCTP, ext4 and Btrfs. It uses the Castagnoli polynomial, which RFC 3309 specifies for SCTP. |
| `crc16_modbus` | The frame check of Modbus RTU, in the Modbus over Serial Line specification. |
| `crc16_ccitt_false` | The 16-bit variant widely called "CRC-16-CCITT". It is not the algorithm CCITT specified. The catalogue's name for it is kept here, because it is the name a reader arrives holding. |
| `crc16_xmodem` | The XMODEM file transfer, the Redis Cluster key slot and the MCUmgr serial transport. It is `crc16_ccitt_false` started from 0. |
| `crc16_arc` | LHA, ARC and the Micro-XRCE-DDS serial transport. It is `crc16_modbus` started from 0. |
| `crc16_x25` | The frame check sequence of HDLC, X.25 and PPP (RFC 1662). The catalogue also files it as CRC-16/IBM-SDLC. |
| `crc16_mcrf4xx` | The E2E-CRC of the Bluetooth Reconnection Configuration Service. It is `crc16_x25` without the final xor. |
| `crc8_nrsc5` | The check byte the Sensirion humidity sensors send after every two data bytes, and several other I2C parts. |
| `crc32_bzip2` | The bzip2 container. It has the polynomial of `crc32` and the opposite bit order. |
| `crc64_xz` | The xz container. A result with the top bit set reads as a negative `Int`. |

The calls, and who uses which:

**`checksum` and `verify` take the whole buffer.** `checksum` answers
the check value and `verify` answers whether the buffer carries a check
value the caller already has. This is the pair for a program that holds
all the bytes at once.

**`start`, `update` and `finish` take the message in pieces.** `start`
answers the state a message begins from, `update` folds a chunk into a
state and answers the new one, and `finish` turns a state into a check
value. This is the form for a message that arrives a chunk at a time.

**`update_range` covers part of a buffer.** It folds `count` bytes from
an offset, so a frame whose header and trailer are outside the check
needs no slice cut for them.

**`step` takes one byte.** It takes an `Int` and answers an `Int`, and
it reads no buffer at all. This is the call a receiver makes when the
bytes come off a UART as they arrive.

**The `_start`, `_step` and `_finish` functions of `crcbits` need no heap.**
`crc32c_start`, `crc32c_step` and `crc32c_finish` are CRC-32C as three
functions over an `Int` state, with the table in the code rather than in
memory; `crc` keeps these three under the same names. `crc32`,
`crc16_xmodem`, `crc16_arc`, `crc16_x25`, `crc16_mcrf4xx` and `crc8_nrsc5`
have the same three in `crcbits`, and fold a byte in eight steps with no table. A
microcontroller's firmware uses them, one byte at a time, from flash or
from a fixed-size buffer. Each answers what its constructor's `checksum`
answers over the same bytes.

## The rules a user needs

1. **Build the algorithm once and keep the value.** A constructor of a
   32-bit or a 64-bit algorithm computes a 256-entry table, and building
   one per message costs more than the message. The 8-bit and the 16-bit
   constructors compute nothing: they fold a byte in eight steps, and a
   message of 256 bytes or more builds its table for the call, so a
   one-call checksum of a short frame or a key costs what a hand-written
   loop costs.
2. **A `Crc` value holds no running state.** One value serves every
   message and every thread. The running state is an `Int` the caller
   passes through.
3. **A running state is not a check value.** The final xor has not been
   applied to what `start` and `update` answer, so nothing should
   compare against one. `finish` applies the final xor, once.
4. **`finish` is called once per message.** Applying the final xor
   twice undoes it.
5. **`update_range` trusts the range it is given.** A byte outside the
   buffer reads as 0 rather than stopping the program, because a frame
   length is input.
6. **Modbus RTU sends the two check bytes low byte first.** That is the
   framing's business rather than this package's. `crc16_modbus`
   answers the number.
7. **A CRC is an error check and not a signature.** It detects
   accidental corruption. It does nothing at all against a change
   someone made on purpose.

## Running on a microcontroller

The `_start`, `_step` and `_finish` functions of `crcbits`, for CRC-32,
CRC-32C, CRC-16/XMODEM, CRC-16/ARC, CRC-16/X-25, CRC-16/MCRF4XX and CRC-8/NRSC-5,
build for a microcontroller with no heap allocator. A program calls them
from `crcbits`, which holds no `Crc` value, so its image carries none of the
host half's type tables. The CRC-32C functions read a
16-entry table written as code, four bits of a byte at a time. The others
fold a byte in eight steps and hold no table. All of them allocate
nothing. The `Crc` value of a 32-bit or a 64-bit algorithm holds its
256-entry table as a list, and its
one-call forms take `Bytes`, so those parts run on a host only. Each of
them is declared for the host, so a device program that depends on this
package is built without them.

`tests/embedded_probe.nv` is a device program that computes the check
value of each of the seven algorithms with these functions:

```
novo build --target=nrf52-qemu tests/embedded_probe.nv
qemu-system-arm -machine mps2-an386 -nographic -semihosting -kernel embedded_probe.elf
```

The registry lists the `crc` and `crcbits` modules at the embedded tier.
`src/main.nv`, the entry point the manifest names, prints a line, and
is listed at the host tiers only.

## What is not included

- **Every catalogue entry.** The eleven here are the algorithms a wire
  format in this ecosystem names. `std.codec.crc8` is a CRC-8 with
  another parameter set.
- **A custom polynomial.** A caller cannot pass one in, so every
  algorithm this package computes is one a catalogue entry specifies
  and a check value pins.
- **Hardware acceleration.** CRC-32C has a processor instruction on
  x86-64 and on AArch64, and this package does not reach for it. The
  cost is the table on every target.
- **The other four algorithms without a heap.** CRC-16/CCITT-FALSE,
  CRC-16/MODBUS, CRC-32/BZIP2 and CRC-64/XZ have no
  `_start`, `_step` and `_finish` form.
- **A constant-time comparison.** `verify` is `checksum(src) ==
  expected` and nothing more, because a CRC is not a signature.
- **Any input or output.** Every function here is arithmetic over bytes
  the caller already holds, which is why the layer is `core` and no
  function declares an effect.

## Related packages

- `std.codec` in the standard library has `crc8`, `crc16_ccitt` and
  `crc32`. Each is an extern over a host C symbol, so each is one call
  and already linked on a host. There is no CRC-32C and no
  CRC-16/MODBUS among them, no streaming form, no range form, and the
  externs are available under the LLVM backend rather than on every
  target.

## Tests

```
novo test tests/crc_tests.nv
```

The suite asserts the published check value of every algorithm, the
result over an empty message, a streaming split and a byte-at-a-time
walk that both agree with the one-call answer, the heap-free forms
against the table forms over every byte value, `update_range` against a
framed message, that a single flipped bit changes the answer, that
`verify` answers both ways, that the reflected and non-reflected 16-bit
algorithms disagree, and that no result leaves its own width.

The check values come from the catalogue of parametrised CRC
algorithms. Every example in a documentation comment is compiled by
`novo doc` and run by `novo test`, so a check value that stopped being
true is a failing test.

## Licence

Apache-2.0. See `LICENSE`.

<!-- docs/writing-a-readme.md is the style guide for this page. -->
