# 🏠 ESP32 Smart Home Automation System (Firebase & OTA)

An embedded **IoT Smart Home Automation** firmware built for the **ESP32** microcontroller in **C++ (Arduino Framework)**. The system combines **Firebase Realtime Database** cloud control, **Over-The-Air (OTA)** remote firmware updates, persistent **EEPROM** Wi-Fi provisioning, multi-sensor safety monitoring, and context-aware **Smart Mode** appliance automation.

---

### ✨ Key Features

* **Dual Cloud & Local Control (`Cloudtask` & `Localtask`):**
  * Polls commands from **Firebase Realtime Database** (`/test/tag`) every second when cloud mode is active.
  * Accepts direct **Serial/UART** commands (`led1on`, `led1off`, `fan1on`, `fan1off`, `smartmodeon`, `ConnectCloud`, `update`, etc.) for local debugging and Bluetooth/USB control.
* **Context-Aware Smart Mode (`smart_mode`):**
  * **Occupancy Detection:** Uses an ultrasonic distance sensor (`< 28 cm` threshold) to turn off lights (`led1`) and fans (`fan1`) automatically when the room is empty.
  * **Weather-Adaptive Climate Control:** Reads a rain sensor (`RainData`)—when occupied and clear weather, runs both fan and light; when raining, automatically shuts off the fan while keeping lighting active.
  * **Emergency Fire Override:** Immediately cuts power to fan and light and triggers a buzzer alarm if fire is detected.
* **Safety Alert System:** Continuously monitors for **Fire** and **Rain** events, triggering audio buzzer alerts (`buz`) and real-time telemetry logs over Serial.
* **Over-The-Air (OTA) Firmware Updates (`OTAdrive`):** Checks remote firmware versions (`OTADRIVE.updateFirmwareInfo()`) and streams binary updates over Wi-Fi with live percentage progress reporting.
* **Persistent EEPROM Wi-Fi Provisioning:** Parses incoming `?SP<SSID>~<PASSWORD>|` serial strings, stores credentials non-volatilely in **EEPROM** (`512` bytes), and reconnects automatically across reboots.

---

### 🔌 Hardware Pinout (ESP32)

| **Component / Sensor** | **ESP32 GPIO Pin** | **Mode / Role** |
|---|---|---|
| Ultrasonic Sensor (`Trigger`) | `GPIO 33` | `OUTPUT` (Room occupancy trigger) |
| Ultrasonic Sensor (`Echo`) | `GPIO 32` | `INPUT` (Distance pulse measurement) |
| Rain Sensor (`Data` / `Power`) | `GPIO 5` / `GPIO 4` | Digital weather state detection |
| Flame / Fire Sensor | `GPIO 14` | `INPUT` (Active-low fire detection) |
| Relay / Appliance 1 (`LED1`) | `GPIO 18` | `OUTPUT` (Smart lighting control) |
| Relay / Appliance 2 (`FAN1`) | `GPIO 19` | `OUTPUT` (Smart fan control) |
| Active Buzzer (`Alert`) | `GPIO 22` | `OUTPUT` (Fire & rain alarm) |

---

### 🛠️ Tech Stack & Libraries

* **Microcontroller:** ESP32 (Wi-Fi + Dual-Core)
* **Language & Framework:** C++ / Arduino IDE
* **Libraries:** `WiFi.h`, `EEPROM.h`, `FirebaseESP32.h`, `otadrive_esp.h`
* **Cloud & DevOps:** Google Firebase Realtime Database, OTAdrive OTA Service

---

### 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd esp32-smart-home-automation-firebase
   ```
2. **Install required Arduino libraries:**
   * **Firebase ESP32 Client** (by Mobizt)
   * **OTAdrive** (`otadrive_esp`)
   * **ESP32 Board Package** (by Espressif Systems)
3. **Configure your credentials in `esp32_smart_home_automation.ino`:**
   ```cpp
   #define FIREBASE_API_KEY "YOUR_FIREBASE_API_KEY"
   #define DATABASE_URL "YOUR_PROJECT_https://firebaseio.com"
   String SSID1 = "YOUR_WIFI_SSID";
   String WIFIPASS = "YOUR_WIFI_PASSWORD";
   String OTA_api_key = "YOUR_OTADRIVE_API_KEY";
   ```
4. **Flash to ESP32:** Connect your ESP32 board, select the correct COM port in Arduino IDE (`9600` baud Serial Monitor), and upload the sketch.
