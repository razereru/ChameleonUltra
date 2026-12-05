# Chameleon Ultra: Standalone Clone-to-Blank-Tag Features

## About the Chameleon Ultra

The [Chameleon Ultra](https://github.com/RfidResearchGroup/ChameleonUltra) is an open-source,
battery-powered RFID/NFC research tool built around an nRF52 chip. It can read, emulate, and
attack both low-frequency (125kHz, e.g. EM410x/HID Prox access fobs) and high-frequency
(13.56MHz, e.g. Mifare Classic/NTAG/Ultralight) tags, either standalone via its two physical
buttons or tethered to a computer through its Python CLI. It's maintained by
[RfidResearchGroup](https://github.com/RfidResearchGroup), the same team behind the
[Proxmark3](https://github.com/RfidResearchGroup/proxmark3) firmware/client, and is widely used
for security research, access-control auditing, and penetration testing.

This branch is a fork of the official firmware with one feature added on top: the ability to
**write** a previously-read tag onto a blank tag, entirely standalone, with no computer involved.

## What this adds

Out of the box, the Ultra's standalone buttons can *read* a tag into a slot (and then emulate
it), but there was no button-driven way to take that data and put it onto a **separate physical
blank tag** - that always required the computer-driven CLI. This branch adds that missing half,
reusing the official project's own write primitives wherever they already existed.

The existing "read" button (long-press B, `Clone IC UID`) is unchanged - it already reads both
LF and HF data into the active slot in one press. This branch extends the existing "write" button
(long-press A) to recognize what's in that slot and write it onto whatever blank tag is now on
the antenna:

| Source (read into slot) | Written onto | Mechanism |
|---|---|---|
| EM410x / EM410x Electra | Blank **T5577** | Standard T55xx write (same helpers the CLI's `lf clone` uses) |
| HID Prox | Blank **T5577** | Same, with the stored Wiegand fields decoded back out first |
| ioProx / Viking / Jablotron | Blank **T5577** | Same |
| Mifare Classic (Mini/1K/2K/4K) UID | **Gen1A "magic" card** | Gen1A backdoor unlock (`0x40`/`0x43`), then a direct block-0 write |
| NTAG213/215/216, Ultralight UID | **Gen2/DirectWrite "magic" card** | 3 plain, unauthenticated page writes (no backdoor needed) |

Typical flow: hold a source tag to the antenna and long-press B to read it into the active slot,
swap in a blank/magic tag of the matching family, then long-press A to write it.

## New CLI command

The T55xx write password is configurable rather than hardcoded, so the same tag can be
re-authenticated and rewritten repeatedly instead of locking itself out after the first write:

```
hw settings t55xxpasswd              # show current password
hw settings t55xxpasswd -p DEADBEEF  # set a new one (4 bytes, hex)
hw settings store                    # persist to flash
```

Defaults to `4368616D` (`"Cham"` in ASCII) if never set.

## Testing status

**Only the EM410x -> T5577 path has been verified against real hardware.** Everything else in
the table above reuses primitives that are already correct and used elsewhere in this codebase
or verified against a reference implementation, but hasn't yet been confirmed against a real
blank/magic tag of that type:

- The Gen1A backdoor unlock (`pcd_14a_reader_gen1a_unlock`) was already implemented in this
  firmware, just never called from anywhere - this branch is the first thing that calls it.
- The Gen2/DirectWrite NTAG/Ultralight write sequence matches the reference
  [`hf_mfu_magicwrite.lua`](https://github.com/RfidResearchGroup/proxmark3/blob/master/client/luascripts/hf_mfu_magicwrite.lua)
  script in RfidResearchGroup's own Proxmark3 client.
- A genuine (non-magic) tag of either HF family will simply reject these writes harmlessly,
  since pages/blocks 0-2 are factory write-protected on real tags - only an actual magic card
  accepts them, so a wrong guess here fails safe rather than damaging anything.
- The *true* backdoor protocol for the NTAG/Ultralight family (closer in spirit to Gen1A) is
  deliberately **not** implemented - it's marked unfinished/TODO even in Proxmark3's own docs,
  so this only targets the common Gen2/DirectWrite magic card variant instead.

If you test any of the untested paths against real hardware, that's the most useful thing you
could report back.

## Building

No changes to the build process - see the
[upstream README](https://github.com/RfidResearchGroup/ChameleonUltra#readme) for toolchain
setup and flashing instructions. The changes here are confined to
`firmware/application/src/{app_main.c,app_cmd.c,settings.c,settings.h,data_cmd.h}` and the
Python CLI (`software/script/chameleon_{cmd,enum,cli_unit}.py`).
