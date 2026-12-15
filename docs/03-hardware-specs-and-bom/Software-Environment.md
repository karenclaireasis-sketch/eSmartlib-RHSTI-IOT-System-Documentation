# Software Environment

## Components
| Software | Layer | Role |
|----------|-------|------|
| C++ firmware (Arduino IDE) | Device | Reads the GM65 over UART and writes the ID to USB serial |
| Python bridge (`scan-bridge.py`) | PC | Reads USB serial and forwards each scan by HTTP POST |
| PHP web application | Server | Validates scans and saves attendance and transactions |
| Apache (XAMPP) | Server | Hosts the PHP app and dashboard |
| MySQL / MariaDB | Database | Stores users, books, attendance, and transactions |
| Browser dashboard | User interface | Shows results with sound, records, and reports |

## Tools and Versions Noted
Arduino IDE (ESP32 board package by Espressif), Python with `pyserial` and `requests`, PHP 8.3, XAMPP, MariaDB, Chrome or Edge browser.

## Environment
| Item | Detail |
|------|--------|
| Operating system | Windows |
| Web app address | `http://localhost/esmartlib_rhsti` |
| Bridge endpoint | `http://localhost/esmartlib_rhsti/api/scan.php` |
| Serial connection | USB, Windows COM port |

The source code is in the System Repository: [eSmartlib-RHSTI-System](https://github.com/karenclaireasis-sketch/eSmartlib-RHSTI-System).
