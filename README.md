# University Student Information Management System

A web-based student information system built for an **Advanced Database Management Systems** project. It manages student records, courses, course registration, examination results and fee payments, and demonstrates advanced database concepts on MariaDB.

## Features

**Student**
- Self-registration: the system issues a unique registration number (e.g. `IT/007/2026`)
- Log in to view personal details, programme cost, payments, results and registered courses
- Register for courses

**Lecturer**
- See own courses and the students registered in them
- Enter and update marks for their own students only

**Administrator**
- Dashboard with totals, grade distribution and fee collection
- View all students, lecturers, courses, registrations, results, payments and programmes
- Record fee payments, add lecturers and courses, reset passwords

## Database concepts demonstrated

| Concept | Implementation |
|---|---|
| Normalization | Seven tables in Third Normal Form (3NF) |
| Stored procedures | `sp_student_profile`, `sp_fee_balance`, `sp_register_student` |
| Triggers | `trg_results_bi`, `trg_results_bu` reject marks outside 0-100 and assign grades |
| Views | `v_student_results`, `v_fee_statement` |
| Indexing | `idx_students_last_name`, plus unique and foreign-key indexes |
| Security | `sims_admin` and `sims_lect` accounts with least-privilege grants; hashed passwords; CSRF protection |
| Backup and recovery | `mysqldump` and phpMyAdmin export/import |

**Tables:** `programmes`, `students`, `lecturers`, `courses`, `registrations`, `results`, `payments`

## Tech stack

PHP 8 · MariaDB 10.4 · XAMPP · phpMyAdmin · HTML/CSS

## Setup

1. Install [XAMPP](https://www.apachefriends.org/) and start **Apache** and **MySQL**.
2. Create the `university_sims` database and import the database scripts (`sql/01` to `sql/05`) in phpMyAdmin.
3. Run `sql/07_system_upgrade.sql` in the phpMyAdmin SQL tab.
4. Copy this folder to `C:\xampp\htdocs\`.
5. Open `http://localhost/university_sims_system/setup.php` once and click **Set initial passwords**.
6. Open `http://localhost/university_sims_system/`.

Edit `config.php` if your MySQL user, password or ports differ.

## Demo accounts

| Role | Login | Password |
|---|---|---|
| Student | `CS/001/2024` | `Welcome@123` |
| Lecturer | `j.kamau@uni.ac.ke` | `Welcome@123` |
| Admin | `admin` | `Admin@2026` |

These are demo credentials for coursework only. Change them before any real use.

## Project structure

```
config.php            settings
setup.php             one-time setup
index.php             home page
register.php          student registration
login.php             login for all roles
student/              student portal
lecturer/             lecturer portal
admin/                admin dashboard
includes/app.php      shared database, security and layout code
assets/style.css      styling
sql/                  database scripts
```

## Screenshots

_Add screenshots of the registration page, student portal, lecturer marks page and admin dashboard here._

## Author

Ringer Martin Kiama, BSc Information Technology, Kirinyaga University
