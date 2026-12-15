# Setup and Installation

## Requirements
| Item | Requirement |
|------|-------------|
| Server PC | Windows, with a free USB port |
| Software | XAMPP (Apache, PHP, MySQL/MariaDB), Python with `pyserial` and `requests`, Arduino IDE |
| Hardware | ESP32, GM65 scanner, data-capable USB cable, wiring per [Hardware Connection Diagram](../02-architecture-and-diagrams/Hardware-Connection-Diagram.md) |
| Browser | Chrome or Edge |

## Steps
1. **Get the code.** Clone the System Repository.
2. **Install XAMPP** and start Apache and MySQL.
3. **Create the database.** Import the SQL script with phpMyAdmin.
4. **Deploy the web app.** Copy the PHP application into the XAMPP `htdocs` folder.
5. **Configure the app.** Enter the database name, username, password, and the 40-character device key in the configuration file (never commit real values).
6. **Flash the ESP32** with the firmware.
7. **Wire the hardware** as shown in the connection diagram.
8. **Install bridge dependencies** with `pip`.
9. **Configure the bridge** (serial port, baud rate, endpoint URL, device key).
10. **Run the bridge:** `py scan-bridge.py`
11. **Test** by scanning a registered QR code and checking the web page.

## Daily Start-Up and Shut-Down
| Start-up | Shut-down |
|----------|-----------|
| 1. Plug in the scanner node | 1. Stop the Python bridge |
| 2. Start Apache and MySQL | 2. Stop Apache and MySQL |
| 3. Run the Python bridge | 3. Unplug the scanner node |
| 4. Open the web page | |
| 5. Test with one scan | |
