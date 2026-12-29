# E-Notice

A digital notice board system for colleges and universities, built with PHP and MySQL. E-Notice keeps students and teachers updated with announcements, exam schedules, events, and holidays — anytime, anywhere — replacing the physical notice board.

## Features

**For users (students/teachers):**
- Sign up and log in
- View notices, events, exam schedules, and holidays
- Notifications for new updates
- Submit complaints and reach out to the admin
- Manage profile, password, and settings

**For admin:**
- Dashboard to manage the system
- Add, edit, and view notices and holidays
- Manage events and exams
- Approve user requests
- View and handle complaints
- Manage profile, password, and settings

Email functionality is integrated using PHPMailer, and file uploads are supported.

## Tech Stack

- **Backend:** PHP (MySQLi)
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript, Bootstrap 5, Bootstrap Icons
- **Mail:** PHPMailer

## Project Structure

```
E-Notice/
├── admin/        # Admin panel: dashboard, notices, events, exams,
│                 # holidays, approvals, complaints, settings
├── user/         # User area: notices, events, exams, holidays,
│                 # notifications, complaints, profile, settings
├── auth/         # Login, signup, logout
├── db/
│   ├── connection.php   # Database connection
│   └── enotice.sql      # Database schema
├── assets/       # CSS and JavaScript
├── phpmailer/    # PHPMailer library
├── uploads/      # Uploaded files
└── index.php     # Landing page
```

The database includes tables for `users`, `students`, `teachers`, `notices`, `events`, `exams`, `subjects`, `holidays`, and `complaints`.

## Getting Started

### Prerequisites

- A local PHP/MySQL server such as XAMPP or WAMP (Apache + MySQL + PHP)

### Installation

```bash
git clone https://github.com/Kannan-01/E-Notice.git
```

1. Move the project folder into your server's web root (for example, `htdocs` in XAMPP).
2. Start Apache and MySQL.
3. Import `db/enotice.sql` into MySQL (for example, through phpMyAdmin) to create the tables.
4. Update the database credentials in `db/connection.php` to match your local MySQL setup.
5. Open the project in your browser, for example `http://localhost/E-Notice`.

## Author

**Kannan** — [github.com/Kannan-01](https://github.com/Kannan-01)
