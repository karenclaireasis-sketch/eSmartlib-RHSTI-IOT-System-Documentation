# Communication and Connectivity

## Links
| Link | From | To | Technology | Data |
|------|------|----|------------|------|
| 1 | GM65 scanner | ESP32 | UART, 9600 bps 8N1 | Decoded QR text |
| 2 | ESP32 | PC (Python bridge) | USB serial | Scanned ID |
| 3 | Python bridge | PHP server | HTTP POST | Scanned ID and 40-character device key |
| 4 | PHP server | Web page | HTTP response | Result message and sound |

## Network Setup
The scanner node plugs into the server PC by USB. The PC runs the Python bridge, Apache/PHP, and the database, and the bridge posts to the local server. The prototype is meant for a local setup on one PC. Offline or remote use was not tested.

## Why Wi-Fi Was Replaced by USB Serial
The ESP32 was first meant to send scans straight to the server over Wi-Fi. During development it could not reach the server on the local network, so the group switched to USB serial with a Python bridge. A direct Wi-Fi connection remains a planned improvement.

## Troubleshooting
| Problem | Likely cause | What to do |
|---------|--------------|------------|
| Nothing appears after a scan | USB link disconnected or the bridge is not running | Check the cable and start or restart the bridge |
| Serial port not found | Wrong COM port, loose cable, or charge-only cable | Check Device Manager and use a data cable |
| Scan read but not saved | Apache or MySQL stopped, or wrong endpoint in the bridge | Start both in XAMPP and check the endpoint setting |
| Server rejects the scan | QR not registered, or device key missing or wrong | Register the QR and check the key in the bridge config |
| Scanner does not read | Dirty or damaged code, poor light, wrong distance | Reprint the code or adjust distance and light |
