# Password Manager App

![PHP](https://img.shields.io/badge/Backend-PHP%208%2B%20(PDO)-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/Database-MySQL%20%2F%20MariaDB-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Frontend-Bootstrap%204.6-7952B3?logo=bootstrap&logoColor=white)
![DataTables](https://img.shields.io/badge/UI-DataTables%20%7C%20Font%20Awesome%206-00A6D6)

A lightweight web-based **Password Manager Application** built with **PHP (PDO)**, **MySQL/MariaDB**, **Bootstrap 4**, and **DataTables**. It allows users to register, sign in, manage their profile, and store, view, search, update, and delete saved account credentials from a single dashboard.

---

## Features

### User Authentication & Profile Management
- **Register & Log In** — Switch between login and registration forms on `index.php` (`endpoint/login.php`, `endpoint/add-user.php`).
- **View & Edit Profile** — View user details via modal, toggle edit mode, save changes (`endpoint/update-user.php`), or delete the account (`endpoint/delete-user.php`).
- **Session Handling** — Tracks logged-in users with PHP sessions.

### Saved Accounts (Vault) Management
- **Add Account** — Save credentials with account name, username, password, URL, and description (`endpoint/add-account.php`).
- **Interactive Accounts Table** — Search, sort, and paginate saved credentials powered by **jQuery DataTables** (`home.php`).
- **Show / Hide Passwords** — Click any password field to toggle visibility inline.
- **Edit & Delete Accounts** — Update account entries via modal (`endpoint/update-account.php`) or remove them with confirmation (`endpoint/delete-account.php`).
- **Direct Links** — Clickable URLs open saved websites in a new tab.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP (PDO with prepared statements), PHP Sessions |
| Database | MySQL / MariaDB (`password_manager_db`) |
| Frontend | HTML5, CSS3, JavaScript, Bootstrap 4.6 |
| UI Plugins | jQuery 3.5, Popper.js, DataTables 1.11.5, Font Awesome 6.4 |

---

## Project Structure

```text
password_manager/
├── assets/
│   ├── script.js               # Form toggles, modals, edit/delete handlers, password visibility
│   └── style.css               # Custom styling
├── conn/
│   └── conn.php                # PDO MySQL database connection
├── endpoint/
│   ├── add-user.php            # Register new user
│   ├── login.php               # Authenticate user
│   ├── update-user.php         # Update user profile
│   ├── delete-user.php         # Delete user account
│   ├── add-account.php         # Add saved credential
│   ├── update-account.php      # Update saved credential
│   └── delete-account.php      # Delete saved credential
├── partials/
│   ├── header.php              # HTML head & CDN stylesheets
│   ├── footer.php              # Scripts & DataTables initialization
│   └── modal.php               # Add/Edit account & user profile modals
├── index.php                   # Login & registration page
├── home.php                    # Main saved accounts dashboard
├── password_manager_db.sql     # Database schema & sample data dump
└── README.md
```

---

## Database Schema

Database name: **`password_manager_db`** (setup file: `password_manager_db.sql`)

| Table | Purpose |
|---|---|
| `tbl_user` | Stores registered user profiles (`tbl_user_id`, `name`, `phone_number`, `email_address`, `username`, `password`) |
| `tbl_accounts` | Stores saved credentials (`tbl_account_id`, `tbl_user_id`, `account_name`, `username`, `password`, `link`, `description`) |

---

## Local Setup & Run (XAMPP / WAMP / LAMP)

1. **Prerequisites**
   - [XAMPP](https://www.apachefriends.org/) (or any Apache + PHP 8+ + MySQL/MariaDB stack)

2. **Place the Project**
   - Copy or clone this repository into your web root as `password-manager-app`:
     ```bash
     git clone https://github.com/kamalrajchandran11-svg/password_manager.git password-manager-app
     ```
     > **Note:** `partials/header.php` and `partials/footer.php` reference `http://localhost/password-manager-app/assets/...`, so naming the folder `password-manager-app` inside `htdocs/` ensures styles and scripts load properly.

3. **Import the Database**
   - Start **Apache** and **MySQL** in XAMPP.
   - Open `http://localhost/phpmyadmin`.
   - Create a database named `password_manager_db`.
   - Import `password_manager_db.sql`.

4. **Check Database Credentials**
   - Default settings in `conn/conn.php`:
     ```php
     $servername = "localhost";
     $username = "root";
     $password = "";
     $db = "password_manager_db";
     ```
   - Update these values if your local MySQL server uses a password or different user.

5. **Run the App**
   - Open your browser and visit:
     ```text
     http://localhost/password-manager-app/index.php
     ```
   - Sample login included in `password_manager_db.sql`:
     - **Username:** `admin`
     - **Password:** `admin`

---

## Security Notice

This project is intended for **local learning and demonstration purposes only**:
- Passwords in `tbl_user` and `tbl_accounts` are stored in **plain text** (no `password_hash()` or symmetric encryption).
- Do not store real personal or production passwords in this application without first adding proper authentication hashing, encryption at rest, CSRF protection, and per-user query scoping (`WHERE tbl_user_id = :user_id`).

---

## Author

**Kamalraj Chandran** — [GitHub](https://github.com/kamalrajchandran11-svg)
