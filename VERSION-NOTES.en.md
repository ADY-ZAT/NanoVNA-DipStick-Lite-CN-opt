# NanoVNA-H (F072, 2.8") DipStick Lite — Final Version Notes and Troubleshooting Log

**English** · [简体中文](VERSION-NOTES.md) · [Repository README](README.en.md)

This source tree is based on a `main` snapshot of **[BA7OGJ/NanoVNA-DipStick-cn](https://github.com/BA7OGJ/NanoVNA-DipStick-cn)** and is an unofficial derivative.
**It is only for the 2.8-inch NanoVNA-H (STM32F072). Do not flash it on the NanoVNA-H4 (STM32F303) or any other model.**
Upstream and this derived source remain under GPL-3.0-or-later.

Updated: 2026-12-24. Current recommended build: `7_主题版_点阵补全_90060.bin`.

> Paths such as `doc/...`, `backups/...` and `固件输出/...` refer to files inside the `source/` directory of the release bundle or to the author's local workspace. This repository root provides the complete bundle zip, final firmware, all screenshots and checksum manifest.

## 1. What the final version contains

1. **Chinese UI + 16×16 Chinese glyphs + Smith chart** (from the upstream Chinese fork, `SMITH=1`).
2. **Larger SWR chart header**: 20 px frequency + separate 20 px `SWR` label + 50 px smooth SWR digits; chart area `gy=101, gh=169`, bottom edge still y=270.
3. **Smooth SWR digits**: the size-5 digits on Antenna Check and Tune Mode now use `dt_font_huge` (Atkinson Hyperlegible 70 px, RLE) instead of `numfont16x22`; `HIGH` fallback clears the whole old field and leaves no remnants.
4. **F072 hardware IWDG watchdog**: `/256`, RLR=1249 (nominal ~8 s; with LSI variation roughly 5.3–10.7 s). First write `KR=0xCCCC` to start the IWDG and force LSI on, then `0x5555` unlock, configure PR/RLR, bounded wait for SR clear, then `0xAAAA` reload. Enabled at the start of `Thread1` and fed every main-loop iteration and every `sweep()` point. **Real-hardware verified: after a freeze the unit auto-resets in about 8–11 s and keeps calibration/config.**
5. **Real-time logs and fine-grained trace (only with `DT_DEBUG=1`)**: `dtlog` streams over the current console; `main.c` / `vna_modules/dtl_ui.c` add short markers around the Thread1 main loop, each-point `DSP_WAIT` in `sweep()`, `ui_process`, analysis and `l_render`.
6. **Performance optimization (focus of the final revision)**:
   - Incremental `l_curve()`: cache each point's y offset from `gy`; on a live frame redraw only the point's column when y changed, the affected following column, and old/new marker columns. Full redraw/frequency-band change still draws everything.
   - Static labels on Antenna Check and Tune Mode are drawn only on a full redraw; live frames update only dynamic values.
   - Live refresh limit `L_LIVE_MS` **120 → 160 ms** (about 8.3→6.25 fps, 25% less load); key/touch-triggered redraw is unchanged.
   - `l_curve` stack usage after optimization: 192 bytes (was 88); total RAM 15016 → 15152, still 1232 bytes free.
7. **Dark / Light theme switch (2026-12-24, V7)**: Settings now has a Theme row. The jog cycles `Dark` (original black/yellow colours) and `Light` (white/blue from the supplied DipDesk screenshot / H4 DAY palette); the choice is saved immediately in the free `L_FLAG_THEME_LIGHT (0x08)` bit of `config._reserved[1]` and persists across boots. Dark colours are unchanged pixel-for-pixel. Static palette macros became runtime colour variables, with a separate on-bad text colour so low-battery text stays readable in Light mode.
8. **The menu text “主题” needed two new bitmap glyphs**: the first V7 build (89992 bytes) showed `Dark`/`Light` but a blank label because `dtl_cjk` still had only 58 characters. `tools/cjkfont.py` was rerun with the matching Noto Sans CJK SC Regular TTC **only as a local rasterisation source**; `DTL_CJK_COUNT` became 60 by adding 主 U+4E3B and 题 U+9898. The old 58 glyphs stayed byte-identical. Two glyphs cost 68 bytes of flash (two code points + two × 32-byte bitmaps); the TTC was deleted and is not in the firmware/source package. Final build: 90060 bytes; the 89992 build is marked obsolete.

See [doc/README-zh-CN.md](https://github.com/ADY-ZAT/NanoVNA-DipStick-Lite-CN-opt/blob/main/README.md) and the files in `source/` of the complete bundle for more detail.

## 2. Version history and the traps we hit (chronological)

| Version | Firmware | What happened / result |
|---|---|---|
| Original unit / upstream snapshot | Upstream DipStick Lite 0.16 Chinese fork | Read-only baseline. The original 128 KB flash and its calibration/config were backed up first. |
| V1 UI-only | `1_恢复用_无看门狗_88484.bin` (88484) | Chinese UI, enlarged chart header, smooth digits, etc. **No watchdog.** Boots on hardware; kept as a recovery image. |
| V2 first watchdog (abandoned) | 88584 (quarantined, **DO NOT FLASH**) | Code waited for `IWDG->SR` to clear before `0xCCCC` started the LSI. LSI was never enabled, the flag never changed, and boot hung in `dt_iwdg_start()`. Quarantined and not shipped. |
| V3 fixed watchdog | `2_看门狗修正版_88596.bin` (88596) | Order changed to `0xCCCC` first to force LSI, then unlock/configure, bounded wait. On a real reproduced freeze the unit reset after about 8–11 s and kept calibration. **The watchdog protection is verified; the freeze root cause was not found.** |
| V4 basic debug | `3_调试版_92848.bin` (92848) | `SMITH=1 DT_DEBUG=1`; RAM `dtlog` of boot, screen switches, keys, per-second sweep results. Flash free 5458, RAM free only 328 bytes — diagnostics only. |
| V5 real-time trace | `4_实时追踪调试版_93304.bin` (93304) | Added short markers `T1 sw±`, `SW<n> w0/a0/w1/a1`, `UI an±`, `R± v<n>`; streamed via CH340 UART to a PC, enabled with `dtlog on`. |
| **V6 optimized** | **`5_优化版_89300.bin` (89300)** | Profiling found Check/Chart full redraw hot spots. Incremental curve + static-label cache + 160 ms refresh. 50/50 screenshot fingerprints identical, all live-vs-full assertions pass. Successfully flashed via USB DFU. |
| **V7 current** | **`7_主题版_点阵补全_90060.bin` (90060)** | Adds the Dark / Light theme and persistence. First theme build 89992 showed a blank “主题” label because the glyph table had not been regenerated; it is obsolete. Local Noto rasterisation added the two 16×16 glyphs 主/题 (58→60 glyphs, +68 bytes); final build 90060. 57/57 simulator fingerprints pass; flashed via USB DFU. **Recommended daily build.** |

Only the final V7 binary is included in this V7 package. V1–V6 were local recovery/debug/development artifacts; V2 must never be flashed; the 89992 theme build with missing glyphs is obsolete.

### Problems and how they were handled

- **Watchdog init order**: do not wait for `IWDG->SR` before enabling the IWDG. First write `0xCCCC` so the LSI really starts, then unlock, set PR/RLR and use a bounded loop for the ready flags. Otherwise boot hangs forever.
- **The watchdog is only a fallback**: a reset erases RAM logs, but logs continuously received on the PC serial port survive. The last coarse log line was `sweep menu ...`; however the simulator shows `l_render` does **not** run when the menu is idle (0 fill/text calls), so UI redraw hot spots alone cannot explain that particular menu stall. The final trace build is needed to locate `DSP_WAIT`/I2C/LCD or another blocking path.
- **Debug builds have very little RAM**: 92848/93304 leave only 328 bytes free; the optimized normal build leaves 1232 bytes.
- **UART wiring/parameters**: P3 UART → CH340: TXD→P3 pin3 (UART_RX), RXD→P3 pin2 (UART_TX), GND→P3 pin4, 3.3 V level, no VCC. With UI `电脑连接=serial port` the shell is **38400 8N1**. STM32 UART bootloader sync is **115200 even parity (8E1)**, send `0x7F` and expect `0x79`. CH340 COM numbers changed between COM6 → COM8 → COM11; always confirm the current port.
- **USB DFU enumeration**: software DFU entered from `Settings → Firmware` (press twice) makes Windows see `0483:df11`. Hardware P1/BOOT0 white screen gave only `Unknown USB Device (Device Descriptor Request Failed)` (Code 43) on this host. Reliable routes: software DFU from the firmware menu, or the CH340 UART bootloader (115200 8E1).
- **Flash page size**: the chip really has 2 KB pages. Some library defaults assume 1 KB for F0 and calculate wrong page numbers; set `flash_page_size=2048` in the script. UART writes in 256-byte blocks once timed out around 73 KB; continuing with 64-byte blocks worked.
- **Calibration area protection**: STM32F072 firmware area `0x08000000–0x08018000` (96 KB). **The 32 KB from `0x08018000` contains calibration/config; never erase or write it.** The original first 128 KB flash backup `backups/h-backup-20261219-143259.bin` contains personal calibration and is kept locally, not published.
- **An overflow found during optimization**: first we stored the absolute curve y in `uint8_t`. Check bottom is y=266, SWR chart bottom y=268; >255 wrapped to 10/12 and produced bright vertical lines across the screen. Store the offset from `gy` instead (gh≤169). The `l_cv_y[]` comment documents this invariant.
- **Neighbouring columns in incremental curves**: column i's segment joins y[i-1]→y[i]. When y[i] changes both column i **and** column i+1 must be redrawn. When the marker moves both its old and new columns must be redrawn. Missing one leaves old vertical fragments.
- **`SWR` label regression**: on first full redraw of the SWR chart there may still be no valid sweep (header/value area not drawn); the next live frame is the first with data. If the static `SWR` label had been drawn only with `!l_live`, it would never appear. We kept that one label on every frame; the `live_check` live-vs-full pixel comparison caught and verified the fix.
- **Theme label was blank in the first V7 build**: the Settings row showed only `Dark`/`Light` with no left-hand Chinese label. `dtl_cjk.c` is generated from the CJK characters found in `dtl_ui.c`; adding the new “主题” string did not update it until `python tools/cjkfont.py --font NotoSansCJK-Regular.ttc` was rerun. This produced exactly two new glyphs 主/题 and no changes to the previous 58. Only the generated bitmap arrays are in firmware; no TTF/TTC or vector font is shipped.

## 3. Simulator profiling and final performance

Host x86 timing is only for relative comparison, not absolute F072 time. Call/pixel counts are the reliable part. The simulator replays calibration, 20 m Antenna Check, SWR Chart, Tune and Smith screens; moving antenna data was injected on every frame for a worst case.

| Scenario (one live frame) | Before | After |
|---|---:|---:|
| Antenna Check `l_fill` / pixels / `l_text` | 419 / 28619 / 12 | **14 / 10629 / 8** (steady curve); about 327 fills when the curve keeps changing |
| SWR Chart `l_fill` / pixels | 609 / 45813 | **2 / 8740** (steady curve); about 510 fills when the curve keeps changing |
| Tune `l_text` | 12 | **5** |
| normal menu loop (no rendering) | ~0.0003 ms | ~0.0003 ms (unchanged) |
| dominant redraw cost | 405/607 `l_fill` calls came from `l_curve` | incremental curve + static-label cache + 160 ms limit |

Result: **57/57 screenshot fingerprints identical (50 Dark + 7 theme/Light regression), all assertions pass (including live vs full pixel-equality)**, symbol contract 0 problems. **Flash 90058 / 98304 (8246 free); RAM 15168 / 16384 (1216 free).** `build/H.bin` is 90060 bytes. Theme test assertions cover default Dark, toggling → Light and saving, the Light palette values, screenshots of both themes and toggling back to Dark.

## 4. Build

Requires ARM GCC (this machine used xPack GNU Arm Embedded GCC 13.2.1), make, and sh (BusyBox or Linux/Git Bash). Keep the toolchain path ASCII-only:

```bash
# Normal Chinese Smith firmware with watchdog, Dark/Light theme and final optimizations
make TARGET=F072 SMITH=1 -j8                # build/H.bin -> 90060 bytes

# Basic debug (dtlog, current theme build 93240 bytes; old V4 debug was 92848)
make TARGET=F072 SMITH=1 DT_DEBUG=1 BUILDDIR=build_dbg -j8

# Fine-grained real-time trace (93304 bytes)
make TARGET=F072 SMITH=1 DT_DEBUG=1 BUILDDIR=build_trace -j8

# Host simulator regression
cd tools/sim
gcc -O1 -w -o dtl_sim dtl_sim.c -lm
./dtl_sim --check lite_golden.txt            # needs out_lite/; must print ALL PASSED
```

Windows builds here used an ASCII temporary toolchain copy, BusyBox `sh` and native make. Git Bash/MSYS previously failed with a signal-pipe error, so BusyBox + native make was used.

## 5. Artifacts and SHA256

| File | Size | SHA256 |
|---|---:|---|
| `1_恢复用_无看门狗_88484.bin` | 88484 | `f28a6a1085e75dde1ce164dc218cedb2f90c8336cf151de39af8b67d34b46ce3` |
| `2_看门狗修正版_88596.bin` | 88596 | `c7c5f021cf247274d813f423c13dcfa7b000cc531deb1f492e193c2a8198e6ae` |
| `3_调试版_92848.bin` | 92848 | `5c7ca4125a5e524e42b70f7005ce2b1968a9e9f27686f55460f6259a94d7fbe2` |
| `4_实时追踪调试版_93304.bin` | 93304 | `296ca2530747b3b901072b81eccc294e456e034fce893f65191eb26bca3a039d` |
| `5_优化版_89300.bin` | 89300 | `73a027261c22b358b44d1926fa84f985beed03d94cc043ce5c320d2eb0e93617` |
| `7_主题版_点阵补全_90060.bin` | 90060 | `c41043f3744f66da0b6615355622f38d20a549861bbb474cb0d95e82ef1c9351` |

Older builds V1–V6 are not included in this V7 package; their hashes are recorded for provenance. For the files that are present, `SHA256SUMS.txt` is authoritative.

## 6. Serial log / trace and flashing

- Set `Settings → PC connection = serial port`, send Enter and expect `ch>`, then `dtlog on` (stream), `dtlog off`, `dtlog clear`, `dtlog` (read RAM).
- Trace markers: `T1 sw±`, `SW<point> w0/a0/w1/a1`, `T1 ui±`, `T1 draw±`, `UI plot`, `UI an±`, `R± v<n>`. The last marker received is where the unit stalled.
- USB DFU (recommended): `dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D NanoVNA-H_DipStick-Lite-0.16-cn-theme-90060.bin` (ASCII-named file in the bundle).
- UART bootloader: 115200-even on the CH340 COM port; four wires to P3; script with 2 KB pages and 64-byte chunks, then `GO 0x08000000`.
- Recovery: flash the original 128 KB backup from DFU, or short P1 at power-on and use the CH340 UART bootloader.

## 7. Still unresolved

**The freeze root cause is not finally localized.** The coarse log suggests it stalls around a menu sweep; the watchdog now resets and saves the unit. `4_实时追踪调试版_93304.bin` remains for the next step: capture the final stage marker and distinguish `sweep()`/`DSP_WAIT`, `ui_process`, analysis or `l_render`, then add a targeted timeout/fix to that wait path instead of blindly slowing everything down again.
