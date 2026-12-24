# NanoVNA-H（F072 2.8"）DipStick Lite 0.16 中文优化版 — Dark / Light 主题

**简体中文** | [English](README.en.md)

> **非官方改进版**：基于 **[BA7OGJ/NanoVNA-DipStick-cn](https://github.com/BA7OGJ/NanoVNA-DipStick-cn)** 的 `main` 源码快照修改。
> 本仓库由 **ADY-ZAT** 维护。曾尝试直接在 BA7OGJ 仓库新建分支并上传，但当前账号对目标仓库没有 push 权限（GitHub 提示 “File uploads require push access to this repository”），因此在 ADY-ZAT 下独立发布。这不是上游官方版本；上游原作者及贡献者的版权和 GPL-3.0-or-later 许可保持不变。

**⚠️ 硬件警告：仅适用于 2.8 英寸 NanoVNA-H（STM32F072，96 KB 固件区）。不要刷到 NanoVNA-H4（STM32F303）或其他机型。刷机有风险，请先备份 128 KB Flash。**

![最终版 57 张模拟器截图总览](00_screenshots_overview.png)

## 下载

| 文件 | 大小 | SHA256 |
|---|---:|---|
| [完整包 zip（源码 + 固件 + 文档 + 57 张截图）](NanoVNA-H-DipStick-Lite-0.16-cn-theme-20261224.zip) | 见校验清单 | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |
| [当前主题版固件 BIN](NanoVNA-H_DipStick-Lite-0.16-cn-theme-90060.bin) | 90060 字节 | `c41043f3744f66da0b6615355622f38d20a549861bbb474cb0d95e82ef1c9351` |
| [当前主题版固件 HEX](NanoVNA-H_DipStick-Lite-0.16-cn-theme-90060.hex) | 253387 字节 | `c5eede14bf694f77ba775a3ce750c1faec501b83ea8aee87a4c319f30c87250b` |
| [版本说明 / 踩坑记录](VERSION-NOTES.md) | — | 全部版本、遇到的问题与最终完善 |
| [完整截图索引](SCREENSHOTS.md) | — | 57 张 V7 模拟器截图（也全部位于本仓库根目录） |

完整包 zip 内：`source/` 是 V7 最终干净源码；`firmware/` 是主题版 BIN/HEX；根目录为 README、版本说明、57 张截图、许可证与校验清单。

DFU 烧录（只写固件区，不覆盖 `0x08018000` 起的校准/配置区）：

```bash
dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D NanoVNA-H_DipStick-Lite-0.16-cn-theme-90060.bin
```

## 最终版包含什么

- 中文界面、16×16 中文字库、Smith 圆图（`SMITH=1`）。
- **Dark / Light 主题切换（2026-12-24，V7）**：设置 → 主题，按旋钮在 `Dark`（暗黑，原黑黄配色）与 `Light`（浅色，白底蓝，取自 DipDesk 截图 / H4 DAY 配色）间即时切换并保存，重启保持。主题保存在 `config._reserved[1]` 的空闲位，配置结构不变。Dark 的颜色数值逐像素不变。
- 菜单“主题”两个汉字已加入 16×16 点阵（`DTL_CJK_COUNT` 58→60，只增加 2 个字模共 68 字节 Flash）。**生成用的 Noto 矢量字体只在生成阶段本机使用，不进固件/源码包**；固件仍只用点阵字库。
- 驻波比图顶栏放大：20px 频率 + 20px `SWR` 标签 + 50px 平滑 SWR 大数字。
- 天线检查、调谐模式的 SWR 大数字改为 `dt_font_huge` 平滑矢量字体；`HIGH` 回退时清干净旧数字。
- F072 硬件 IWDG 看门狗：先写 `0xCCCC` 启动 IWDG/强制 LSI，再解锁配置；`/256`、RLR=1249，标称约 8 秒；主循环和每个扫描点喂狗。**实机验证：死机后约 8–11 秒自动复位重启，校准/配置保留。**
- `DT_DEBUG=1` 实时日志与细粒度追踪标记：`dtlog on` 经当前 console（USB 或 CH340 串口）实时输出；包括 `T1 sw±`、`SW<n> w0/a0/w1/a1`、`T1 ui±`、`T1 draw±`、`UI an±`、`R± v<n>`。
- **性能优化**：`l_curve()` 增量刷新（只重画变化列、相邻列及旧/新标尺列）；静态标签只在整屏刷新时绘制；实时刷新限频 120 ms → 160 ms（约 8.3→6.25 帧/秒）。按键/触摸触发的重绘不变慢。

## 版本演进与踩过的坑

| 版本 | 文件 | 大小 | 经过与结果 |
|---|---|---|---:|
| V1 | `1_恢复用_无看门狗_88484.bin` | 88484 | 仅中文界面/顶栏/字体修改，无看门狗；可正常开机，留作恢复用。 |
| V2 | 首版看门狗（隔离，**禁止烧录**） | 88584 | 先等 `IWDG->SR` 清零再写 `0xCCCC` 启动 LSI，LSI 未开导致卡在 `dt_iwdg_start()`，不能开机。已隔离，不在发布包里。 |
| V3 | `2_看门狗修正版_88596.bin` | 88596 | 改为先 `0xCCCC` → `0x5555` 解锁 → PR/RLR → 有界等 SR → `0xAAAA`。实机复现死机后 8–11 秒自动重启，校准保留；死机根因仍未定位。 |
| V4 | `3_调试版_92848.bin` | 92848 | `DT_DEBUG=1` + `dtlog`；Flash 余 5458，RAM 余仅 328 字节，只适合诊断。 |
| V5 | `4_实时追踪调试版_93304.bin` | 93304 | 在 V4 上增加每阶段短标记；PC 串口实时接收保存，设备看门狗复位后 PC 已收到的日志不丢；仍未捕获到最终卡点标记。 |
| V6 | `5_优化版_89300.bin` | 89300 | 模拟器剖析定位重绘热点；增量曲线 + 静态标签 + 160 ms 刷新；50/50 截图指纹一致，全部 live/整屏一致性断言通过。 |
| **V7 当前** | **`7_主题版_点阵补全_90060.bin`** | **90060** | 新增 Dark / Light 主题切换并保存；主题初版 89992 因没有重新生成字库，“主题”两字为空白（已作废）；本地用 Noto 仅栅格化补“主”“题”两个 16×16 点阵（58→60 字，+68 字节）得最终 90060 字节版。57/57 模拟器指纹通过，已通过 USB DFU 烧录。**当前推荐。** |

> 说明：V1–V6 是历史开发/恢复/调试记录，未放进本 V7 发布包；本包只发布最终 V7。首版缺字主题固件（89992 字节）已作废，不应使用。

更多细节（串口/DFU 接线、看门狗初始化顺序的坑、UART 分块与 2 KB 页大小、P1 硬件 BOOT0 导致 USB 描述符失败、`uint8_t` y 坐标溢出 255→10/12、增量曲线影响相邻列、驻波比图 `SWR` 标签首帧问题、校准区保护、主题点阵漏字修复等）见 **[VERSION-NOTES.md](VERSION-NOTES.md)**。

## 模拟器剖析与最终数据

热点测量（主机 x86 只用于相对比较；调用/像素计数是主要依据）：

| 场景（一个实时帧） | 优化前 | 优化后 |
|---|---:|---:|
| 天线检查：`l_fill` / 像素 / `l_text` | 419 / 28619 / 12 | **14 / 10629 / 8**（曲线稳定）；曲线持续变化最坏约 **327** 次 fill |
| 驻波比图：`l_fill` / 像素 | 609 / 45813 | **2 / 8740**（曲线稳定）；曲线持续变化最坏约 **510** 次 fill |
| 调谐模式：`l_text` | 12 | **5** |

- 优化前 `l_curve` 占检查模式 405/419（96.7%）、驻波比图 607/609（99.7%）的 `l_fill` 调用。
- 最终资源（V7 主题版）：**Flash 90058 / 98304（余 8246）**；**RAM 15168 / 16384（余 1216）**；符号约定 0 问题；`l_curve` 栈 192 字节（原 88）。
- 模拟器回归：**57/57 张截图指纹一致，ALL PASSED**（50 张 Dark + 7 张主题/Light 回归；含 live 与整屏逐像素比较）。主题切换不增加字库之外的字体数据。

## 重新编译与回归

```bash
# 正常版：中文 Smith + 看门狗 + Dark/Light 主题 + 性能优化
make TARGET=F072 SMITH=1 -j8                # build/H.bin → 90060 字节

# 基础调试版（DT_DEBUG=1）
make TARGET=F072 SMITH=1 DT_DEBUG=1 BUILDDIR=build_dbg -j8

# 模拟器（主机 GCC）
cd tools/sim
gcc -O1 -w -o dtl_sim dtl_sim.c -lm
mkdir -p out_lite && ./dtl_sim --check lite_golden.txt   # 应显示 57 screenshots, ALL PASSED
```

本机使用 xPack GNU Arm Embedded GCC 13.2.1。注意 ARM GCC 路径不要含中文；Windows 上曾使用 BusyBox `sh` + 原生 make 构建。

## 完整截图（V7，共 57 张）

以下均为 **2026-12-24 V7 最终版固件在模拟器中的渲染截图（不是实机屏摄）**，`--check lite_golden.txt` 为 57/57 指纹一致、ALL PASSED。也可按文件单独查看 [SCREENSHOTS.md](SCREENSHOTS.md) 或下载完整包。前 50 张以 Dark 主题展示全部界面；后 7 张是主题设置与 Light 主题回归。

<details>
<summary><b>点击展开全部 57 张截图及中文说明</b></summary>

<table><tr>
<td align="center"><strong>01 · 主菜单</strong><br><a href="screenshots_01_menu.png"><img src="screenshots_01_menu.png" width="190" alt="01_menu – 主菜单"></a></td>
<td align="center"><strong>02 · 校准范围选择</strong><br><a href="screenshots_02_cal_setup.png"><img src="screenshots_02_cal_setup.png" width="190" alt="02_cal_setup – 校准范围选择"></a></td>
<td align="center"><strong>03 · 校准 OPEN 步骤</strong><br><a href="screenshots_03_cal_open.png"><img src="screenshots_03_cal_open.png" width="190" alt="03_cal_open – 校准 OPEN 步骤"></a></td>
<td align="center"><strong>04 · 重新校准 OPEN</strong><br><a href="screenshots_04_cal_redo_open.png"><img src="screenshots_04_cal_redo_open.png" width="190" alt="04_cal_redo_open – 重新校准 OPEN"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>05 · 错件提示</strong><br><a href="screenshots_05_cal_wrong_part.png"><img src="screenshots_05_cal_wrong_part.png" width="190" alt="05_cal_wrong_part – 错件提示"></a></td>
<td align="center"><strong>06 · 校准完成</strong><br><a href="screenshots_06_cal_done.png"><img src="screenshots_06_cal_done.png" width="190" alt="06_cal_done – 校准完成"></a></td>
<td align="center"><strong>07 · 天线检查 20m</strong><br><a href="screenshots_07_check_20m.png"><img src="screenshots_07_check_20m.png" width="190" alt="07_check_20m – 天线检查 20m"></a></td>
<td align="center"><strong>08 · 对准目标</strong><br><a href="screenshots_08_check_on_target.png"><img src="screenshots_08_check_on_target.png" width="190" alt="08_check_on_target – 对准目标"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>09 · 无负载</strong><br><a href="screenshots_09_check_no_load.png"><img src="screenshots_09_check_no_load.png" width="190" alt="09_check_no_load – 无负载"></a></td>
<td align="center"><strong>10 · 假负载</strong><br><a href="screenshots_10_check_dummy_load.png"><img src="screenshots_10_check_dummy_load.png" width="190" alt="10_check_dummy_load – 假负载"></a></td>
<td align="center"><strong>11 · CW 模式</strong><br><a href="screenshots_11_check_mode_cw.png"><img src="screenshots_11_check_mode_cw.png" width="190" alt="11_check_mode_cw – CW 模式"></a></td>
<td align="center"><strong>12 · 驻波比图</strong><br><a href="screenshots_12_chart.png"><img src="screenshots_12_chart.png" width="190" alt="12_chart – 驻波比图"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>13 · 驻波比图 HIGH</strong><br><a href="screenshots_13_chart_high.png"><img src="screenshots_13_chart_high.png" width="190" alt="13_chart_high – 驻波比图 HIGH"></a></td>
<td align="center"><strong>14 · HF 总览未校准</strong><br><a href="screenshots_14_hf_no_cal.png"><img src="screenshots_14_hf_no_cal.png" width="190" alt="14_hf_no_cal – HF 总览未校准"></a></td>
<td align="center"><strong>15 · HF 总览</strong><br><a href="screenshots_15_hf_overview.png"><img src="screenshots_15_hf_overview.png" width="190" alt="15_hf_overview – HF 总览"></a></td>
<td align="center"><strong>16 · 15m 标记</strong><br><a href="screenshots_16_hf_marker_15m.png"><img src="screenshots_16_hf_marker_15m.png" width="190" alt="16_hf_marker_15m – 15m 标记"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>17 · 15m 放大</strong><br><a href="screenshots_17_hf_zoom_15m.png"><img src="screenshots_17_hf_zoom_15m.png" width="190" alt="17_hf_zoom_15m – 15m 放大"></a></td>
<td align="center"><strong>18 · 调谐模式</strong><br><a href="screenshots_18_tune.png"><img src="screenshots_18_tune.png" width="190" alt="18_tune – 调谐模式"></a></td>
<td align="center"><strong>19 · 调谐 HIGH</strong><br><a href="screenshots_19_tune_high.png"><img src="screenshots_19_tune_high.png" width="190" alt="19_tune_high – 调谐 HIGH"></a></td>
<td align="center"><strong>20 · 线缆检测开始</strong><br><a href="screenshots_20_cable_start.png"><img src="screenshots_20_cable_start.png" width="190" alt="20_cable_start – 线缆检测开始"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>21 · 线缆开路</strong><br><a href="screenshots_21_cable_open.png"><img src="screenshots_21_cable_open.png" width="190" alt="21_cable_open – 线缆开路"></a></td>
<td align="center"><strong>22 · 线缆短路</strong><br><a href="screenshots_22_cable_short.png"><img src="screenshots_22_cable_short.png" width="190" alt="22_cable_short – 线缆短路"></a></td>
<td align="center"><strong>23 · 同轴长度输入 (未给)</strong><br><a href="screenshots_23_coax_length.png"><img src="screenshots_23_coax_length.png" width="190" alt="23_coax_length – 同轴长度输入 (未给)"></a></td>
<td align="center"><strong>24 · 同轴长度已设定</strong><br><a href="screenshots_24_coax_length_set.png"><img src="screenshots_24_coax_length_set.png" width="190" alt="24_coax_length_set – 同轴长度已设定"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>25 · 同轴 OPEN</strong><br><a href="screenshots_25_coax_open.png"><img src="screenshots_25_coax_open.png" width="190" alt="25_coax_open – 同轴 OPEN"></a></td>
<td align="center"><strong>26 · 同轴 OPEN→SHORT</strong><br><a href="screenshots_26_coax_open_shorted.png"><img src="screenshots_26_coax_open_shorted.png" width="190" alt="26_coax_open_shorted – 同轴 OPEN→SHORT"></a></td>
<td align="center"><strong>27 · 未短路提示</strong><br><a href="screenshots_27_coax_not_shorted.png"><img src="screenshots_27_coax_not_shorted.png" width="190" alt="27_coax_not_shorted – 未短路提示"></a></td>
<td align="center"><strong>28 · 同轴结果 50Ω</strong><br><a href="screenshots_28_coax_result.png"><img src="screenshots_28_coax_result.png" width="190" alt="28_coax_result – 同轴结果 50Ω"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>29 · 同轴结果 75Ω</strong><br><a href="screenshots_29_coax_result_75.png"><img src="screenshots_29_coax_result_75.png" width="190" alt="29_coax_result_75 – 同轴结果 75Ω"></a></td>
<td align="center"><strong>30 · 设置：信号源</strong><br><a href="screenshots_30_menu_gen.png"><img src="screenshots_30_menu_gen.png" width="190" alt="30_menu_gen – 设置：信号源"></a></td>
<td align="center"><strong>31 · 菜单滚动</strong><br><a href="screenshots_31_menu_scrolled.png"><img src="screenshots_31_menu_scrolled.png" width="190" alt="31_menu_scrolled – 菜单滚动"></a></td>
<td align="center"><strong>32 · DFU 二次确认</strong><br><a href="screenshots_32_menu_dfu_armed.png"><img src="screenshots_32_menu_dfu_armed.png" width="190" alt="32_menu_dfu_armed – DFU 二次确认"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>33 · 连接方式 USB</strong><br><a href="screenshots_33_menu_link.png"><img src="screenshots_33_menu_link.png" width="190" alt="33_menu_link – 连接方式 USB"></a></td>
<td align="center"><strong>34 · 连接方式串口</strong><br><a href="screenshots_34_menu_link_serial.png"><img src="screenshots_34_menu_link_serial.png" width="190" alt="34_menu_link_serial – 连接方式串口"></a></td>
<td align="center"><strong>35 · 关于</strong><br><a href="screenshots_35_about.png"><img src="screenshots_35_about.png" width="190" alt="35_about – 关于"></a></td>
<td align="center"><strong>36 · 频段列表</strong><br><a href="screenshots_36_bands.png"><img src="screenshots_36_bands.png" width="190" alt="36_bands – 频段列表"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>37 · 开机选项</strong><br><a href="screenshots_37_menu_power_on.png"><img src="screenshots_37_menu_power_on.png" width="190" alt="37_menu_power_on – 开机选项"></a></td>
<td align="center"><strong>38 · 电池显示</strong><br><a href="screenshots_38_menu_battery.png"><img src="screenshots_38_menu_battery.png" width="190" alt="38_menu_battery – 电池显示"></a></td>
<td align="center"><strong>39 · 电池满</strong><br><a href="screenshots_39_menu_battery_full.png"><img src="screenshots_39_menu_battery_full.png" width="190" alt="39_menu_battery_full – 电池满"></a></td>
<td align="center"><strong>40 · GMRS 检查/电池</strong><br><a href="screenshots_40_check_battery_gmrs.png"><img src="screenshots_40_check_battery_gmrs.png" width="190" alt="40_check_battery_gmrs – GMRS 检查/电池"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>41 · 电池低</strong><br><a href="screenshots_41_check_battery_low.png"><img src="screenshots_41_check_battery_low.png" width="190" alt="41_check_battery_low – 电池低"></a></td>
<td align="center"><strong>42 · 电池空</strong><br><a href="screenshots_42_check_battery_empty.png"><img src="screenshots_42_check_battery_empty.png" width="190" alt="42_check_battery_empty – 电池空"></a></td>
<td align="center"><strong>43 · 无电池读数</strong><br><a href="screenshots_43_check_no_battery_reading.png"><img src="screenshots_43_check_no_battery_reading.png" width="190" alt="43_check_no_battery_reading – 无电池读数"></a></td>
<td align="center"><strong>44 · 屏幕条带清除</strong><br><a href="screenshots_44_menu_strip_clear.png"><img src="screenshots_44_menu_strip_clear.png" width="190" alt="44_menu_strip_clear – 屏幕条带清除"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>45 · 目标频率键盘</strong><br><a href="screenshots_45_keypad_target.png"><img src="screenshots_45_keypad_target.png" width="190" alt="45_keypad_target – 目标频率键盘"></a></td>
<td align="center"><strong>46 · 目标频率越界</strong><br><a href="screenshots_46_keypad_target_error.png"><img src="screenshots_46_keypad_target_error.png" width="190" alt="46_keypad_target_error – 目标频率越界"></a></td>
<td align="center"><strong>47 · 调谐频率键盘</strong><br><a href="screenshots_47_keypad_tune.png"><img src="screenshots_47_keypad_tune.png" width="190" alt="47_keypad_tune – 调谐频率键盘"></a></td>
<td align="center"><strong>48 · ADS-B 校准范围</strong><br><a href="screenshots_48_adsb_cal_setup.png"><img src="screenshots_48_adsb_cal_setup.png" width="190" alt="48_adsb_cal_setup – ADS-B 校准范围"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>49 · ADS-B 1090 检查</strong><br><a href="screenshots_49_adsb_check_1090.png"><img src="screenshots_49_adsb_check_1090.png" width="190" alt="49_adsb_check_1090 – ADS-B 1090 检查"></a></td>
<td align="center"><strong>50 · 2ft 线缆</strong><br><a href="screenshots_50_cable_2ft.png"><img src="screenshots_50_cable_2ft.png" width="190" alt="50_cable_2ft – 2ft 线缆"></a></td>
<td align="center"><strong>51 · 主题设置：Dark（暗黑）</strong><br><a href="screenshots_51_theme_dark_settings.png"><img src="screenshots_51_theme_dark_settings.png" width="190" alt="51_theme_dark_settings – 主题设置：Dark（暗黑）"></a></td>
<td align="center"><strong>52 · 主题设置：Light（浅色）</strong><br><a href="screenshots_52_theme_light_settings.png"><img src="screenshots_52_theme_light_settings.png" width="190" alt="52_theme_light_settings – 主题设置：Light（浅色）"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>53 · Light 主题：主菜单</strong><br><a href="screenshots_53_theme_light_menu.png"><img src="screenshots_53_theme_light_menu.png" width="190" alt="53_theme_light_menu – Light 主题：主菜单"></a></td>
<td align="center"><strong>54 · Light 主题：天线检查 20m</strong><br><a href="screenshots_54_theme_light_check_20m.png"><img src="screenshots_54_theme_light_check_20m.png" width="190" alt="54_theme_light_check_20m – Light 主题：天线检查 20m"></a></td>
<td align="center"><strong>55 · Light 主题：驻波比图</strong><br><a href="screenshots_55_theme_light_chart.png"><img src="screenshots_55_theme_light_chart.png" width="190" alt="55_theme_light_chart – Light 主题：驻波比图"></a></td>
<td align="center"><strong>56 · Light 主题：调谐模式</strong><br><a href="screenshots_56_theme_light_tune.png"><img src="screenshots_56_theme_light_tune.png" width="190" alt="56_theme_light_tune – Light 主题：调谐模式"></a></td>
</tr></table>
<table><tr>
<td align="center"><strong>57 · Light 主题：调谐 HIGH</strong><br><a href="screenshots_57_theme_light_tune_high.png"><img src="screenshots_57_theme_light_tune_high.png" width="190" alt="57_theme_light_tune_high – Light 主题：调谐 HIGH"></a></td>
</tr></table>

</details>

## 许可、署名与来源

- 上游：**[BA7OGJ/NanoVNA-DipStick-cn](https://github.com/BA7OGJ/NanoVNA-DipStick-cn)**（本项目所基于的中文分支）。
- 更上游：**[HamRadioDude/NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick)**，以及 NanoVNA-D / 原始 NanoVNA。
- 固件许可证：**GPL-3.0-or-later**，见完整包与源码中的 `LICENSE`、文件头。中文字形来源 Noto Sans CJK SC（SIL OFL 1.1），仅作为生成 16×16 点阵的参考，未随固件分发字体文件。
- 本仓库未上传原机 128 KB Flash 备份（包含个人校准/配置数据，仅本地保留）。
- 截图来自 `tools/sim/dtl_sim.c` 的模拟器，不是实机屏摄；截图与 `lite_golden.txt` 全部一致。

## 仍未解决

**死机根因尚未最终定位。** 粗粒度日志最后一行在菜单扫描后，但菜单静止时 UI 不重绘；看门狗已可自动复位保命。保留 `4_实时追踪调试版_93304.bin`，下一步用它的最后阶段标记区分 `sweep()`/`DSP_WAIT`、`ui_process`、分析或 `l_render` 等待，再针对性处理。
