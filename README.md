# MCU-Datalogger-PCB
2-layer KiCad PCB design for a standalone ATmega328P MCU datalogger featuring an I2C Real-Time Clock (RTC) and built-in 512K non-volatile EEPROM storage.
## Key Features
* **Standalone Microcontroller:** Built around an 8-bit AVR MCU (ATmega328P) with a 16 MHz crystal oscillator and dedicated `/RESET` circuitry.
* **Accurate Timestamping:** Onboard I2C Real-Time Clock (DS1337S) paired with a 32.768 kHz watch crystal for timekeeping and periodic wake-up interrupts.
* **Non-Volatile Storage:** Built-in 512K serial EEPROM over the shared I2C bus to log sensor readings without needing an SD card or PC connection.
* **Expandable I/O & Programming:** Pin headers exposing power, GPIO/analogue sensor pins, and programming/communication interfaces (ICSP / UART).
* **2-Layer PCB Layout:** Routed with solid ground pours, decoupling capacitors near IC power pins, and verified against Design Rule Checks (DRC).

## Core Components
| Component | Function |
| :--- | :--- |
| **ATmega328P** | Main microcontroller for sensor acquisition and I2C communication |
| **DS1337S** | I2C Real-Time Clock (RTC) with programmable alarms |
| **Serial EEPROM (I2C)** | Non-volatile memory for storing timestamped sensor logs |
| **16 MHz & 32.768 kHz Crystals** | System clock for MCU and timebase for RTC |
| **Passives & Headers** | I2C pull-ups, decoupling capacitors, status LEDs, and sensor/programming headers |

## Repository Contents
* `Hardware/` – KiCad project, schematic (`.kicad_sch`), and PCB layout (`.kicad_pcb`) files.
* `Docs/` – Exported schematic PDF, Bill of Materials (`BOM.csv`), DRC report, 2D layout views, and 3D renders.

## Tools Used
* **KiCad** (Schematic Capture, 2-Layer PCB Layout, and DRC Verification)
