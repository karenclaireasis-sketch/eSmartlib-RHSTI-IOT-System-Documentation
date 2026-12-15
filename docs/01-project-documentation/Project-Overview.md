# Project Overview

## Project Title
**IoT-Based Library Borrowing and Returning System Using QR Codes and Scanner, with Time-In/Time-Out Attendance** (eSmartLib RHSTI)

| Item | Detail |
|------|--------|
| School | Mabini Colleges, Inc., Daet, Camarines Norte |
| Course | BS Computer Science (Block A), Internet of Things |
| Adviser / Instructor | Aeron Dave C. Enova |
| Priority area | Education (SDG) |
| Target setting | School library |
| Project type | IoT-enabled library borrowing/returning and attendance information system |
| Proposal date | October 23, 2026 |
| Final defense paper | December 1, 2026 |

## Background
School libraries normally need to record two things: who comes in and out, and which books are borrowed or returned. When these are written in separate logbooks, the same details get typed or written again and again, records can be incomplete, and it is hard to see attendance and borrowing together.

eSmartLib RHSTI joins both tasks in one system. A QR scanner node reads the QR code on a student ID or a book, the scan is sent to a web application, and the record is saved in a single database that the librarian can search and report on.

## Problem Statement
- How can library attendance be recorded digitally with QR codes?
- How can borrowing and returning be saved consistently, with the book status updated?
- How can time-in, time-out, and transaction times be captured automatically?
- How can the librarian view attendance, book availability, and reports in one place?
- How can a connected scanner talk to the application and get a result back?

## Objectives
**General objective:** Automate library borrowing, returning, and attendance using QR codes and an IoT scanner.

**Specific objectives:**
1. Record the time-in and time-out of library users.
2. Log borrowed and returned books and update book status.
3. Provide a librarian dashboard and reports.

## Intended Users
| User | Use of the system |
|------|-------------------|
| Librarian / administrator | Registers books and users, monitors scans, views records and reports |
| Students and teachers | Scan QR codes to time in/out and to borrow or return books |
| School management | Reads attendance and borrowing summaries when authorized |
| Project team | Sets up, tests, and maintains the prototype |

## Why It Is an IoT System
A physical action (scanning a QR code) is captured by a connected device, sent to a server, processed and stored, and answered with an on-screen result and sound. This sense, transmit, process, store, and respond cycle is what makes the project an IoT solution.

## Major Functions
| Module | Function |
|--------|----------|
| QR scanning node | Reads student and book QR codes through the GM65 and ESP32 |
| Attendance | Saves time-in and time-out |
| Borrow and return | Saves transactions and updates book status |
| Book availability | Shows whether each book is available or borrowed |
| Dashboard and reports | Displays records and reports for the librarian |

## Expected Outputs
- Saved time-in/time-out records
- Saved borrow and return records with updated book status
- On-screen result and sound after each scan
- Records and reports on the librarian dashboard
