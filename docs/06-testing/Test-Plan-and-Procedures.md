# Test Plan and Procedures

## Test Information
| Item | Detail |
|------|--------|
| Tester | King Jasper Lozano |
| Date | December 3, 2026 |
| Hardware tested | ESP32, GM65, USB cable |
| Evidence kept | Screenshots, serial logs, database records, photos |

## Procedures
**1. Scanner functionality.** Scan printed student and book QR codes one at a time at normal distance, mark each as read or not read on the first try, and compute the scan success rate.

**2. Device-to-server connectivity.** Start Apache, MySQL, and the bridge. Scan a code and confirm the bridge receives it and the server responds. Scan at intervals and count lost scans or disconnections.

**3. Attendance.** Scan a registered student QR to save a time-in. Scan again to save the time-out on the same record. Check the database and dashboard.

**4. Borrow.** Scan a registered student, then an available book. Confirm the transaction is saved and the book becomes borrowed.

**5. Return.** Scan the student, then the borrowed book. Confirm the return is saved and the book becomes available.

**6. Invalid input.** Scan an unregistered student, an unregistered book, and a non-library QR code. Try borrowing an already-borrowed book. Each should be rejected with a clear message and no wrong record saved.

**7. Response time.** Measure the time from scan to result on the web page, and note the slowest result.

**8. Dashboard and reports.** Confirm the figures on the dashboard and reports match the database.

**9. Security check.** Send a scan without the device key and confirm it is rejected.
