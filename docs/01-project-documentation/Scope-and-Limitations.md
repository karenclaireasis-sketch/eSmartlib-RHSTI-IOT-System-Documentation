# Scope and Limitations

## Scope
- QR-based identification of students, teachers, and books
- Time-in and time-out attendance
- Borrowing and returning with automatic book-status updates
- Searchable attendance and transaction records and basic reports
- A scanner node (GM65 + ESP32) connected by USB to the server PC

## Limitations of the Current Prototype
- The scanner node is connected to the server PC by USB, and the Python bridge must be running for scans to reach the server.
- The ESP32 uses USB serial instead of direct Wi-Fi, because Wi-Fi did not work during development.
- Only registered users and QR-tagged books can be processed.
- The node has no backup power; it stops when the PC or USB link is off.
- Offline or remote operation was not designed or tested.

## Excluded Unless Separately Approved
RFID, biometrics, facial recognition, automated fines or payments, integration with outside databases, SMS notifications, cloud hosting, and a dedicated mobile app.

## Privacy
QR codes carry only the identifier the system needs (such as `STU:000123`), not personal details. Student names and attendance are personal data, so access is limited to the librarian and authorized school staff.
