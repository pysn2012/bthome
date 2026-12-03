# BTHome 测试与在线编译仓库

用 ESPHome 外部组件实现「传感器广播 BTHome → Home Assistant 自动发现」的完整链路：一个 **BTHome 广播节点** + 一个 **ESPHome 蓝牙代理**，推送代码后 GitHub Actions 自动编译出固件。

> 仓库里的开发板（SuperMini C3 / XIAO S3 / 普通C3 / C5-WROOM-1）**只是示例**——配置换个 `board` 名就能用到其他 ESP32 开发板上，`esp32-btproxy/` 文件夹就是按板子分文件的代理配置集。

## 1. 背景

ESPHome 官方（截至 2026.11）没有 BTHome 广播组件：唯一的 `bthome_mithermometer` 是接收端（解析小米温湿度计），社区广播端 PR（#11962 / #14472）均未合并。

本仓库使用外部组件 **[mvoss96/esphome-bthome-broadcaster](https://github.com/mvoss96/esphome-bthome-broadcaster) `@v0.6.0`**：广播 sensor / binary_sensor / text_sensor 为 BTHome v2 广播（UUID `0xFCD2`），走 ESPHome 官方 `esp32_ble` 栈，要求 ESPHome ≥ 2026.7.0，支持 AES-CCM 加密。已在 ESPHome 2026.11.2 / ESP32-C3 实测编译通过。

## 2. BTHome 广播节点（示例：SuperMini ESP32-C3）

`supermini_c3_bthome_test.yaml` —— 纯 BLE 广播，无 `wifi` / `api` / `ota`，升级走 USB-C 刷机。

- 广播内容：芯片内部温度（`internal_temperature`，零外设），HA 里每 5 分钟一条新读数 = 链路通
- 周期：醒 30 秒 → 深睡 5 分钟
- 关键配置：

```yaml
external_components:
  - source: github://mvoss96/esphome-bthome-broadcaster@v0.6.0
    components: [bthome_broadcaster]

esp32_ble:

sensor:
  - platform: internal_temperature
    id: cpu_temp

bthome_broadcaster:
  interval: 10s
  sensors:
    - type: temperature
      source: cpu_temp
```

换其他 ESP32 开发板：改 `esp32: board:` 和 `variant:` 即可；扩展板做好后，`sensors:` 里加 `{type, source}` 就能广播温湿度/气压/电池等 60+ 类型。

## 3. 蓝牙代理（`esp32-btproxy/` 目录）

HA 虚拟机主机没有蓝牙硬件时，蓝牙不走 IP，必须靠代理转发 BLE 广播。目录里按板子分文件，配置只差 `board` / `variant` / 名称：

| 文件 | 板子 | board |
|---|---|---|
| `xiao-esp32s3-btproxy.yaml` | XIAO ESP32-S3 | `xiao_esp32s3` |
| `esp32c3-btproxy.yaml` | 普通 ESP32-C3（4M Flash） | `esp32-c3-devkitm-1` |
| `esp32c5-btproxy.yaml` | ESP32-C5-WROOM-1（4MB Flash） | `esp32-c5-devkitc1-n4` |

共同配置要点：

- `esp32_ble_tracker:` 监听广播 + `bluetooth_proxy: active: true`、`connection_slots: 3`（每槽约 1KB RAM）
- Wi-Fi 必须 2.4GHz（C5 支持双频），`power_save_mode: none`（持续监听）
- Wi-Fi 凭据用 `!secret` 引用，密码只放 GitHub Actions Secrets，不进仓库
- 部署：常供电，位置兼顾"离 HA 近、离 BTHome 设备近"

上电后 HA 的 ESPHome 集成自动发现，蓝牙集成直接可用。**没有你的板子？** 复制一份改 `board` / `variant` / `substitutions.name` 三处即可。

## 4. 在线编译（GitHub Actions）

| 工作流 | 编译目标 | secrets |
|---|---|---|
| `build-bthome.yml` | BTHome 广播节点 | 不需要（纯 BLE 配置） |
| `build-bt-proxy.yml` | `esp32-btproxy/` 下全部代理固件（矩阵并行编译） | 需要：Settings → Secrets → Actions 配 `WIFI_SSID` / `WIFI_PASSWORD` |

触发：手动 workflow_dispatch；`build-bthome.yml` 另支持 push 自动触发。产物为 `firmware.factory.bin`（USB 全量烧录）和 `firmware.ota.bin`（OTA 升级），按板子分 Artifact 下载。

## 5. 仓库结构

```
├── supermini_c3_bthome_test.yaml        # BTHome 广播节点示例（纯 BLE）
├── esp32-btproxy/                       # 蓝牙代理，按板子分文件
│   ├── xiao-esp32s3-btproxy.yaml
│   ├── esp32c3-btproxy.yaml
│   └── esp32c5-btproxy.yaml
└── .github/workflows/
    ├── build-bthome.yml                 # 编译广播节点固件
    └── build-bt-proxy.yml               # 矩阵编译全部代理固件
```

## 参考

- [BTHome 协议规范](https://bthome.io/format/)
- [mvoss96/esphome-bthome-broadcaster](https://github.com/mvoss96/esphome-bthome-broadcaster)
- [Home Assistant BTHome 集成](https://www.home-assistant.io/integrations/bthome/)
- [Home Assistant 蓝牙集成 / 蓝牙代理](https://www.home-assistant.io/integrations/bluetooth/)
