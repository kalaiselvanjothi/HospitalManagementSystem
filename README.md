Hospital Management System
A Windows Forms application built with .NET 8.0 for managing hospital operations.
Features

Patient Management - Register and manage patient records
Doctor Management - Track doctor information and schedules
Diagnosis - Record and manage patient diagnoses
Login System - Secure authentication for system access
Dashboard - Home screen for system navigation

Technology Stack

.NET 8.0 - Windows Desktop Application
C# Windows Forms - User interface
Microsoft SQL Server - Database (via Microsoft.Data.SqlClient)

Project Structure
HospitalManagementSystem-master/
├── Login/          - Authentication module
├── Home/           - Main dashboard
├── Patient/        - Patient management
├── Doctor/         - Doctor management
├── Diagnosis/      - Diagnosis records
├── Properties/     - Application resources and icons
└── sqlConnection.cs - Database connection handler
Getting Started

Ensure you have .NET 8.0 SDK installed
Configure your SQL Server connection in sqlConnection.cs
Open the solution file Hospital_Management_System.sln in Visual Studio
Build and run the application

Database
The application uses Microsoft SQL Server. You'll need to set up the appropriate database schema and update the connection string in the application.
