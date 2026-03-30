# 16-Channel Multiplexed Line Sensor Library

## Key Features

* **Multiplexer Control:** Reads 16 sensors using only 1 analog pin and 4 digital select pins ($S_0-S_3$).
* **Auto-Calibration:** Built-in 10-second routine to map individual sensor sensitivity (Min/Max).
* **Non-Volatile Storage:** Saves calibration data to **EEPROM** to skip calibration on every power-up.
* **Weighted Average Algorithm:** Provides a precise line position ranging from **0 to 15,000**.
* **Loss-of-Line Memory:** If the robot loses the line, it remembers the last known side (Left/Right) to assist in recovery.
* **Debug Tools:** Easy Serial printing of normalized values and EEPROM data.
* **Kalman Filter:** To smooth out the LinePosition the Kalman filter can be used, but it must be tunned.

## 🛠 Pin Configuration

| Microcontroller Pin | Multiplexer Pin | Function |
| :--- | :--- | :--- |
| **Defined in SetLineSensor** | **SIG** | Analog Signal Input |
| **Defined in SetLineSensor** | **S0** | Select Bit 0 |
| **Defined in SetLineSensor** | **S1** | Select Bit 1 |
| **Defined in SetLineSensor** | **S2** | Select Bit 2 |
| **Defined in SetLineSensor** | **S3** | Select Bit 3 |

---

## Quick Start

### 1. Call the Library
Include `LineSensor.h` in your project folder.

### 2. Basic Example
```cpp
#include "LineSensor.h"

LineSensor sensor;

void setup() {
    Serial.begin(115200);

    // Initialize: (SIG_PIN, S0, S1, S2, S3)
    sensor.SetLineSensor(A0, 2, 3, 4, 5);

    // Pass 'true' to start a 10s calibration (swing robot over line)
    // Pass 'false' to load previously saved data from EEPROM
    sensor.calibrate(true); 
}

void loop() {
    // Returns a value between 0 (far left) and 15000 (far right)
    long position = sensor.getLinePosition();

    // Visualizes the sensor array in the Serial Monitor
    sensor.SerialPrintData();
    
    delay(10);
}
