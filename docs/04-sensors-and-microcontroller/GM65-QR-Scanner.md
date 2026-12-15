# GM65 QR Scanner Module

## Role
The GM65 is the only sensing element in the node. Every attendance, borrow, and return record starts with a GM65 scan. It reads the QR code and outputs the decoded text to the ESP32 over UART, so no image processing is needed on the microcontroller.

## Specifications
| Item | Detail |
|------|--------|
| Type | Embedded barcode / QR code reader module |
| Interface | UART (TTL serial) |
| Baud rate | 9600 bps, 8 data bits, no parity, 1 stop bit |
| Supply voltage | 5 V |
| Operating current | about 240 to 280 mA |
| Reading distance | about 5 inches |

## Measuring Performance
The GM65 does not measure a physical quantity, so its performance is judged by read reliability: how many scans are read correctly on the first try. Results are in [Test Results](../06-testing/Test-Results.md).

## Why It Was Chosen
- Outputs plain text over UART, which keeps the firmware simple.
- Affordable and available from local electronics suppliers.
- Works with the group's QR format (`STU`, `BK`, `TCH`).
