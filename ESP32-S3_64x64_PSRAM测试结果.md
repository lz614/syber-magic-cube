# ESP32-S3（16n8r）PSRAM 像素测试报告

测试日期：2026-12-04
测试对象：ESP32-S3 DevKit（16MB Flash + 8MB OPI PSRAM）驱动 64×64 HUB75 全彩模组（1/32 扫描，带 E 脚）

## 一、结论

PSRAM 工作正常。64×64 RGB888 帧缓冲（12288 B）成功分配在外部 RAM，全字节填充与逐像素读回校验均为 0 错误，整帧经 DMA 推送到 HUB75 显示正常。实测 PSRAM→DMA 推送耗时 6202 µs，对应理论上限约 161 fps。

## 二、测试环境

| 项 | 值 |
|---|---|
| 芯片 | ESP32-S3 QFN56 rev0.2，双核 240 MHz |
| Flash | 16 MB（`board_upload.flash_size=16MB` + `default_16MB.csv`） |
| PSRAM | 8 MB Octal SPI，`board_build.arduino.memory_type=qio_opi` |
| 串口 | CH340 / COM6，115200 baud |
| 构建目录 | `.pio/build16`（与旧 8MB 配置隔离） |
| 编译环境 | `psram_test` |

## 三、测试方法

1. 用 `heap_caps_malloc(FRAME_BYTES, MALLOC_CAP_SPIRAM)` 在 PSRAM 分配 64×64 RGB888 帧缓冲。
2. 整块填 0xA5 后逐字节读回，校验可写性。
3. 循环生成三种图案（四象限 RGBW / 灰阶渐变 / 黑底移动白块），每种逐像素与期望值比对，统计错误像素数。
4. 将 PSRAM 中的整帧通过 `draw_pixels()` 送 HUB75 显示。
5. 串口打印分配地址、`external_ram` 标志、写/校验/推送耗时及错误数。

## 四、实测数据

| 指标 | 结果 |
|---|---|
| 帧缓冲大小 | 12288 B（64×64×3，RGB888） |
| 分配地址 | `0x3D800A0C` |
| `esp_ptr_external_ram()` | 1（确认落在外部 RAM） |
| 0xA5 全字节填充校验 | **0 错误 / 12288 B** |
| 逐像素读回校验 | **0 / 4096 错误** |
| 整帧写入 PSRAM | 1034 µs |
| 读回校验 | 1191 µs |
| PSRAM → DMA 推送 | 6202 µs（≈161 fps 理论上限） |
| PSRAM 空闲变化 | 8189 KB → 8177 KB（正好减少 12 KB） |
| 显示结果 | 四象限 RGBW → 灰阶渐变 → 移动白块，循环正常 |
| 编译占用 | Flash 294,489 B / 6,553,600 B（4.5%），RAM 18,628 B / 327,680 B（5.7%） |

## 五、串口原始输出

```
=== PSRAM pixel test (16n8r / OPI) ===
chip: ESP32-S3 @ 240MHz
psram heap total=8191 KB free=8189 KB
frame: 12288 bytes @ 0x3D800A0C, external_ram=1
0xA5 fill verify: 0 errors / 12288 bytes
HUB75 ok: 64x64, E=GPIO14
--- loop: write -> verify -> DMA push ---
mode=0 tick= 0  err=0/4096  write=1034us verify=1191us push=6202us  psramFree=8177KB
```

## 六、关键实现要点

- **必须用 `heap_caps_malloc(FRAME_BYTES, MALLOC_CAP_SPIRAM)`，不能用 `ps_malloc()`。** 后者依赖 Arduino 核心的 `spiramDetected` 标志，在该 `qio_opi` 配置下恒为 false，会返回 NULL。
- `ESP.getPsramSize()` 在该配置下误报 0：Arduino 核心依赖 `CONFIG_SPIRAM` 宏，PlatformIO 的 `qio_opi` SDK 未透传到 sketch。PID 启动阶段已完成 OPI PSRAM 初始化，应改用 `heap_caps_get_total_size(MALLOC_CAP_SPIRAM)` 读真值。
- **不要在 setup 中重复调用 `esp_spiram_init()`**：即使返回 `ESP_OK`，也会触发 `TG1WDT_SYS_RST` 重启循环（已实测踩坑并撤回）。
- 校验函数与图案生成共用同一套 `expectedColor()` 逻辑，避免校验自洽性缺陷。

## 七、复现命令

```bash
pio run -e psram_test -t upload -d "C:/Users/Admin/Desktop/esp32_s3_64x64_led"
pio device monitor -e psram_test -d "C:/Users/Admin/Desktop/esp32_s3_64x64_led"
```

源码：`C:/Users/Admin/Desktop/esp32_s3_64x64_led/src/psram_test.cpp`
