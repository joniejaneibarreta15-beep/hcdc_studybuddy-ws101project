# HCDC StudyBuddy
### Campus Skill-Swap & Peer Tutoring Hub

## Project Description

HCDC StudyBuddy is a web-based platform designed for Holy Cross of Davao College (HCDC) BSIT students from 1st to 4th year. It allows students to share their skills, apply as tutors, take qualifying tests, and request peer tutoring sessions.

The platform also provides an admin dashboard for managing users, tutor applications, skills, and tutoring sessions.

## Team Members

1. Abonero, Nikki
2. Arcilla, Rj
3. Devilla, Jenny Ann
4. Ibarreta, Jonie Jane
5. Prado, Awren Faith

## Technologies Used

- **Frontend:** HTML, CSS, JavaScript, Bootstrap
- **Backend:** PHP
- **Database:** MySQL
- **Local Server:** XAMPP
- **Libraries:** Composer, PHPMailer, Google API Client

## Installation and Setup Guide

Follow these instructions to run HCDC StudyBuddy on a fresh XAMPP installation.

### Prerequisites

Install the following software:

- XAMPP (PHP and MySQL)
- Composer
- Web browser (Google Chrome recommended)

### Step 1: Install XAMPP

1. Download and install XAMPP from https://www.apachefriends.org/.
2. Open the XAMPP Control Panel.
3. Start the following services:
   - Apache
   - MySQL

### Step 2: Copy the Project

1. Locate your XAMPP installation folder.
2. Open the `htdocs` directory.

   Example:
   `C:\xampp\htdocs\`

3. Copy or clone the HCDC StudyBuddy project into the directory.

   The project folder should look like this:

   `C:\xampp\htdocs\hcdc_studybuddy`

### Step 3: Import the Database

1. Open your browser.
2. Visit http://localhost/phpmyadmin/.
3. Click **New** to create a database.
4. Enter the database name:

   `hcdc_studybuddy`

5. Select the newly created database.
6. Click the **Import** tab.
7. Choose the project's SQL database file.
8. Click **Import** or **Go** to execute the SQL file.
9. Wait for the successful import confirmation.

### Step 4: Configure the Database Connection

1. Open the project folder.
2. Locate the database configuration file.
3. Update the database credentials according to your XAMPP configuration.

Example configuration:

```php
$host = "localhost";
$dbname = "hcdc_studybuddy";
$username = "root";
$password = "";
```

Make sure the database name and credentials match your local MySQL configuration.

### Step 5: Install Project Dependencies

1. Open Command Prompt or VS Code terminal.
2. Navigate to the project directory:

```bash
cd C:\xampp\htdocs\hcdc_studybuddy
```

3. Install the required Composer dependencies:

```bash
composer install
```

### Step 6: Configure Application Settings

Before using the application:

1. Configure the required email settings in the appropriate configuration file.
2. Configure Google OAuth credentials if Google Sign-In is enabled.
3. Make sure all required configuration files are present.
4. Do not upload private credentials, passwords, API secrets, or email configuration files to a public GitHub repository.

### Step 7: Run the Application

1. Make sure Apache and MySQL are running in XAMPP.
2. Open your browser.
3. Visit:

   http://localhost/hcdc_studybuddy/

4. Log in using the default administrator account below.

## Default Admin Account

Use the following account for administrator testing:

| Account Details | Value |
|---|---|
| Role | Administrator |
| Email | [ADMIN EMAIL] |
| Password | [ADMIN PASSWORD] |

**Important:** Replace the placeholders with the actual administrator credentials created in your database.

For security purposes, change the default password after your first login. Never use a real administrator password in a public repository.

## Main Features

### 1. Student Account Management
- Student registration and login.
- Restricted registration for HCDC BSIT students from 1st to 4th year.
- Profile management and profile picture upload.
- Password change and password reset through email.
- Google Sign-In authentication.

### 2. Tutor Application and Qualification
- Students can apply to become tutors.
- Applicants must take a qualifying test.
- Automatic test score calculation.
- Minimum passing score of 7 out of 10 (70%).
- Admin approval is required before qualified tutors can publish their skills.

### 3. Skill Management
- Tutors can add, edit, and delete their skills.
- Skill categorization.
- Skill descriptions and availability schedules.
- Uploading of study materials in PDF format.

### 4. Tutoring Session Management
- Students can browse available tutoring skills.
- Students can request tutoring sessions.
- Tutors can approve or reject session requests.
- Session cancellation and completion tracking.

### 5. Admin Dashboard
- Manage student accounts.
- Review tutor applications.
- Monitor qualifying test results.
- Manage and monitor tutoring sessions.
- View pending, approved, rejected, completed, and cancelled sessions.

### 6. Security and Validation
- Password hashing.
- Session-based authentication.
- Role-based access control.
- Form validation and error handling.
- Secure file upload validation.
- Protected configuration files.

## Project Information

**Project Name:** HCDC StudyBuddy  
**Project Type:** Web-Based Application  
**Institution:** Holy Cross of Davao College  
**Target Users:** HCDC BSIT Students (1st–4th Year)  
**Database:** MySQL

---

*HCDC StudyBuddy – Learn Together, Grow Together.*
