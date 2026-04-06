# 📡 SwiftUI Sensor Example

A SwiftUI app demonstrating how to read motion sensor data — accelerometer, gyroscope, and device motion — using `CoreMotion`'s `CMMotionManager` and display it live in the UI.

---

## 🤔 What this is

This project shows how to access the device's motion sensors via `CMMotionManager`: starting accelerometer and gyroscope updates, reading `CMAccelerometerData` and `CMGyroData` at a set frequency, and publishing the values into a SwiftUI view using `@State` or an `ObservableObject`.

## ✅ Why you'd use it

- **CMMotionManager** — start/stop accelerometer, gyroscope, and device motion updates
- **Accelerometer** — reads X, Y, Z acceleration values in real time
- **Gyroscope** — reads rotation rate around each axis
- **Update interval** — configure the sensor polling frequency
- **Physical device** — demonstrates sensor data that only works on real hardware

## 📺 Watch on YouTube

[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/YS4K_GT2_vM)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@NoahDoesCoding97).

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/SwiftUISensorExample.git
cd SwiftUISensorExample
```

### 2. Open in Xcode
- Double-click `SensorExample.xcodeproj`

### 3. Set Your Development Team
In Xcode: **TARGET → Signing & Capabilities → Team**

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique identifier (e.g., `com.yourname.SensorExample`).

---

## 🛠️ Notes

- Motion sensors require a physical device — the simulator returns zero values.
- If you see a code signing error, check that Team and Bundle ID are set.

## 📦 Requirements

- iOS 16+
- Xcode 15+
- Swift 5.9+
- Physical device required for live sensor data

---

📺 [Watch the guide on YouTube](https://youtu.be/YS4K_GT2_vM)
