# Test Results

Tested on December 3, 2026 at a group member's residence by King Jasper Lozano.

## Test Case Record
| No. | Test | Expected result | Actual result | Status |
|-----|------|-----------------|---------------|--------|
| 1 | Scan student QR | ID read and sent | 4.09 s | Pass |
| 2 | Scan book QR | ID read and sent | 4.78 s | Pass |
| 3 | Connectivity | Bridge forwards to server | 1 s | Pass |
| 4 | Time-in | Time-in saved | 4.09 s | Pass |
| 5 | Time-out | Time-out saved | 2.9 s | Pass |
| 6 | Borrow | Transaction saved, book marked borrowed | 13.51 s | Pass |
| 7 | Return | Return saved, book marked available | 12.27 s | Pass |
| 8 | Unregistered user | Rejected with message | "Invalid user" | Pass |
| 9 | Unregistered book | Rejected with message | "Invalid book" | Pass |
| 10 | Already-borrowed book | Rejected or handled | "Already borrowed" | Pass |
| 11 | Dashboard accuracy | Matches database | Completed | Pass |
| 12 | Reports | Correct figures | Completed | Pass |
| 13 | Missing device key | Rejected | Rejected | Pass |

## Summary
| Measure | Result |
|---------|--------|
| Test cases passed | 13 of 13 |
| Scan success | 3 of 3 attempts |
| Slowest response | 13.51 seconds |
| Connectivity drops and lost scans | None |
| Failed tests | None |
| Test duration | 10 minutes |

## Raw Timing Log
| Attempt | Action | Read on first try | Response time (s) |
|---------|--------|-------------------|-------------------|
| 1 | Attendance | Yes | 4.09 |
| 2 | Borrowing | Yes | 13.51 |
| 3 | Returning | Yes | 12.27 |

## Notes
- All planned tests passed, but the sample was small (3 scan attempts), so the figures show that the main workflows work, not long-term reliability.
- Borrow and return took longer than attendance because they need two scans (student, then book).
