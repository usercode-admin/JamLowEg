# ESP32-C3 + E01-ML01DP5 (nRF24L01) RF Hardware Prototype

> **Legal & Authorization Notice:** This project is intended strictly for authorized security research, radio-frequency (RF) lab testing, and hardware prototyping in controlled environments where you have explicit permission. Transmitting RF interference or disrupting wireless communications without proper authorization may violate local laws and regulations.

---

## Overview

This hardware prototype pairs an **ESP32-C3** microcontroller with an **EBYTE E01-ML01DP5** (nRF24L01-based) 2.4 GHz transceiver module and an **MP1584EN** DC-DC buck converter to supply a clean, regulated **3.3 V** rail for RF operations.

### Key Components
* **MCU:** ESP32-C3
* **RF Module:** E01-ML01DP5 (nRF24L01)
* **Step-Down Regulator:** MP1584EN Buck Module
* **Decoupling & Bulk Capacitors:** `100nF` ceramic, `100µF` electrolytic (or `470µF` per wiring reference), and `10µF` + `100nF` on the buck input rail

---

## Diagram & PCB Layout

### Wiring & System Diagram
![Wiring & System Diagram](./digital.png)

### PCB Layout (`ESP32-C3 + NRF24L01 REV 1.0`)
![PCB Layout](./pcb.png)

* **PCB Fabrication & Gerber Files:** [PCB Fabrication / Gerber Files](./pcb/)

### Hardware Notes
* **Board Revision & Layout:** Based on the `ESP32-C3 + NRF24L01 REV 1.0 (2026)` layout, grouping the RF transceiver (`U2`), buck converter (`U3`), and MCU (`U1`) along a compact board profile with an SMA antenna connector at the top edge and matched SPI routing.
* **Power Integrity:** High-frequency nRF24L01 TX/RX bursts can introduce supply ripple. Placing low-ESR decoupling (`100nF`) and bulk capacitance (`100µF`) directly at the E01 `VCC`–`GND` pins—alongside input filtering (`10µF` + `100nF`) at `MP1584EN` `VIN+`/`VIN−`—helps stabilize the `3.3 V` rail and reduce ground bounce.
* **Common Ground & Lead Length:** Keep the `MP1584EN VOUT+` to `E01 VCC` connection short and thick to minimize voltage drop, and tie `MP1584EN VIN−` and `ESP32 GND` to a shared ground reference.
* **Pre-Power Verification:** Always verify that `MP1584EN VOUT+` is trimmed and measured at **`3.3 V`** *before* connecting the E01 module for the first time to prevent overvoltage damage.

---

## Pinout & Wiring Reference

*Exact GPIO assignments on the ESP32-C3 depend on your board pinout and firmware configuration; verify your silkscreen/pin map before soldering.*

| Source / Subsystem | Signal / Pin | Destination / Subsystem | Signal / Pin | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **ESP32-C3** | `VBUS` (`5V`) | **MP1584EN** | `VIN+` | 5 V input supply to buck converter |
| **MP1584EN** | `VIN−` | **ESP32-C3** | `GND` | Shared common ground reference |
| **MP1584EN** | `VOUT+` (`3.3V`) | **E01-ML01DP5** | `VCC` | Short, heavy gauge wire; verify `3.3 V` first |
| **MP1584EN** | `VOUT−` (`GND`) | **E01-ML01DP5** | `GND` | Module ground return |
| **ESP32-C3** | `SCK` (GPIO) | **E01-ML01DP5** | `SCK` | SPI clock line |
| **ESP32-C3** | `MISO` (GPIO) | **E01-ML01DP5** | `MISO` | SPI master-in / slave-out |
| **ESP32-C3** | `MOSI` (GPIO) | **E01-ML01DP5** | `MOSI` | SPI master-out / slave-in |
| **ESP32-C3** | `CE` (GPIO) | **E01-ML01DP5** | `CE` | Chip enable (TX/RX mode control) |
| **ESP32-C3** | `CSN` (GPIO) | **E01-ML01DP5** | `CSN` | SPI chip select (active low) |

---

## Assembly Checklist

- [ ] 1. Solder a `100nF` ceramic capacitor close to the `VCC`–`GND` pins of the E01 module (underside of the module).
- [ ] 2. Solder a `100µF` electrolytic capacitor right next to the ceramic capacitor across the same two points.
- [ ] 3. Solder `10µF` + `100nF` ceramic capacitors close to the `VIN+` / `VIN−` pins of the `MP1584EN`.
- [ ] 4. Solder the `MP1584` `VOUT+` wire to `VCC` of the E01 module (use a thick, short wire).
- [ ] 5. Solder the `MP1584` `VOUT−` wire to `GND` of the E01 module.
- [ ] 6. Solder a common ground wire: `MP1584 VIN−` ↔ `ESP32 GND`.
- [ ] 7. Solder the `5V` wire: `ESP32 VBUS` pin → `MP1584 VIN+`.
- [ ] 8. Solder the 5 signal wires: `SCK`, `MISO`, `MOSI`, `CE`, `CSN`.
- [ ] 9. **Measure `VOUT+ = 3.3V`** before plugging in/connecting the E01 module for the first time.

<br><br><br>

<p align="center">Source code is under unofficial development</p>
