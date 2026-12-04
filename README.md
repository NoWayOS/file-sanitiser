# NoWayOS File Sanitiser

**Every file comes out rebuilt.**

> Part of NoWayOS: no way to exploit what was never built in.

Protected networks still take in files from outside: a supplier's drawings, a
contractor's report, an engineer's photographs from site. They arrive on USB
sticks, and the machine that checks the stick is the first thing the stick
attacks. Its USB stack, its file-system code and its file parsers all read
hostile bytes, usually inside one operating system with privileges over
everything.

File Sanitiser turns that around. It is a station for USB sticks built on
[NoWayOS](https://github.com/NoWayOS/nowayos), the Single Purpose OS. Each
layer of the stick (the USB device, its file system, each file) is read in a
compartment of its own. Every file it accepts is rebuilt from what it means:
a picture from its pixels, a text from its characters. Only the rebuilt copy
leaves. A file it cannot rebuild is refused, and the screen says why.

File Sanitiser is at the design stage. This repository is where it is being
built, and nothing here runs yet.

## The design

```text
 USB stick ──▶ USB ──▶ mass storage ──▶ file system ──▶ one compartment per format ──▶ out
               (read-only, always)       (read-only)     (parse, then rebuild)
                                                                  │
                                              screen: found, rebuilt, refused, and why
```

- **Read-only, always.** The mass-storage compartment knows a fixed list of
  commands, and none of them writes. The stick leaves exactly as it came in.
- **One layer, one compartment.** USB, the file system and each file format
  run in separate protection domains on [seL4](https://sel4.systems). A flaw
  exploited in one is contained there, with nothing to steal: no key, no
  network, no other file.
- **Rebuilt, not scanned.** There is no signature database and no hunt for
  malware. Pictures are decoded to pixels and encoded fresh. Text is checked
  as UTF-8, with control characters removed. A CSV field that a spreadsheet
  would run as a formula comes out marked as text. Metadata, and anything else
  outside a picture's pixels or a text's characters, is left behind.
- **A fresh start for every file.** Each format compartment restarts between
  files, so one file cannot affect the next.
- **Refused means refused.** A format the station cannot rebuild is listed on
  screen with the reason, and never passed on.
- **A record of everything.** Every file in, out or refused is recorded, with
  its hash, and the record is signed.

The first formats are PNG and JPEG pictures, plain text and CSV. More follow,
one compartment each, in the order people need them.

## What it is not

- **Not antivirus.** It does not look for malware. It rebuilds what it
  understands and refuses the rest.
- **Rebuilding keeps meaning, not everything.** A rebuilt photograph loses its
  metadata; a text loses anything that is not text. That is the point.
- **Not disk wiping.** "Sanitisation" also means erasing storage. File
  Sanitiser erases nothing.

## Built on NoWayOS

Already in NoWayOS:

- a USB host driver, running on the Raspberry Pi 5 with keyboards, mice and a
  microphone;
- a picture decoder compartment for PNG and JPEG that decodes within fixed
  bounds, on a memory budget of its own, and restarts after a failure;
- the UI core that draws the screen, and the display and input compartments.

Coming to NoWayOS for the station: USB mass storage (read-only), a FAT32 and
exFAT reader, and a PNG encoder.

## First steps

1. A stick's files listed on screen, in QEMU.
2. Pictures rebuilt.
3. Text and CSV rebuilt; everything else refused.
4. The way out: a second, freshly formatted stick, or the network.
5. On a Raspberry Pi 5, with a real stick.

## Licence

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT licence](LICENSE-MIT), at your option. Contributions are licensed the
same way.

Security problems: see NoWayOS's
[SECURITY.md](https://github.com/NoWayOS/nowayos/blob/main/SECURITY.md).

NoWayOS is sponsored by Adappt.ai.
