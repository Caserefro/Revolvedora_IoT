# Revolvedora_IoT

IoT mixer and electromechanical valve control system built with ESP32 FreeRTOS nodes, a Python Flask + SQLAlchemy backend, and a PyQt5 desktop interface.

---

## Components

- **`Electromechanic_Valve/`**: ESP32 firmware reading a YF-B1 flowmeter, driving a servo valve (`ESP32Servo`), and running FreeRTOS PID/timer tasks over HTTP.
- **`Mixer/`**: ESP32 firmware controlling tank level sensing and mixer motor actuation.
- **`Python/Revolvedora_IoT/Backend/`**: Flask + SQLAlchemy (SQLite) HTTP server handling node telemetry and control operations.
- **`Python/Revolvedora_IoT/GUI/`**: PyQt5 MDI desktop interface for continuous and mixture modes.

---

## Setup

1. **Firmware Credentials**:
   - Copy `Credentials.example.h` to `Credentials.h` inside `Mixer/` and `Electromechanic_Valve/` and set your Wi-Fi SSID, password, and 16-byte AES key.
2. **Backend & GUI**:
   ```bash
   cd Python/Revolvedora_IoT
   pip install -r Backend/requirements.txt
   python Backend/main_http.py
   python GUI/Revolvedora_IoT_UI.py
   ```
