# eSmartlib-RHSTI-IOT-System-Documentation

Documentation Repository for the eSmartlib RHSTI IoT System. This repository contains the group's project and technical documentation.

**Project:** IoT-Based Library Borrowing and Returning System Using QR Codes and Scanner, with Time-In/Time-Out Attendance
**School:** Mabini Colleges, Inc., Daet, Camarines Norte | BS Computer Science (Block A) | Internet of Things, Final Defense
**Adviser:** Aeron Dave C. Enova

**Official Consolidated Documentation (Google Docs):** [paste link here]

## Project Summary

A GM65 QR scanner and ESP32 read QR codes on student IDs and books and send them over USB serial to a Python bridge on the server PC. The bridge forwards each scan by HTTP POST to a PHP web app (Apache/XAMPP), which saves time-in/time-out, borrow, and return records in MySQL/MariaDB. The librarian views records and reports on a browser dashboard.

## Group Members

| Name | Role |
|------|------|
| Karen Claire Asis | Project Manager / Documentation / Python Bridge Developer / Hardware Engineer |
| Ahron Melvin Rada | Lead Developer (Backend) / Firmware Developer / Hardware Engineer |
| Johnloyd Sulit | Database Developer / Hardware Engineer |
| Francis Bacos | Database Developer / Report Development / Tester / QA |
| Charles Kenneth Lacheca | Database Developer / Demo and Preparation |
| King Jasper Lozano | Firmware Developer / Hardware Engineer |
| Jake Laguador | Python Bridge Developer / Frontend Developer / Report Development |
| Tim Jaztin Sarte | Hardware Engineer |
| Ken James Era | Frontend Developer |
| Eduard Entong | QR Codes and Data Preparation |
| Alexander Turla | Tester / QA |
| Johncarlo Agripa | Troubleshooting and Integration |

## Contents

1. [Project Documentation](docs/01-project-documentation/)
2. [System Architecture and Diagrams](docs/02-architecture-and-diagrams/)
3. [Hardware Specifications and Bill of Materials](docs/03-hardware-specs-and-bom/)
4. [Sensor and Microcontroller Documentation](docs/04-sensors-and-microcontroller/)
5. [Technical Implementation Documentation](docs/05-technical-implementation/)
6. [Testing Procedures and Results](docs/06-testing/)
7. [User and Technical Manuals](docs/07-manuals/)
8. [Deployment Records](docs/08-deployment-records/)
9. [User and Stakeholder Feedback](docs/09-feedback/)
10. [Issues, Corrections, and Improvements](docs/10-issues-and-improvements/)
11. [Other Relevant Documents](docs/11-other-documents/)

## Related Repository

Code Repository: [eSmartlib-RHSTI-System](https://github.com/karenclaireasis-sketch/eSmartlib-RHSTI-System)

## Security Note

Real device keys, passwords, and configuration files are **not** stored in this repository.

---
*Last updated: December 2026*
