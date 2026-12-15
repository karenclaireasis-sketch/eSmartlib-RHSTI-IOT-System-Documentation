# Implementation Overview

## How the System Works
1. A user presents a QR code to the GM65 scanner.
2. The ESP32 firmware reads the decoded ID and sends it over USB serial.
3. The Python bridge forwards it to the PHP web app by HTTP POST with the device key.
4. The PHP app decides whether the scan is attendance, a borrow, or a return, and saves it in the database.
5. The web page shows a result message and plays a sound.
6. The librarian opens the dashboard to view records and reports.

## Main Parts of the Code (System Repository)
| Part | Contents |
|------|----------|
| `esp32_gm65-scan.ino` | ESP32 firmware |
| `scan-bridge.py` | Python bridge |
| `api/` | PHP scan endpoints: `scan.php`, `scan_event.php`, `scan_feed.php`, `scan_mode.php` |
| Web app | PHP pages and dashboard |
| `database/` | SQL scripts |

Related documents: [Communication and Connectivity](Communication-and-Connectivity.md), [Database Structure](Database-Structure.md), [Security Practices](Security-Practices.md), [Setup and Installation](Setup-and-Installation.md).
