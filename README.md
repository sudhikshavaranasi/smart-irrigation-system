# Smart Irrigation System using Arduino

## Overview

This project implements a **Smart Irrigation System** using an Arduino that automatically waters plants based on soil moisture levels and water availability.

The system ensures:

* Plants are watered only when the soil is dry 
* Water is available before turning on the pump 
* Overwatering is prevented 

---

## Components Required

* Arduino Uno (or compatible board)
* Soil Moisture Sensor
* Water Level Sensor (analog)
* Relay Module
* Water Pump
* Breadboard & Jumper Wires
* Power Supply

---

##  Working Principle

The system continuously reads:

* **Soil Moisture Level**
* **Water Availability**

Based on these readings:

*  Pump turns **ON** when soil is dry *and* water is available
* Pump turns **OFF** when soil is wet *or* water is not available

---

##  Pin Configuration

| Component            | Arduino Pin |
| -------------------- | ----------- |
| Soil Moisture Sensor | A0          |
| Water Sensor         | A1          |
| Relay Module         | 7           |

---

## Logic Explanation

### Pump ON Condition

```
Soil is DRY AND Water is PRESENT
```

### Pump OFF Condition

```
Soil is WET OR Water is NOT PRESENT
```

---

## 🔧 Threshold Values

| Parameter       | Value | Description                    |
| --------------- | ----- | ------------------------------ |
| Dry Threshold   | 700   | Soil considered dry above this |
| Wet Threshold   | 450   | Soil considered wet below this |
| Water Threshold | 300   | Water presence detection       |

> Note: These values may vary depending on your sensor and soil type. Calibrate before use.

---

## Code

```cpp
int soilPin = A0;     
int waterPin = A1;    
int relayPin = 7;     

int dryThreshold = 700;
int wetThreshold = 450;
int waterThreshold = 300;

bool pumpState = false;

void setup() {
  Serial.begin(9600);

  pinMode(relayPin, OUTPUT);
  digitalWrite(relayPin, HIGH);

  Serial.println("SMART IRRIGATION SYSTEM STARTED");
  delay(2000);
}

void loop() {
  int soilValue = analogRead(soilPin);
  int waterValue = analogRead(waterPin);

  Serial.print("Soil: ");
  Serial.print(soilValue);
  Serial.print(" | Water: ");
  Serial.println(waterValue);

  if (soilValue > dryThreshold && waterValue > waterThreshold && pumpState == false) {
    digitalWrite(relayPin, LOW);
    pumpState = true;
    Serial.println("DRY + WATER → Pump ON");
  }

  else if ((soilValue < wetThreshold || waterValue < waterThreshold) && pumpState == true) {
    digitalWrite(relayPin, HIGH);
    pumpState = false;
    Serial.println("WET or NO WATER → Pump OFF");
  }

  if (soilValue > dryThreshold) {
    Serial.print("Soil: DRY | ");
  } else if (soilValue < wetThreshold) {
    Serial.print("Soil: WET | ");
  } else {
    Serial.print("Soil: OK | ");
  }

  if (waterValue > waterThreshold) {
    Serial.println("Water: PRESENT");
  } else {
    Serial.println("Water: NOT PRESENT");
  }

  Serial.println("--------------------------");

  delay(1000);
}
```

---

## How to Test

1. Insert soil sensor into dry soil → observe values
2. Add water → check value changes
3. Adjust threshold values accordingly
4. Ensure relay activates only under correct conditions

---

## Features

* Automatic irrigation system
* Prevents water wastage
* Protects pump from dry running
* Real-time monitoring via Serial Monitor

---

## Future Improvements

* Add LCD display for live data
* Integrate IoT (mobile monitoring)
* Use solar power for sustainability
* Add humidity & temperature sensors

---

## Output Example

```
Soil: 750 | Water: 500
DRY + WATER → Pump ON
Soil: DRY | Water: PRESENT
--------------------------
```

---

##  Author

* Sudhiksha Varanasi
* Suravi Vijay Joshi
* Praneetha Sreedharala

---

## 📜 License

This project is open-source and free to use for educational purposes.
