# NanoVNA-H (F072, 2.8") DipStick Lite 0.16 — Chinese Optimized Edition with Dark / Light themes

[简体中文](README.md) · **English**

> **Unofficial improvement** based on a source snapshot of **[BA7OGJ/NanoVNA-DipStick-cn](https://github.com/BA7OGJ/NanoVNA-DipStick-cn)** (`main`).
> This repository is maintained by **ADY-ZAT**. We first tried to create a branch and upload directly to the BA7OGJ repository, but the current account has no push access there (GitHub: "File uploads require push access to this repository"). This is therefore an independent publication under ADY-ZAT, **not an official upstream release**. Copyright and the GPL-3.0-or-later license of upstream authors/contributors are unchanged.

**WARNING: For 2.8-inch NanoVNA-H (STM32F072, 96 KB firmware area) ONLY. Do not flash NanoVNA-H4 (STM32F303) or any other model. Flashing has risk; back up the full 128 KB flash first.**

![Overview of all 57 final simulator screenshots](00_screenshots_overview.png)

## Downloads

| File | Size | SHA256 |
|---|---:|---|
| [Complete bundle (source + firmware + docs + 57 screenshots)](NanoVNA-H-DipStick-Lite-0.16-cn-theme-20261224.zip) | see checksum manifest | see [SHA256SUMS.txt](SHA256SUMS.txt) |
| [Current theme-build firmware BIN](NanoVNA-H_DipStick-Lite-0.16-cn-theme-90060.bin) | 90060 bytes | `c41043f3744f66da0b6615355622f38d20a549861bbb474cb0d95e82ef1c9351` |
| [Current theme-build firmware HEX](NanoVNA-H_DipStick-Lite-0.16-cn-theme-90060.hex) | 253387 bytes | `c5eede14bf694f77ba775a3ce750c1faec501b83ea8aee87a4c319f30c87250b` |
| [Version history & troubleshooting notes](VERSION-NOTES.en.md) | — | all versions, problems and final improvements |
| [Complete screenshot index](SCREENSHOTS.md) | — | 57 final V7 simulator screenshots (all are also in the repository root) |

The complete bundle contains `source/` (clean V7 final source tree), `firmware/` (theme-build BIN/HEX), README files, version notes, 57 screenshots, license and checksum manifest at its root.

USB DFU flashing (firmware area only; does **not** touch calibration/config from `0x08018000`):

```bash
dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D NanoVNA-H_DipStick-Lite-0.16-cn-theme-90060.bin
```

## What the final version includes

- Chinese UI, 16×16 Chinese glyphs, Smith chart (`SMITH=1`).
- **Dark / Light theme switch (2026-12-24, V7):** Settings → 主题, rotate/press the jog to switch between `Dark` (original black/yellow) and `Light` (white/blue, based on the supplied DipDesk screenshot / H4 DAY palette). The choice is saved immediately in a free bit of `config._reserved[1]` and survives reboot. Dark colours are unchanged pixel-for-pixel.
- The two Chinese characters "主" and "题" were added to the 16×16 bitmap font (`DTL_CJK_COUNT` 58→60; both glyphs cost 68 bytes of flash in total). **The Noto vector font was used only locally to rasterize these bitmaps and is not included in the firmware or source package.**
- Enlarged SWR chart header: 20 px frequency + 20 px `SWR` label + 50 px smooth SWR digits.
- Large SWR digits on Antenna Check / Tune Mode use the `dt_font_huge` smooth RLE glyphs; the whole field is cleared when falling back to `HIGH`.
- Hardware IWDG watchdog for F072: write `0xCCCC` first to start the IWDG/force LSI on, then unlock/configure; `/256`, RLR=1249, nominal timeout ~8 s. Fed in the main loop and at every sweep point. **Verified on real hardware: after a freeze the unit auto-resets in about 8–11 s and keeps its calibration/config.**
- Real-time `dtlog` and fine-grained trace markers with `DT_DEBUG=1`: `dtlog on` streams over the current console (USB or CH340 UART); markers include `T1 sw±`, `SW<n> w0/a0/w1/a1`, `T1 ui±`, `T1 draw±`, `UI an±`, `R± v<n>`.
- **Performance tuning:** incremental `l_curve()` redraw (only changed columns, their neighbour columns and the old/new marker columns); static labels are drawn only on a full redraw; live refresh limit 120 ms → 160 ms (~8.3→6.25 fps). Key/touch-triggered redraw is still immediate.

## Version history and problems we hit

| Rev | File | Size | What happened |
|---|---|---:|---|
| V1 | `1_恢复用_无看门狗_88484.bin` | 88484 | Chinese UI / header / font changes only, no watchdog. Boots; kept as a recovery image. |
| V2 | first watchdog attempt (quarantined, **DO NOT FLASH**) | 88584 | Waited for `IWDG->SR` before writing `0xCCCC` to start the LSI; LSI was never enabled and boot hung in `dt_iwdg_start()`. Not included in the release. |
| V3 | `2_看门狗修正版_88596.bin` | 88596 | Fixed order: `0xCCCC` → unlock `0x5555` → PR/RLR → bounded wait for SR → `0xAAAA`. On a real reproducible freeze it auto-reset in 8–11 s and kept calibration. Root cause remained unknown. |
| V4 | `3_调试版_92848.bin` | 92848 | `DT_DEBUG=1` + `dtlog`; 5458 bytes flash free, only 328 bytes RAM free — diagnostic use only. |
| V5 | `4_实时追踪调试版_93304.bin` | 93304 | Added per-stage short markers; PC captures the serial stream, so already-received logs survive a watchdog reset. Final stuck-stage marker not captured yet. |
| V6 | `5_优化版_89300.bin` | 89300 | Simulator profiling located the redraw hot spots. Incremental curve + static-label cache + 160 ms limit. 50/50 screenshot fingerprints identical, all live-vs-full pixel assertions pass. |
| **V7 current** | **`7_主题版_点阵补全_90060.bin`** | **90060** | Adds the Dark / Light theme switch and persistence. The first theme build (89992) forgot to regenerate the font table, so the label "主题" was blank and that build is obsolete. The final build adds the two 16×16 glyphs “主” and “题” (58→60 glyphs, +68 bytes flash) and is 90060 bytes. 57/57 simulator fingerprints pass; flashed successfully via USB DFU. **Recommended build.** |

> Note: V1–V6 are local development/recovery/debug records and are not included in this V7 package. Only the final V7 is released here. The earlier 89992 theme build with missing glyphs is obsolete and should not be used.

Full notes (CH340/UART wiring and 38400 8N1 shell, 115200-even UART bootloader, IWDG init-order trap, 2 KB pages and 64-byte UART chunks, P1 hardware BOOT0 giving "Unknown USB Device" code 43, `uint8_t` y-overflow 255→10/12, neighbouring columns in incremental curves, first-frame `SWR` label regression, calibration-area protection, missing theme glyph fix, etc.) are in **[VERSION-NOTES.en.md](VERSION-NOTES.en.md)**.

## Simulator analysis and final measurements

Host x86 timings are only for relative comparison; call and pixel counts are the main evidence.

| Scene (one live frame) | Before | After |
|---|---:|---:|
| Antenna Check: `l_fill` / pixels / `l_text` | 419 / 28619 / 12 | **14 / 10629 / 8** (steady curve); about **327** fills when the curve keeps changing |
| SWR Chart: `l_fill` / pixels | 609 / 45813 | **2 / 8740** (steady curve); about **510** fills when the curve keeps changing |
| Tune Mode: `l_text` | 12 | **5** |

- Before optimization `l_curve` caused 405/419 (96.7%) of Antenna Check `l_fill` calls and 607/609 (99.7%) on the SWR Chart.
- Final resources (V7 theme build): **Flash 90058 / 98304 (8246 free)**; **RAM 15168 / 16384 (1216 free)**; symbol contract 0 problems; `l_curve` stack 192 bytes (was 88).
- Simulator regression: **57/57 screenshot fingerprints identical, ALL PASSED** (50 Dark screenshots + 7 theme/Light regression screenshots, including live-vs-full pixel checks). The theme adds no font data beyond the two bitmap glyphs above.

## Rebuild and regression

```bash
# Normal build: Chinese Smith + watchdog + Dark/Light themes + performance tuning
make TARGET=F072 SMITH=1 -j8                # build/H.bin -> 90060 bytes

# Basic debug build (DT_DEBUG=1)
make TARGET=F072 SMITH=1 DT_DEBUG=1 BUILDDIR=build_dbg -j8

# Simulator (host GCC)
cd tools/sim
gcc -O1 -w -o dtl_sim dtl_sim.c -lm
mkdir -p out_lite && ./dtl_sim --check lite_golden.txt   # must print 57 screenshots, ALL PASSED
```

This machine used xPack GNU Arm Embedded GCC 13.2.1. Keep the ARM GCC path free of non-ASCII characters; Windows builds used BusyBox `sh` + native make.

## Complete screenshots (V7, all 57)

These are **simulator-rendered screenshots of the final V7 firmware on 2026-12-24**, not photos of hardware. `--check lite_golden.txt` reported 57/57 identical and ALL PASSED. The first 50 show every screen in the Dark theme; the last 7 cover the theme setting and Light theme. Full-size files are linked in [SCREENSHOTS.md](SCREENSHOTS.md); they are also in the repository root and in the complete bundle.

<details>
<summary><b>Click to expand all 57 screenshots (with captions)</b></summary>

<table><tr>
<td align="center"><strong>01 · Main menu</strong><br><a href="screenshots_01_menu.png"><img src="screenshots_01_menu.png" width="190" alt="01_menu – Main menu"></a></td>
<td align="center"><strong>02 · Calibration range selection</strong><br><a href="screenshots_02_cal_setup.png"><img src="screenshots_02_cal_setup.png" width="190" alt="02_cal_setup – Calibration range selection"></a></td>
<td align="center"><strong>03 · Calibration: OPEN step</strong><br><a href="screenshots_03_cal_open.png"><img src="screenshots_03_cal_open.png" width="190" alt="03_cal_open – Calibration: OPEN step"></a></td>
<td align="center"><strong>04 · Redo OPEN</strong><br><a href="screenshots_04_cal_redo_open.png"><img src="screenshots_04_cal_redo_open.png" width="190" alt="04_cal_redo_open – Redo OPEN"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>05 · Wrong-part warning</strong><br><a href="screenshots_05_cal_wrong_part.png"><img src="screenshots_05_cal_wrong_part.png" width="190" alt="05_cal_wrong_part – Wrong-part warning"></a></td>
<td align="center"><strong>06 · Calibration complete</strong><br><a href="screenshots_06_cal_done.png"><img src="screenshots_06_cal_done.png" width="190" alt="06_cal_done – Calibration complete"></a></td>
<td align="center"><strong>07 · Antenna Check, 20 m</strong><br><a href="screenshots_07_check_20m.png"><img src="screenshots_07_check_20m.png" width="190" alt="07_check_20m – Antenna Check, 20 m"></a></td>
<td align="center"><strong>08 · Antenna Check on target</strong><br><a href="screenshots_08_check_on_target.png"><img src="screenshots_08_check_on_target.png" width="190" alt="08_check_on_target – Antenna Check on target"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>09 · No load</strong><br><a href="screenshots_09_check_no_load.png"><img src="screenshots_09_check_no_load.png" width="190" alt="09_check_no_load – No load"></a></td>
<td align="center"><strong>10 · Dummy load</strong><br><a href="screenshots_10_check_dummy_load.png"><img src="screenshots_10_check_dummy_load.png" width="190" alt="10_check_dummy_load – Dummy load"></a></td>
<td align="center"><strong>11 · CW mode</strong><br><a href="screenshots_11_check_mode_cw.png"><img src="screenshots_11_check_mode_cw.png" width="190" alt="11_check_mode_cw – CW mode"></a></td>
<td align="center"><strong>12 · SWR chart</strong><br><a href="screenshots_12_chart.png"><img src="screenshots_12_chart.png" width="190" alt="12_chart – SWR chart"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>13 · SWR chart HIGH</strong><br><a href="screenshots_13_chart_high.png"><img src="screenshots_13_chart_high.png" width="190" alt="13_chart_high – SWR chart HIGH"></a></td>
<td align="center"><strong>14 · HF overview, not calibrated</strong><br><a href="screenshots_14_hf_no_cal.png"><img src="screenshots_14_hf_no_cal.png" width="190" alt="14_hf_no_cal – HF overview, not calibrated"></a></td>
<td align="center"><strong>15 · HF overview</strong><br><a href="screenshots_15_hf_overview.png"><img src="screenshots_15_hf_overview.png" width="190" alt="15_hf_overview – HF overview"></a></td>
<td align="center"><strong>16 · 15 m marker</strong><br><a href="screenshots_16_hf_marker_15m.png"><img src="screenshots_16_hf_marker_15m.png" width="190" alt="16_hf_marker_15m – 15 m marker"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>17 · 15 m zoom</strong><br><a href="screenshots_17_hf_zoom_15m.png"><img src="screenshots_17_hf_zoom_15m.png" width="190" alt="17_hf_zoom_15m – 15 m zoom"></a></td>
<td align="center"><strong>18 · Tune mode</strong><br><a href="screenshots_18_tune.png"><img src="screenshots_18_tune.png" width="190" alt="18_tune – Tune mode"></a></td>
<td align="center"><strong>19 · Tune HIGH</strong><br><a href="screenshots_19_tune_high.png"><img src="screenshots_19_tune_high.png" width="190" alt="19_tune_high – Tune HIGH"></a></td>
<td align="center"><strong>20 · Cable check start</strong><br><a href="screenshots_20_cable_start.png"><img src="screenshots_20_cable_start.png" width="190" alt="20_cable_start – Cable check start"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>21 · Cable open</strong><br><a href="screenshots_21_cable_open.png"><img src="screenshots_21_cable_open.png" width="190" alt="21_cable_open – Cable open"></a></td>
<td align="center"><strong>22 · Cable short</strong><br><a href="screenshots_22_cable_short.png"><img src="screenshots_22_cable_short.png" width="190" alt="22_cable_short – Cable short"></a></td>
<td align="center"><strong>23 · Coax length, not set</strong><br><a href="screenshots_23_coax_length.png"><img src="screenshots_23_coax_length.png" width="190" alt="23_coax_length – Coax length, not set"></a></td>
<td align="center"><strong>24 · Coax length set</strong><br><a href="screenshots_24_coax_length_set.png"><img src="screenshots_24_coax_length_set.png" width="190" alt="24_coax_length_set – Coax length set"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>25 · Coax OPEN</strong><br><a href="screenshots_25_coax_open.png"><img src="screenshots_25_coax_open.png" width="190" alt="25_coax_open – Coax OPEN"></a></td>
<td align="center"><strong>26 · Coax OPEN→SHORT</strong><br><a href="screenshots_26_coax_open_shorted.png"><img src="screenshots_26_coax_open_shorted.png" width="190" alt="26_coax_open_shorted – Coax OPEN→SHORT"></a></td>
<td align="center"><strong>27 · Not-shorted warning</strong><br><a href="screenshots_27_coax_not_shorted.png"><img src="screenshots_27_coax_not_shorted.png" width="190" alt="27_coax_not_shorted – Not-shorted warning"></a></td>
<td align="center"><strong>28 · Coax result 50Ω</strong><br><a href="screenshots_28_coax_result.png"><img src="screenshots_28_coax_result.png" width="190" alt="28_coax_result – Coax result 50Ω"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>29 · Coax result 75Ω</strong><br><a href="screenshots_29_coax_result_75.png"><img src="screenshots_29_coax_result_75.png" width="190" alt="29_coax_result_75 – Coax result 75Ω"></a></td>
<td align="center"><strong>30 · Settings: generator</strong><br><a href="screenshots_30_menu_gen.png"><img src="screenshots_30_menu_gen.png" width="190" alt="30_menu_gen – Settings: generator"></a></td>
<td align="center"><strong>31 · Scrolled menu</strong><br><a href="screenshots_31_menu_scrolled.png"><img src="screenshots_31_menu_scrolled.png" width="190" alt="31_menu_scrolled – Scrolled menu"></a></td>
<td align="center"><strong>32 · DFU, press again</strong><br><a href="screenshots_32_menu_dfu_armed.png"><img src="screenshots_32_menu_dfu_armed.png" width="190" alt="32_menu_dfu_armed – DFU, press again"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>33 · Connection: USB</strong><br><a href="screenshots_33_menu_link.png"><img src="screenshots_33_menu_link.png" width="190" alt="33_menu_link – Connection: USB"></a></td>
<td align="center"><strong>34 · Connection: serial</strong><br><a href="screenshots_34_menu_link_serial.png"><img src="screenshots_34_menu_link_serial.png" width="190" alt="34_menu_link_serial – Connection: serial"></a></td>
<td align="center"><strong>35 · About</strong><br><a href="screenshots_35_about.png"><img src="screenshots_35_about.png" width="190" alt="35_about – About"></a></td>
<td align="center"><strong>36 · Band list</strong><br><a href="screenshots_36_bands.png"><img src="screenshots_36_bands.png" width="190" alt="36_bands – Band list"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>37 · Power-on option</strong><br><a href="screenshots_37_menu_power_on.png"><img src="screenshots_37_menu_power_on.png" width="190" alt="37_menu_power_on – Power-on option"></a></td>
<td align="center"><strong>38 · Battery display</strong><br><a href="screenshots_38_menu_battery.png"><img src="screenshots_38_menu_battery.png" width="190" alt="38_menu_battery – Battery display"></a></td>
<td align="center"><strong>39 · Battery full</strong><br><a href="screenshots_39_menu_battery_full.png"><img src="screenshots_39_menu_battery_full.png" width="190" alt="39_menu_battery_full – Battery full"></a></td>
<td align="center"><strong>40 · GMRS check / battery</strong><br><a href="screenshots_40_check_battery_gmrs.png"><img src="screenshots_40_check_battery_gmrs.png" width="190" alt="40_check_battery_gmrs – GMRS check / battery"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>41 · Battery low</strong><br><a href="screenshots_41_check_battery_low.png"><img src="screenshots_41_check_battery_low.png" width="190" alt="41_check_battery_low – Battery low"></a></td>
<td align="center"><strong>42 · Battery empty</strong><br><a href="screenshots_42_check_battery_empty.png"><img src="screenshots_42_check_battery_empty.png" width="190" alt="42_check_battery_empty – Battery empty"></a></td>
<td align="center"><strong>43 · No battery reading</strong><br><a href="screenshots_43_check_no_battery_reading.png"><img src="screenshots_43_check_no_battery_reading.png" width="190" alt="43_check_no_battery_reading – No battery reading"></a></td>
<td align="center"><strong>44 · Screen strip clear</strong><br><a href="screenshots_44_menu_strip_clear.png"><img src="screenshots_44_menu_strip_clear.png" width="190" alt="44_menu_strip_clear – Screen strip clear"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>45 · Target-frequency keypad</strong><br><a href="screenshots_45_keypad_target.png"><img src="screenshots_45_keypad_target.png" width="190" alt="45_keypad_target – Target-frequency keypad"></a></td>
<td align="center"><strong>46 · Target out of band</strong><br><a href="screenshots_46_keypad_target_error.png"><img src="screenshots_46_keypad_target_error.png" width="190" alt="46_keypad_target_error – Target out of band"></a></td>
<td align="center"><strong>47 · Tune-frequency keypad</strong><br><a href="screenshots_47_keypad_tune.png"><img src="screenshots_47_keypad_tune.png" width="190" alt="47_keypad_tune – Tune-frequency keypad"></a></td>
<td align="center"><strong>48 · ADS-B calibration range</strong><br><a href="screenshots_48_adsb_cal_setup.png"><img src="screenshots_48_adsb_cal_setup.png" width="190" alt="48_adsb_cal_setup – ADS-B calibration range"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>49 · ADS-B 1090 check</strong><br><a href="screenshots_49_adsb_check_1090.png"><img src="screenshots_49_adsb_check_1090.png" width="190" alt="49_adsb_check_1090 – ADS-B 1090 check"></a></td>
<td align="center"><strong>50 · 2 ft cable</strong><br><a href="screenshots_50_cable_2ft.png"><img src="screenshots_50_cable_2ft.png" width="190" alt="50_cable_2ft – 2 ft cable"></a></td>
<td align="center"><strong>51 · Theme setting: Dark</strong><br><a href="screenshots_51_theme_dark_settings.png"><img src="screenshots_51_theme_dark_settings.png" width="190" alt="51_theme_dark_settings – Theme setting: Dark"></a></td>
<td align="center"><strong>52 · Theme setting: Light</strong><br><a href="screenshots_52_theme_light_settings.png"><img src="screenshots_52_theme_light_settings.png" width="190" alt="52_theme_light_settings – Theme setting: Light"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>53 · Light theme: Main menu</strong><br><a href="screenshots_53_theme_light_menu.png"><img src="screenshots_53_theme_light_menu.png" width="190" alt="53_theme_light_menu – Light theme: Main menu"></a></td>
<td align="center"><strong>54 · Light theme: Antenna Check 20 m</strong><br><a href="screenshots_54_theme_light_check_20m.png"><img src="screenshots_54_theme_light_check_20m.png" width="190" alt="54_theme_light_check_20m – Light theme: Antenna Check 20 m"></a></td>
<td align="center"><strong>55 · Light theme: SWR chart</strong><br><a href="screenshots_55_theme_light_chart.png"><img src="screenshots_55_theme_light_chart.png" width="190" alt="55_theme_light_chart – Light theme: SWR chart"></a></td>
<td align="center"><strong>56 · Light theme: Tune mode</strong><br><a href="screenshots_56_theme_light_tune.png"><img src="screenshots_56_theme_light_tune.png" width="190" alt="56_theme_light_tune – Light theme: Tune mode"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>57 · Light theme: Tune HIGH</strong><br><a href="screenshots_57_theme_light_tune_high.png"><img src="screenshots_57_theme_light_tune_high.png" width="190" alt="57_theme_light_tune_high – Light theme: Tune HIGH"></a></td>
</tr></table>

</details>

## License, credits and provenance

- Upstream: **[BA7OGJ/NanoVNA-DipStick-cn](https://github.com/BA7OGJ/NanoVNA-DipStick-cn)**, the Chinese fork this work is based on.
- Further upstream: **[HamRadioDude/NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick)**, NanoVNA-D and the original NanoVNA.
- Firmware license: **GPL-3.0-or-later** — see `LICENSE` and source file headers. Chinese glyph source: Noto Sans CJK SC (SIL OFL 1.1), used only to generate the 16×16 bitmaps; no vector font file is distributed with the firmware.
- The original unit's 128 KB flash backup is **not** published here (it contains personal calibration/config); it stays local.
- Screenshots are from `tools/sim/dtl_sim.c`, and all match `lite_golden.txt`.

## Still unresolved

**The root cause of the freeze is not yet fully localized.** The last coarse log line was after a menu sweep, but the menu does not redraw its UI when idle. The watchdog now protects the unit and auto-resets it. `4_实时追踪调试版_93304.bin` is kept for the next step: use its final stage marker to tell whether the stall is in `sweep()`/`DSP_WAIT`, `ui_process`, analysis or `l_render`, then address that wait path with a timeout rather than merely slowing everything down.
