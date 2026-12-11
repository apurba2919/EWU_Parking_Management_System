# EWU_Parking_Management_System
A web-based Parking Management System developed for East West University (EWU) as a CSE302 Database Systems project. It allows students and faculty members to register vehicles, check and book available parking slots, while guards manage vehicle entry and exit and admins oversee users, bookings and parking operations.

## Project Description

This application simulates a real university parking system. Students and faculty members can register their vehicles, check available parking slots, and book parking spaces. Guards can verify bookings and confirm vehicle entry and exit. Admin can view and manage users, parking slots, and bookings.

The main goal is to utilize limited parking spaces efficiently and make the parking process easier for everyone.

## Key Features

- User registration and login
- Role-based access for Admin, Student, Faculty, and Guard
- Vehicle registration
- View available parking slots
- Separate parking zones for Cars and Bikes
- Book parking slots
- View current bookings and booking history
- Cancel bookings
- Request early exit
- Extend booking time if the next time slot is available
- Automatic cancellation of no-show bookings
- Guard can verify Booking ID and vehicle registration number
- Confirm vehicle entry and exit
- Admin can view and manage users and bookings
- Receive booking-related notifications
- Track parking slot status

## User Roles

### Admin
- View and manage users
- View parking slots
- Monitor all bookings
- Cancel incorrect bookings
- Monitor parking information

### Student
- Register vehicles
- View available parking slots
- Book parking spaces
- Cancel bookings
- View booking history

### Faculty
- Register vehicles
- View available parking slots
- Book parking spaces
- Cancel bookings
- View booking history

### Guard
- View daily bookings
- Verify booking details
- Confirm vehicle entry and exit
- Check occupied parking slots

## Database Design

The system consists of seven database tables:

| Table Name | Description |
|---|---|
| `users` | Stores user information, EWU ID, password, and role. |
| `parking_zones` | Stores parking zone information for cars and bikes. |
| `vehicles` | Stores registered vehicle information. |
| `parking_slots` | Stores parking slot numbers and current status. |
| `bookings` | Stores booking details, date, time, and booking status. |
| `notifications` | Stores booking-related notifications. |
| `user_audit` | Stores deleted user information using a database trigger. |

### Database Operations
- AFTER DELETE Trigger
- Stored Procedure for retrieving user booking information

## Tools & Technologies

| Category | Technology |
|---|---|
| Programming Language | PHP |
| Database | MySQL |
| Frontend | HTML, CSS |
| Code Editor | Visual Studio Code (VS Code) |
| Local Server | XAMPP |
| Database Management | phpMyAdmin |

## Installation & Setup

Follow these steps to run the project locally:

1. Install and open **XAMPP**.
2. Start **Apache** and **MySQL**.
3. Open phpMyAdmin in your browser.
4. Create a database named `ewu_parking`.
5. Import the project database SQL file.
6. Place the project folder inside the XAMPP `htdocs` directory.
7. Check the database credentials in `db_conn.php`.
8. Open your browser and visit:

   `http://localhost/ewu_parking/`

9. Register a new account or log in with an existing account to use the system.

---

**Project:** EWU Parking Management System  
**Institution:** East West University  
**Course:** CSE302 – Database Systems
