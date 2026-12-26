# Sign Language Gesture to Speech Glove

An ESP32-based assistive technology project that recognizes predefined hand gestures and converts them into audible speech, helping bridge communication between people with speech or hearing impairments and others.

## About the Project

The **Sign Language Gesture to Speech Glove** is an embedded systems project designed to make everyday communication easier through gesture recognition and voice output.

The glove uses an MPU6050 motion sensor to capture hand movements and an ESP32 microcontroller to process the sensor data. Based on predefined gesture patterns, the system identifies the corresponding output and uses Python-based text-to-speech to convert it into spoken words.

The main objective is to develop a simple, affordable, and portable communication aid using embedded hardware and software.

## Key Features

- **Gesture Recognition:** Detects predefined hand gestures using motion sensor data.
- **Motion Tracking:** Uses the MPU6050 accelerometer and gyroscope to capture hand orientation and movement.
- **ESP32 Integration:** Processes sensor readings using an ESP32 microcontroller.
- **Speech Conversion:** Converts recognized gestures into audible speech using Python text-to-speech.
- **Real-Time Interaction:** Designed to provide speech output in response to recognized gestures.
- **Portable Design:** Uses a wearable glove-based setup.

## Technologies Used

| Component | Purpose |
|---|---|
| ESP32 | Microcontroller and processing |
| MPU6050 | Accelerometer and gyroscope |
| Arduino IDE | ESP32 programming |
| Embedded C/C++ | Sensor interfacing and gesture logic |
| Python | Speech generation |
| Text-to-Speech (TTS) | Converts text into spoken output |
| Serial Communication | Transfers recognized gesture data |

## Hardware Requirements

- ESP32 Development Board
- MPU6050 Motion Sensor
- Glove
- Connecting Jumper Wires
- USB Cable
- Computer/Laptop for programming and speech output

## Working Principle

The project follows a simple sequence:

1. **Hand Movement:** The user performs a predefined hand gesture while wearing the glove.
2. **Motion Detection:** The MPU6050 captures accelerometer and gyroscope readings.
3. **Data Processing:** The ESP32 reads and processes the sensor values.
4. **Gesture Identification:** The programmed logic matches the readings with predefined gesture patterns.
5. **Text Generation:** The corresponding text is generated for the recognized gesture.
6. **Speech Output:** Python-based text-to-speech converts the text into audible speech.

### System Workflow

```text
     Hand Gesture
          |
          v
    MPU6050 Sensor
          |
          v
     ESP32 Board
          |
          v
   Gesture Recognition
          |
          v
    Text Generation
          |
          v
   Python Text-to-Speech
          |
          v
      Voice Output
```

## Project Structure

```text
Sign-Language-Gesture-to-Speech-Glove/
│
├── Project Code
│
├── Working Audio.mp4
│
├── Working Video 01.mp4
│
├── Working Video 02.mp4
│
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/sahubhavna012-code/Sign-Language-Gesture-to-Speech-Glove.git
```

### 2. Open the Project

Navigate to the downloaded project folder and open the project code.

### 3. Hardware Setup

- Connect the MPU6050 sensor to the ESP32 using the I2C interface.
- Connect SDA and SCL to the configured ESP32 I2C pins.
- Connect the ESP32 to your computer using a USB cable.

### 4. Upload the ESP32 Code

- Open the code in Arduino IDE.
- Select the appropriate ESP32 board and COM port.
- Upload the program to the ESP32.

### 5. Configure Python

Install Python and the required text-to-speech dependencies according to the speech script.

### 6. Run the System

Start the Python speech program, connect the ESP32, and perform the predefined gestures to test the voice output.

## Applications

- Assistive communication
- Human-computer interaction
- Gesture-based interfaces
- Educational demonstrations
- Embedded systems and IoT learning

## Future Scope

- Support for a larger vocabulary of gestures.
- Improved gesture recognition accuracy.
- Integration of flex sensors for finger-level movement detection.
- Wireless communication between the glove and speech output device.
- Development of a mobile application.
- Support for multiple sign languages and more complex gesture sequences.

## Project Demonstration

The repository includes demonstration files:

- Working Audio
- Working Video 01
- Working Video 02

Check the repository for the demonstration recordings.

## Contributors

**Bhavna Sahu**

Information Technology Engineering Student

GitHub: [@sahubhavna012-code](https://github.com/sahubhavna012-code)

## Acknowledgement

This project was developed as an academic and practical exploration of embedded systems, motion sensing, gesture recognition, and assistive technology.

---

**If you find this project interesting, consider giving the repository a star!**
