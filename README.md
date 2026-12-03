# BTHome 测试与在线编译仓库

两个 ESPHome 固件，打通「ESP32-C3 广播传感器数据 → Home Assistant 自动发现」的完整链路。

| 固件 | 目标硬件 | 作用 |
|---|---|---|
| `supermini_c3_bthome_test.yaml` | SuperMini ESP32-C3 | BTHome 广播节点，广播芯片内部温度当"心跳" |
| `bt-proxy-xiao.yaml` | XIAO ESP32-S3 | ESPHome 蓝牙代理，替没有蓝牙硬件的 HA 主机接收广播 |

## 1. 背景

ESPHome 官方（截至 2026.11）没有 BTHome 广播组件：唯一的 `bthome_mithermometer` 是接收端（解析小米温湿度计），社区广播端 PR（#11962 / #14472）均未合并。

本仓库使用外部组件 **[mvoss96/esphome-bthome-broadcaster](https://github.com/mvoss96/esphome-bthome-broadcaster) `@v0.6.0`**：广播 sensor / binary_sensor / text_sensor 为 BTHome v2 广播（UUID `0xFCD2`），走 ESPHome 官方 `esp32_ble` 栈，要求 ESPHome ≥ 2026.7.0，支持 AES-CCM 加密。已在 ESPHome 2026.11.2 / ESP32-C3 实测编译通过。

## 2. ESP32-C3 BTHome 广播节点

`supermini_c3_bthome_test.yaml` —— 纯 BLE 广播，无 `wifi` / `api` / `ota`，升级走 USB-C 刷机。

- 广播内容：芯片内部温度（`internal_temperature`，零外设）
- 周期：醒 30 秒 → 深睡 5 分钟，HA 里每 5 分钟一条新温度读数 = 链路通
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

## 3. XIAO ESP32-S3 蓝牙代理

`bt-proxy-xiao.yaml` —— HA 虚拟机主机没有蓝牙硬件，蓝牙不走 IP，必须靠代理转发 BLE 广播。

- `board: xiao_esp32s3` + `esp-idf`，`esp32_ble_tracker:` 监听广播
- `bluetooth_proxy: active: true`，`connection_slots: 3`（每槽约 1KB RAM）
- Wi-Fi `power_save_mode: none`（持续监听），必须 2.4GHz
- Wi-Fi 凭据用 `!secret` 引用，密码只放 GitHub Actions Secrets，不进仓库
- 部署：常供电，位置兼顾"离 HA 近、离 BTHome 设备近"

上电后 HA 的 ESPHome 集成自动发现，蓝牙集成直接可用。

## 4. 在线编译（GitHub Actions）

| 工作流 | 编译目标 | secrets |
|---|---|---|
| `build-bthome.yml` | SuperMini C3 广播节点 | 不需要（纯 BLE 配置） |
| `build-bt-proxy.yml` | XIAO S3 蓝牙代理 | 需要：Settings → Secrets → Actions 配 `WIFI_SSID` / `WIFI_PASSWORD` |

触发：手动 workflow_dispatch；`build-bthome.yml` 另支持 push 自动触发。产物为 `firmware.factory.bin`（USB 全量烧录）和 `firmware.ota.bin`（OTA 升级）。

## 5. 仓库结构

```
├── supermini_c3_bthome_test.yaml    # C3 广播节点（纯 BLE）
├── bt-proxy-xiao.yaml               # XIAO S3 蓝牙代理
└── .github/workflows/
    ├── build-bthome.yml             # 编译广播节点固件
    └── build-bt-proxy.yml           # 编译蓝牙代理固件
```

## 参考

- [BTHome 协议规范](https://bthome.io/format/)
- [mvoss96/esphome-bthome-broadcaster](https://github.com/mvoss96/esphome-bthome-broadcaster)
- [Home Assistant BTHome 集成](https://www.home-assistant.io/integrations/bthome/)
- [Home Assistant 蓝牙集成 / 蓝牙代理](https://www.home-assistant.io/integrations/bluetooth/)
