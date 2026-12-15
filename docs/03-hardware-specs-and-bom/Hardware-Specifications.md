# Hardware Specifications

## GM65 QR Scanner Module
| Item | Detail |
|------|--------|
| Role | Reads the QR code on student IDs and books |
| Interface | UART (TTL serial), 9600 bps, 8N1 |
| Supply voltage | 5 V |
| Operating current | about 240 to 280 mA |
| Reading distance | about 5 inches |
| Codes read | QR codes (and other 1D/2D codes per its datasheet) |

## ESP32 Development Board
| Item | Detail |
|------|--------|
| Role | Receives scanner data and sends it to the PC |
| Processor | Dual-core 32-bit microcontroller |
| Logic level | 3.3 V |
| Radios | Wi-Fi and Bluetooth (not used in the final design) |
| Interfaces used | UART to the scanner, USB serial to the PC |
| Power | 5 V through USB |

## USB Cable
Carries both power and serial data between the ESP32 and the PC. It must be a data-capable cable, not charge-only.

## Printed QR Codes
Identify each registered student and each book (see [QR Code Data Format](../04-sensors-and-microcontroller/QR-Code-Data-Format.md)).

## Server PC
Windows computer running the Python bridge, Apache/PHP (XAMPP), and MySQL/MariaDB. It also supplies power to the scanner node through USB.
