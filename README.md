# Vidloq Video Firmware

Vidloq Video is the RTOS firmware for the ESP32-CAM video node used by the Vidloq streaming system. The firmware captures camera frames and sends them to the Vidloq Stream Server through a WebSocket connection.

<img width="1672" height="941" alt="Vidloq_Video" src="https://github.com/user-attachments/assets/2a7dccb9-5fe2-4e26-835a-09abdad0b19c" />

## What This Project Does

- Connects the ESP32-CAM to a configured Wi-Fi network.
- Initializes the camera module and captures video frames.
- Sends frames to the Vidloq Stream Server WebSocket endpoint.
- Uses ESP-IDF / FreeRTOS so the firmware demonstrates embedded RTOS task management, Wi-Fi networking, WebSocket transport, and camera capture.
- Includes fallback behavior so the server can still receive test frames when the camera module is unstable.

## Hardware

- ESP32-CAM module
- ESP32-CAM-MB USB programmer or compatible USB-to-serial adapter
- USB cable for flashing and serial monitor
- Vidloq Stream Server running at `sparqm.com`

## Required Setup First

Before building or flashing, open:

```text
main/config.h
```

Set these values first:

```c
#define WIFI_SSID "YOUR_WIFI_NETWORK"
#define WIFI_PASSWORD "YOUR_WIFI_PASSWORD"
#define SERVER_URL "http://sparqm.com"
#define SERVER_HOST "sparqm.com"
#define VIDEO_WS_BASE_URL "ws://sparqm.com"
#define SERVER_PORT 8000
#define VIDEO_WS_PATH "/device/video"
#define USB_SERIAL_PORT "/dev/cu.usbserial-21330"
```

The Wi-Fi network name, Wi-Fi password, server host, server URL, WebSocket base URL, server port, WebSocket path, and USB serial port are intentionally kept in `main/config.h` so the rest of the project does not contain repeated hardcoded connection values.

Do not commit your real Wi-Fi password to GitHub.

## Build, Flash, and Monitor

From the project directory:

```bash
. ~/esp/esp-idf-v5.5.2/export.sh
python3 startup.py --monitor --deep
```

Or use the helper script:

```bash
./flash_with_monitor.sh
```

## Main Files

| File | Purpose |
|---|---|
| `main/config.h` | Required Wi-Fi, server, WebSocket, USB serial port, and camera settings |
| `main/main.c` | RTOS camera capture, Wi-Fi, WebSocket, and frame delivery logic |
| `startup.py` | Build, repair, flash, and monitor helper |
| `flash_with_monitor.sh` | Shortcut for flashing and opening the monitor |
| `sdkconfig.defaults` | ESP-IDF project defaults |

## Expected Behavior

After flashing, the ESP32-CAM connects to Wi-Fi and sends video frames to:

```text
ws://sparqm.com:8000/device/video
```

The Vidloq Stream Server can then expose the latest image, MJPEG debug stream, and combined stream endpoints.

## Troubleshooting

If the board does not connect to Wi-Fi, confirm the SSID and password in `main/config.h`.

If flashing fails, confirm `USB_SERIAL_PORT` in `main/config.h` matches the port shown by the OS.

If the server receives no video, confirm the Vidloq Stream Server is running on `sparqm.com:8000` and that the WebSocket endpoint `/device/video` is available.

If the ESP32-CAM reports camera initialization issues, check the camera ribbon cable, board power, and whether the camera module is fully seated.
