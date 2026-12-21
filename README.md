## 1. Prerequisites

- **Arduino IDE** (2.x recommended) or PlatformIO
- **ESP32 board package** installed:
  - Arduino IDE → *File → Preferences → Additional Boards Manager URLs*:
    ```
    https://raw.githubusercontent.com/espressif/arduino-esp32/master/package_esp32_index.json
    ```
  - *Tools → Board → Boards Manager* → search **esp32** → install **"esp32 by Espressif Systems"**
- **ESP32 board** selected (e.g., *ESP32 Dev Module*)
- USB drivers for your board (CP2102 or CH340)

## 2. Flash the Sketch

1. Open `esp32-sketch.ino` in Arduino IDE
2. Select **Tools → Board → ESP32 Arduino → ESP32 Dev Module**
3. Select the correct **Port** (e.g., `COM3` / `/dev/ttyUSB0`)
4. Click **Upload** (→)
5. If upload fails, hold **BOOT** button while plugging in, then release after "Connecting..."

## 3. First Boot

- Open **Serial Monitor** at **115200 baud**
- ESP32 creates Wi-Fi AP:
  - **SSID:** `DevilTwin`
  - **Password:** `12345678`
- Connect your phone/laptop to `DevilTwin`
- Open browser → go to `http://192.168.4.1` (or any URL — DNS hijacks everything)

## 4. Using the Web UI

| Button | Action |
|---|---|
| **Start deauthing** | Sends deauth frames to selected AP (kicks clients) |
| **Start EvilTwin** | Clones the selected AP's SSID (open network) to capture the password |
| **Select** (per row) | Choose target AP from the scan list |

**Workflow:**
1. Wait ~15 s for the scan to populate the table
2. Click **Select** next to your target AP
3. Click **Start deauthing** (kicks clients off the real AP)
4. Click **Start EvilTwin** (fake AP appears with same SSID)
5. Victim connects → sees "Router needs to be updated" → enters password
6. Password is tested via `WiFi.begin()`; result shown on `/result`
7. Captured credentials appear in the web UI and Serial Monitor

## 5. Key Files / Libraries Used

| Library | Source |
|---|---|
| `WiFi.h` | ESP32 core |
| `WebServer.h` | ESP32 core |
| `DNSServer.h` | ESP32 core |
| `esp_wifi.h` | ESP-IDF (bundled with ESP32 core) |

No external libraries needed.

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| `esp_wifi_80211_tx` undefined | Make sure ESP32 core ≥ 2.0.0 is installed |
| Upload fails | Hold **BOOT**, press **EN/RST**, release BOOT |
| AP not visible | Check Serial Monitor for boot errors; power cycle |
| Deauth not working | Some APs/clients are 802.11w (PMF) protected — deauth won't work on those |
| `WiFi.begin` always fails | Target may be 5 GHz only (ESP32 is 2.4 GHz only) or wrong channel/BSSID |
| DNS hijack not working | Some devices use DoH/DoT; try `http://192.168.4.1` directly |

## 7. Legal Note

⚠️ **Only use on networks you own or have explicit written permission to test.** Deauthentication and evil-twin attacks are illegal in many jurisdictions without authorization. This is for educational / authorized penetration testing only.

## 8. Quick Reference — What Changed from ESP8266

| ESP8266 | ESP32 |
|---|---|
| `ESP8266WiFi.h` | `WiFi.h` |
| `ESP8266WebServer.h` | `WebServer.h` |
| `user_interface.h` | `esp_wifi.h` |
| `ESP8266WebServer` | `WebServer` |
| `wifi_promiscuous_enable(1)` | `esp_wifi_set_promiscuous(true)` |
| `wifi_set_channel(ch)` | `esp_wifi_set_channel(ch, WIFI_SECOND_CHAN_NONE)` |
| `wifi_send_pkt_freedom(...)` | `esp_wifi_80211_tx(WIFI_IF_AP, ...)` |
