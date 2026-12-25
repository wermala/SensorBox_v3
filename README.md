# SensorBox V3 - Home Assistant Air Quality Monitor

[![ESPHome](https://img.shields.io/badge/ESPHome-2025.12.6-blue.svg)](https://esphome.io/)
[![ESP32-S2](https://img.shields.io/badge/ESP32--S2-Supported-green.svg)](https://www.espressif.com/en/products/socs/esp32-s2)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Compatible-blue.svg)](https://www.home-assistant.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A comprehensive air quality monitoring station based on Tom Sanladerer's SensorBox V2 PCB (SBR1), with enhanced firmware features including improved WiFi status indication, SNTP time synchronization fixes, and optimized display rendering.

![SensorBox V3](docs/sensorbox_v3.jpg) <!-- Add your photo here -->

## 📋 Table of Contents

- [Features](#features)
- [Hardware Requirements](#hardware-requirements)
- [Sensors Supported](#sensors-supported)
- [Software Requirements](#software-requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Display Features](#display-features)
- [WiFi Status Indicator](#wifi-status-indicator)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)
- [License](#license)

## ✨ Features

- **Real-time air quality monitoring** with multiple sensor types
- **ILI9341 TFT display** (320x240) with three display pages:
  - Page 0: Live sensor readings
  - Page 1: Last hour graphs
  - Page 2: Last 24 hours graphs
- **WiFi connectivity** with 3-state status indicator (disabled/connecting/connected)
- **SNTP time synchronization** with Swiss time servers
- **Home Assistant integration** via ESPHome API
- **Adjustable display brightness** (0-100%)
- **Persistent baseline calibration** for SGP30 sensor
- **Web interface** for remote monitoring

## 🔧 Hardware Requirements

### Main Components

- **ESP32-S2 Mini N4R2** (with PSRAM) - Required for display functionality
- **SensorBox V2 PCB (SBR1)** by Tom Sanladerer ([Get PCB](https://go.toms3d.org/sbr1))
- **ILI9341 TFT Display** (320x240, SPI)

### Sensors

| Sensor | Measurement | Interface | Status |
|--------|-------------|-----------|--------|
| **SCD40** | CO₂ (400-5000 ppm) | I²C | ✅ Primary |
| **SGP30** | eCO₂, TVOC | I²C | ✅ Primary |
| **SGP41** | VOC Index, NOx Index | I²C | ✅ Optional |
| **ENS160** | eCO₂, TVOC, AQI | I²C | ✅ Optional |
| **PMS5003/7003** | PM1.0, PM2.5, PM10 | UART | ✅ Primary |
| **ZE08-CH2O** | Formaldehyde (CH₂O) | UART | ✅ Optional |
| **SHT40** | Temperature, Humidity | I²C | ✅ Primary |
| **AHT20** | Temperature, Humidity | I²C | ✅ Backup |
| **BMP280** | Pressure, Temperature | I²C | ✅ Primary |

## 💻 Software Requirements

- **Python 3.12+** (Python 3.14 not yet supported by ESPHome)
- **ESPHome 2025.12.6+**
- **Git** (for PlatformIO dependencies)
- **Home Assistant** (optional, for integration)

## 📥 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/wermala/SensorBox_v3.git
cd SensorBox_v3
```

### 2. Install ESPHome

```bash
pip install esphome
```

### 3. Configure Secrets

Edit `secrets.yaml` with your WiFi credentials and API key:

```yaml
# WiFi AP mode (HotSpot)
wifi_ap_ssid: "SensorBox_V2"
wifi_ap_password: "ChooseAStrongPassword"

# WiFi Station mode
wifi_ssid: "YourWiFiSSID"
wifi_password: "YourWiFiPassword"

# API Encryption Key (generate with: python -m esphome wizard)
api_encryption_key: "your_base64_key_here"
```

### 4. Initial Flash (USB)

Connect your ESP32-S2 to USB while holding the BOOT button:

```bash
python -m esphome run sensor-box-ha.yaml
```

Select your COM port when prompted and wait for compilation and upload.

### 5. Subsequent Updates (OTA)

Once WiFi is configured, you can update wirelessly:

```bash
python -m esphome run sensor-box-ha.yaml
```

Choose "Over The Air (sensorbox-2.local)" option.

## ⚙️ Configuration

### Timezone Configuration

Edit `packages/wifi.yaml` to set your timezone:

```yaml
time:
  - platform: sntp
    id: esptime
    timezone: "Europe/Zurich"  # Change to your timezone
    servers:
      - time.google.com
      - 0.ch.pool.ntp.org
```

### Display Brightness

Adjust via:
- **Web interface**: http://sensorbox-2.local
- **Home Assistant**: Control via the "Display Brightness" entity
- **Physical button**: Short press cycles through brightness levels (33% → 15% → 0% → 100%)

### Button Functions

| Press Duration | Action |
|----------------|--------|
| Short (< 500ms) | Cycle brightness levels |
| Long (500-2000ms) | Switch display page |
| Very Long (2200-5000ms) | Toggle WiFi on/off |
| Ultra Long (5100-7500ms) | Save SGP30 baseline manually |

## 📊 Display Features

### Page 0: Live Readings
- Temperature, Humidity, Pressure (top row)
- Particulate Matter (PM1, PM2.5, PM10)
- CO₂ levels from multiple sensors
- VOC measurements
- WiFi status indicator (bottom-left)
- Current time and date (bottom-right)

### Page 1: 1-Hour Graphs
Historical graphs with 20-minute grid intervals

### Page 2: 24-Hour Graphs
Historical graphs with 6-hour grid intervals

## 🌐 WiFi Status Indicator

The WiFi status is shown in the bottom-left corner with a colored dot:

- 🔴 **Red**: WiFi disabled
- 🟠 **Orange**: WiFi enabled but not connected
- 🟢 **Green**: WiFi connected

## 🔍 Troubleshooting

### Display shows no time

**Symptom**: Clock shows `--:--`

**Solution**: The time will appear once SNTP synchronization is complete (usually 5-30 seconds after WiFi connection). Ensure your time servers are accessible.

### WiFi indicator always red

**Symptom**: Status dot remains red despite WiFi connection

**Solution**: This version uses the internal ESP32 WiFi state. If you're using an older ESPHome version (< 2024.x), you may need to update.

### Sensors show "NA"

**Symptom**: Sensors display "Not Available"

**Solution**: 
1. Check physical connections (I²C pull-ups, UART wiring)
2. Verify sensor addresses via I²C scan in logs
3. Ensure sensors are powered correctly (3.3V/5V as required)

### Flash fails on Windows

**Symptom**: `PermissionError` or port access issues

**Solution**:
1. Install USB drivers (CH340 or CP210x depending on your board)
2. Hold BOOT button during connection
3. Try a different USB cable (data-capable, not charge-only)
4. Use lower baud rate: `upload_speed: 115200` in `platformio.ini`

### Python/pip not found

**Symptom**: `'python' is not recognized` or `'pip' is not recognized`

**Solution**:
1. Install Python 3.12 from [python.org](https://www.python.org/downloads/)
2. **Check "Add Python to PATH"** during installation
3. Restart terminal/command prompt
4. Verify: `python --version` and `pip --version`

## 📚 Project Structure

```
SensorBox_v3/
├── packages/
│   ├── colors.yaml          # Color definitions
│   ├── commons.yaml         # ESP32 & API configuration
│   ├── display.yaml         # Display logic & rendering
│   ├── fonts.yaml           # Font definitions
│   ├── globals.yaml         # Global variables
│   ├── graphs.yaml          # Graph configurations
│   ├── interfaces.yaml      # UART, I²C, SPI setup
│   ├── sensors.yaml         # Sensor configurations
│   └── wifi.yaml            # WiFi & time settings
├── sensor-box-ha.yaml       # Main configuration file
├── secrets.yaml             # User credentials (not in git)
└── README.md                # This file
```

## 🙏 Credits

- **Tom Sanladerer** - Original SensorBox V2 PCB design ([Printables](https://www.printables.com/))
- **Guy Turcotte** - Base ESPHome configuration
- **ESPHome Community** - Framework and support
- **Contributors** - Bug fixes and enhancements

### Key Improvements in V3

- Fixed SNTP time synchronization for ESP-IDF framework
- Enhanced WiFi status with 3-state indicator (red/orange/green)
- Moved WiFi indicator to bottom-left with "Wi-Fi:" label
- Added `--:--` placeholder before time sync
- Optimized display rendering performance
- Modularized configuration into packages
- Swiss timezone and NTP server configuration

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/wermala/SensorBox_v3/issues)
- **Discussions**: [GitHub Discussions](https://github.com/wermala/SensorBox_v3/discussions)
- **Tom's Original Project**: [Printables](https://www.printables.com/)

---

**Made with ❤️ in Switzerland** 🇨🇭
