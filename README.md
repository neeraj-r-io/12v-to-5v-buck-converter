# Dual-Channel 5V Power Distribution Board (11.1V 3S to 5V)

A custom point-to-point soldered **power distribution hub** built on a perforated (zero) PCB to step down an **11.1V (3S) Li-ion battery pack** into two independent, regulated **5V DC** power rails for microcontrollers, sensors, and servo/actuator loads.

![Dual 5V Buck Converter Board Test](images/power-board-test.jpg)

---

## Why Dual Buck Converters?
In robotics and embedded builds, sharing a single 5V rail between sensitive logic (microcontrollers/sensors) and high-current loads (servos/motors) often causes voltage dips and brownouts. Using two dedicated **LM2596 step-down converters** fed from a common 11.1V input isolates the rails while keeping thermal dissipation low compared to linear regulators.

---

## Hardware & Bill of Materials
| Component | Specification | Role |
| :--- | :--- | :--- |
| **Power Source** | 11.1V 3000mAh (3S) Li-ion Battery Pack | Primary portable DC supply |
| **Input Interface** | DC Barrel Jack + Rocker Switch | Safe power connection and master isolation switch |
| **Step-Down Regulators** | 2× LM2596 DC-DC Buck Converter Modules | Independent 11.1V → 5.0V voltage regulation |
| **Output Filtering** | Electrolytic Decoupling Capacitor | Smooths output ripple and handles transient current spikes |
| **Board & Connectors** | Perforated (Zero) PCB + Male Header Pins | Point-to-point soldered power bus and modular 5V/GND rails |

---

## Testing & Verification
- **Input Supply:** 11.1V nominal (3S Li-ion pack)
- **Measured Output:** **4.99V DC** verified on digital multimeter after potentiometer calibration
- **Status Indicators:** Both onboard regulator LEDs active with clean, stable rail distribution across header pins
