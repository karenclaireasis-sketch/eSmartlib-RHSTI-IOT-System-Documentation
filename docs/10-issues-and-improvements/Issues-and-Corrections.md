# Issues and Corrections

## Issue Log
| No. | Category | Issue | How it was found | Effect |
|-----|----------|-------|------------------|--------|
| 1 | Connectivity | Wi-Fi did not work | ESP32 could not reach the server on the local network during testing | ESP32 could not send data to the server directly |
| 2 | Security | Device key was too short | Review of the device authentication | Authentication was weak |
| 3 | Scanner / data | The GM65's end-of-scan character was not known at first | Scans were not read as complete IDs | A scan could be cut off or not recognized |

## Corrections
| Issue | Correction | Date | Done by | Result |
|-------|-----------|------|---------|--------|
| 1 | Switched to USB serial with a Python bridge that forwards scans to the server by HTTP POST | Nov 28, 2026 | Rada and Asis | Scans now reach the server, and attendance, borrow, and return records are saved |
| 2 | Replaced the key with a 40-character device key | Nov 28, 2026 | Rada and Asis | Requests are accepted only with the correct key |
| 3 | Firmware now reads until the scanner's end character before sending the ID | Nov 28, 2026 | Asis | Each scan arrives as one complete ID |

## Problems by Type
| Type | Problems found |
|------|----------------|
| Hardware | None found |
| Software | None found |
| Connectivity | Wi-Fi failure (issue 1) |
| Sensor reading | None found |
| Security and data | Short device key (issue 2) |
