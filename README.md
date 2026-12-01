# Air Quality Monitoring System

An embedded edge-computing project that measures and displays real-time indoor air quality using an MQ-135 sensor, along with temperature and humidity readings from a DHT11 sensor. Everything runs locally on an Arduino Uno — no internet connection required.

## Features

- Fully offline operation, no internet connectivity needed
- Edge computing for real-time air quality monitoring
- MQ-135 sensor for detecting air pollutants
- DHT11 sensor for temperature and humidity measurement
- 16x2 LCD display (I2C) for real-time data visualization

## How It Works

```mermaid
flowchart LR
    A[MQ-135<br/>Gas Sensor] --> C[Arduino Uno]
    B[DHT11<br/>Temp/Humidity Sensor] --> C
    C --> D[16x2 I2C LCD]
    C --> E[Serial Monitor]
```

The Arduino reads pollutant levels from the MQ-135 and temperature/humidity from the DHT11, then outputs the combined readings to the LCD display and over Serial.

![Air quality system diagram](images/air_quality_system_diagram.png)

## Components Used

| Component | Details |
|---|---|
| Microcontroller | Arduino Uno |
| Gas sensor | MQ-135 (Air Quality Sensor) |
| Temperature & humidity sensor | DHT11/DHT22 |
| Display | 16x2 LCD with I2C module |
| Power supply | 9V battery or adapter |

## Setup Instructions

1. Connect the sensors to the Arduino Uno according to the circuit diagram.
2. Upload the firmware (`firmware/air_quality_system_code.cpp`) using the Arduino IDE.
3. Install the necessary libraries:
   ```bash
   Install DHT, MQ135, LiquidCrystal_I2C libraries
   ```
4. Assemble the components into an enclosure for deployment.
5. View real-time air quality, temperature, and humidity readings on the LCD display.

## Data Visualization

The LCD display (I2C) provides instant data output.

## Usage

- Indoor air quality monitoring
- Smart homes and workspaces
- Industrial air pollution monitoring
- Classrooms and public spaces

## Future Enhancements

- Battery/solar-powered air quality station
- Additional gas sensors for wider pollutant detection
- Data logging with SD card for long-term analysis

## Repository Structure

```text
Air_Quality_Monitoring_System/
├── firmware/
│   └── air_quality_system_code.cpp
├── images/
│   └── air_quality_system_diagram.png
└── README.md
```
