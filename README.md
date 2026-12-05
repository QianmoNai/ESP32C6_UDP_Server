**English** | [简体中文](README.zh-CN.md)

# ESP32-C6 1.47-inch LCD test (UDP host)

ESP32-C6 test firmware for a 1.47-inch ST7789T LCD. It brings up LVGL, a single RGB LED, and a Wi-Fi station that acts as a UDP host on the local network.

Current version: V1.0 ([release notes](RELEASE_V1.0.en.md))

## What it does

On boot the firmware starts Wi-Fi, a color-cycle task for one addressable LED, the LCD, and a status screen. After the station has an IP address it opens a UDP socket, broadcasts a test counter, and shows payloads that arrive from preset peer addresses.

The screen that actually runs is `Lvgl_Example1()` in `main/LVGL_UI/LVGL_Example.c`: Wi-Fi status, SSID, IP address, and four lines labeled D1–D4. LVGL demo entry points in `app_main` (`lv_demo_widgets`, keypad, benchmark, stress, music) are compiled with the project and left commented out.

## Features in this tree

| Area | What the firmware does |
| --- | --- |
| LCD | ST7789T over SPI2, 172×320, 16-bit color, PWM backlight |
| LVGL | LVGL 8.3 port and the status screen above. Draw buffers sit in internal RAM |
| RGB LED | One LED on GPIO 8, driven by the RMT `led_strip` driver, color-cycle demo |
| Wi-Fi | Station mode, scan, WPA2-PSK join, NVS save, reconnect timer |
| UDP | Port 4000. Broadcasts a decimal counter and receives datagrams |

## Hardware

CMake project name: `ESP32-C6-LCD-1.47-Test`. Chip target in the committed `sdkconfig`: `esp32c6`. Flash size in that file: 4 MB. Custom partition table: `partitions.csv`.

| Signal | GPIO | Notes |
| --- | --- | --- |
| LCD SCLK | 7 | SPI2 |
| LCD MOSI | 6 | SPI2 |
| LCD MISO | 5 | SPI2 |
| LCD CS | 14 | |
| LCD DC | 15 | |
| LCD RST | 21 | |
| Backlight | 22 | LEDC PWM, 5 kHz, 13-bit. `BK_Light()` takes 0–100 |
| RGB LED | 8 | One LED, RMT at 10 MHz |

SPI pixel clock is 12 MHz, SPI mode 0. The panel is 16-bit BGR. The visible origin is shifted by X offset 34 (`Offset_X` in `main/LCD_Driver/ST7789.h`). `LCD_Init()` mirrors the panel on X. `LCD_Init()` sets the backlight argument to 75, then `app_main` sets it to 50, which is the value left running.

`partitions.csv` defines NVS at `0x9000` (24 KB), a factory app of 2 MB at `0x10000`, and a FAT partition named `flash_test` (528 KB). The application sources do not mount `flash_test`.

`sdkconfig.defaults` lists octal SPIRAM at 80 MHz. The committed `sdkconfig` for ESP32-C6 does not set `CONFIG_SPIRAM`. LVGL buffers in `main/LVGL_Driver/LVGL_Driver.c` are static internal-RAM arrays; the SPIRAM allocation lines there are comments.

## Wi-Fi

The station scans, then joins. Credentials are configured in the project and must be supplied by you. They are not copied into this document.

- When NVS has no saved network, `WIFI_Init()` in `main/Wireless/Wireless.c` uses the default SSID and password written in that function. Replace those strings with your own network before you build or flash.
- A successful join stores the SSID and password in the NVS namespace `wifi_config`. The next boot calls `wifi_auto_connect()` and uses that record.
- `wifi_config_clear()` erases the saved record.
- `wifi_connect()` sets the authentication threshold to WPA2-PSK and waits up to 10 seconds.
- Auto-reconnect is enabled. After a disconnect, an LVGL timer retries every 5 seconds by reloading NVS, up to 255 attempts.
- The serial log prints the SSID it is joining. The status screen refreshes status, SSID, and IP every 2 seconds.

## UDP host

`udp_comm_init()` runs from the Wi-Fi “got IP” handler. It binds `UDP_PORT` (**4000**) on `INADDR_ANY`, with broadcast enabled.

The send task in `main/main.c` waits until Wi-Fi and UDP are up, then broadcasts a decimal counter as a text payload to `255.255.255.255:4000`. Each value is tried up to 3 times, with 100 ms between failed attempts. The task then waits **100 ms** (`vTaskDelay`) before the next value. A comment in that function describes a three-second interval; the delay in the source is 100 ms.

The receive task prints each datagram on the serial console and passes it to the screen. D1–D4 update only when the source address matches one of the four preset addresses in `update_udp_status_display()` in `main/LVGL_UI/LVGL_Example.c`. Change those addresses for your own LAN. They are private configuration and are omitted here. A line shows `on` when a broadcast was sent and a datagram from that preset address arrived within the last 2 seconds; otherwise it shows `off`, plus the last payload from that address.

`udp_add_target_ip()` can store up to two explicit destinations (`MAX_TARGET_IPS`). The running demo does not call it. The send task uses `udp_broadcast_data()`.

## Software layout

- **LCD driver** (`main/LCD_Driver`): SPI bus, ST7789T panel (`Vernon_ST7789T`), backlight PWM
- **LVGL port** (`main/LVGL_Driver`): 16-bit color, two draw buffers of 172×20 pixels, 2 ms tick. `app_main` calls `lv_timer_handler()` every 10 ms
- **UI** (`main/LVGL_UI`): status screen. Labels that set a font use Montserrat 16
- **RGB** (`main/RGB`): `RGB_Example()` steps through a 192-entry color table every 20 ms and multiplies each channel by 3. Task priority 4, pinned to core 0
- **Wireless** (`main/Wireless`): Wi-Fi station and UDP socket

| Piece | Version recorded in this tree |
| --- | --- |
| ESP-IDF | `dependencies.lock` records **5.4.2** for target `esp32c6`. `main/idf_component.yml` accepts `idf >= 4.4` |
| LVGL | Vendored **8.3.11**. Manifest constraint `lvgl/lvgl ~8.3.0` |
| LED strip | Vendored **2.5.5**. Manifest constraint `espressif/led_strip ^2.4.1` |

The lock file lists those components as local paths from the machine that generated it. The sources used by the build are the copies under `components/`.

## Development setup

- An ESP-IDF install that can build `esp32c6`. The lock file was produced with 5.4.2.
- CMake 3.16 or newer, as required by the root `CMakeLists.txt`.
- The Python environment that ships with that ESP-IDF install.
- A RISC-V toolchain for ESP32-C6, installed by the ESP-IDF tools installer.

`.devcontainer/` is a VS Code / Codespaces container based on `espressif/idf`, with the Espressif ESP-IDF extension. Its settings name the Python environment `idf5.3_py3.10_env`.

```bash
. $IDF_PATH/export.sh
idf.py set-target esp32c6
idf.py menuconfig   # optional
```

The repository already contains an `sdkconfig` for `esp32c6`. `idf.py set-target esp32c6` selects the chip if you regenerate configuration.

## Build and flash

From the repository root, with ESP-IDF exported:

```bash
idf.py build
```

Flash and watch the serial log (the UDP and Wi-Fi traces go there):

```bash
idf.py flash monitor
```

Pick a serial port:

```bash
idf.py -p /dev/ttyUSB0 flash
```

Clean:

```bash
idf.py clean
```

Put your own Wi-Fi SSID and password into `main/Wireless/Wireless.c` before flashing if NVS does not already hold a network. See [Wi-Fi](#wi-fi).

## Repository layout

```text
.
├── components
│   ├── espressif__led_strip    # led_strip 2.5.5
│   └── lvgl__lvgl              # LVGL 8.3.11
├── main
│   ├── LCD_Driver              # ST7789T and backlight
│   ├── LVGL_Driver             # LVGL display port
│   ├── LVGL_UI                 # Status screen
│   ├── RGB                     # Single RGB LED
│   ├── Wireless                # Wi-Fi station and UDP
│   └── main.c                  # app_main
├── partitions.csv
├── sdkconfig.defaults
├── dependencies.lock
├── README.md                   # English overview (GitHub default)
├── README.zh-CN.md             # Chinese overview
├── RELEASE_V1.0.en.md          # English V1.0 notes
├── RELEASE_V1.0.md             # Chinese V1.0 notes
├── CHANGELOG.en.md             # English changelog
└── CHANGELOG.md                # Chinese changelog
```

## Documentation

English is the GitHub landing page. Chinese copies are complete pages, not summaries.

| Topic | English | 简体中文 |
| --- | --- | --- |
| Project overview | [README.md](README.md) | [README.zh-CN.md](README.zh-CN.md) |
| V1.0 notes | [RELEASE_V1.0.en.md](RELEASE_V1.0.en.md) | [RELEASE_V1.0.md](RELEASE_V1.0.md) |
| Changelog | [CHANGELOG.en.md](CHANGELOG.en.md) | [CHANGELOG.md](CHANGELOG.md) |

`CHANGELOG.md` and `RELEASE_V1.0.md` record the same V1.0 notes. The English pair matches that.

## Notes

1. Replace the Wi-Fi SSID and password in `main/Wireless/Wireless.c` for a new board. A saved NVS record is reused until `wifi_config_clear()` runs or NVS is erased.
2. The RGB demo task wakes every 20 ms.
3. The ST7789T command sequence lives in `main/LCD_Driver/Vernon_ST7789T/Vernon_ST7789T.c`. A different panel may need a different sequence.
4. This tree is a hardware test project.
5. LVGL demo sources are enabled in `sdkconfig` (`CONFIG_LV_USE_DEMO_WIDGETS` and the other `CONFIG_LV_USE_DEMO_*` options). The screen `app_main` starts is the status UI.
6. The UDP send comment and the 100 ms delay disagree. The delay is what runs.

## Security

- UDP payloads are plaintext. There is no TLS on this socket.
- The firmware has no authentication step for UDP peers.
- Use it on a LAN you trust.
- Keep real Wi-Fi passwords out of published copies of the source. This page does not repeat the credentials or the preset peer addresses that are currently in the tree.

## License

There is no project-level `LICENSE` file. Use the license of each bundled component:

- ESP-IDF: Apache License 2.0
- LVGL: MIT License (`components/lvgl__lvgl/LICENCE.txt`)
- LED strip: Apache License 2.0 (`components/espressif__led_strip/LICENSE`)

---

[简体中文](README.zh-CN.md) · [V1.0 notes](RELEASE_V1.0.en.md)
