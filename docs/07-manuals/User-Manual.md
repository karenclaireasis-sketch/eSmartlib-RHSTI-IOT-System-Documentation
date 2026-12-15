# User Manual

The system records who enters and leaves the library and which books are borrowed and returned. You only need to scan QR codes. Results appear on the screen with a sound.

## Before You Start
- The scanner is plugged into the computer and the Python bridge is running (the librarian or a technician does this).
- The library web page is open in the browser.
- Your ID and the book have registered QR codes.
- Hold the QR code flat and steady, without folds, smudges, or glare.

## Student Guide
**Time-in and time-out**
1. Hold your ID QR code in front of the scanner.
2. Wait for the sound and the message on the screen.
3. The first scan confirms time-in; the next scan confirms time-out.

**Borrowing a book**
1. Scan your ID QR code.
2. Scan the QR code on the book.
3. Wait for the confirmation that the borrowing is recorded.

**Returning a book**
1. Scan your ID QR code.
2. Scan the QR code on the book.
3. Wait for the confirmation that the return is recorded and the book is available again.

## Librarian Guide
| Task | How |
|------|-----|
| Open the dashboard | Go to `http://localhost/esmartlib_rhsti` and sign in (create an account first if needed) |
| View attendance | Open the Attendance page and filter by date or student |
| View borrowing and returns | Open the Borrow page |
| Check book status | Open the Books page (available or borrowed) |
| Add a book | Open the Books page and enter the book details |
| Generate a report | Open the History page, choose the type and date range, then view, print, or export |

## Messages You May See
| Message | Meaning | What to do |
|---------|---------|------------|
| Success | The scan was saved | Continue |
| User not registered | The ID is not in the system | Ask the librarian to register it |
| Book not registered | The book has no record | Ask the librarian to register it |
| Book already borrowed | The book is not available | Choose another book or ask the librarian |
| No sound or message | The scan was not received | Rescan; if it repeats, call the librarian |

## Rules
- Do not scan another person's ID.
- Keep QR codes clean and undamaged.
- Report wrong records to the librarian.
