# zmk-config-lily58

[English](./README.md) · **简体中文**

> **当前分支：** **`zmk-vial`** — 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial)

**Lily58 Pro** 分体键盘的统一 ZMK 固件仓库，提供三个分支：**`zmk-studio`**（默认）、**`DYA`** 与 **`zmk-vial`**。

> **全分支通用特性：** 通过 [`tangbonze/zmk-ble-priority`](https://github.com/tangbonze/zmk-ble-priority) 默认启用 **蓝牙优先输出**（BLE 未连接时自动回退 USB，`&out OUT_TOG` 可运行时切换）；内置 [`tangbonze/zmk-control-hid`](https://github.com/tangbonze/zmk-control-hid)（**USB Raw HID `0xFF69`**），支持在 **[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)** 中自动识别机型/分支/版本与一键进 DFU。

## 固件分支与功能对比

| 分支 | ZMK 底座 | 改键工具 | 连接方式 | 核心特性 | 变体 |
| --- | --- | --- | --- | --- | --- |
| [`zmk-studio (默认)`](https://github.com/tangbonze/zmk-config-lily58/tree/zmk-studio) | 官方 ZMK `v0.3.0` | [ZMK Studio](https://zmk.studio/) | USB（默认解锁） | 官方稳定版，可视化改键与层级编辑，精简省空间 | OLED + nice!view 双版本 |
| [`DYA`](https://github.com/tangbonze/zmk-config-lily58/tree/DYA) | `cormoran/zmk` `main+dya` + Zephyr 4.1 | [DYA Studio](https://studio.dya.cormoran.works/) | USB 与 Web Bluetooth | 运行时宏/组合键/Tap Dance、BLE 配置档管理、OS 识别与自动默认层、抖键诊断、看门狗、电池历史、ZMK KeyTester 物理矩阵测试 | OLED + nice!view 双版本 |
| **`zmk-vial`**（当前） | 官方 ZMK `main` + [`tangbonze/zmk-vial`](https://github.com/tangbonze/zmk-vial) | [Vial](https://vial.rocks/) / Vial 桌面端 | USB + BLE（Vial 桌面端） | QMK/Vial 兼容改键、16 宏、8 Tap Dance、8 组合键、8 Key Override、矩阵测试、QMK 设置 | OLED + nice!view 双版本 |

## 关于 Lily58 Pro

[Lily58](https://github.com/kata0510/Lily58) 是 kata0510 设计的开源 58 键分体人体工学键盘，带完整数字行与每半 5 枚拇指/内侧键。

`3dmodel/` 与 `refers/` 目录保留了外壳 3D 模型（`.3mf`）与硬件参考图片。

| 项目 | 说明 |
| --- | --- |
| 微控制器 | nice!nano v2 / Pro Micro 兼容 nRF52840 |
| 配列 | 58 键（每半 6×4 + 5 枚拇指/内侧键） |
| 显示 | 板载 0.91" SSD1306 OLED（128×32）**或** nice!view 扩展板 |
| 主从角色 | **左手 = 主机 (Central)**（USB/BLE/改键），**右手 = 从机 (Peripheral)** |
| USB / BLE 名称 | 产品名：**`Lily58 by Keebnerd`** · 厂商名：**`Keebnerd`** · 蓝牙短名：**`Lily58`** |

## 固件变体（`zmk-vial`）

前往 **[GitHub Releases（`zmk-vial-v1.1.4`）](https://github.com/tangbonze/zmk-config-lily58/releases/tag/zmk-vial-v1.1.4)**、**[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/)** 或 **GitHub Actions → 最新构建 → Artifacts → `zmk-firmware`** 下载：

| 产物文件 | 对应半边 | 说明 |
| --- | --- | --- |
| `lily58_left_oled.uf2` | 左手（主机） | 板载 SSD1306 OLED（128×32） |
| `lily58_right_oled.uf2` | 右手（从机） | 板载 SSD1306 OLED（128×32） |
| `lily58_left_niceview.uf2` | 左手（主机） | nice!view 扩展板（已禁用板载 SSD1306） |
| `lily58_right_niceview.uf2` | 右手（从机） | nice!view 扩展板（已禁用板载 SSD1306） |
| `settings_reset.uf2` | 任意半边 | 清除已保存的配对与运行时设置 |

### 刷写步骤
1. 用 USB 连接单半主控，双击 Reset 按钮进入 UF2 刷写盘模式。
2. 将对应的 `.uf2` 文件拖入磁盘（左手 = 主机，右手 = 从机）。
3. 切换固件分支后若两半无法配对，请先在两半上刷写 `settings_reset.uf2`，再重新刷写正常固件。

> ⚠️ 请务必刷入对应半边的固件（左手 = 主机，右手 = 从机），主从刷反会导致键盘无响应。

## 使用 Vial（ZMK-Vial）

1. 按主从角色刷写两半固件（左手 = 主机，右手 = 从机）。
2. 通过 **USB** 连接 **左手**（`Lily58 by Keebnerd`）并打开 [Vial](https://vial.rocks/) 或 Vial 桌面端。无线改键可在支持 BLE 的 Vial 桌面端配对后点击 **Connect Bluetooth**（`CONFIG_FT_VIAL_BLE=y`）。
- **键盘名称：** `Lily58 by Keebnerd`（BLE：`Lily58`，USB 厂商：`Keebnerd`；定义文件：`config/ft_vial/lily58/ft_vial_keyboard.h`）
- **解锁组合键：** Vial 提示解锁时，按住左手左上角两个按键（默认 `ESC` 与 `1`）

### Vial 特性
- 实时键位与层级编辑（通过 ZMK 运行时键位存储持久化）
- **16 组宏**（1024 B）、**8 组 Tap Dance**、**8 组组合键**、**8 组 Key Override**
- 内置 **矩阵测试（Matrix tester）**、蓝牙键码（位于 **User** 分类）及部分 QMK 设置

## 键位布局

由 [`keymap-drawer`](https://github.com/caksoylar/keymap-drawer) 生成并通过 `.github/workflows/keymap_drawer.yml` 自动更新。
完整总览图：[`keymap-drawer/lily58.svg`](keymap-drawer/lily58.svg)。

键位移植自 `kata0510/qmk_firmware`（`add_lily58_rev2`，`keyboards/lily58_rp2040/keymaps/default/keymap.c`）：

| 索引 | 层名 | 内容 | 激活方式 |
| --- | --- | --- | --- |
| 0 | `default` | 标准 QWERTY + 数字行 | 默认基础层 |
| 1 | `lower` | 符号与数字布局 | 按住 `&mo 1` 或 `&lt 1 SPACE` |
| 2 | `raise` | `F1`–`F12`、方向键、常用符号 | 按住 `&mo 2` 或 `&lt 2 ENTER` |
| 3 | `adjust` | 预留空白层，供运行时自定义 | 预留层 |

**默认层（`default`）**

![default layer](keymap-drawer/layers/default.svg)

**LOWER 层（`lower`）**

![lower layer](keymap-drawer/layers/lower.svg)

**RAISE 层（`raise`）**

![raise layer](keymap-drawer/layers/raise.svg)

**ADJUST 层（`adjust`）**

![adjust layer](keymap-drawer/layers/adjust.svg)

## 固件构建

预编译 `.uf2` 可在 [GitHub Releases（`zmk-vial-v1.1.4`）](https://github.com/tangbonze/zmk-config-lily58/releases/tag/zmk-vial-v1.1.4)、[KeebNERD Hub](https://tangbonze.github.io/keebnerd-hub/) 或 **Actions → 最新 `zmk-vial` 构建 → Artifacts → `zmk-firmware`** 下载。

使用 ZMK `main` + `tangbonze/zmk-vial` 本地构建：
```bash
west init -l config
west update
west zephyr-export
# 构建目标见 build.yaml（board: nice_nano//zmk）
```

## 依赖模块

- [zmkfirmware/zmk](https://github.com/zmkfirmware/zmk)（`main`）
- [tangbonze/zmk-vial](https://github.com/tangbonze/zmk-vial)
- [tangbonze/zmk-control-hid](https://github.com/tangbonze/zmk-control-hid)（`0xFF69` USB Raw HID）
- [tangbonze/zmk-ble-priority](https://github.com/tangbonze/zmk-ble-priority)（默认蓝牙优先）

## 许可证

MIT
