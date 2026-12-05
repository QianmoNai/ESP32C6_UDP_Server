[English](README.md) | **简体中文**

# ESP32-C6 LCD 1.47 英寸显示屏测试项目（作为 UDP 通信的主机）

本项目是基于 ESP32-C6 的 1.47 英寸 LCD（ST7789T）测试固件，集成 LVGL 显示、一颗 RGB LED，以及作为局域网 UDP 主机的 Wi-Fi 站点。

[English](README.md) 是 GitHub 默认展示的项目说明。本文件是完整的中文说明。

## 版本信息

当前版本：V1.0（[查看详细发布说明](RELEASE_V1.0.md)）

## 项目概述

上电后固件启动 Wi-Fi、单颗可寻址 LED 的色环任务、LCD，以及一块状态界面。站点获得 IP 后打开 UDP 套接字，广播一个测试计数，并把来自预设对端地址的数据送到屏幕上。

实际运行的界面是 `main/LVGL_UI/LVGL_Example.c` 里的 `Lvgl_Example1()`：Wi-Fi 状态、SSID、IP，以及 D1–D4 四行。`app_main` 里的 LVGL 演示入口（`lv_demo_widgets`、按键编码器、benchmark、stress、music）会随工程编译，调用本身处于注释状态。

## 主要功能

| 部分 | 当前固件实际做的事 |
| --- | --- |
| LCD | ST7789T，SPI2，172×320，16 位色，PWM 背光 |
| LVGL | LVGL 8.3 移植和上面的状态界面。绘图缓冲放在内部 RAM |
| RGB LED | GPIO 8 上一颗 LED，用 RMT 的 `led_strip` 驱动，色环演示 |
| Wi-Fi | 站点模式、扫描、WPA2-PSK 连接、NVS 保存、重连定时器 |
| UDP | 端口 4000。广播十进制计数，并接收数据报 |

## 硬件

CMake 工程名：`ESP32-C6-LCD-1.47-Test`。已提交的 `sdkconfig` 目标为 `esp32c6`，Flash 为 4 MB。分区表：`partitions.csv`。

| 信号 | GPIO | 说明 |
| --- | --- | --- |
| LCD SCLK | 7 | SPI2 |
| LCD MOSI | 6 | SPI2 |
| LCD MISO | 5 | SPI2 |
| LCD CS | 14 | |
| LCD DC | 15 | |
| LCD RST | 21 | |
| 背光 | 22 | LEDC PWM，5 kHz，13 位。`BK_Light()` 参数为 0–100 |
| RGB LED | 8 | 一颗 LED，RMT 10 MHz |

SPI 像素时钟 12 MHz，SPI 模式 0。面板为 16 位 BGR。可见区域 X 方向偏移 34（`main/LCD_Driver/ST7789.h` 中的 `Offset_X`）。`LCD_Init()` 打开 X 镜像。`LCD_Init()` 把背光参数设为 75，随后 `app_main` 设为 50，运行中保持 50。

`partitions.csv` 定义：NVS 位于 `0x9000`（24 KB），factory 应用 2 MB 位于 `0x10000`，名为 `flash_test` 的 FAT 分区 528 KB。应用程序源码没有挂载 `flash_test`。

`sdkconfig.defaults` 写了 80 MHz 八线 SPIRAM。已提交的 ESP32-C6 `sdkconfig` 没有设置 `CONFIG_SPIRAM`。`main/LVGL_Driver/LVGL_Driver.c` 里的 LVGL 缓冲是内部 RAM 静态数组，SPIRAM 分配那几行是注释。

## Wi-Fi

站点先扫描再连接。凭据在工程里配置，需要由使用者自己填入。本文不抄录这些值。

- NVS 里还没有已保存的网络时，`main/Wireless/Wireless.c` 的 `WIFI_Init()` 使用该函数里写好的默认 SSID 和密码。构建或烧录前，把这两个字符串换成你自己的网络。
- 连接成功后，SSID 和密码写入 NVS 命名空间 `wifi_config`。下次启动调用 `wifi_auto_connect()`，使用这条记录。
- `wifi_config_clear()` 清除已保存的记录。
- `wifi_connect()` 把认证阈值设为 WPA2-PSK，最多等待 10 秒。
- 自动重连默认打开。断开后，LVGL 定时器每 5 秒从 NVS 重新加载并重试，最多 255 次。
- 串口日志会打印正在连接的 SSID。状态屏每 2 秒刷新状态、SSID 和 IP。

## UDP 主机

`udp_comm_init()` 在 Wi-Fi 获得 IP 的事件里调用。它在 `INADDR_ANY` 上绑定 `UDP_PORT`（**4000**），并打开广播。

`main/main.c` 里的发送任务等到 Wi-Fi 和 UDP 就绪后，把十进制计数的文本广播到 `255.255.255.255:4000`。每个计数值最多尝试 3 次，失败后相隔 100 ms 再试。然后任务再等待 **100 ms**（`vTaskDelay`）才发送下一个计数值。该函数里的注释写的是三秒一次；源码里的延时是 100 ms。

接收任务把每个数据报打到串口，并交给屏幕。只有源地址与 `main/LVGL_UI/LVGL_Example.c` 中 `update_udp_status_display()` 里四个预设地址之一相符时，D1–D4 才会更新。请按你自己的局域网修改这些地址。它们属于私人配置，本文不列出。某一行在最近 2 秒内既发出过广播、又收到该预设地址的数据报时显示 `on`，否则显示 `off`，并带上该地址最后一次的载荷。

`udp_add_target_ip()` 最多保存两个明确目标（`MAX_TARGET_IPS`）。正在运行的演示没有调用它。发送任务使用 `udp_broadcast_data()`。

## 技术架构

- **LCD 驱动**（`main/LCD_Driver`）：SPI 总线、ST7789T 面板（`Vernon_ST7789T`）、背光 PWM
- **LVGL 移植**（`main/LVGL_Driver`）：16 位色，两块 172×20 像素绘图缓冲，2 ms tick。`app_main` 每 10 ms 调用 `lv_timer_handler()`
- **界面**（`main/LVGL_UI`）：状态屏。设置了字体的标签使用 Montserrat 16
- **RGB**（`main/RGB`）：`RGB_Example()` 每 20 ms 走一步，共 192 级颜色表，每个通道再乘以 3。任务优先级 4，固定在 core 0
- **无线**（`main/Wireless`）：Wi-Fi 站点与 UDP 套接字

### 技术选型

| 组件 | 本仓库记录的版本 |
| --- | --- |
| MCU | ESP32-C6 |
| GUI | LVGL 8.3.11，已随仓库提供。清单约束 `lvgl/lvgl ~8.3.0` |
| 开发框架 | ESP-IDF。`dependencies.lock` 记录 **5.4.2**、目标 `esp32c6`。`main/idf_component.yml` 接受 `idf >= 4.4` |
| LED 驱动 | `espressif/led_strip` 2.5.5，已随仓库提供。清单约束 `^2.4.1`。本工程用 RMT，一颗 LED |
| 通信 | Wi-Fi 站点 + UDP |

锁文件里的组件路径是生成那台机器上的本地路径。构建使用的是 `components/` 下的副本。

## 开发环境搭建

### 必需工具

- 能编译 `esp32c6` 的 ESP-IDF。锁文件由 5.4.2 生成。
- CMake 3.16 或更高，与根目录 `CMakeLists.txt` 一致。
- 该 ESP-IDF 自带的 Python 环境。
- ESP-IDF 工具安装器提供的 ESP32-C6 RISC-V 工具链。

`.devcontainer/` 是基于 `espressif/idf` 的 VS Code / Codespaces 容器，并装有乐鑫 ESP-IDF 扩展。其中的设置把 Python 环境命名为 `idf5.3_py3.10_env`。

### 环境配置步骤

1. 安装支持 ESP32-C6 的 ESP-IDF（本仓库锁文件对应 5.4.2）。
2. 导出环境：`. $IDF_PATH/export.sh`。
3. 克隆本仓库。
4. 选择目标芯片：

   ```bash
   idf.py set-target esp32c6
   ```

5. 可选配置：

   ```bash
   idf.py menuconfig
   ```

仓库里已经有一份 `esp32c6` 的 `sdkconfig`。需要重新生成配置时，用 `idf.py set-target esp32c6` 选择芯片。

## 项目构建与部署

在仓库根目录、并且已经导出 ESP-IDF 的终端里执行。

### 构建项目

```bash
idf.py build
```

### 本地开发（烧录并监视）

UDP 和 Wi-Fi 的跟踪信息在串口日志里。

```bash
idf.py flash monitor
```

### 指定串口烧录

```bash
idf.py -p /dev/ttyUSB0 flash
```

### 清理构建

```bash
idf.py clean
```

如果 NVS 里还没有网络，烧录前把你自己的 Wi-Fi SSID 和密码写入 `main/Wireless/Wireless.c`。见 [Wi-Fi](#wi-fi)。

## 目录结构

```text
.
├── components
│   ├── espressif__led_strip    # led_strip 2.5.5
│   └── lvgl__lvgl              # LVGL 8.3.11
├── main
│   ├── LCD_Driver              # ST7789T 与背光
│   ├── LVGL_Driver             # LVGL 显示移植
│   ├── LVGL_UI                 # 状态界面
│   ├── RGB                     # 单颗 RGB LED
│   ├── Wireless                # Wi-Fi 站点与 UDP
│   └── main.c                  # app_main
├── partitions.csv
├── sdkconfig.defaults
├── dependencies.lock
├── README.md                   # 英文说明（GitHub 默认页）
├── README.zh-CN.md             # 中文说明
├── RELEASE_V1.0.en.md          # 英文 V1.0 说明
├── RELEASE_V1.0.md             # 中文 V1.0 说明
├── CHANGELOG.en.md             # 英文更新日志
└── CHANGELOG.md                # 中文更新日志
```

## 文档

GitHub 默认打开英文说明。中文页面是完整文档。

| 主题 | English | 简体中文 |
| --- | --- | --- |
| 项目说明 | [README.md](README.md) | [README.zh-CN.md](README.zh-CN.md) |
| V1.0 说明 | [RELEASE_V1.0.en.md](RELEASE_V1.0.en.md) | [RELEASE_V1.0.md](RELEASE_V1.0.md) |
| 更新日志 | [CHANGELOG.en.md](CHANGELOG.en.md) | [CHANGELOG.md](CHANGELOG.md) |

`CHANGELOG.md` 与 `RELEASE_V1.0.md` 记录的是同一份 V1.0 说明。英文的两份文件与此对应。

## 已知问题与注意事项

1. 新板子请更换 `main/Wireless/Wireless.c` 里的 Wi-Fi SSID 和密码。NVS 里已有记录时会一直复用，直到调用 `wifi_config_clear()` 或擦除 NVS。
2. RGB 演示任务每 20 ms 唤醒一次。
3. ST7789T 初始化命令在 `main/LCD_Driver/Vernon_ST7789T/Vernon_ST7789T.c`。换一块面板时可能要改这组命令。
4. 当前是硬件测试工程。
5. `sdkconfig` 打开了 LVGL 演示源码（`CONFIG_LV_USE_DEMO_WIDGETS` 以及其他 `CONFIG_LV_USE_DEMO_*`）。`app_main` 启动的画面是状态界面。
6. UDP 发送函数的注释和 100 ms 延时不一致。实际运行的是这段延时。

## 安全提醒

- UDP 载荷是明文，这个套接字上没有 TLS。
- 固件不对 UDP 对端做身份验证。
- 请在你信任的局域网里使用。
- 不要把真实的 Wi-Fi 密码放进对外发布的源码副本。本页不重复仓库里现有的凭据，也不列出预设的对端地址。

## 许可证

仓库根目录没有项目级 `LICENSE` 文件。请分别遵循各组件的许可证：

- ESP-IDF：Apache License 2.0
- LVGL：MIT License（`components/lvgl__lvgl/LICENCE.txt`）
- LED Strip：Apache License 2.0（`components/espressif__led_strip/LICENSE`）

---

[English](README.md) · [V1.0 发布说明](RELEASE_V1.0.md)
