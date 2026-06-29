# 🌿 Smart Plant Mood Monitor

**Arduino-Based Soil & Light Sensing with OLED Display**

A fun, personality-driven IoT project that gives a plant a "voice." Two analog sensors read soil moisture and ambient light, and an OLED display reports the plant's mood — thriving, thirsty, cold, or sleepy — based on the combined readings.

| | |
|---|---|
| **Software** | Cirkit Designer |
| **Microcontroller** | Arduino UNO (ATmega328P) |
| **Language** | C++ (Arduino Framework) |
| **Display** | OLED 128×64 I2C Monochrome (SSD1306, address `0x3C`) |
| **Update Interval** | Every 2 seconds |

---

## Table of Contents

- [Overview](#overview)
- [Components Required](#components-required)
- [Circuit Connections](#circuit-connections)
- [Mood Decision Logic](#mood-decision-logic)
- [Arduino Source Code](#arduino-source-code)
- [Code Explanation](#code-explanation)
- [Cirkit Designer Simulation Steps](#cirkit-designer-simulation-steps)
- [Learning Outcomes](#learning-outcomes)
- [Conclusion](#conclusion)

---

## Overview

The Smart Plant Mood Monitor continuously measures soil moisture and ambient light levels using two analog sensors. Based on the combined sensor readings, the system selects one of four mood states and displays a corresponding message on an OLED screen — letting the plant "tell you" whether it's thriving, thirsty, cold, or sleepy.

**Mood states:** `Cold & Thirsty` · `Water Me Please` · `Sleepy` · `I Feel Great`

---

## Components Required

| # | Component | Specification / Role | Pin / Address | Qty |
|---|-----------|----------------------|----------------|-----|
| 1 | Arduino UNO | ATmega328P, 5V, 14 digital + 6 analog I/O | Central MCU | 1 |
| 2 | SparkFun Soil Moisture Sensor | Analog output, measures soil conductivity | A0 | 1 |
| 3 | Photoresistor (LDR) Module | Analog output, measures ambient light | A1 | 1 |
| 4 | OLED 128×64 I2C Display | SSD1306 controller, monochrome, 3.3–5V | SDA/SCL (I2C) | 1 |
| 5 | Resistors (200 Ω) | Current limiting for sensor signal lines | — | 2 |
| 6 | Breadboard | Full-size, for component interconnection | — | 1 |
| 7 | Jumper Wires | Male-to-Male for all connections | — | Many |
| 8 | USB Cable | Type-A to Type-B, powers Arduino via PC | — | 1 |

### Required Libraries

- `Wire.h` — I2C communication
- `Adafruit_GFX.h` — graphics primitives
- `Adafruit_SSD1306.h` — OLED driver

---

## Circuit Connections

**Soil Moisture Sensor**
- VCC → 5V rail (breadboard)
- GND → GND rail (breadboard)
- SIG → Arduino **A0** (via 200 Ω resistor)

**LDR (Photoresistor) Module**
- VCC → 5V rail
- GND → GND rail
- AO → Arduino **A1** (via 200 Ω resistor)

**OLED Display**
- VDD → 3.3V or 5V rail
- GND → GND rail
- SDA → Arduino **A4** (Hardware I2C SDA)
- SCL → Arduino **A5** (Hardware I2C SCL)

---

## Mood Decision Logic

The Arduino evaluates both sensor readings in real time and maps them to one of four moods:

| Soil Moisture | Light Level | OLED Message |
|---|---|---|
| < 300 (Dry) | < 300 (Dark) | `Cold & Thirsty!` |
| < 300 (Dry) | ≥ 300 (Bright) | `Water Me Please!` |
| ≥ 300 (Moist) | < 300 (Dark) | `Sleepy zzz...` |
| ≥ 300 (Moist) | ≥ 300 (Bright) | `I Feel Great!` |

### Simulation Cases (Cirkit Designer)

1. **Cold & Thirsty** — Soil < 300, Light < 300 → both readings low, plant is cold and thirsty.
2. **Water Me Please** — Soil < 300, Light ≥ 300 → soil dry but light adequate, plant needs water.
3. **Sleepy** — Soil ≥ 300, Light < 300 → soil moist but dark, plant is resting.
4. **I Feel Great** — Soil ≥ 300, Light ≥ 300 → both readings good, plant is happy and healthy.

---

## Arduino Source Code

```cpp
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

int soilPin = A0;
int lightPin = A1;

void setup() {
  Serial.begin(9600);
  display.begin(SSD1306_SWITCHCAPVCC, 0x3C);
  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  display.display();
}

void setMood(String line1, String line2) {
  display.clearDisplay();
  display.setTextSize(1);
  display.setCursor(10, 0);
  display.println("Plant Mood");
  display.drawLine(0, 10, 127, 10, SSD1306_WHITE);
  display.setTextSize(2);
  display.setCursor(10, 20);
  display.println(line1);
  display.setTextSize(1);
  display.setCursor(10, 50);
  display.println(line2);
  display.display();
}

void loop() {
  int soil = analogRead(soilPin);
  int light = analogRead(lightPin);

  if (soil < 300 && light < 300) {
    setMood("Cold &", "Thirsty!");
  } else if (soil < 300 && light >= 300) {
    setMood("Water", "Me Please!");
  } else if (soil >= 300 && light < 300) {
    setMood("Sleepy", "zzz...");
  } else {
    setMood("I Feel", "Great! JAY");
  }

  delay(2000);
}
```

---

## Code Explanation

### Library Includes & Display Object
- `Wire.h` enables I2C communication between the Arduino and the OLED display.
- `Adafruit_GFX.h` provides graphics primitives (text, lines, shapes).
- `Adafruit_SSD1306.h` is the driver library for the SSD1306 OLED controller.
- The `display` object is created at 128×64 resolution, I2C address `0x3C`.

### `setup()`
- `Serial.begin(9600)` opens the serial port for optional debug monitoring.
- `display.begin()` initializes the OLED and clears it before the main loop starts.

### `setMood()` Helper Function
- Accepts two message strings as parameters.
- Clears the OLED, draws a title ("Plant Mood") and a horizontal separator line.
- Renders `line1` at text size 2 (large) and `line2` at text size 1 (small), then calls `display.display()` to push the buffer to the screen.

### `loop()`
- `analogRead(A0)` reads raw soil moisture (0–1023); values below 300 indicate dry soil.
- `analogRead(A1)` reads ambient light via the LDR module; values below 300 indicate darkness.
- A 2-level `if/else` chain evaluates both readings and calls `setMood()` with the appropriate message.
- `delay(2000)` waits 2 seconds before the next reading cycle.

---

## Cirkit Designer Simulation Steps

1. Open [Cirkit Designer](https://www.cirkitdesigner.com) and create a new project.
2. Add an **Arduino UNO** from the component library to the canvas.
3. Add a **SparkFun Soil Moisture Sensor** and connect `VCC→5V`, `GND→GND`, `SIG→A0` via a 200 Ω resistor.
4. Add a **Photoresistor (LDR) Module** and connect `VCC→5V`, `GND→GND`, `AO→A1` via a 200 Ω resistor.
5. Add an **OLED 128×64 I2C display** and connect `VDD→5V`, `GND→GND`, `SDA→A4`, `SCL→A5`.
6. Open the Code Editor, select Arduino, and paste the sketch from [Arduino Source Code](#arduino-source-code).
7. Add the `Adafruit_GFX` and `Adafruit_SSD1306` libraries in the Libraries panel.
8. Click **Simulate** — adjust the soil and light sensor sliders to cycle through all four mood cases.
9. Observe the OLED message change with each 2-second update.

---

## Learning Outcomes

- Reading multiple analog sensors (soil moisture + LDR) on separate Arduino analog pins.
- I2C communication protocol for interfacing the OLED SSD1306 display.
- Conditional logic (multi-variable `if/else`) for sensor-driven decision making.
- Modular function design (`setMood`) to keep `loop()` clean and readable.
- Hands-on simulation experience with Cirkit Designer, including library management.

---

## Conclusion

The Smart Plant Mood Monitor demonstrates how multiple environmental sensors can be fused to drive an expressive, human-readable output. By combining soil moisture and light readings with an OLED display, the project creates an engaging, personality-driven interface that communicates plant status at a glance. The Cirkit Designer simulation validates all four operational scenarios before any physical hardware is required, making it an ideal rapid-prototyping exercise for embedded IoT development.

---

*Smart Plant Mood Monitor | Simulated in Cirkit Designer*
