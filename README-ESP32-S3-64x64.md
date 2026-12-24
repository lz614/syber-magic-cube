# ESP32-S3 → 64×64 HUB75 全彩模组（带 E 脚 / 1/32 扫描）

## 板卡实测

| 项     | 实测值                                                                       |
| ----- | ------------------------------------------------------------------------- |
| 芯片    | ESP32-S3 QFN56 rev0.2                                                     |
| 串口    | CH340 / COM6 (VID_1A86 PID_7523)                                          |
| MAC   | cc:ba:97:04:cf:80                                                         |
| 主频    | 双核 240MHz                                                                 |
| Flash | 16 MB（`board_upload.flash_size=16MB` + `default_16MB.csv`）                |
| PSRAM | 8 MB Octal SPI（`board_build.arduino.memory_type=qio_opi`），实测 heap 8191 KB |

## 接线：ESP32-S3 → HUB75 16P

| HUB75 脚 |   信号  | ESP32-S3 GPIO | 代码宏       |
| :-----: | :---: | :-----------: | :-------- |
|    1    |   R1  |     GPIO4     | `PIN_R1`  |
|    2    |   G1  |     GPIO5     | `PIN_G1`  |
|    3    |   B1  |     GPIO6     | `PIN_B1`  |
|    4    |  GND  |      GND      | —         |
|    5    |   R2  |     GPIO7     | `PIN_R2`  |
|    6    |   G2  |     GPIO8     | `PIN_G2`  |
|    7    |   B2  |     GPIO9     | `PIN_B2`  |
|  **8**  | **E** |   **GPIO14**  | `PIN_E`   |
|    9    |   A   |     GPIO10    | `PIN_A`   |
|    10   |   B   |     GPIO11    | `PIN_B`   |
|    11   |   C   |     GPIO12    | `PIN_C`   |
|    12   |   D   |     GPIO13    | `PIN_D`   |
|    13   |  CLK  |     GPIO17    | `PIN_CLK` |
|    14   |  LAT  |     GPIO15    | `PIN_LAT` |
|    15   |   OE  |     GPIO16    | `PIN_OE`  |
|    16   |  GND  |      GND      | —         |

**核对点**

1. 部分模组第 8 脚是 GND、E 在别处。看模组背面丝印找 `E`，接到 GPIO14。E 脚悬空只会亮半屏。
2. 3.3V 逻辑 → 5V TTL：排线 <20cm 多数能直接亮；闪/花屏加 74HCT245。
3. 电源：5V/10A 以上。全白峰值 2 行 × 64 列 × 3 色 × 20mA = **7.68A**。面板电源 GND、ESP32 GND、电源 GND 必须共地。

## 编译 / 烧录

```bash
pio run -e hub75 -d "C:/Users/Admin/Desktop/esp32_s3_64x64_led"
pio run -e hub75 -t upload -d "C:/Users/Admin/Desktop/esp32_s3_64x64_led"
pio device monitor -e hub75 -d "C:/Users/Admin/Desktop/esp32_s3_64x64_led"
```

## 自检结果（实测）

```
=== ESP32-S3 64x64 LED self test ===
chip   : ESP32-S3 rev0
cores  : 2 @ 240MHz
flash  : 16 MB
psram  : 8.00 MB OPI (heap 8189 KB free)
pixels : 4096 (64x64)
HUB75 ok: 64x64, E=14, clk=10MHz
```

- 编译：Flash 294,669 B / 6,553,600 B（4.5%），RAM 18,628 B / 327,680 B（5.7%）
- 烧录：4 段镜像全部 Hash verified，COM6 23.4s
- 构建目录：`.pio/build16`（与旧 8MB 配置的 `.pio/build` 隔离，避免覆盖时触发批量删除拦截）
- 动画：红 600ms → 绿 600ms → 蓝 600ms → 白 600ms → 黑 300ms → 渐变 + 移动黄块循环

## 已知坑（已处理）

- `esp-hub75@0.4.0` 用了 C++14/17 `constexpr` 语法，PlatformIO 默认 C++11 → 已加 `build_unflags = -std=gnu++11` + `-std=gnu++17`。
- 该库无条件编译 ESP32-P4 的 PARLIO 后端，S3 Arduino 框架缺 `driver/parlio_tx.h` → 已把本地库副本里的 `parlio_stream_dma.cpp` 改名为 `.disabled`。S3 走 GDMA 后端，不影响功能。
- 时钟先设 10MHz（默认 20MHz）。排线稳定后可改回 `Hub75ClockSpeed::HZ_20M`。
- 若花屏且驱动 IC 是 FM6126A/ICN2038S，把 `cfg.shift_driver` 改成 `Hub75ShiftDriver::FM6126A`。
- `ESP.getPsramSize()` 在该配置下误报 0：Arduino 核心依赖 `CONFIG_SPIRAM` 宏，PlatformIO 的 `qio_opi` SDK 没把它透传到 sketch。IDF 启动阶段已完成 OPI PSRAM 初始化，自检改用 `heap_caps_get_total_size(MALLOC_CAP_SPIRAM)` 读真值（实测 8191 KB）。别在 setup 里重复调 `esp_spiram_init()`，会触发 TG1WDT 重启。

## PSRAM 像素测试 sketch

```bash
pio run -e psram_test -t upload -d "C:/Users/Admin/Desktop/esp32_s3_64x64_led"
```

`src/psram_test.cpp`：在 PSRAM 分配 64×64 RGB888 帧缓冲（12288 B），写三种图案 →  
逐像素读回校验 → 整帧送 HUB75。三种 env 靠 `build_src_filter` 切换源码，互不干扰。

实测输出：

```
frame: 12288 bytes @ 0x3D800A0C, external_ram=1
0xA5 fill verify: 0 errors / 12288 bytes
mode=0 tick= 0  err=0/4096  write=1034us verify=1191us push=6202us  psramFree=8177KB
```

- 分配地址 `0x3D800A0C` 落在外部 RAM 区，`external_ram=1`
- 12288 B 全字节 0xA5 填充校验 **0 错误**；逐像素校验 **0/4096 错误**
- 写入 1034 µs，校验 1191 µs，整帧推送 6202 µs（≈161 fps 理论上限）
- `psramFree` 从 8189 KB 降到 8177 KB，正好少 12 KB，与帧缓冲大小吻合

关键：必须用 `heap_caps_malloc(FRAME_BYTES, MALLOC_CAP_SPIRAM)`，不能用 `ps_malloc()`  
（后者依赖 `spiramDetected`，在 qio_opi 这套配置下恒 false，会返回 NULL）。  
新 env 首次编译会重新下载 `esp-hub75`，需同样把 `parlio_stream_dma.cpp` 改名 `.disabled`。

## 变色曲线屏保

```bash
pio run -e screensaver -t upload -d "C:/Users/Admin/Desktop/esp32_s3_64x64_led"
```

`src/screensaver.cpp`：三条不同频率/速度/相位的正弦曲线在 64×64 屏上流动，色相沿 X 轴和时间循环（HSV），叠加高斯状辉光 + 整体呼吸。帧缓冲 12288 B 放 PSRAM，`heap_caps_malloc(MALLOC_CAP_SPIRAM)`。

实测：

```
=== Chromatic Curve Screensaver ===
psram heap free=8189 KB
frame: 12288 B @ 0x3D800A0C, external=1
HUB75 ok: 64x64, E=GPIO14
fps=32.9  calc+push=20660us
```

- 帧率约 **32 fps**，单帧计算 + DMA 推送约 **21 ms**（4096 像素 × 3 曲线 × HSV 转换）
- 相位步进 `t += 0.020`，曲线完整循环约 10 秒，流动平滑
- 性能瓶颈在软件像素计算，不是 HUB75 刷新（DMA 后台跑）
- `screensaver` env 同样在首次编译时需打 PARLIO 后端补丁

## 双屏级联 + 黄色 A/B 字幕

第二块 64×64 屏通过 HUB75E 级联后，虚拟画布 128×64：

```bash
pio run -e dual_ab -t upload -d "C:/Users/Admin/Desktop/esp32_s3_64x64_led"
```

`src/dual_ab.cpp`：屏保曲线照常流动（频率翻倍适配 128 宽，波长不变），第一屏居中 40×40 黄色 **A**、第二屏居中 40×40 黄色 **B**。字形用线段距离场几何生成（黄 RGB255,255,0 + 黑描边），不依赖字库。

关键配置：

```cpp
cfg.panel_width = 64;
cfg.panel_height = 64;
cfg.layout_cols = 2;   // 两块横向级联
cfg.layout_rows = 1;
cfg.layout = Hub75PanelLayout::HORIZONTAL;
```

实测：

```
frame: 24576 B @ 0x3D800A0C, external=1
glyphs A/B built (40x40)
HUB75 ok: 128x64 (2x 64x64 panels)
fps=19.8  calc+push=41384us
```

- 帧缓冲 24576 B（128×64×3），比单屏翻倍
- 帧率约 **20 fps**，单帧计算 + 推送约 41 ms（8192 像素 × 3 曲线 × HSV）
- A/B 字形经本地渲染预览自检，笔画清晰无断开
- 双屏供电电流翻倍，5V 电源建议 15A 以上

## 双屏魔方模拟（相邻两面）

两块 64×64 作为魔方相邻两面：第一屏 = 前面 F，第二屏 = 右面 R。后台维护真实 3×3×3 魔方状态，每 500 ms 随机转一层。

```bash
pio run -e cube_twins -t upload -d "C:/Users/Admin/Desktop/esp32_s3_64x64_led"
```

`src/cube_twins.cpp` 要点：

- **状态模型**：54 个贴纸，每个记录所属小块坐标 (x,y,z ∈ -1/0/1) 和朝向法线。旋转 = 整层贴纸做刚体 90° 旋转，天然保证魔方物理合法。
- **走法**：只转外层（layer = -1 或 +1），3 轴 × 2 层 × 2 方向 = **12 种**。中心块（坐标 0）永不参与旋转，位置固定。
- **初始打乱**：开机先随机走 20 步（瞬间完成，无动画）。
- **连续过渡**：每步 500 ms 周期内，前 350 ms 用 smoothstep 缓动做插值动画。动画期间贴纸按当前旋转角做 3D 旋转（`rotVecF` 任意角）后投影到可见面，位置连续移动；350 ms 到点后用整数 90° 旋转（`rotVec90`）提交到状态。两条路径终态一致，无跳变。
- **渲染方式**：逐贴纸投影（不再用固定 facelet 查表），动画中贴纸可跨共享棱从一面平滑移到另一面。格子 20px + 1px 黑缝。
- **可见面映射**：前面 F（Z=+1）和右面 R（X=+1）共享 x=1,z=1 竖棱；右面 col 从前往后对应 z=1→-1。

实测：

```
=== Cube twins: outer-layer only, animated ===
cube init valid=1
scrambled 20 outer moves
HUB75 ok: 128x64
moves=10 (+10/5s)  fps=40.2  valid=1
moves=20 (+10/5s)  fps=40.0  valid=1
```

- 每 5 秒 10 步，符合 0.5 s/步；插值动画期间渲染 **40 fps**
- `valid=1`：每色恒为 9 个贴纸，状态持续合法
- 中心块固定：Python 复现验证动画前后前面中心=绿(2)、右面中心=红(4)，位置不变
- 动画中间帧（25%/50%/75%）经渲染自检，色块连续移动、无缺块或重叠异常
- 模型另用 Python 独立验证 1000 次随机旋转（`cube_verify.py`），每色计数始终 [9,9,9,9,9,9]

## 双屏魔方 + BLE 手动控制（当前烧录版本）

在魔方模型基础上加 BLE，**停止自动随机旋转**，改由 Windows 上位机六个按键手动控制。

```bash
pio run -e cube_ble -t upload -d "C:/Users/Admin/Desktop/esp32_s3_64x64_led"
```

`src/cube_ble.cpp` 要点：

- **BLE**：Nordic UART Service，设备名 `CubeTwin-S3`
  - Service `6e400001-b5a3-f393-e0a9-e50e24dcca9e`
  - RX `6e400002-b5a3-f393-e0a9-e50e24dcca9e`（write，PC → ESP32）
  - TX `6e400003-b5a3-f393-e0a9-e50e24dcca9e`（notify，ESP32 → PC）
- **六面指令**：`U` 上 / `D` 下 / `L` 左 / `R` 右 / `F` 前 / `B` 后，单字节 ASCII，大小写均可。方向按标准魔方记法（从该面外侧正对看顺时针 90°）：+ 面用 `dir=-1`，负面用 `dir=+1`。
- **其他指令**：`A` 开关连续随机演示、`X` 瞬时打乱 20 步、`0` 瞬间复原、`?` 查询状态、`S` 请求 FACES、`V<0..255>` 设亮度 / `V` 查亮度
- **无自动旋转**：loop 里不再有随机走法；开机仍先打乱 20 步，之后完全等指令
- **指令队列**：16 条 FIFO，连按不丢指令；动画空闲时逐条启动，每步 350 ms smoothstep 连续过渡；`X`/`0` 会清空队列
- **回执**：`RUN:<key>` / `RESET` / `SCRAMBLE:20` / `AUTO:ON|OFF` / `BRIGHT:<0..255>` / `STATE:<valid>,<moves>,<busy>` / `FULL`
- **连续随机演示**：`A` 切换；空闲时每 530ms 随机转一层（350ms 动画 + 180ms 间隔）；按方向键或 `0`/`X` 自动退出演示

实测：

```
=== Cube twins: BLE manual control ===
frame: 24576 B @ 0x3D800A0C, external=1
cube init valid=1
scrambled 20 outer moves
HUB75 ok: 128x64
BLE adv: CubeTwin-S3
--- waiting for BLE commands ---
```

- 编译：Flash **945,209 B / 6,553,600 B（14.4%）**，RAM **44,996 B / 327,680 B（13.7%）**（BLE 协议栈开销）
- Windows 侧扫描：`CubeTwin-S3 @ CC:BA:97:04:CF:81`（BLE 地址比 esptool 公共 MAC 末位 +1）
- 六条指令闭环：发送 `U/D/L/R/F/B` → 逐条收到 `RUN:U/D/L/R/F/B`
- 状态查询：`STATE:1,6,0`（合法、6 步、空闲）；`RESET` 生效

## Windows 上位机

目录：`C:/Users/Admin/Desktop/魔方蓝牙控制/`

| 文件 | 说明 |
|---|---|
| `CubeController.exe` | 双击运行，自动打开无地址栏独立窗口 |
| `cube_controller.py` | 源码（Python 3.13 + bleak） |
| `ui.html` | 界面（深色主题、六按键、连接状态、实时日志） |

- 六个按钮对应 `U/D/L/R/F/B`，也支持键盘按键；另有打乱、恢复、状态查询、退出
- 打乱/恢复区显示步数与计时：打乱后自动开始计时，每执行一步计数 +1，恢复后归零
- 3D 模拟区斜上可见三面，左右/上下滑动条调整视角，贴纸状态随 BLE 实时同步
- 亮度滑块 0~100% 映射到固件 0~255，拖动即写屏，连接时自动回读当前亮度
- 连接状态灯 + 设备 BLE notify 实时日志（SSE 推送）
- 后台本地 HTTP 服务（127.0.0.1:8765，占用则自动递增端口），BLE 连接跑在独立 asyncio 线程
- 连接时显式 `get_services()`，避免紧接着 write 触发 `service discovery has not been performed yet` 静默失败
- 不用 pywebview：本机 WebView2 与 winforms 两个后端实测均白屏，改用系统浏览器 `--app` 模式，渲染可靠

命令行闭环测试：`python cube_controller.py --test`

## 改引脚

只改 `src/main.cpp` 顶部的 `PIN_*` 宏，重新编译烧录。
