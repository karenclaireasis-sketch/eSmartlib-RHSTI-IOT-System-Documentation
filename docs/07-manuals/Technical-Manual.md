# Technical Manual

For the librarian, technician, or maintainer.

## Installation and Start-Up
See [Setup and Installation](../05-technical-implementation/Setup-and-Installation.md) for the full installation steps and the daily start-up and shut-down checklist.

## Folder and File Guide
| Item | Contents |
|------|----------|
| `esp32_gm65-scan.ino` | ESP32 firmware (C++) |
| `scan-bridge.py` | Python bridge and its configuration |
| `api/` | PHP scan endpoints (`scan.php`, `scan_event.php`, `scan_feed.php`, `scan_mode.php`) |
| Web app | PHP application and dashboard |
| `database/` | SQL scripts |
| `README.md` | Installation and usage summary |

## Maintenance
- Back up the database regularly, for example with a phpMyAdmin export.
- Replace damaged QR codes and keep a record of each reprint.
- Change the device key and database password if they may have been exposed.
- Note the software versions before updating anything.
- Clean the scanner window with a soft dry cloth.

## Troubleshooting
See the troubleshooting table in [Communication and Connectivity](../05-technical-implementation/Communication-and-Connectivity.md) and the [Issues and Corrections](../10-issues-and-improvements/Issues-and-Corrections.md) log.

## Security Reminders
- Never upload passwords, keys, or configuration files with real values to GitHub.
- Do not expose the server to the public internet without proper security.
- Limit dashboard access to the librarian and authorized staff.
- Use student data only for library purposes.
