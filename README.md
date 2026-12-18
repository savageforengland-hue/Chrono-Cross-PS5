# Chrono Cross PS5

PlayStation 5 homebrew package for **Chrono Cross** (title ID `PPSA64109`), built on the OpenCross engine.

**Download:** [Chrono Cross v1.1](https://github.com/savageforengland-hue/Chrono-Cross-PS5/releases/tag/v1.1)

This package has no game files. Use your own Chrono Cross disc images (USA, Disc 1 and Disc 2).

## What you need
- A PS5 with the homebrew chain loaded in this order: kstuff, then OnionHEN, then ShadowMount+ (or a compatible mounter)
- Your own Chrono Cross disc images
- FTP access or another way to copy files to the PS5

## Install
1. Unzip `Chrono-Cross-v1.1-PS5.zip`.
2. Copy the `PPSA64109` folder to your mounter scan folder, usually `/data/homebrew/PPSA64109`.
3. Put your disc images in `/data/cc`. The default paths are in `PPSA64109/discs.txt`.
4. Rescan with ShadowMount+ and start **Chrono Cross v1.1**.

See `README.txt` inside the zip for all steps and checksums.

## Changes in v1.1
- New title name and tile: Chrono Cross v1.1
- Uses the tested OpenCross v101 engine `eboot.bin`
- v101 fixes slow boot and movies by removing per-read log writes, moving the room and battle scan to main-menu open, and fixing a shared read-buffer race

The new title and tile were not tested on a PS5 console. `eboot.bin` is the same console-tested file.

## License
OpenCross is licensed under GPL-3.0-or-later. See `LICENSE` and `CREDITS.md` in the release zip.

Chrono Cross is owned by Square Enix. This fan package is not affiliated with Square Enix.
