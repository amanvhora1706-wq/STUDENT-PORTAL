# 🎓 Student Management Portal

A web portal for newly admitted students to sign up, log in, submit registration details and upload admission documents. Built with PHP, MySQL, HTML, CSS and JavaScript.

▶️ **[Watch the demo](https://drive.google.com/file/d/11jl0fGW2x6V-pZKMh_ribex7ytgaJ6Lp/view?usp=sharing)**

## ✨ Features

- **Sign-up and login:** Passwords are hashed with `password_hash()` and checked with `password_verify()`, using prepared statements.
- **Student registration:** Collects contact and personal details and stores them in MySQL.
- **Document upload:** Accepts a photo, ID, marksheet, birth certificate and income certificate, then lists the uploaded files.
- **Profile form:** Lets students submit their name, email and password.
- **Password reset (prototype):** Demonstrates a verification-code flow using PHP sessions.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | PHP |
| Database | MySQL (managed with phpMyAdmin) |
| Local server | XAMPP |

## 👤 My Role

I led a three-person team over a three-month project. I ran requirements meetings with faculty, planned the schedule and assigned front-end and documentation work.

## 🚀 Run Locally

1. Install [XAMPP](https://www.apachefriends.org/) and start Apache and MySQL.
2. Clone this repository and copy the contents of `SOURCE CODE` into a folder inside `htdocs`.
3. Create the required databases and tables in phpMyAdmin, matching the names used in the PHP files.
4. Open `http://localhost/<your-folder>/signup.html`.

## 🔭 Planned Improvements

- Protect portal pages with login sessions
- Update existing profiles instead of creating new records
- Validate uploaded files on the server and store them securely
- Email reset codes and save new passwords to the database

> This is an academic project and is not intended for production use.
