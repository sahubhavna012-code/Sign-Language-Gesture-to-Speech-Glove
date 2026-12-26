# Sign Language Gesture to Speech Glove

An ESP32-based assistive technology prototype that reads hand orientation and finger-bend sensor data to recognize predefined sign-language gestures, display them on a hosted web dashboard, and transmit results over Bluetooth.

---

## How It Works

1. **Sensor Capture**: Five flex sensors (one per finger) measure finger bending, while an **MPU6050** accelerometer and gyroscope (`0x68`) capture hand movement and orientation over I2C.
2. **Gesture Classification**: The **ESP32** compares live flex and motion readings against programmed threshold rules to identify the active gesture.
3. **Live Web Dashboard**: The ESP32 hosts an HTTP web server (`WebServer` on port 80) exposing:
   - `/` — Live dashboard displaying recognized gestures, sensor values, and motion data.
   - `/api/data` — JSON endpoint serving real-time readings.
4. **Bluetooth Output**: Transmits recognized gesture output via `BluetoothSerial` (`Sign_Glove_ESP32`) for pairing with a companion device or speech output app.

```text
5 Flex Sensors + MPU6050 (I2C)
              │
              ▼
        ESP32 Board
      (Threshold Logic)
        ┌─────┴─────┐
        ▼           ▼
  Web Dashboard   Bluetooth Serial
  (/ & /api/data) (Sign_Glove_ESP32)
```

---

## Hardware & Pin Mapping

| Component | ESP32 Pin / Interface | Purpose |
| :--- | :--- | :--- |
| Thumb Flex Sensor | GPIO 36 | Finger bend reading |
| Index Flex Sensor | GPIO 39 | Finger bend reading |
| Middle Flex Sensor | GPIO 34 | Finger bend reading |
| Ring Flex Sensor | GPIO 35 | Finger bend reading |
| Pinky Flex Sensor | GPIO 32 | Finger bend reading |
| MPU6050 | I2C (`0x68`) | Accelerometer & gyroscope motion tracking |
| ESP32 Dev Board | Wi-Fi + Bluetooth | Processing, web server & wireless output |

---

## Supported Gesture Messages

The current firmware in `Project Code` defines 11 gesture outputs:

- `Hello! Good morning.`
- `Yes, I agree.`
- `No, thank you.`
- `Thank you very much.`
- `Excuse me / Attention please.`
- `I am okay / Everything is fine.`
- `I need water / I am thirsty.`
- `I am hungry / Need food.`
- `Need to use the washroom.`
- `I love you / Take care.`
- `EMERGENCY! Please help me!`

---

## Technologies Used

- **Hardware**: ESP32, 5× Flex Sensors, MPU6050 (6-axis IMU)
- **Firmware**: Embedded C/C++ (Arduino framework)
- **Libraries**: `Wire.h`, `math.h`, `WiFi.h`, `WebServer.h`, `BluetoothSerial.h`
- **Connectivity**: Wi-Fi (local dashboard + JSON API), Bluetooth Classic Serial, USB Serial Monitor (`150 ms` loop interval)

---

## Repository Structure

```text
Sign-Language-Gesture-to-Speech-Glove/
├── Project Code             # ESP32 Arduino sketch source + overview notes
├── Working Audio.mp4        # Audio demonstration recording
├── Working Video 01.mp4     # Working prototype demo video 1
├── Working Video 02.mp4     # Working prototype demo video 2
└── README.md                # Project documentation
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/sahubhavna012-code/Sign-Language-Gesture-to-Speech-Glove.git
   ```
2. Open `Project Code` and copy the C++ sketch (starting from `#include <Wire.h>`) into a `.ino` file in **Arduino IDE**.
3. Replace the placeholder Wi-Fi credentials with your own network before flashing:
   ```cpp
   const char* WIFI_SSID = "YOUR_WIFI_SSID";
   const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
   ```
4. Select your **ESP32 Dev Module** board and COM port, then upload.
5. Open Serial Monitor to view live flex values, acceleration data, recognized gestures, and the ESP32 local IP address for the web dashboard.

---

## Future Scope

- Save the firmware directly as a standalone `.ino` sketch inside a `src/` folder.
- Calibrate per-user flex thresholds dynamically and expand the gesture vocabulary.
- Add a dedicated companion mobile app or script for Bluetooth text-to-speech playback.

---

## Author

**Bhavna Sahu** — Information Technology Engineering Student  
GitHub: [@sahubhavna012-code](https://github.com/sahubhavna012-code)
