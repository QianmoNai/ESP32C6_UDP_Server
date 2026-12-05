[English](CHANGELOG.en.md) | **简体中文**

# 更新日志

所有重要的项目变更都会记录在这个文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)，
版本遵循 [语义化版本](https://semver.org/spec/v2.0.0.html) 规范。

本页是中文更新日志。[RELEASE_V1.0.md](RELEASE_V1.0.md) 目前记录同一份 V1.0 文字。下面的行为与源码一致；凭据和预设对端地址不在这里重复。构建步骤和引脚见 [README.zh-CN.md](README.zh-CN.md)。

## [V1.0] - 2025-12-14

### 新增

- 基于 ESP32-C6 的 1.47 英寸 ST7789T LCD 固件：SPI2，172×320，16 位色，GPIO 22 PWM 背光
- LVGL 8.3 显示移植，以及状态界面（Wi-Fi 状态、SSID、IP，以及四行 UDP 信息 D1–D4）
- GPIO 8 上一颗 WS2812 风格 LED，RMT `led_strip` 驱动，192 级色环，每 20 ms 一步
- Wi-Fi 站点：扫描、WPA2-PSK 连接、写入 NVS、每 5 秒重连
- UDP 主机，端口 4000：向 `255.255.255.255` 广播十进制计数，串口打印并在屏幕上显示收到的数据报
- ESP-IDF 工程默认值：4 MB Flash、`partitions.csv`，仓库内带 LVGL 8.3.11 与 led_strip 2.5.5

### 功能详情

#### LCD 显示

- 自定义 ST7789T 面板驱动在 `main/LCD_Driver/Vernon_ST7789T`
- SPI2，12 MHz，模式 0，16 位 BGR，X 偏移 34，X 镜像
- 背光函数 `BK_Light()`（0–100）。`app_main` 把参数留在 50
- 以位图方式刷到 LVGL。移植层使用两块内部 RAM 绘图缓冲，大小为 172×20 像素，tick 为 2 ms

#### LVGL 界面

- `app_main` 启动的画面是 `Lvgl_Example1()`
- 设置了字体的标签使用 Montserrat 16
- Wi-Fi 标签每 2 秒刷新。UDP 标签每 100 ms 刷新
- `sdkconfig` 启用了 LVGL 演示源码。`app_main` 里的 `lv_demo_*()` 调用处于注释状态

#### RGB LED

- `max_leds` 为 1。演示任务优先级 4，固定在 core 0
- `Set_RGB()` 写这一颗像素。演示把颜色表的每个通道乘以 3

#### Wi-Fi 与 UDP

- 仅站点模式。NVS 命名空间 `wifi_config` 为空时，`WIFI_Init()` 使用 `main/Wireless/Wireless.c` 里设置的 SSID 和密码。请换成你自己的网络。连接成功后会保存并在下次复用
- `wifi_connect()` 的认证阈值是 WPA2-PSK
- 站点获得 IP 后 UDP 绑定端口 4000。正在运行的演示走广播，没有调用 `udp_add_target_ip()`（该列表容量为 2）
- 发送任务对每个计数值最多尝试 3 次，失败间隔 100 ms，然后等待 100 ms 再发下一个值。`udp_send_task` 里的注释写的是三秒一次
- D1–D4 对应 `main/LVGL_UI/LVGL_Example.c` 里的四个预设源地址。最近 2 秒内既广播过、又收到匹配数据报时，该行显示 `on`

### 已知问题

- Wi-Fi 凭据和四个对端地址编译在上述源文件里。请自行填入，不要公开发布密码
- RGB 演示任务每 20 ms 运行一次
- 换一块面板时，ST7789T 初始化序列可能需要调整
- `sdkconfig.defaults` 请求了 SPIRAM。已提交的 ESP32-C6 `sdkconfig` 没有启用它，LVGL 缓冲在内部 RAM
- FAT 分区 `flash_test` 写在 `partitions.csv` 里，应用程序没有挂载它
