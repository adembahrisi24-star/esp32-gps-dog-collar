#  Smart Dog Collar  ESP32 GPS Geofencing System

<div align="center">

![Platform](https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge&logo=espressif)
![Language](https://img.shields.io/badge/Language-Arduino%20C++-00979D?style=for-the-badge&logo=arduino)
![Simulator](https://img.shields.io/badge/Simulator-Wokwi-green?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)

**A GPS-based smart collar that alerts you when your dog leaves a defined safe zone.**

[🔗 Live Simulation on Wokwi](https://wokwi.com/projects/460494954224918529) · [ Documentation](#-how-it-works) · [ Getting Started](#-getting-started)

</div>

---

##  Preview

> Simulation running on Wokwi with real-time GPS distance tracking and zone alerts.

```
[GPS] Distance: 237.4 m  |  ALERTE HORS ZONE !
[GPS] Distance: 258.6 m  |  ALERTE HORS ZONE !
[GPS] Distance: 279.9 m  |  ALERTE HORS ZONE !
```

---

##  Features

- **Real-time GPS tracking** using Haversine formula for accurate distance calculation
- **Buzzer alert** when dog exits the safe zone
- **Green LED** = dog is inside the safe zone
- **Red LED** = dog is outside the safe zone
- **Configurable safe zone radius** (default: 10 meters)
- **Custom home coordinates** (latitude/longitude)
- **Low power design** for ESP32

---

## 🛠️ Hardware

| Component       | Quantity | Pin        |
|----------------|----------|------------|
| ESP32 Dev Board | 1        | —          |
| Buzzer (Passive) | 1       | GPIO 25    |
| Red LED         | 1        | GPIO 2     |
| Green LED       | 1        | GPIO 4     |


---

## 📁 Project Structure

```
smart-dog-collar/
├── src/
│   └── sketch.ino          # Main Arduino sketch
├── diagram.json            # Wokwi circuit diagram
├── libraries.txt           # Required libraries
├── docs/
│   └── wiring-diagram.png  # Hardware wiring diagram
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

---

## Getting Started

### Option 1 — Simulate Online (Recommended)

1. Click the  Live Simulation](https://wokwi.com/projects/460494954224918529) link
2. Press the ▶️ **Play** button
3. Watch the Serial Monitor for GPS output

### Option 2 — Flash to Real Hardware

**Prerequisites:**
- [Arduino IDE](https://www.arduino.cc/en/software) or [PlatformIO](https://platformio.org/)
- ESP32 board package installed

**Steps:**

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/smart-dog-collar.git
cd smart-dog-collar

# 2. Open in Arduino IDE
# File > Open > src/sketch.ino

# 3. Configure your home coordinates in sketch.ino
```

**Edit your home coordinates** in `src/sketch.ino`:

```cpp
#define ZONE_RAYON_M    10.0      // Safe zone radius in meters
#define LAT_MAISON      36.806500 // Your home latitude
#define LON_MAISON      10.181500 // Your home longitude
```

**Select board:**
- Board: `ESP32 Dev Module`
- Upload Speed: `115200`
- Flash Frequency: `80MHz`

---

##  How It Works

```
┌─────────────────────────────────────────────────┐
│                   MAIN LOOP                      │
│                                                   │
│  GPS reads position ──► Calculate distance        │
│                              │                    │
│                    ┌─────────▼──────────┐         │
│                    │  Inside safe zone? │         │
│                    └─────┬────────┬─────┘         │
│                         YES       NO              │
│                          │         │              │
│                    Green LED   Red LED +          │
│                    ON          Buzzer ALERT       │
└─────────────────────────────────────────────────┘
```

The distance is calculated using the **Haversine formula**, which accounts for the curvature of the Earth for precise short-distance GPS measurements.

---

##  Configuration

| Parameter        | Default   | Description                    |
|-----------------|-----------|--------------------------------|
| `ZONE_RAYON_M`  | `10.0`    | Safe zone radius (meters)      |
| `LAT_MAISON`    | `36.8065` | Home latitude (decimal degrees)|
| `LON_MAISON`    | `10.1815` | Home longitude (decimal degrees)|
| `PIN_BUZZER`    | `25`      | Buzzer GPIO pin                |
| `PIN_LED_ROUGE` | `2`       | Red LED GPIO pin               |
| `PIN_LED_VERTE` | `4`       | Green LED GPIO pin             |

---

##  Libraries Used

- `TinyGPS++` — GPS NMEA parsing
- `HardwareSerial` — UART communication with GPS module

---

##  Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

## Author

Made with love for dogs everywhere 

---

<div align="center">
 If this project helped you, give it a star!
</div>
