Smart Community Resource Rental & Booking System

📌 Project Overview

The Smart Community Resource Rental & Booking System is a Java-based application designed to help community members rent and book commonly used resources easily.

The system allows users to explore available resources, check rental prices, and book resources according to their requirements. It also provides administrative features to manage resources and bookings.

🎯 Objectives

- Provide an easy platform for renting community resources.
- Reduce manual booking processes.
- Display available resources and rental charges.
- Manage user registrations and bookings.
- Provide an admin interface for managing the system.

🛠️ Technologies Used

- Programming Language: Java
- GUI: Java Swing
- Database: MySQL
- Database Connectivity: JDBC
- IDE: IntelliJ IDEA
- Database Tool: MySQL Workbench

✨ Main Features

User Module

- User Registration
- User Login
- User Dashboard
- View Available Resources
- Search Resources
- Book Resources
- Calculate Rental Charges

Admin Module

- Admin Login
- Manage Users
- Manage Resources
- Manage Bookings
- View Booking Details

📂 Project Structure

SmartCommunityRental/
│
├── src/
│   ├── LoginFrame.java
│   ├── RegisterFrame.java
│   ├── UserDashboard.java
│   ├── ResourceFrame.java
│   ├── BookingFrame.java
│   ├── AdminLoginFrame.java
│   ├── ManageBooking.java
│   └── DBConnection.java
│
├── database/
│   └── smart_community_rental.sql
│
├── README.md
└── db.properties

Note: Update the structure according to the final project files.

⚙️ Installation & Setup

1. Install Java JDK.
2. Install MySQL Server and MySQL Workbench.
3. Install IntelliJ IDEA.
4. Download or clone the project.
5. Open the project in IntelliJ IDEA.
6. Create a MySQL database named:

CREATE DATABASE smart_community_rental;

7. Configure database credentials in "db.properties".
8. Add the MySQL JDBC Connector to the project.
9. Run the main Java file.

🗄️ Database Configuration

Example database configuration:

db.url=jdbc:mysql://localhost:3306/smart_community_rental
db.username=root
db.password=your_password

Replace "your_password" with your MySQL password.

🚀 Future Enhancements

- Online Payment Integration
- Booking History
- Resource Availability Tracking
- Improved User Interface
- Booking Cancellation
- Rental Reports

👨‍💻 Project Information

Project Name: Smart Community Resource Rental & Booking System

Project Type: Academic Project

Domain: Java Application Development

Technologies: Java, Swing, MySQL, JDBC

📄 License

This project is developed for academic and educational purposes.
