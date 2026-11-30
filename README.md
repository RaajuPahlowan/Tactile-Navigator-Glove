# 🧤 Tactile Navigator Glove

> A wearable assistive device that helps visually impaired users detect obstacles through **touch** and **sound**.

<p align="center">
  <img src="docs/app-screens.png" alt="Tactile Navigator companion app: welcome screen, obstacle alert, and settings" width="100%">
</p>

The **Tactile Navigator Glove** uses ultrasonic sensors to detect obstacles in real time. It warns the user with **vibration motors** on the glove and with **spoken alerts** from a companion smartphone app powered by **Google Text-to-Speech (TTS)**, for example:

> *"Obstacle detected 30 centimeters ahead."*

---

## 📖 Table of Contents
- [Overview](#-overview)
- [Features](#-features)
- [Tangible User Interface (TUI) & HCI](#-tangible-user-interface-tui--hci)
- [How It Works](#-how-it-works)
- [Hardware](#-hardware)
- [Companion App](#-companion-app)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🔎 Overview

Traditional navigation aids rely on screens or a single channel of feedback. The Tactile Navigator uses **touch and motion as the primary input and output channels**, so the user can move through their environment without looking at, or even holding, a phone.

The glove senses the world, the phone explains it, and the user feels and hears the result.

## ✨ Features

- 📡 **Real-time obstacle detection** with ultrasonic sensors on the glove
- 📳 **Tactile feedback** from vibration motors (stronger or faster as obstacles get closer)
- 🔊 **Audio feedback** with Google TTS ("Obstacle detected 30 centimeters ahead.")
- 🎙️ **Voice control**, e.g. say *"Start Navigation"* to begin
- 🔵 **Bluetooth connection** between glove and smartphone
- 🔋 **Glove status** shown in the app: connection and battery level
- ⚙️ **Adjustable settings:** sensitivity, alerts, pause/stop navigation, start a new route
- ♿ **Accessibility-first design:** dark, high-contrast UI, large touch targets, VoiceOver support

## 🧠 Tangible User Interface (TUI) & HCI

This project is a practical example of a **Tangible User Interface**. The glove is a *physical* interface through which the user interacts with a *digital* system (sensor data and auditory output).

| | Traditional GUI | Tactile Navigator (TUI) |
|---|---|---|
| **Primary input** | Taps, clicks, typing | Hand movement and gestures in space |
| **Primary output** | Visual display | Vibration + spoken audio |
| **Attention needed** | Eyes on screen | Hands and ears only |
| **Accessibility** | Needs adaptation | Built in from the start |

By bridging the physical and digital worlds, the project shows how tangible interaction can make technology more natural and accessible.

## ⚙️ How It Works

```
┌──────────────┐   distance (cm)   ┌────────────────┐   text    ┌────────────┐
│  Ultrasonic  │ ────────────────▶ │   Glove MCU    │ ───BLE──▶ │ Smartphone │
│   sensor(s)  │                   │ (microcontrol.)│           │    App     │
└──────────────┘                   └───────┬────────┘           └─────┬──────┘
                                           │                          │
                                   PWM vibration                 Google TTS
                                           ▼                          ▼
                                    🖐️ Tactile alert        🔊 "Obstacle detected
                                                                30 centimeters ahead."
```

1. The ultrasonic sensor measures the distance to the nearest obstacle.
2. The glove's microcontroller drives the **vibration motors** immediately, so the warning works even if the phone is in a pocket.
3. The same distance is sent to the phone over **Bluetooth** as a text line, e.g. `30\n`.
4. The app converts the distance into a spoken sentence and plays it using **Google TTS**.

## 🔧 Hardware

| Component | Purpose |
|---|---|
| Ultrasonic sensor(s) | Distance measurement |
| Vibration motor(s) | Tactile feedback |
| Microcontroller with Bluetooth | Reads sensors, drives motors, sends data to the phone |
| Rechargeable battery | Power (level reported to the app) |
| Glove | Wearable base for mounting parts |

> 📝 *Add your exact parts here, e.g. board model, sensor model, motor type, battery capacity.*

## 📱 Companion App

The app has three main screens, shown in the picture above:

1. **Welcome / voice start:** greets the user and listens for *"Start Navigation"*. Shows *Glove Connected* status.
2. **Navigation / listening:** speaks and shows alerts such as *"Obstacle detected 30 centimeters ahead,"* with the glove battery level and a *Pause Navigation* button.
3. **Settings / controls:** glove status, battery, sensitivity, voice (Google TTS), plus *Adjust Sensitivity*, *Pause Navigation*, *Start New Route*, *Manage Alerts* and *Stop Navigation*.

**Tech stack**

- iOS, built with SwiftUI
- CoreBluetooth for the glove connection
- Google Text-to-Speech for voice output (Apple's `AVSpeechSynthesizer` can be used as an offline fallback)

## 🚀 Getting Started

### Prerequisites
- Xcode 15+ and an iPhone running iOS 16+
- The assembled glove, or a BLE simulator that sends distance values
- *(Optional)* a Google Cloud account with the Text-to-Speech API enabled

### Run the app
```bash
git clone https://github.com/<your-username>/tactile-navigator-glove.git
cd tactile-navigator-glove/ios-app
open TactileNavigator.xcodeproj
```
1. Add `NSBluetoothAlwaysUsageDescription` and `NSMicrophoneUsageDescription` to `Info.plist`.
2. Add your Google TTS API key in the app's configuration file (never commit it).
3. Build and run on a real iPhone (Bluetooth does not work in the simulator).

### Flash the glove
1. Open `firmware/` in the Arduino IDE or PlatformIO.
2. Select your board and upload.
3. Power on the glove. The app will find and connect to it automatically.

### Data format
The glove sends one line of plain text per reading over a Bluetooth UART-style service:
```
30\n      ← distance in centimeters
```

## 📂 Project Structure

```
tactile-navigator-glove/
├── docs/              # Images and diagrams
├── firmware/          # Glove microcontroller code
├── ios-app/           # SwiftUI companion app
└── README.md
```

## 🗺️ Roadmap

- [ ] Direction-aware feedback (left / right / ahead)
- [ ] Multiple sensors and different vibration patterns per direction
- [ ] Android version
- [ ] Offline voice fallback
- [ ] Route guidance and indoor mapping
- [ ] User testing with visually impaired participants

## 🤝 Contributing

Contributions and accessibility feedback are very welcome. Open an issue to discuss a change, then submit a pull request.

## 📄 License

Released under the [MIT License](LICENSE). *(Change this if you prefer another license.)*

## 👤 Author

**[Your Name]** · [Your University / Course] · [your-email@example.com]
