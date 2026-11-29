# Setup and Installation Guide

This guide explains how to configure and run the **Attendance Management System** on a Windows computer for the first time.

It covers the required software, SQL Server configuration, connection strings, automatic database initialization, and backup/restore permissions.

---

## 1. Prerequisites

Before running the application, install the following:

### Required

- **Windows 10 or Windows 11**
- **Visual Studio 2022** with a version that supports the .NET 10 SDK and WPF development
- **.NET 10 SDK**
- **SQL Server Database Engine** (a local SQL Server instance)

### Recommended

- **SQL Server Management Studio (SSMS)** for managing and inspecting SQL Server databases.

> **Important:** Installing SSMS alone is not enough. You must install the SQL Server Database Engine and make sure its service is running.

---

## 2. Clone the Repository

Open a terminal or Command Prompt and run:

```bash
git clone https://github.com/HaiderMohammed7/AttendanceManagementSystem.git
```

Move into the project directory:

```bash
cd AttendanceManagementSystem
```

Open the solution file:

```text
AttendanceManagementSystem.slnx
```

You can open it using Visual Studio.

---

## 3. Install and Configure SQL Server

The application uses SQL Server to store course, student, lecture, and attendance information.

Before starting the application, make sure that:

1. SQL Server Database Engine is installed.
2. The SQL Server service is running.
3. You know the name of your SQL Server instance.
4. The Windows account running the application has sufficient SQL Server permissions for database initialization.

### 3.1 Find Your SQL Server Instance Name

The connection string depends on the SQL Server instance installed on your computer.

Common examples:

| SQL Server installation | Server name |
|---|---|
| Default SQL Server instance | `.` |
| SQL Server Express named instance | `.\SQLEXPRESS` |
| Localhost default instance | `localhost` |
| Localhost Express instance | `localhost\SQLEXPRESS` |

These are examples. Your actual instance name may be different.

To find it:

1. Open **SQL Server Configuration Manager** or **Windows Services**.
2. Find the SQL Server service.
3. Check its name:
   - `SQL Server (MSSQLSERVER)` indicates the default instance.
   - `SQL Server (SQLEXPRESS)` indicates an Express named instance.
4. Use the matching server name in your connection string.

---

## 4. Configure the Connection String

The connection string is stored in:

```text
AttendanceManagementSystem/appsettings.json
```

The repository currently uses this configuration:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=AttendanceManagementSystem;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

### 4.1 Change the Server Name

If your SQL Server instance is different, update the `Server` value.

For SQL Server Express, for example:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.\\SQLEXPRESS;Database=AttendanceManagementSystem;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

For a default local instance:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=AttendanceManagementSystem;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

**Connection string details:**

- `Server` identifies your SQL Server instance.
- `Database` is the application database name.
- `Trusted_Connection=True` enables Windows Authentication.
- `TrustServerCertificate=True` trusts the SQL Server certificate for this connection.

The application currently uses Windows Authentication. SQL Server therefore uses the Windows identity running the application when connecting to the database.

Save `appsettings.json` after changing the server name.

> **Security note:** Do not commit passwords, production credentials, or other secrets to a public repository. The checked-in connection string uses Windows Authentication and does not contain a SQL password.

---

## 5. Database Initialization and Migrations

You do not need to create the application database or its tables manually.

When the application starts, it automatically runs Entity Framework Core migrations:

```csharp
await dbContext.Database.MigrateAsync();
```

The database name is:

```text
AttendanceManagementSystem
```

### Required SQL Server Permissions

The Windows account used to run the application must be able to:

- Connect to the selected SQL Server instance.
- Create the application database if it does not exist.
- Apply the pending migrations and create or update the required tables.

If database initialization fails, verify the SQL Server service, instance name, connection string, and SQL Server permissions.

### Startup Diagnostics

If database initialization fails, the application writes additional diagnostic information to:

```text
startup-diagnostics.log
```

The file is written to the application's startup directory. The application also displays a database initialization error message.

---

## 6. Run the Application

After completing the previous steps:

1. Open `AttendanceManagementSystem.slnx` in Visual Studio.
2. Wait for NuGet package restoration to finish.
3. Set the WPF application project as the startup project if it is not already selected.
4. Build the solution.
5. Run the application using **F5** or **Start**.

On the first successful launch, the application initializes the database automatically through EF Core migrations.

---

## 7. Configure the Backup Directory

The application supports SQL Server database backups using native `.bak` files.

> **Important:** SQL Server writes the backup file using the identity of the **SQL Server Database Engine service account**, not necessarily the Windows account running the application.

This is a common reason for backup operations to fail with an access-denied error.

### 7.1 Create a Dedicated Backup Folder

Create a folder on the computer running SQL Server, for example:

```text
C:\SqlBackups
```

The folder must already exist before you select a backup filename in the application.

### 7.2 Find the SQL Server Service Account

Identify the account used by the SQL Server Database Engine service:

1. Open **SQL Server Configuration Manager** or **Windows Services**.
2. Locate your SQL Server service.
3. Open its Properties.
4. Select the **Log On** tab.
5. Check the account shown there.

Common examples:

| SQL Server instance | Possible service account |
|---|---|
| Default instance | `NT Service\MSSQLSERVER` |
| SQL Server Express | `NT Service\MSSQL$SQLEXPRESS` |

These are examples only. Always check the actual account configured on your computer.

### 7.3 Grant Folder Permissions

After identifying the service account:

1. Right-click `C:\SqlBackups`.
2. Select **Properties**.
3. Open the **Security** tab.
4. Click **Edit**, then **Add**.
5. Enter the SQL Server service account you identified.
6. Click **Check Names** and confirm that Windows resolves the account.
7. Grant the account **Modify** permission.
8. Apply the changes.

The SQL Server service account needs permission to create and write backup files in this folder.

> **Important:** Granting permission only to your personal Windows account is not sufficient. SQL Server performs the actual backup file operation using its own service account.

### 7.4 Select a Backup Location

When creating a backup in the application:

1. Open the database management section.
2. Choose the backup operation.
3. Select a location inside the folder configured above.
4. Use the `.bak` extension.

Example:

```text
C:\SqlBackups\AttendanceBackup.bak
```

The application checks that the destination directory exists, that the backup filename uses the `.bak` extension, and that the destination file does not already exist.

---

## 8. Backup and Restore

The application uses SQL Server's native backup and restore commands.

### 8.1 Creating a Backup

When a backup is created:

- SQL Server creates a `.bak` file.
- The backup is written to the selected location.
- The SQL Server service account must have permission to write to that location.
- The destination folder must already exist.
- The destination filename must not already exist.

### 8.2 Restoring a Backup

The restore workflow is designed to protect the current database:

1. The application checks that the selected backup file exists and uses the `.bak` extension.
2. It creates a safety backup of the current database.
3. It checks the selected backup's metadata and verifies the backup.
4. It restores the selected backup to a temporary database.
5. It checks that the restored database contains the required application tables.
6. It switches the restored database into the application database name.
7. It preserves the previous database under a different name.

The previous database is not automatically deleted after a successful restore.

> **Important:** Do not manually delete the preserved database until you have confirmed that the restored database contains the data you need.

### Restore File and SQL Server Permissions

For restore operations:

- The Windows account running the application must be able to access the selected `.bak` file because the application checks that the file exists.
- The SQL Server service account must be able to read the backup file.
- SQL Server must be able to write to its configured default data and log directories when creating the temporary restored database.
- The Windows account used by the application must have sufficient SQL Server permissions to perform the backup, restore, database verification, and database-switch operations.

The backup file path must be accessible to both the application and the SQL Server service. This guide assumes the application and SQL Server are running on the same computer.

---

## 9. Troubleshooting

### Database initialization failed

**Possible causes:**

- SQL Server Database Engine is not installed.
- The SQL Server service is stopped.
- The instance name in the connection string is incorrect.
- Windows Authentication is not configured as expected.
- The Windows account does not have sufficient SQL Server permissions.

**What to check:**

1. Confirm that SQL Server is running.
2. Verify the instance name.
3. Check `appsettings.json`.
4. Verify the Windows account's SQL Server permissions.
5. Review `startup-diagnostics.log` in the application's startup directory.

### Cannot connect to SQL Server

Check the `Server` value in the connection string.

For example, if your instance is SQL Server Express, you may need:

```text
Server=.\SQLEXPRESS
```

instead of:

```text
Server=.
```

### Backup failed: Access is denied

**Cause:** The SQL Server service account does not have sufficient filesystem permissions for the selected backup directory.

**Solution:**

1. Create a dedicated folder such as `C:\SqlBackups`.
2. Find the actual SQL Server service account.
3. Grant that account **Modify** permission on the folder.
4. Try creating the backup again.

Remember that the Windows account running the application and the SQL Server service account are not necessarily the same account.

### Backup failed: Directory does not exist

The selected backup directory must already exist.

Create the directory before selecting the backup destination in the application.

### Backup failed: The destination file already exists

The application does not overwrite an existing backup file.

Choose a different filename or select another destination.

### Restore failed

Check the following:

- The selected file exists and has a `.bak` extension.
- The file is a valid SQL Server backup.
- The backup belongs to the `AttendanceManagementSystem` database.
- The SQL Server service account can read the backup file.
- SQL Server can write to its configured default data and log directories.
- The Windows account running the application has sufficient SQL Server permissions for the restore workflow.

The application is designed to preserve the current database during the restore workflow. Read the displayed error message before attempting another restore.

---

## 10. Additional Notes

- The application is a Windows desktop application built with WPF.
- SQL Server Database Engine must be available whenever the application needs to access its database.
- The database is initialized automatically through Entity Framework Core migrations.
- Keep regular backups of your database.
- Do not publish database backup files containing real student information.

---

**Repository:** [Attendance Management System](https://github.com/HaiderMohammed7/AttendanceManagementSystem)
