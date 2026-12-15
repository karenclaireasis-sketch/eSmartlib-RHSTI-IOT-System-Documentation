# Hardware Connection Diagram

## Connections
| Link | From | To | Medium | Purpose |
|------|------|----|--------|---------|
| 1 | GM65 QR scanner | ESP32 | UART, 4 wires | Sends decoded QR text to the microcontroller |
| 2 | ESP32 | Server PC | USB cable | Sends the scanned ID and powers the node |

## Wiring (TX and RX are crossed)
| GM65 pin | Wire color | ESP32 pin | Signal |
|----------|-----------|-----------|--------|
| VCC | Red | 5V | Power |
| GND | Black | GND | Ground |
| TX | Yellow | GPIO 16 (RX2) | Scanner data to ESP32 |
| RX | Green | GPIO 17 (TX2) | ESP32 commands to scanner |

## Serial Settings
| Setting | Value |
|---------|-------|
| Scanner to ESP32 | 9600 bps, 8 data bits, no parity, 1 stop bit (8N1) |
| ESP32 UART used | Serial2 (UART2) |
| ESP32 to PC (USB serial) | 115200 bps |

## Diagram
```
GM65 QR SCANNER                      ESP32
---------------                      -----
VCC  ------------------------------> 5V
GND  ------------------------------> GND
TX   ------------------------------> GPIO 16 (RX2)
RX   <------------------------------ GPIO 17 (TX2)

ESP32 --USB cable--> SERVER PC
                     |-- Python bridge
                     |-- Apache / PHP
                     |-- MySQL / MariaDB
```

## Power
| Item | Specification |
|------|---------------|
| Source | USB port of the server PC |
| ESP32 supply | 5 V through USB |
| GM65 supply | ESP32 5V pin |
| Backup power | None |

## Setup Steps
1. Place the ESP32 and GM65 on a stable surface, with the USB cable unplugged.
2. Wire the four connections in the table above.
3. Check polarity and voltage before powering up.
4. Plug the USB cable into the ESP32 and the PC, and confirm the PC detects the COM port.
5. Start Apache and MySQL in XAMPP, then run the Python bridge.
6. Scan a test QR code and confirm the result appears on the web page.

## Safety Notes
- Check the scanner's supply voltage and logic level before wiring, to protect the ESP32 pins.
- Do not connect or disconnect wires while the board is powered.
- Keep cables away from liquids and avoid strain on the USB connector.

Photos of the actual hardware are in [Deployment Photos](../08-deployment-records/Deployment-Photos.md).
