# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

picox's main job is to assemble a local, pinned copy of the Raspberry Pi Pico SDK and toolchain under `ext/` (pico-sdk + submodule libs, pico-extras, ARM GNU toolchain, picotool, pioasm). Other repos build their Pico apps by pointing at this tree with absolute paths (`PICO_SDK_PATH=.../picox/ext/sdk`, `PICO_TOOLCHAIN_PATH=.../picox/ext/usr/bin`, `picotool_DIR`/`pioasm_DIR` under `ext/usr/lib/cmake/`); the README has an example consumer Makefile. Nothing relies on a system-installed Pico SDK or ARM compiler.

Because external projects depend on it, changes to `ext/Makefile` (version bumps, patches, dependency layout under `ext/`) are the significant changes here — they affect every consuming repo. The `appN/` directories are small examples / smoke tests for checking that the SDK + toolchain + board combination builds.

## Commands

```
make                # fetch/build ext deps (first time only, via .stamp_ext), then configure + build the selected app
make clean          # remove build/
make clobber        # clean + wipe ext/ deps and .stamp_ext (forces full re-download/rebuild)
make -C ext tiny_go # install TinyGo .deb (uses sudo dpkg) — needed only for app2
make -C app2        # build the TinyGo app (blink.uf2), independent of the top-level Makefile
./format.sh         # run GNU indent (-linux style) over the C files listed in the script
```

There are no tests or linters. C apps compile with `-Wall -Wextra -Wstrict-prototypes -Werror` (except app1), so warnings break the build.

Build output (`.elf`, `.uf2`, `.bin`, `.hex`, `.map`) lands in `build/`.

## Selecting app / board / toolchain

The top-level `Makefile` selects what gets built by commenting/uncommenting variables:
- `SRC_PATH` — which `appN/` directory to build
- `BOARD` — Pico SDK board name (e.g. `pico`, `pico2`, `pimoroni_pico_plus2_rp2350`, `waveshare_rp2350_zero`)
- `COMPILER` and `PLATFORM` — must be consistent with the board (e.g. `pico_arm_cortex_m33_gcc` + `rp2350-arm-s` for RP2350; `pico_arm_cortex_m0plus_gcc` + `rp2040` for RP2040)

There is a single shared `build/` directory, so run `make clean` after changing `SRC_PATH`, `BOARD`, or `PLATFORM` (CMake refuses a different source dir and caches board/platform settings). Local edits to these selections in `Makefile` are normal working state; avoid committing them unless intended.

## Architecture

- **`ext/Makefile`** — pins and fetches all external deps into `dl/` (tarball cache), then extracts into `ext/`: pico-sdk, pico-extras, pico-examples, pico-playground, ARM GNU toolchain (into `ext/usr`), and builds picotool + pioasm (installed to `ext/usr`). tinyusb, mbedtls, lwip, btstack and cyw43-driver are extracted *into* `ext/sdk/lib/` at pinned commits (tinyusb's version is chosen for compatibility with PicoRx). Each step is guarded by a `.stamp_*` file in `ext/`; delete the stamp (or `make clobber`) to redo a step. Version bumps are done by editing the `*_VER` variables there.
- **`ext/100-waveshare.patch`** — applied to the SDK after extraction; modifies the `waveshare_rp2350_zero` board header (RP2350B variant, I2C0, 16MB flash, flash clkdiv 2).
- **Top-level `Makefile`** — passes `PICO_SDK_PATH`, `PICO_EXTRAS_PATH`, `PICO_TOOLCHAIN_PATH`, `picotool_DIR`, `pioasm_DIR`, board/platform/compiler, and `COMMON_PATH` to CMake, then builds with Ninja.
- **`appN/`** — each C app is a standalone CMake project with its own copies of `pico_sdk_import.cmake` / `pico_extras_import.cmake`. Apps that use PIO call `pico_generate_pio_header` on their `.pio` file. stdio goes to UART by default.
  - app0: LED blink + serial; app1: I2S audio (pico_audio_i2s from pico-extras); app2: TinyGo blinker; app3: PIO blinker; app4: PIO PWM.
- **`common/`** — shared C sources (`log.c/h` — rxi/log.c adapted for Pico, compiled out unless `LOG_ENABLE` is defined; `util.c/h`). Apps opt in by adding `${COMMON_PATH}/*.c` to `add_executable` and `${COMMON_PATH}` to include dirs.
- **`old/`** — legacy earlier project (audio/MIDI synth code and Python LUT generators); not part of the current build.

When adding a new C file, also add it to the list in `format.sh` if it should be formatted.
