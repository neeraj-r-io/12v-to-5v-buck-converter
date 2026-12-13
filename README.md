# 12v-to-5v-buck-converter
# 12V to 5V DC-DC Buck Converter

A step-down (buck) DC-DC switching regulator circuit designed to efficiently convert a **12V DC** input into a regulated **5V DC** output for powering microcontrollers, sensors, and embedded peripherals.

## Overview
Unlike linear regulators (such as the LM7805) that dissipate excess voltage as heat, a switching buck converter uses high-frequency switching, an inductor, and a freewheeling diode/synchronous switch to step down voltage with significantly higher efficiency and lower thermal loss.

- **Input Voltage ($V_{in}$):** 12V DC *(or specify your tested range, e.g., 9V–15V DC)*
- **Output Voltage ($V_{out}$):** 5.0V DC (regulated)
- **Topology:** Step-Down (Buck) Switching Converter
- **Core IC / Module:** [e.g., LM2596 / XL4015 / Discrete MOSFET + 555/PWM Controller]

---

## Circuit & Build

![Circuit Setup](images/circuit-photo.jpg)
*(Replace with your actual circuit photo or schematic screenshot)*

### Key Components (Bill of Materials)
| Component | Value / Part Number | Purpose |
| :--- | :--- | :--- |
| **Buck Regulator IC / Module** | [e.g., LM2596S-5.0 / Adjustable LM2596] | Main switching controller and internal power switch |
| **Inductor ($L_1$)** | [e.g., 33 µH / 47 µH] | Energy storage and current smoothing |
| **Schottky Diode ($D_1$)** | [e.g., 1N5822 / SS34] | Low-drop freewheeling path during switch-off |
| **Input Capacitor ($C_{in}$)** | [e.g., 100 µF / 25V Electrolytic] | Stabilizes input rail and supplies pulse current |
| **Output Capacitor ($C_{out}$)** | [e.g., 220 µF / 16V Low-ESR] | Filters switching ripple to produce clean 5V DC |
| **Feedback Network** | [e.g., 10 kΩ Potentiometer / Fixed R1 & R2] | Sets and regulates the 5.0V output reference |

---

## Testing & Verification

| Parameter | Measured Value | Notes |
| :--- | :--- | :--- |
| **Input Voltage ($V_{in}$)** | 12.0 V | Measured at input terminals |
| **No-Load Output ($V_{out}$)** | [e.g., 5.02 V] | Verified with digital multimeter |
| **Loaded Output ($V_{out}$)** | [e.g., 4.98 V] | Tested with [e.g., Arduino / LED load / resistor load] |
| **Thermal Behavior** | Minimal heating | Cool to the touch under continuous load |

![Multimeter Output Verification](images/output-voltage-test.jpg)

---

## Key Learnings & Troubleshooting
- **Capacitor Placement & Polarity:** Placed input and output decoupling capacitors as close as possible to the regulator pins to minimize voltage spikes and switching noise.
- **Load Regulation:** Verified output stability under load rather than relying solely on open-circuit multimeter readings.
- **Thermal Advantage:** Observed noticeably lower heat dissipation compared to a linear 7805 regulator dropping the same 7V difference.

---

## Repository Contents
- `images/` – Hardware build photos, schematic captures, and multimeter verification shots
- `simulation/` – Circuit simulation files *(remove line if not applicable)*
- `hardware/` – Schematic and PCB layout files *(remove line if not applicable)*
