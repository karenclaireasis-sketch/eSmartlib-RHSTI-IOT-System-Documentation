# ESP32 Microcontroller

## Role
The ESP32 receives the decoded text from the GM65 over UART and sends it to the PC through USB serial, where the Python bridge picks it up. The same USB cable powers it.

## Specifications
| Item | Detail |
|------|--------|
| Board | ESP32 DevKit |
| Processor | Dual-core 32-bit |
| Logic level | 3.3 V |
| Radios | Wi-Fi and Bluetooth (not used in the final design) |
| Interfaces used | UART (scanner), USB serial (PC) |
| Power input | 5 V through USB |

## Firmware
| Item | Detail |
|------|--------|
| Language | C++ |
| Environment | Arduino IDE, ESP32 board package by Espressif (board: ESP32 Dev Module) |
| Libraries | None external; uses the built-in `HardwareSerial` |
| Source file | `esp32_gm65-scan.ino` (in the System Repository) |

**What the firmware does**
1. Starts the serial ports (UART to the scanner, USB serial to the PC).
2. Waits for data from the GM65.
3. Reads until the scanner's end-of-scan character so the ID is complete.
4. Cleans the text (removes line endings).
5. Sends the ID through USB serial to the PC.

## Uploading the Firmware
1. Install the ESP32 board package in Arduino IDE.
2. Open the firmware from the System Repository.
3. Select the board and COM port.
4. Upload, then open the serial monitor.
5. Scan a QR code and confirm the ID appears.

## Why It Was Chosen
Widely available, low cost, has several UART ports, is easy to program in Arduino IDE, and has Wi-Fi for a future direct connection.

## Design Changes
| Version | Change | Reason |
|---------|--------|--------|
| 1 | ESP32 sent data to the server over Wi-Fi | Original design |
| 2 | ESP32 sends data over USB serial to a Python bridge | Wi-Fi did not work during development |
| 2 | Device key replaced with a 40-character key | The earlier key was too short |
