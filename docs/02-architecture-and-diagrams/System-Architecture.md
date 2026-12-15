# System Architecture

The system has six layers, from the physical QR code to the librarian's screen.

```mermaid
flowchart LR
    A[QR code<br/>student ID or book] --> B[Scanner node<br/>GM65 + ESP32]
    B -- USB serial --> C[Python bridge<br/>on server PC]
    C -- HTTP POST --> D[PHP web app<br/>Apache / XAMPP]
    D -- SQL --> E[(MySQL / MariaDB)]
    E --> F[Librarian dashboard<br/>records and reports]
    D -- result and sound --> G[Scan result page]
```

## Layers
| Layer | Components | Passes data to the next layer by |
|-------|------------|----------------------------------|
| Sensing | Printed QR code, GM65 scanner | UART to the ESP32 |
| Device | ESP32 with C++ firmware | USB serial to the PC |
| Gateway | Python bridge on the server PC | HTTP POST to the PHP server |
| Application | PHP on Apache (XAMPP) | SQL queries |
| Data | MySQL / MariaDB | Read by the dashboard |
| Presentation | Browser dashboard and scan page | HTTP response (result and sound) |

## Integration Summary
The GM65 is wired to the ESP32, which runs the firmware. The ESP32 is plugged into the server PC, which also runs the Python bridge, Apache/PHP, and the database. The dashboard is served by the PHP application. The system works only while the PC, the USB link, and the Python bridge are all running.

## Design Change
The first design sent scans straight from the ESP32 to the server over Wi-Fi. Because Wi-Fi did not work during development, the final design routes data through USB serial and a Python bridge. See [Issues and Corrections](../10-issues-and-improvements/Issues-and-Corrections.md).
