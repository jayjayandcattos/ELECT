<div align="center">

<img src="Pics/ELECT-Logo.png" alt="ELECT logo" width="120" />

# 🗳️ ELECT

**QCU Supreme Student Council Online Voting System**

A web-based electoral management and online voting platform built for the Quezon City University (QCU) Supreme Student Council elections.

[![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![jQuery](https://img.shields.io/badge/jQuery-3.6.0-0769AD?style=for-the-badge&logo=jquery&logoColor=white)](https://jquery.com/)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=for-the-badge)](LICENSE)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
  - [Voter Portal](#-voter-portal)
  - [Administrative Dashboard](#-administrative-dashboard)
  - [Security & Integrity Safeguards](#-security--integrity-safeguards)
- [Tech Stack](#-tech-stack)
- [Demo Accounts](#-demo-accounts)
- [Database Schema](#-database-schema)
- [Project Directory Structure](#-project-directory-structure)
- [Installation & Local Setup](#-installation--local-setup)
- [Usage Workflow](#-usage-workflow)
- [Security Audit & Design Safeguards](#-security-audit--design-safeguards)
- [Data & Privacy Notes](#-data--privacy-notes)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 🌟 Overview

Student elections require absolute integrity, usability, and accessibility. **ELECT** streamlines the election lifecycle at Quezon City University by eliminating paper-based ballots, enabling instant vote counting, providing voters with candidate platform visibility, and giving administrators full operational control over candidate listings, party lists, user roles, and voter logs.

This repository is published as a portfolio and reference implementation. **It ships with fictional demo data only** — see [Demo Accounts](#-demo-accounts).

---

## ✨ Key Features

### 🗳️ Voter Portal

- **Student Authentication** — Secure login using unique Student IDs and encrypted passwords.
- **Double-Voting Prevention** — Automated system verification preventing students who have already cast a vote from accessing the ballot.
- **Party List Showcase** — Browse competing political parties, their mission statements, platforms, and official logos.
- **Interactive Digital Ballot** — Dynamic candidate selection for positions such as:
  - President
  - Vice President for Operations
  - Vice President for Internal Affairs
  - Vice President for External Affairs
  - Executive Secretary
  - Treasurer
  - Auditor
  - Councilors (Membership, Internal Affairs, External Affairs, Logistics & Events, Information Dissemination, Documentaries & Reports)
- **Vote Confirmation & Thank-You Screen** — Confirmation receipt following successful ballot submission.

### 🛡️ Administrative Dashboard

- **Real-time Vote Monitoring & Tallying** — Automated, instantaneous aggregation of votes per candidate and position.
- **Printable Tally Reports** — One-click browser print integration (`window.print()`) for official election result archival.
- **Candidate Management**
  - Add candidates with position selection, party affiliation, platform details, and image uploads.
  - Edit and update existing candidate profiles.
  - Archive candidate records to soft-delete without losing historic data.
- **Partylist Management**
  - Create, edit, and manage party lists, platforms, and official emblems.
  - Soft-delete / archive obsolete party lists.
- **User & Role Management**
  - Manage voter and administrator accounts.
  - Promote / demote user roles (Admin vs. Voter).
- **Archive Vault** — View and restore archived candidates, party lists, and user records.

### 🔒 Security & Integrity Safeguards

- **Password Encryption** — Sensitive user credentials hashed using standard `BCrypt` algorithms (`password_hash` & `password_verify`).
- **Prepared SQL Statements** — Defensive database access using `mysqli` and `PDO` prepared statements to neutralize SQL Injection vulnerabilities.
- **Copy/Paste Prevention** — Disabled clipboard paste/copy on sensitive login input fields to mitigate credential leakage.
- **Session Integrity & Back-Button Shielding** — Client-side navigation lock (`history.pushState`) preventing unauthorized form resubmission or post-logout navigation.

---

## 💻 Tech Stack

| Layer | Technology | Description |
| :--- | :--- | :--- |
| **Frontend Framework** | HTML5, CSS3, Vanilla JS | Custom responsive UI styling with Google Fonts (*Saira*, *Roboto*, *Unbounded*) |
| **Client Scripts** | jQuery 3.6.0, AJAX | Dynamic page updates, modal forms, and smooth scrolling animations |
| **Backend Runtime** | PHP 8.x | Procedural and Object-Oriented server logic, session handling, and authentication |
| **Database** | MySQL / MariaDB | Relational database management system with foreign key constraints |
| **Database Access** | PHP Data Objects (PDO) & `mysqli` | Prepared statement drivers for database querying |
| **Web Server** | Apache (XAMPP / WAMP / LAMP) | Local environment serving PHP scripts |

---

## 🔑 Demo Accounts

The bundled dump at [`sql/electovs.sql`](sql/electovs.sql) seeds **fictional demo users** so the system is usable immediately after import. No real student records are included.

| Role | Student ID | Password | Notes |
| :--- | :--- | :--- | :--- |
| **Administrator** | `00-0001` | `admin123` | Full access to the admin dashboard |
| **Voter** | `00-0002` | `voter123` | Has already cast a ballot (demonstrates double-vote blocking) |
| **Voter** | `00-0003` | `voter123` | Has already cast a ballot |
| **Voter** | `00-0004` | `voter123` | Has already cast a ballot |

> **These credentials exist for local evaluation only.** Never deploy this project with the seeded accounts, and replace them before any real election. See [Data & Privacy Notes](#-data--privacy-notes).

Roles are stored numerically on `users.role_id`, where `0` = **Admin** and `1` = **Voter**. This is what the application code checks at login and on every protected admin script.

---

## 🗄️ Database Schema

The database `electovs` consists of core tables managing users, candidate entities, voting records, and archival tracking.

```mermaid
erDiagram
    ROLES ||--o{ USERS : "has"
    USERS ||--o{ VOTES : "casts"
    PARTY_LISTS ||--o{ CANDIDATES : "belongs to"
    CANDIDATES ||--o{ VOTES : "receives"

    USERS {
        int id PK
        string student_id UK
        string first_name
        string surname
        string password
        int role_id FK
        timestamp created_at
    }

    CANDIDATES {
        int candidate_id PK
        string first_name
        string surname
        string position
        string party_list
        string picture
        text platform
        datetime timestamp
    }

    PARTY_LISTS {
        int party_id PK
        string name UK
        string picture
        text platform
        datetime created_at
    }

    VOTES {
        int id PK
        string student_id FK
        int candidate_id FK
        timestamp vote_timestamp
    }

    ROLES {
        int id PK
        string role_name
    }
```

### Table Breakdown

1. `users` — Stores registered students and administrators (`role_id`: `0` = Admin, `1` = Voter).
2. `candidates` — Stores candidate names, running positions, party list affiliations, platform statements, and picture paths.
3. `party_lists` — Tracks registered political parties, emblems, and platforms.
4. `votes` — Tracks individual position selections per voter with foreign key cascade deletion for referential integrity.
5. `archived_candidates`, `archived_party_lists`, `archived_users` — Preserves soft-deleted records for audit trails and restoration.

---

## 📁 Project Directory Structure

```text
ELECT/
├── admin/                            # Administrative UI views
│   ├── A_partylists.php              # Admin partylist views
│   ├── admin-dashboard.php           # Main admin dashboard layout
│   └── admin.php                     # Sidebar navigation & AJAX module loader
├── backend/                          # Server-side APIs & module content
│   ├── HeaderAdmin.php               # Admin header template
│   ├── a-vote_monitoring.php         # Live vote tallies and printable report page
│   ├── add_candidate.php             # Candidate creation form & image upload handler
│   ├── add_party.php                 # Party list creation handler
│   ├── add_user.php                  # User registration handler
│   ├── archives.php                  # Soft-deleted records management & restoration
│   ├── candidates_management.php     # Candidate data table & controls
│   ├── dashboardcontent.php          # Admin analytics overview widgets
│   ├── db_connection.php             # Database configuration helper
│   ├── delete_candidate.php          # Candidate soft-delete / archive script
│   ├── delete_party.php              # Party list archive script
│   ├── delete_user.php               # User archive script
│   ├── edit_candidate.php            # Candidate modification form
│   ├── edit_party.php                # Party list modification form
│   ├── edit_user.php                 # User modification form
│   ├── gen_hash.php                  # Dev utility: generate a BCrypt hash
│   ├── insert_candidate.php          # Candidate insert handler
│   ├── party_lists_management.php    # Party list table & controls
│   ├── update_candidate.php          # Candidate update form
│   ├── update_candidate_process.php  # Candidate update handler
│   ├── update_role.php               # Role promotion / demotion handler
│   └── user_management.php           # User table & role management
├── css/                              # Application stylesheets
│   ├── ELECT-Styles.css              # Main voter portal stylesheet
│   ├── HeaderAdmin.css               # Admin navbar stylesheet
│   ├── admin.css                     # Admin dashboard layout styles
│   └── backend.css                   # Management tables and modal styles
├── Main/                             # Core voter frontend pages
│   ├── Header.php                    # Voter navigation header
│   ├── SSC.php                       # Supreme Student Council info section
│   ├── about.php                     # About ELECT section
│   ├── animation.js                  # UI interaction scripts
│   ├── db_connection.php             # Database connection (voter pages)
│   ├── footer.php                    # Secondary footer
│   ├── footerindex.php               # Main portal footer
│   ├── home.php                      # Main landing page & authentication logic
│   ├── login.php                     # Login widget template
│   ├── logout.php                    # Session teardown
│   └── set_seen_animation.php        # One-time intro animation flag
├── Pics/                             # System images & candidate/party assets
│   ├── candidate_pictures/           # Candidate portraits
│   ├── party_lists/                  # Party list logos
│   └── team/                         # Development team photos
├── sql/
│   └── electovs.sql                  # Schema dump + sanitized demo seed data
├── user/
│   └── logout.php                    # Voter logout handler
├── Voter_db/                         # Voting system modules
│   ├── db_connection.php             # Database connection (ballot pages)
│   ├── partylists.php                # Party list showcase container
│   ├── partylists-info.php           # Detailed party list modal view
│   ├── thanks.php                    # Post-voting confirmation screen
│   └── voter-form.php                # Digital ballot voting form
├── .gitignore
├── db_connection.php                 # Root PDO database connection configuration
├── index.php                         # Application entry point
├── LICENSE                           # Apache License 2.0
└── README.md                         # Project documentation
```

---

## ⚙️ Installation & Local Setup

### Prerequisites

- **Web Server** — [XAMPP](https://www.apachefriends.org/), WAMP, or any Apache + PHP 8.x environment.
- **Database Server** — MySQL 5.7+ or MariaDB 10.4+.
- **Web Browser** — Modern browser (Chrome, Firefox, Edge, Safari).

### Setup Instructions

1. **Clone the Repository**

   Place the project folder in your web server's document root (e.g. `C:\xampp\htdocs\ELECT`):

   ```bash
   git clone https://github.com/jayjayandcattos/ELECT.git
   ```

2. **Import the Database Schema**

   - Open **phpMyAdmin** (`http://localhost/phpmyadmin`) or your MySQL client.
   - Create a new database named `electovs`:

     ```sql
     CREATE DATABASE electovs CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
     ```

   - Import the SQL file at [`sql/electovs.sql`](sql/electovs.sql):

     ```bash
     mysql -u root -p electovs < sql/electovs.sql
     ```

3. **Configure the Database Connection**

   The project keeps four copies of the connection script — at the repo root, in `Main/`, in `backend/`, and in `Voter_db/`. Update the credentials in each to match your environment:

   ```php
   $servername = 'localhost';
   $dbname     = 'electovs';
   $username   = 'root';
   $password   = '';
   ```

4. **Launch the Application**

   - Start the Apache and MySQL modules in XAMPP.
   - Open your browser and navigate to:

     ```text
     http://localhost/ELECT/
     ```

5. **Log In**

   Use one of the seeded [demo accounts](#-demo-accounts).

---

## 🚀 Usage Workflow

### 1. Voter Flow

1. Navigate to the homepage (`http://localhost/ELECT/`).
2. Log in using your **Student ID** and **Password**.
3. View the Supreme Student Council information and explore available **Party Lists** and candidate platforms.
4. Click **VOTE NOW** to load the dynamic digital ballot.
5. Select your preferred candidates for each electoral position.
6. Submit your ballot to receive a vote confirmation. Subsequent login attempts will detect the existing vote record and prevent double-voting.

### 2. Admin Flow

1. Log in with an administrator account (`role_id = 0`).
2. Access the **Admin Dashboard** at [`admin/admin-dashboard.php`](admin/admin-dashboard.php).
3. Use the sidebar to navigate between:
   - **Dashboard** — Overview of voter participation metrics.
   - **Partylists Management** — Register new political parties and upload party emblems.
   - **Candidates Management** — Register candidates, set positions, and upload profile pictures.
   - **User Management** — Manage student voter accounts and administrative privileges.
   - **View Results** — Monitor incoming votes live by position and print certified tally reports.
   - **Archives** — Audit soft-deleted entries and restore records when necessary.

---

## 🔒 Security Audit & Safeguards Summary

| Threat Vector | Mitigation Strategy | Implementation Location |
| :--- | :--- | :--- |
| **SQL Injection (SQLi)** | PDO & MySQLi prepared statements with parameterized queries | [`Main/home.php`](Main/home.php), [`backend/`](backend) |
| **Credential Theft** | Password hashing via standard `BCrypt` | [`Main/home.php`](Main/home.php), [`backend/add_user.php`](backend/add_user.php) |
| **Double Voting** | Single-cast enforcement via `votes` table checks | [`Main/home.php`](Main/home.php), [`Voter_db/voter-form.php`](Voter_db/voter-form.php) |
| **Privilege Escalation** | Session-level `role_id` verification on administrative scripts | [`admin/admin-dashboard.php`](admin/admin-dashboard.php), [`backend/update_role.php`](backend/update_role.php) |
| **Client-Side Tampering** | Disabled copy/paste events & history push-state traps | [`Main/home.php`](Main/home.php) |

> **Note:** This is a student project built for coursework and demonstration. It has not been penetration-tested or audited for production election use. Treat the safeguards above as reasonable baseline practices, not a production-grade security guarantee.

---

## 🔐 Data & Privacy Notes

This repository is safe to browse publicly. To make that true, the following was done:

- **All voter records are fictional.** The seed dump uses demo accounts (`00-0001` … `00-0009x`) with names like *Demo Voter One*. No real student IDs, names, or password hashes are present.
- **No real ballot data is exposed.** The `votes` table contains only entries from the fictional demo voters. A secret ballot is only secret if nobody can join `student_id` to `candidate_id` — never publish a production `votes` table.
- **Candidate and party-list entries are retained** because candidate names, party names, and campaign platforms are public campaign material by nature. If you fork this and want those pseudonymized too, replace the rows in `candidates` and `party_lists` and update the matching filenames under `Pics/`.
- **Sanitized history.** If you are maintaining your own fork, note that the original commit history of this repository previously contained real student data. Sanitizing the working tree does not rewrite past commits.

If you deploy this system for a real election: change every seeded password, move database credentials out of source control (see `.gitignore`), enable HTTPS, and restrict access to the `sql/` directory.

---

## 📜 License

Distributed under the **Apache License 2.0**. See [`LICENSE`](LICENSE) for the full text.

```
Copyright 2024 Justin Christopher Rivera

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0
```

In short: you may use, modify, and redistribute this project, including commercially, provided you keep the copyright notice, include a copy of the license, and state any changes you made. The license also grants an explicit patent license and comes with no warranty.

---

## 🙏 Acknowledgments

- **Institution** — Quezon City University (QCU)
- **Project Scope** — Supreme Student Council (SSC) Online Voting System
- **Development** — Created for educational and electoral management purposes.
- **Assets** — Icons and imagery are used for academic demonstration only.

*For inquiries or system support, please contact the Quezon City University Supreme Student Council Electoral Committee.*
