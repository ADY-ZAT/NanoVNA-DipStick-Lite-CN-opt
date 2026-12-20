# NanoVNA-H（F072 2.8"）DipStick Lite 0.16 中文优化版

> **非官方改进版**：基于 **[BA7OGJ/NanoVNA-DipStick-cn](https://github.com/BA7OGJ/NanoVNA-DipStick-cn)** 的 `main` 源码快照修改。
> 本仓库由 **ADY-ZAT** 维护。曾尝试直接在 BA7OGJ 仓库新建分支并上传，但当前账号对目标仓库没有 push 权限（GitHub 提示 “File uploads require push access to this repository”），因此在 ADY-ZAT 下独立发布。这不是上游官方版本；上游原作者及贡献者的版权和 GPL-3.0-or-later 许可保持不变。

**⚠️ 硬件警告：仅适用于 2.8 英寸 NanoVNA-H（STM32F072，96 KB 固件区）。不要刷到 NanoVNA-H4（STM32F303）或其他机型。刷机有风险，请先备份 128 KB Flash。**

![最终版 50 张模拟器截图总览](00_screenshots_overview.png)

## 下载

| 文件 | 大小 | SHA256 |
|---|---:|---|
| [完整包 zip（源码 + 固件 + 文档 + 50 张截图）](NanoVNA-H-DipStick-Lite-0.16-cn-opt-20261220.zip) | 约 14.1 MB | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |
| [当前优化版固件 BIN](NanoVNA-H_DipStick-Lite-0.16-cn-opt-89300.bin) | 89300 字节 | `73a027261c22b358b44d1926fa84f985beed03d94cc043ce5c320d2eb0e93617` |
| [当前优化版固件 HEX](NanoVNA-H_DipStick-Lite-0.16-cn-opt-89300.hex) | 251243 字节 | 见 [SHA256SUMS.txt](SHA256SUMS.txt) |
| [版本说明 / 踩坑记录](VERSION-NOTES.md) | — | 全部版本、遇到的问题与最终完善 |
| [完整截图索引](SCREENSHOTS.md) | — | 50 张最终版模拟器截图（也全部位于本仓库根目录） |

完整包 zip 内：`source/` 是最终版干净源码；`firmware/` 是优化版 BIN/HEX；根目录为 README、版本说明、截图、许可证与校验清单。

DFU 烧录（只写固件区，不覆盖 `0x08018000` 起的校准/配置区）：

```bash
dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D NanoVNA-H_DipStick-Lite-0.16-cn-opt-89300.bin
```

## 最终版包含什么

- 中文界面、16×16 中文字库、Smith 圆图（`SMITH=1`）。
- 驻波比图顶栏放大：20px 频率 + 20px `SWR` 标签 + 50px 平滑 SWR 大数字。
- 天线检查、调谐模式的 SWR 大数字改为 `dt_font_huge` 平滑矢量字体；`HIGH` 回退时清干净旧数字。
- F072 硬件 IWDG 看门狗：先写 `0xCCCC` 启动 IWDG/强制 LSI，再解锁配置；`/256`、RLR=1249，标称约 8 秒；主循环和每个扫描点喂狗。**实机验证：死机后约 8–11 秒自动复位重启，校准/配置保留。**
- `DT_DEBUG=1` 实时日志与细粒度追踪标记：`dtlog on` 经当前 console（USB 或 CH340 串口）实时输出；包括 `T1 sw±`、`SW<n> w0/a0/w1/a1`、`T1 ui±`、`T1 draw±`、`UI an±`、`R± v<n>`。
- **最终性能优化**：`l_curve()` 增量刷新（只重画变化列、相邻列及旧/新标尺列）；静态标签只在整屏刷新时绘制；实时刷新限频 120 ms → 160 ms（约 8.3→6.25 帧/秒）。按键/触摸触发的重绘不变慢。

## 版本演进与踩过的坑

| 版本 | 文件 | 大小 | 经过与结果 |
|---|---|---:|---|
| V1 | `1_恢复用_无看门狗_88484.bin` | 88484 | 仅中国界面/顶栏/字体修改，无看门狗；可正常开机，留作恢复用。 |
| V2 | 首版看门狗（隔离，**禁止烧录**） | 88584 | 先等 `IWDG->SR` 清零再写 `0xCCCC` 启动 LSI，LSI 未开导致卡在 `dt_iwdg_start()`，不能开机。已隔离，不在发布包里。 |
| V3 | `2_看门狗修正版_88596.bin` | 88596 | 改为先 `0xCCCC` → `0x5555` 解锁 → PR/RLR → 有界等 SR → `0xAAAA`。实机复现死机后 8–11 秒自动重启，校准保留；死机根因仍未定位。 |
| V4 | `3_调试版_92848.bin` | 92848 | `DT_DEBUG=1` + `dtlog`；Flash 余 5458，RAM 余仅 328 字节，只适合诊断。 |
| V5 | `4_实时追踪调试版_93304.bin` | 93304 | 在 V4 上增加每阶段短标记；PC 串口实时接收保存，设备看门狗复位后 PC 已收到的日志不丢；仍未捕获到最终卡点标记。 |
| **V6 最终** | **`5_优化版_89300.bin`** | **89300** | 模拟器剖析定位重绘热点；增量曲线 + 静态标签 + 160 ms 刷新；50/50 截图指纹一致，全部 live/整屏一致性断言通过；已通过 USB DFU 写入成功。**当前推荐日常使用。** |

更多细节（包括串口/DFU 接线、看门狗初始化顺序的坑、UART 分块与 2 KB 页大小、P1 硬件 BOOT0 导致 USB 描述符失败、`uint8_t` y 坐标溢出 255→10/12、增量曲线影响相邻列、驻波比图 `SWR` 标签首帧问题、校准区保护等）见 **[VERSION-NOTES.md](VERSION-NOTES.md)**。

## 模拟器剖析与最终数据

热点测量（主机 x86 只用于相对比较；调用/像素计数是主要依据）：

| 场景（一个实时帧） | 优化前 | 优化后 |
|---|---:|---:|
| 天线检查：`l_fill` / 像素 / `l_text` | 419 / 28619 / 12 | **14 / 10629 / 8**（曲线稳定）；曲线持续变化最坏约 **327** 次 fill |
| 驻波比图：`l_fill` / 像素 | 609 / 45813 | **2 / 8740**（曲线稳定）；曲线持续变化最坏约 **510** 次 fill |
| 调谐模式：`l_text` | 12 | **5** |
| 菜单普通 loop（无重绘时） | ~0.0003 ms | ~0.0003 ms（UI 本来不重绘） |

- 优化前 `l_curve` 占检查模式 405/419（96.7%）、驻波比图 607/609（99.7%）的 `l_fill` 调用。
- Smith 圆图原本就是增量重绘：每帧约 6 次 fill、2444 像素，约为驻波比图的 1/6 耗时；最终版把同一思路扩展到检查/驻波比曲线。
- 最终资源：**Flash 89298 / 98304（余 9006）**；**RAM 15152 / 16384（余 1232）**；符号约定 0 问题；`l_curve` 栈 192 字节（原 88）。

## 重新编译与回归

```bash
# 正常版：中文 Smith + 看门狗 + 最终优化
make TARGET=F072 SMITH=1 -j8                # build/H.bin → 89300 字节

# 基础调试版 / 细粒度追踪版
make TARGET=F072 SMITH=1 DT_DEBUG=1 BUILDDIR=build_dbg -j8
make TARGET=F072 SMITH=1 DT_DEBUG=1 BUILDDIR=build_trace -j8

# 模拟器（主机 GCC）
cd tools/sim
gcc -O1 -w -o dtl_sim dtl_sim.c -lm
mkdir -p out_lite && ./dtl_sim --check lite_golden.txt   # 应显示 ALL PASSED
```

本机使用 xPack GNU Arm Embedded GCC 13.2.1。注意 ARM GCC 路径不要含中文；Windows 上曾使用 BusyBox `sh` + 原生 make 构建。

## 许可、署名与来源

- 上游：**[BA7OGJ/NanoVNA-DipStick-cn](https://github.com/BA7OGJ/NanoVNA-DipStick-cn)**（本项目所基于的中文分支）。
- 更上游：**[HamRadioDude/NanoVNA-DipStick](https://github.com/HamRadioDude/NanoVNA-DipStick)**，以及 NanoVNA-D / 原始 NanoVNA。
- 固件许可证：**GPL-3.0-or-later**，见完整包与源码中的 `LICENSE`、文件头。
- 本仓库未上传原机 128 KB Flash 备份（包含个人校准/配置数据，仅本地保留）。
- 最终版截图来自 `tools/sim/dtl_sim.c` 的模拟器，不是实机屏摄；截图与 `lite_golden.txt` 全部一致。

## 仍未解决

**死机根因尚未最终定位。** 粗粒度日志最后一行在菜单扫描后，但菜单静止时 UI 不重绘；看门狗已可自动复位保命。保留 `4_实时追踪调试版_93304.bin`，下一步用它的最后阶段标记区分 `sweep()`/`DSP_WAIT`、`ui_process`、分析或 `l_render` 等待，再针对性处理。
