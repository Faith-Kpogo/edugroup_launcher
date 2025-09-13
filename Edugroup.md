EduGroup – Local Launcher

This package contains a standalone launcher for the EduGroup application. It includes a pre-built backend API, a web-based frontend, and an integrated SQLite database—everything you need to run the system locally without any additional installation.

📂 Contents

| File / Folder                 | Purpose                                           |
|--------------------------------|--------------------------------------------------|
| edugroup-backend.exe         | Packaged Node.js backend API (SQLite powered)      |
| edugroup_supervisor.db       | SQLite database with all system data               |
| build/                       | Frontend React application (already built)         |
| .env (optional)              | Environment variables (already embedded if not present)|


🚀 Quick Start

1. Launch the Application:
Double-click the `edugroup-backend.exe` file.
A terminal window will open.
Wait for the success message:
   ✅ Connected to SQLite database at: .../edugroup_supervisor.db
   Server is running on: http://localhost:5000
Keep this terminal window open while using the application.

2.  Open EduGroup:
Your default web browser should open automatically to the application. If it doesn't, manually navigate to/ search for: `http://localhost:5000` in your browser


🔑 Default Login Credentials

Administrator Account
   Email: `admin@edugroup.com`
   Password: `admin123`
   Access: Full system privileges. Use this account to manage departments, courses, lecturers, and perform system-level tasks.

Supervisor Demo Account
   Email: `supervisor@edugroup.com`
   Password: `supervisor123`
   Access: Supervisor dashboard linked to the Information Technology department.


🛠️ Common Tasks

   Adding Departments & Courses: Log in as the Admin and use the Admin Dashboard.
   Importing Students: From the User Dashboard, go to Create Groups → Import Students and upload a valid CSV or Excel file.
   Deleting All Students: Log in as the Admin, navigate to the Students section, and click the “Delete All Students” button.

⚠️ Troubleshooting

   "Port 5000 is already in use" error:
       Another application is using the port. The server will automatically try to use a different port (e.g., 5001, 8080).
       Check the terminal window for the new address (e.g., `http://localhost:5001`).

   The app window doesn't open automatically:
       The terminal will show the correct URL. Simply open your browser and go to the address shown in the terminal (e.g., `http://localhost:5000`).

   "Failed to load" or blank page errors:
       Ensure you are accessing the URL shown in the terminal and that the backend.exe is still running.

   I need to reset the system to its original state:
    1.  Close the `edugroup-backend.exe` terminal.
    2.  Replace the current `edugroup_supervisor.db` file with a fresh copy from the original package.
    3.  Re-launch the application.

 📝 Important Notes

This is a self-contained system. The `edugroup_supervisor.db` file is your database; all data is saved there.
Do not move or rename the `.exe` or `.db` files after you start using the application, as this may break the connection between them.
Closing the terminal window will shut down the application.


Enjoy using EduGroup!
