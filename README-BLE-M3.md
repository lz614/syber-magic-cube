# BLE-M3 蓝牙遥控器 → ESP32-S3 连接与状态监视

> 把 BLE-M3（四向 D-pad + 圆按钮，共 6 键）通过 BLE HID 接到 ESP32-S3，
> ESP32 解析按键后经串口输出到 PC，PC 端网页实时显示 6 键按下/松开状态。
>
> 本文档记录**连接方法、通信协议、状态机、实测键值表和踩过的坑**，供其他程序复现。

---

## 1. 系统结论（先看这个）

| 项 | 值 |
|---|---|
| 遥控器 | BLE-M3，标准 **BLE HID**（不是经典蓝牙），设备名 `BLE-M3` |
| 遥控 MAC | `80:ac:c8:15:3c:9c`（随机静态地址，信号 -51~-60 dBm） |
| ESP32 板 | ESP32-S3（QFN56 rev0.2），USB-SERIAL CH340 在 **COM6**，Flash 16MB |
| 芯片兼容 | S3/C3/C6 可用（只有 BLE）；原版 ESP32 双模也可；S2/P4 无蓝牙不行 |
| BLE 库 | NimBLE-Arduino **2.x**（实测 2.6.0，API 是 2.3.x+ 形态） |
| HID Service | `0x1812`，Report `0x2A4D`，电池 `0x180F`/`0x2A19` |
| Report 格式 | **3 字节自定义码**（不是标准 8 字节键盘 report） |
| 连接触发 | **手动**：网页点「连接」发 `CONNECT:<MAC>`；上电不自动连 |
| 断线重连 | 连过一次后，`loop()` 自动重连上次地址（3 秒窗口） |

---

## 2. 目录与文件

| 文件 | 作用 |
|---|---|
| `ble-m3-fw/platformio.ini` | PlatformIO 工程，环境 `esp32s3`，flash 16MB |
| `ble-m3-fw/src/main.cpp` | 固件：命令驱动 + BLE 扫描/连接/订阅 + 按键解析（v1.2） |
| `serial_bridge.py` | 本地串口桥接：列口/开关/发命令 + SSE 推数据，监听 8791 |
| `ble-m3-monitor.html` | PC 网页 UI：串口下拉选口 + 蓝牙搜索窗 + 6 键状态 |

编译/烧录：

```
cd ble-m3-fw
pio run -e esp32s3              # 编译
pio run -e esp32s3 -t upload    # 烧录到 COM6
```

运行 UI：

```
python serial_bridge.py
# 浏览器打开 http://127.0.0.1:8791/
```

---

## 3. 三段链路与状态机

```
[PC 网页] ──USB串口(115200)── [ESP32-S3] ──BLE HID── [BLE-M3 遥控器]
```

### 3.1 串口连接状态（PC ↔ ESP32）

- 网页打开串口下拉选 COM6 → 点连接 → 桥接 `POST /api/open`，立即点亮链路。
- 网页主动发 `PING` → 固件回 `PONG:ESP32S3;BLE-MON;1.2` → 显示"在线"。
- 掉电/拔线 → 桥接 `connected:false`，链路熄灭。

### 3.2 蓝牙连接状态（ESP32 ↔ BLE-M3）

固件内部状态由网页解析 `C:` / `A:` 行驱动：

| 状态 | 触发 | 串口行 | UI 显示 |
|---|---|---|---|
| 未连接 | 上电 / DISCONNECT | `C:0` | 未连接 |
| 扫描中 | SCAN/SCANA | `SCAN:START` | 扫描中… |
| 找到设备 | 扫描回调命中 | `DEV:MAC\|名称\|RSSI` | 出现在设备列表 |
| 连接中 | CONNECT | `C:C` | 连接中… |
| 已连接 | 订阅完成 | `C:1` + `READY` + `A:MAC` | 已连接 · MAC |
| 断线重连中 | 连接掉线 | `C:0` + `断线，重连中...` | 未连接 → 恢复 |

重连逻辑（`loop()` L275-292）：连过一次后（`pClient && g_lastAddr`），每轮检测
`!isConnected()` 就尝试重连 `g_lastAddrObj`，3 秒窗口、200ms 间隔。成功则重新
`subscribeAll()` 并发 `C:1`；失败则清空 `g_lastAddr`，提示重新 SCAN。

**注意**：`connect()` 是同步阻塞的。BLE-M3 不需要配对，正常；若换用需要
Pairing 的设备，同步 connect 会卡死主循环——那种场景需要改异步连接
（`NimBLEClient` 有 `asyncConnect` 参数）。

---

## 4. 通信协议

### 4.1 PC → ESP32 串口命令（换行 `\n` 结束）

| 命令 | 作用 |
|---|---|
| `PING` | 握手，回 `PONG` |
| `SCAN` | 被动扫描（不主动发 SCAN_REQ，很多设备的名字拿不到） |
| `SCANA` | **主动扫描**（推荐，能拿到 scan response 里的完整设备名，含 BLE-M3） |
| `CONNECT:<MAC>` | 连接指定地址，成功回 `C:1` + `READY` |
| `DISCONNECT` | 断开当前连接 |
| `STATUS` | 回 `STATUS:BLE_ON/OFF;INIT=1;MAC` |
| `RESET` | 清按键状态、发 `S:000000`（固定键值表不变） |

### 4.2 ESP32 → PC 串口行（机器可读，UI 解析）

| 行格式 | 含义 |
|---|---|
| `PONG:ESP32S3;BLE-MON;1.2` | 固件身份 + 版本，握手应答 |
| `READY` | 就绪 |
| `C:C` / `C:1` / `C:0` | 蓝牙状态：连接中 / 已连接 / 断开（v1.2 固件只发这三种） |
| `A:<MAC>` | 已连接遥控器 MAC |
| `DEV:<MAC>\|<名称>\|<RSSI>` | 扫描到的设备（名称内 `\|` 已替换为空格） |
| `SCAN:START` / `SCAN:RAW:n` / `SCAN:DONE:n` | 扫描开始 / 原始广播包数 / 去重后设备数 |
| `KEY:1=00D200,...` | 固定键值表（连接就绪时发一次） |
| `K:<n>:DOWN` / `K:<n>:UP` | 第 n 键按下/松开（状态变化时） |
| `S:<6位01串>` | 6 键实时状态，1=按下。如 `S:100000` |
| `B:<0-100>` | 电量百分比 |
| `[学习] / 状态> / RAW len=` | 人可读行，只记日志不参与解析 |

### 4.3 桥接 HTTP API（`serial_bridge.py`，端口 8791）

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/` | 托管 `ble-m3-monitor.html` |
| GET | `/api/ports` | 列出串口 `[{device,desc,vid,pid}]` |
| GET | `/api/status` | `{connected, port}` |
| GET | `/api/stream` | SSE，逐行推串口数据（`data: <line>\n\n`） |
| POST | `/api/open` `{port}` | 打开串口（DTR/RTS=False，避免复位 S3） |
| POST | `/api/close` | 关闭串口 |
| POST | `/api/cmd` `{cmd}` | 发送命令 |

---

## 5. 实测键值表（关键）

BLE-M3 上报的是**3 字节自定义 report**，固件把完整 hex 串与固定表比对：
匹配到 = 置键状态；不匹配（待机杂码）= 忽略，不改变状态。

| 键 | 按下 report | 松开 report |
|---|---|---|
| K1 | `00D200` | `00FA00` |
| K2 | `00000F` | `000005` |
| K3 | `0000F0` | `0000FA` |
| K4 | `003200` | `002800` |
| K5 | `41400B` | `000000` |
| K6 | `0100` / `0200`（2 字节）或 `010000`（3 字节） | `0000` / `000000` |

**按键 → 魔方转动**（v2.2 新增，按一次键入队一步 90°）：

| 键 | 面 | 指令 | 轴/层/方向 |
|---|---|---|---|
| K1 | 上 | `U` | axis1 layer+1 dir-1 |
| K2 | 左 | `L` | axis0 layer-1 dir+1 |
| K3 | 右 | `R` | axis0 layer+1 dir-1 |
| K4 | 下 | `D` | axis1 layer-1 dir+1 |
| K5 | 前 | `F` | axis2 layer+1 dir-1 |
| K6 | 后 | `B` | axis2 layer-1 dir+1 |

按下即入队一次转动，与串口方向指令共用动画队列；会自动退出自动演示/还原。

**公共/心跳码**（必须忽略，否则方块乱闪）：
`011880` / `001080` / `3C4007`；来自心跳句柄 `0x002C` 的 `000000` 也要忽略。

> 2026-12-17 实抓补充：`010000` 是 K6 按下码，但按 K1–K5 时也会紧跟一帧；
> 固件/界面在其它键按下后 350ms 内忽略它，解决“按 K5 时 K6 也闪”的串扰。
> K5 松开以 `000000` 为准，旧表里的 `010000` 属于误记。

> 这套表来自实测抓码：6 键各按 2 遍，每键按下 report 连发 3 次 + 松开 1 次，
> 两组完全一致。建表后待机 4 秒实测 `S:` 误触发 **0 条**。

---

## 6. 连接流程（其他程序复现步骤）

1. **编译烧录**固件到 ESP32-S3（COM6），确认 `pio run` SUCCESS。
2. **启动桥接** `python serial_bridge.py`，浏览器开 `http://127.0.0.1:8791/`。
3. **连串口**：下拉选 COM6 → 点连接 → 发 `PING` 收到 `PONG` = ESP32 在线。
4. **唤醒遥控器**：按一下 BLE-M3 任意键（休眠时不广播）。
5. **搜索**：点「搜索蓝牙设备」→ 网页发 `SCANA`（主动扫描）→ 收 `DEV:` 列表。
   - 实测主动扫描：49 台总数 / 8 台具名 / BLE-M3 出现（-51dBm）；
   - 被动扫描：47 台 / 仅 3 台具名 / **没有** BLE-M3（名字只在 scan response 里）。
6. **连接**：点 BLE-M3 行的「连接」→ 发 `CONNECT:80:ac:c8:15:3c:9c`。
   - 固件：扫到的地址用缓存的 `NimBLEAddress` 对象（含正确 public/random type）；
     没扫到则用 `BLE_ADDR_RANDOM` 重建兜底。
7. **订阅**：`discoverAttributes()` → 遍历所有服务的特征，对 `canNotify()` 的
   订阅 `onKeyNotify`；电池 `0x2A19` 用独立回调 `onBatteryNotify`（避免电量值
   混进按键）。成功回 `SUB:SUMMARY ok=8 fail=0`、`C:1`、`READY`。
8. **按键**：直接按 6 键，网页方块实时亮灭，收到 `K:n:DOWN/UP` + `S:xxxxxx`。

---

## 7. 踩过的坑（复现时避开）

| 坑 | 现象 | 根因 / 修法 |
|---|---|---|
| 扫描 0 台 | `SCAN:DONE:0` 反复出现 | `NimBLEScan::start(6,...)` 的 **duration 单位是毫秒**，6ms 什么都扫不到。改 `6000`。 |
| 假 0 诊断 | start 后立即读 RAW 恒为 0 | start 是**非阻塞**的，统计要移到 `onScanEnd` 回调里读。 |
| 老 API 编译失败 | `NimBLEService`/`subscribe(true,cb对象)` 报错 | 实际装的是 NimBLE 2.6（新 API）：用 `NimBLERemoteService`、notify 回调是函数指针、`setScanCallbacks`。 |
| 连上但没按键 | `SUB:SUMMARY ok=0 fail=0` | 连接后没调 `discoverAttributes()`，`getServices()` 返回**空缓存**。补上后 `ok=8`。 |
| 页面乱亮 | 待机就触发按键 | 自动学习把待机杂码学成键。改固定 report 表，杂码直接忽略。 |
| 设备没名字 | 多数显示 `(未命名)`，BLE-M3 要扫多次才出现 | 第一包常无名字，原去重逻辑直接丢弃后续带名字的 scan response。改为：重复地址时若旧名字为空则用新包补名，并对已知 MAC `80:ac:c8:15:3c:9c` 强制别名 `BLE-M3`。 |
| 读不到串口 | pyserial 打开后 0 行 | DTR 电平拉住 S3 的 EN 脚复位。必须 `setDTR(False); setRTS(False)`。 |
| 端口 8765 冲突 | 请求串到旧服务，一直 404 | 8765 被 `CubeController.exe` 占用，改用 **8791**。 |
| Web Serial 不可用 | 连接弹窗失败、列不出串口 | 预览面板出不来原生弹窗、网页无权枚举串口。改本地桥接 REST+SSE。 |
| 地址连接失败 | 字符串重建 `NimBLEAddress` 猜错 type | 扫描时缓存完整 `NimBLEAddress` 对象（含 type），连接时按 MAC 取回。 |

---

## 8. 硬件/环境前提

- 编译：PlatformIO，platform `espressif32 6.13.0`，库 `NimBLE-Arduino 2.6.0`，
  板卡 `esp32-s3-devkitc-1`，flash 16MB（8MB 会 OOM 或分区不匹配）。
- 串口：COM6 = CH340（VID 1A86 / PID 7523），115200。
- 端口：桥接用 8791（**不要**用 8765，被 CubeController 占用）。
- 通电顺序：先烧录 → 起桥接 → 开网页 → 连串口 → 唤醒遥控器 → 搜索 → 连接。

---

*文档对应固件版本 v1.2（`FW_VERSION`）。键值表由实测抓码得出，换遥控器需重新抓码建表。*
