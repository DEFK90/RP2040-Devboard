# MY RP2040 Custom Devboard

A breadboardfriendly devboard I'm building aroud the Raspberry Pi **RP2040** in KiCad. It has USB C for power and drag and drop UF2 flashing,QSPI flash memory,  status LEDs, and pin headers that drop straight into a breadboard.

# What's on the Board
- **Chip:** `RP2040` (dual-core ARM Cortex-M0+, `QFN-56`)
- *USB:* `USB-C` for `5V` power and flashing firmware over USB
- **Memory & Clock:** QSPI flash (`W25Q16` or `W25Q32`) + a `12 MHz` crystal
- **Layout:** Breadboard DIP style with two `1×20` (`2.54 mm`) headers

# Parts Breakdown

| Block | Part | Footprint
| **MCU** | `RP2040` | QFN-56-1EP_7x7mm_P0.4mm | Main microcontroller |
| **Flash** | `W25Q16JVUXIQ` / `W25Q32` | `SOIC-8` / `USON-8` | Holds UF2, C/C++, or MicroPython code |
| **Clock** | `12 MHz` Crystal + `2× 22pF` | `SMD 3225` + `0603` | Clock source for the chip and USB |
| **Regulator** | `AMS1117-3.3` / `XC6206P332MR` | `SOT-223` / `SOT-23` | Drops `5V` USB power to `3.3V` |
| **USB** | `USB-C` Receptacle + `2× 5.1kΩ` | `16-pin SMD` + `0603` | `5V` power and `D+`/`D-` data lines |
| **Buttons** | `BOOTSEL` & `RESET` switches | `SMD Tactile Switch` | Enter bootloader mode and reset the board |
| **LEDs** | Power LED + User LED (`GP25`) | `0603` / `0805` | Power check and a basic blink LED |
| **Headers** | `2× 1×20` Pin Headers | `2.54 mm` pitch | Breaks out GPIOs, power, and SWD on a breadboard |

# Checklist
- [x] Started the KiCad project (`RP2040_Devboard`)
- [ ] Wired up the schematic (power, USB-C, crystal, QSPI flash, decoupling caps, headers)
- [ ] Passed ERC with 0 errors
- [ ] Laid out the PCB, routed USB + power, and poured ground
- [ ] Passed DRC with 0 errors
- [ ] Exported Gerbers, drill files, BOM, and CPL

# Repo Layout
- `RP2040_Devboard.kicad_pro` — Kicad project file
- `RP2040_Devboard.kicad_sch` — Schematic
- `RP2040_Devboard.kicad_pcb` — PCB layout
- `fab/` — Gerbers, drills, BOM, and CPL files *(once exported)*

## Code & Firmware
Since it uses the standard RP2040 setup (`12 MHz` crystal, QSPI flash, and a `BOOTSEL` button), it works with:
- **Raspberry Pi Pico C/C++ SDK**
- **MicroPython & CircuitPython**
- **Arduino RP2040 cores**
