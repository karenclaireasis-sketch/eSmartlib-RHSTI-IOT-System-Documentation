# Database Structure

The database (MySQL / MariaDB) has four tables.

| Table | Purpose | Main fields |
|-------|---------|-------------|
| `users` | Registered students, teachers, and the librarian | ID, name, QR value, role |
| `books` | QR-tagged books and their status | ID, title, QR value, status (available / borrowed) |
| `attendance` | Time-in and time-out records | ID, user, time in, time out |
| `transactions` | Borrow and return records | ID, user, book, borrowed at, returned at |

The field names above describe what each table stores. The exact schema is in the SQL scripts in the System Repository's `database/` folder.

## Notes
- Passwords are stored as hashed values.
- The database is imported through phpMyAdmin when installing.
- Back up the database regularly (for example, a phpMyAdmin export).
