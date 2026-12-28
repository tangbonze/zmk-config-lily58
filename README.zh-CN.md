# zmk-config-lily58

[English](./README.md) · **简体中文**

> **当前分支：** **`DYA`** — `cormoran/zmk`（`main+dya`，Zephyr 4.1）+ DYA Studio + ZMK KeyTester

**Lily58** 分体键盘的统一 ZMK 固件仓库，提供三个分支：**`zmk-studio`**（默认）、**`DYA`** 与 **`zmk-vial`**。

## 固件分支与功能对比

| 分支 | ZMK 底座 | 改键工具 | 连接方式 | 核心特性 | 显示 / 变体 |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (默认)`](https://github.com/tangbonze/zmk-config-lily58/tree/zmk-studio) | 官方 ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB（默认解锁） | 官方稳定版，可视化改键与层级编辑，精简省空间 | OLED + nice!view 双版本 |
| **`DYA`**（当前） | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB 与 Web Bluetooth | 运行时宏/组合键、BLE 配置档管理、OS 识别与自动默认层、抖键诊断、看门狗、电池历史、ZMK KeyTester 物理矩阵测试 | OLED + nice!view 双版本 |
| [`zmk-vial`](https://github.com/tangbonze/zmk-config-lily58/tree/zmk-vial) | 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial 桌面端 | USB + BLE（Vial 桌面端） | QMK/Vial 兼容改键、16 宏、8 Tap Dance、8 组合键、8 Key Override、矩阵测试、QMK 设置 | OLED + nice!view 双版本 |

## 关于 Lily58

[Lily58](https://github.com/kata0510/Lily58) 是 kata0510 设计的 58 键开源分体人体工学键盘，配备完整数字行与每半 5 枚拇指/内侧键。

仓库内 `3dmodel/` 与 `refers/` 目录保留外壳 3D 模型（`.3mf`）与硬件参考图片。

| 项目 | 说明 |
| --- | --- |
| 微控制器 | nice!nano v2 / Pro Micro 兼容 nRF52840 |
| 配列 | 58 键（每半 6×4 + 5 枚拇指/内侧键） |
| 显示 | 板载 0.91" SSD1306 OLED（128×32）**或** nice!view 扩展板 |
| 主从角色 | **左手 = 主机 (Central)**（USB/BLE/改键），**右手 = 从机 (Peripheral)** |

## 固件变体（`DYA`）

前往 **GitHub Actions → 最新构建 → Artifacts → `zmk-firmware`** 下载：

| 产物文件 | 对应半边 | 说明 |
| --- | --- | --- |
| `lily58_left_oled.uf2` | 左手（主机） | 板载 SSD1306 OLED（128×32） |
| `lily58_right_oled.uf2` | 右手（从机） | 板载 SSD1306 OLED（128×32） |
| `lily58_left_niceview.uf2` | 左手（主机） | nice!view 扩展板（已禁用板载 SSD1306） |
| `lily58_right_niceview.uf2` | 右手（从机） | nice!view 扩展板（已禁用板载 SSD1306） |
| `settings_reset.uf2` | 任意半边 | 清除已保存的配对与运行时设置 |

### 刷写步骤
1. 用 USB 连接单半主控，双击 Reset 按钮进入 UF2 刷写盘模式。
2. 将对应的 `.uf2` 文件拖入磁盘（左手 → 主机，右手 → 从机）。
3. 切换固件分支后若左右手无法配对，请先给两半各刷一次 `settings_reset`，再重新刷入正常固件。

> ⚠️ 请务必将**左手**固件刷到左手（主机），**右手**固件刷到右手（从机）。刷反会导致分体无法配对、键盘无响应。

## 使用 DYA Studio

1. 分别刷入左右手固件（左手 = 主机，右手 = 从机），用 Chrome / Edge（或 Android Chrome / iOS Bluefy）打开 <https://studio.dya.cormoran.works/>。
2. 通过 **USB（Web Serial）** 或 **蓝牙（Web Bluetooth）** 连接**左手**（`Lily58 by Keebnerd`）。
3. 主机端已设置 `CONFIG_ZMK_STUDIO_LOCKING=n`，**默认常开解锁**。

### DYA 扩展功能
- **可视化键位编辑**与实时按键高亮
- **运行时宏与组合键**（网页创建，无需重编固件）
- **蓝牙连接管理**（配置档重命名、切换、解绑）
- **主机 OS 识别与自动默认层切换**
- **设备设置**（休眠/待机超时自动中继到右手）
- **诊断工具：** 抖键检测、看门狗、电池历史曲线
- **ZMK KeyTester（WebHID 物理矩阵测试）：** USB 连接左手后打开
  <https://tangbonze.github.io/zmk-keyboard-tester/?config=https://github.com/tangbonze/zmk-config-lily58>

> ⚠️ `cormoran/zmk`（`main+dya`）为实验性分支；若追求极致稳定，建议使用默认的 `zmk-studio` 分支。

## 键位布局

键位图由 [`keymap-drawer`](https://github.com/caksoylar/keymap-drawer) 自动生成，并通过 `.github/workflows/keymap_drawer.yml` 保持同步。
完整四层总图：[`keymap-drawer/lily58.svg`](keymap-drawer/lily58.svg)。

键位移植自 `kata0510/qmk_firmware`（`add_lily58_rev2`，`keyboards/lily58_rp2040/keymaps/default/keymap.c`）：

| 编号 | 层名 | 内容 | 触发方式 |
| --- | --- | --- | --- |
| 0 | `default` | 标准 QWERTY + 数字行 | 默认层 |
| 1 | `lower` | 符号与数字 | 按住 `&mo 1` 或 `&lt 1 SPACE` |
| 2 | `raise` | `F1`–`F12`、方向键与常用符号 | 按住 `&mo 2` 或 `&lt 2 ENTER` |
| 3 | `adjust` | 空白预留层，供网页端自定义 | 预留层 |

**默认层（`default`）**

![default layer](keymap-drawer/layers/default.svg)

**LOWER 层（`lower`）**

![lower layer](keymap-drawer/layers/lower.svg)

**RAISE 层（`raise`）**

![raise layer](keymap-drawer/layers/raise.svg)

**ADJUST 层（`adjust`）**

![adjust layer](keymap-drawer/layers/adjust.svg)

## 固件编译

可直接前往 **Actions → 最新 `DYA` 分支构建 → Artifacts → `zmk-firmware`** 下载 `.uf2` 固件。

本地编译（`cormoran/zmk` `main+dya` + Zephyr 4.1，`west zmk-build`）：
```bash
west init -l config --mf west-isolated.yml
west update --narrow
west zephyr-export
west zmk-build -d ./build -q
```

## 上游依赖

- [cormoran/zmk](https://github.com/cormoran/zmk) (`main+dya`) & DYA Studio feature modules
- [cormoran/zephyr](https://github.com/cormoran/zephyr) (`v4.1.0+zmk-fixes+nrf-half-duplex-uart`)
- [tangbonze/zmk-matrix-tester](https://github.com/tangbonze/zmk-matrix-tester) (WebHID physical matrix tester)

## 许可证

MIT
