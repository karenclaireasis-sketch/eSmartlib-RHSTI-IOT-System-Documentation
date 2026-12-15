# Data Flow

```mermaid
sequenceDiagram
    participant U as User
    participant G as GM65 + ESP32
    participant B as Python bridge
    participant S as PHP server
    participant D as Database
    U->>G: Shows QR code
    G->>B: Scanned ID (USB serial)
    B->>S: HTTP POST (ID + device key)
    S->>D: Validate and save record
    D-->>S: Saved
    S-->>U: Result message and sound on web page
```

## Step by Step
1. **Scan.** The GM65 reads the QR code and sends the text to the ESP32.
2. **Transmit.** The ESP32 writes the ID to USB serial.
3. **Forward.** The Python bridge reads each line and sends it to the PHP app by HTTP POST together with the device key.
4. **Process.** The app checks the device key and whether the student or book is registered, then decides whether it is attendance, a borrow, or a return.
5. **Store.** The record is saved in MySQL/MariaDB.
6. **Respond.** The web page shows the result and plays a sound.
7. **Report.** The librarian dashboard reads the saved records.

## Workflows
| Action | What is scanned | Result |
|--------|-----------------|--------|
| Time-in / Time-out | Student QR (first scan = in, next scan = out) | Attendance record saved |
| Borrow | Student QR, then book QR | Transaction saved, book marked borrowed |
| Return | Student QR, then book QR | Return saved, book marked available |
| Unknown or invalid scan | Unregistered student/book, or book already borrowed | Rejected with a message, nothing wrong saved |
