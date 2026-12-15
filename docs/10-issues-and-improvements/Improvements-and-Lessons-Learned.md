# Improvements and Lessons Learned

## Open Technical Concern
The system depends on the PC, the USB link, and the Python bridge all running at the same time. If any one stops, scanning stops.

## Planned Enhancements
| Enhancement | Purpose | Status |
|-------------|---------|--------|
| Direct ESP32 Wi-Fi (HTTP) connection | Remove the need for the PC, USB link, and Python bridge | Planned |
| Overdue-book alerts | Notify when books are not returned on time | Planned |
| Deployment in the school library with the librarian | Test under real conditions | In progress, see [Deployment Summary](../08-deployment-records/Deployment-Summary.md) |
| Librarian login for the dashboard | Restrict access to records | Listed as future work if not yet implemented |

## Lessons Learned
Building an IoT library system showed the group that hardware, software, and communication must be tested together. The Wi-Fi failure showed the value of having an alternative way to send data, which is why the group moved to USB serial with a Python bridge. Replacing the short device key showed that device security matters. Troubleshooting these problems made the system more reliable.
