# ESP32 SNTP Time Sync

ESP-IDF project that connects an ESP32 to Wi-Fi and sets its clock from an NTP server, then prints the local time.
It is based on Espressif's SNTP example, with the local time zone set to Pakistan (PKT).

## Build

1. Install ESP-IDF.
2. Set the Wi-Fi network and time server with `idf.py menuconfig`.
3. Build and flash:

```
idf.py set-target esp32
idf.py build flash monitor
```

The main code is in `main/sntp_example_main.c`.
