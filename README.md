# Attendance Management System

A Windows desktop application for managing university course attendance, student records, lecture sessions, attendance statistics, and database backups.

Built with **C#**, **WPF**, **.NET 10**, **Entity Framework Core**, and **SQL Server**.

---

## Overview

The Attendance Management System is designed to help an instructor manage course attendance from a single Windows computer.

It provides a centralized way to manage students and lecture sessions, record attendance, monitor student attendance performance, generate PDF reports, and protect application data through SQL Server backup and restore operations.

The application is intended for local use by an instructor. Students do not need accounts or direct access to the system.

## Features

### Course Management
- Create and manage course information.
- Organize student and lecture records under a course.

### Student Management
- Add, edit, search, and view student records.
- Activate or deactivate students without deleting their attendance history.
- Import student information from CSV files.
- Update existing students and add new students during CSV import.

### Lecture Management
- Create and manage lecture sessions.
- Track lecture status as **Draft** or **Completed**.
- Edit attendance while a lecture is in Draft status.
- Keep completed lecture sessions read-only.

### Attendance Management
- Record students as **Present** or **Absent**.
- Save attendance changes to the database.
- Display student attendance information for each lecture.

### Dashboard and Statistics
- View active student counts.
- Monitor completed and draft lecture sessions.
- View total present and absent records.
- Identify students who have reached the attendance warning threshold.
- View individual student attendance statistics and percentages.

### PDF Reports
Generate PDF reports for:
- Course attendance.
- Individual student attendance.
- Students with attendance warnings.

### Database Backup and Restore
- Create SQL Server database backups in `.bak` format.
- Validate backup information before restoration.
- Restore a backup through a temporary database workflow.
- Preserve the previous database during the restore process.

> **Backup permission note:** SQL Server writes backup files using its Database Engine service account. The service account must have the required filesystem permissions on the selected backup folder. See the [Setup Guide](SETUP.md) for the full instructions.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| C# | Application programming language |
| .NET 10 | Application platform |
| WPF | Windows desktop user interface |
| MVVM | UI and application logic organization |
| Dependency Injection | Service and ViewModel dependency management |
| Entity Framework Core 10 | Object-relational mapping and database access |
| SQL Server | Relational database |
| EF Core Migrations | Database schema creation and updates |
| CsvHelper | CSV student data import |
| QuestPDF | PDF report generation |

---

## Architecture

The application uses the **Model-View-ViewModel (MVVM)** pattern within a single WPF project.

The project is organized into folders for the main application responsibilities:

- **Models** – application entities and data models.
- **Views** – WPF user interface.
- **ViewModels** – presentation logic and UI state.
- **Services** – application operations and business logic.
- **Interfaces** – service contracts.
- **Data** – Entity Framework Core database context and data access configuration.
- **Resources** – application resources.

Dependency Injection is used to register and provide the application's services and ViewModels.

---

## Database Design

The application uses SQL Server with four main entities:

| Entity | Description |
|---|---|
| `Course` | Stores course and academic information. |
| `Student` | Stores student information and active status. |
| `LectureSession` | Represents a lecture belonging to a course. |
| `AttendanceRecord` | Stores a student's attendance status for a lecture. |

### Main Relationships

- A course has many students.
- A course has many lecture sessions.
- A lecture session has many attendance records.
- A student has many attendance records.

`AttendanceRecord` connects a student to a lecture session and stores the attendance status.

### Database Initialization

The application uses Entity Framework Core migrations to initialize and update the database.

On application startup, it calls `Database.MigrateAsync()` to apply pending migrations. The database does not need to be created manually when the SQL Server connection and required permissions are configured correctly.

---

## Getting Started

To install the prerequisites, configure SQL Server, update the connection string, run the application, and configure backup permissions, follow the dedicated setup guide:

**[Setup and Installation Guide](SETUP.md)**

The guide includes:
- Required software.
- SQL Server instance configuration.
- Connection string setup.
- Database initialization.
- Running the WPF application.
- Backup folder permissions for the SQL Server service account.
- Backup and restore instructions.
- Troubleshooting.

---

## Project Structure

```text
AttendanceManagementSystem/
│
├── AttendanceManagementSystem.slnx
├── README.md
├── SETUP.md
├── .gitignore
│
└── AttendanceManagementSystem/
    ├── Data/
    ├── Interfaces/
    ├── Models/
    ├── Resources/
    ├── Services/
    ├── ViewModels/
    ├── Views/
    ├── appsettings.json
    └── ...
```

The exact contents may change as the project evolves.

---

## Important Notes

- This is a Windows desktop application built with WPF.
- A running SQL Server Database Engine instance is required.
- The application uses Windows Authentication by default. Your connection string may need to be updated to match your SQL Server instance.
- The Windows account running the application needs sufficient SQL Server permissions for database initialization and application operations.
- The SQL Server service account needs filesystem permissions on backup locations.
- Do not commit real student data, database backups, passwords, or other sensitive information to the repository.

For detailed instructions, see **[SETUP.md](SETUP.md)**.

---

## Repository

[Attendance Management System on GitHub](https://github.com/HaiderMohammed7/AttendanceManagementSystem)
