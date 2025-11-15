# Claims Management System (CMS)

An ASP.NET Core MVC application for managing claims with role-based access control.

## Features

- **Role-Based Access Control**: Three user roles (Lecturer, Coordinator, Manager)
- **Claim Management**: Submit, approve, and reject claims
- **File Upload**: Support for document attachments
- **SQLite Database**: Lightweight database solution

## Prerequisites

Before running this project, ensure you have:

- **.NET 8.0 SDK** or later installed
  - Download from: https://dotnet.microsoft.com/download
  - Verify installation: `dotnet --version` (should show 8.0.x or higher)
- **Visual Studio 2022** (Community, Professional, or Enterprise)
  - Download from: https://visualstudio.microsoft.com/downloads/
  - Make sure to install the "ASP.NET and web development" workload

## Setup Instructions

### Option 1: Open in Visual Studio (Recommended)

1. **Extract the ZIP file** to a folder on your computer
2. **Open Visual Studio 2022**
3. **File → Open → Project/Solution**
4. Navigate to the extracted folder and select `CMS ASSIGNMENT.sln`
5. Visual Studio will automatically restore NuGet packages (this may take a minute)
6. **Press F5** or click the green "Run" button to start the application
7. The database will be automatically created and seeded with sample data on first run

### Option 2: Command Line

1. **Extract the ZIP file** to a folder
2. **Open Command Prompt or PowerShell** in the project folder
3. Run: `dotnet restore` (to restore NuGet packages)
4. Run: `dotnet run` (to start the application)
5. Open your browser and navigate to the URL shown in the console (usually `https://localhost:5001` or `http://localhost:5000`)

## Default Login Credentials

The application is seeded with the following test users:

### Lecturer

- **Email**: lecturer@test.com
- **Password**: Lecturer123!

### Coordinator

- **Email**: coordinator@test.com
- **Password**: Coordinator123!

### Manager

- **Email**: manager@test.com
- **Password**: Manager123!

## Project Structure

```
CMS ASSIGNMENT/
├── Controllers/          # MVC Controllers
├── Data/                 # DbContext and database configuration
├── Models/               # Entity models (Claim, ApplicationUser)
├── Views/                # Razor views
├── Services/             # Business logic services
├── Repositories/         # Data access layer
├── Interfaces/           # Service and repository interfaces
└── wwwroot/             # Static files (CSS, JS, uploads)
```

## Database

- **Database Type**: SQLite
- **Database File**: `ClaimsManagement.db` (created automatically on first run)
- **Note**: The database is automatically deleted and recreated on each application start (configured in `Program.cs`)

## Troubleshooting

### Issue: "Unable to determine the relationship..."

- **Solution**: This has been fixed. If you see this error, ensure you have the latest version of the code.

### Issue: NuGet packages not restoring

- **Solution**: Right-click the solution in Visual Studio → "Restore NuGet Packages"

### Issue: Database errors

- **Solution**: Delete the `ClaimsManagement.db` file if it exists, and restart the application. It will be recreated automatically.

### Issue: Port already in use

- **Solution**: The application will try to use ports 5000/5001. If these are in use, Visual Studio will automatically assign different ports. Check the console output for the actual URL.

## Technologies Used

- ASP.NET Core 8.0 MVC
- Entity Framework Core 8.0
- SQLite
- ASP.NET Core Identity
- Bootstrap 5
- jQuery

## Notes

- The database is reset on each application start (for development purposes)
- File uploads are stored in `wwwroot/uploads/`
- All passwords must meet the requirements: at least 6 characters, 1 uppercase, 1 lowercase, 1 digit
