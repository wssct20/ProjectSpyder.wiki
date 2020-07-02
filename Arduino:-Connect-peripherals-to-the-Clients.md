___Please note that these connections are only valid if you have not made any changes in the client code.___

## Client Overview

| Sensors            | Actuators                 |
|--------------------|---------------------------|
| Button             | LED                       |
| Color Sensor       | RGB-LED                   |
| Rotation Sensor    | Addressable RGB-LED Strip |
| Temperature Sensor | Digital Output            |

## Connection of the individual clients

### Button
| Client | ESP32 |
|--------|-------|
| Pin1   | GPIO4 |
| Pin2   | GND   |

### LED
| Client | ESP32 |
|--------|-------|
| +      | GPIO5 |
| -      | GND   |

### RGB-LED
| Client        | ESP32  |
|---------------|--------|
| red channel   | GPIO19 |
| green channel | GPIO18 |
| blue channel  | GPIO5  |
| GND           | GND    |

### Addressable RGB-LED Strip
| Client | ESP32  |
|--------|--------|
| +5V    | -      |
| GND    | GND    |
| Din    | GPIO5  |

| Client | External power supply |
|--------|-----------------------|
| +5V    | 5V DC                 |
| GND    | 0V DC                 |

**⚠Pay attention to the current required by the Strip**

### Color sensor
| Client | ESP32  |
|--------|--------|
| LED    | GPIO23 |
| INT    | -      |
| SDA    | GPIO21 |
| SCL    | GPIO22 |
| 3V3    | -      |
| GND    | GND    |
| VIN    | 3V3    |

###  Rotation Sensor
| Client | ESP32  |
|--------|--------|
| Vin    | 3V3    |
| 3vo    | -      |
| GND    | GND    |
| SDA    | GPIO21 |
| SCL    | GPIO22 |
| RST    | -      |
| PS0    | -      |
| PS1    | -      |
| INT    | -      |
| ADR    | -      |

### Temperature Sensor
| Client | ESP32 |
|--------|-------|
| +      | 3V3   |
| -      | GND   |
| out    | GPIO5 |

### Digital Output
| Client | ESP32 |
|--------|-------|
| +      | GPIO5 |
| -      | GND   |

---
There are already ideas for more clients, we will see what the future brings.