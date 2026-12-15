# Security Practices

- **Device key.** The scanner node proves its identity to the server with a 40-character device key. An earlier, shorter key was replaced because it was easy to guess.
- **No secrets in GitHub.** Keys, passwords, and configuration files with real values are never uploaded. Keep them in a config file that is excluded from the repository.
- **Change on exposure.** Change the device key and database password if they may have been exposed.
- **Registered items only.** The system accepts only registered users and QR-tagged books, and scans without the correct device key are rejected.
- **Local use.** The server is for local use. Do not expose it to the public internet without proper security.
- **Limited access.** Dashboard access is for the librarian and authorized staff.
- **Student data.** Names and attendance are personal data, used only for library purposes under the Data Privacy Act.
