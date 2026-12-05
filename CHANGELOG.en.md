**English** | [简体中文](CHANGELOG.md)

# Changelog

Notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This page is the English changelog. [RELEASE_V1.0.en.md](RELEASE_V1.0.en.md) currently records the same V1.0 text. Behavior below matches the source tree; credentials and preset peer addresses are not repeated here. See [README.md](README.md) for build steps and pinout.

## [V1.0] - 2025-12-14

### Added

- ESP32-C6 firmware for a 1.47-inch ST7789T LCD on SPI2 (172×320, 16-bit color, PWM backlight on GPIO 22)
- LVGL 8.3 display port and a status screen (Wi-Fi status, SSID, IP, and four UDP lines D1–D4)
- One WS2812-style LED on GPIO 8, RMT `led_strip` driver, 192-step color cycle every 20 ms
- Wi-Fi station: scan, WPA2-PSK join, save to NVS, reconnect every 5 seconds
- UDP host on port 4000: broadcast a decimal counter to `255.255.255.255`, print and display received datagrams
- ESP-IDF project defaults: 4 MB flash, `partitions.csv`, vendored LVGL 8.3.11 and led_strip 2.5.5

### Details

#### LCD

- Custom ST7789T panel driver in `main/LCD_Driver/Vernon_ST7789T`
- SPI2 at 12 MHz, mode 0, 16-bit BGR, X offset 34, X mirror
- Backlight helper `BK_Light()` (0–100). `app_main` leaves the argument at 50
- Bitmap flush into LVGL. The port keeps two internal-RAM draw buffers of 172×20 pixels and a 2 ms tick

#### LVGL screen

- `Lvgl_Example1()` is the screen `app_main` starts
- Labels that set a font use Montserrat 16
- Wi-Fi labels refresh every 2 seconds. UDP labels refresh every 100 ms
- LVGL demo sources are enabled in `sdkconfig`. The `lv_demo_*()` calls in `app_main` are commented out

#### RGB LED

- `max_leds` is 1. The demo task is pinned to core 0 at priority 4
- `Set_RGB()` writes that pixel. The demo multiplies each table channel by 3

#### Wi-Fi and UDP

- Station only. If NVS namespace `wifi_config` is empty, `WIFI_Init()` uses the SSID and password set in `main/Wireless/Wireless.c`. Replace them with your own. A successful join is stored and reused
- Authentication threshold in `wifi_connect()` is WPA2-PSK
- UDP binds port 4000 after the station receives an IP. The running demo broadcasts; it does not call `udp_add_target_ip()` (that list holds two entries)
- The send task tries each counter value up to 3 times, with 100 ms between failed attempts, then waits 100 ms before the next value. A comment in `udp_send_task` describes a three-second interval
- D1–D4 follow four preset source addresses in `main/LVGL_UI/LVGL_Example.c`. A line shows `on` when a broadcast and a matching receive both happened within 2 seconds

### Known issues

- Wi-Fi credentials and the four peer addresses are compiled into the sources above. Supply your own; do not publish the passwords
- The RGB demo task runs every 20 ms
- The ST7789T init sequence may need changes on a different panel
- `sdkconfig.defaults` requests SPIRAM. The committed ESP32-C6 `sdkconfig` does not enable it, and the LVGL buffers are internal RAM
- The FAT partition `flash_test` is in `partitions.csv` and is not mounted by the application
