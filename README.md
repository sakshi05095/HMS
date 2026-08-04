# Hospital Management System

A Java-based desktop application designed to simplify hospital operations by managing patients, doctors, rooms, appointments, and employee records through an easy-to-use graphical interface.

---

## Overview

The Hospital Management System is developed using **Java Swing**, **JDBC**, and **MySQL**. It digitizes hospital workflows by allowing administrators and staff to efficiently manage patient information, doctor records, room allocation, appointments, and billing.

---

## Features

* 🔐 Secure Login Authentication
* 👨‍⚕️ Doctor Management
* 🧑‍🤝‍🧑 Patient Registration
* 🛏️ Room Allocation
* 📅 Appointment Management
* 🏥 Department Management
* 👨‍💼 Employee Management
* 💳 Billing & Payment Records
* 📋 Patient Information Dashboard
* 🚪 Patient Discharge

---

## Tech Stack

| Technology              | Purpose               |
| ----------------------- | --------------------- |
| Java                    | Programming Language  |
| Java Swing              | GUI Development       |
| JDBC                    | Database Connectivity |
| MySQL                   | Database              |
| IntelliJ IDEA / Eclipse | IDE                   |

---

## Project Structure

Hospital-Management-System/
│
├── Login.java
├── Reception.java
├── AddPatient.java
├── Doctor.java
├── Room.java
├── Department.java
├── Employee.java
├── PatientInfo.java
├── conn.java
└── icons/


## Database

**Database:** MySQL

Main Tables

* Login
* Patient_Info
* Doctor
* Room
* Employee
* Department
* Appointment

---

## Project Architecture

             +----------------+
             |     User       |
             +-------+--------+
                     |
                     v
            +------------------+
            |  Java Swing GUI  |
            +--------+---------+
                     |
                     v
             +---------------+
             | Java (JDBC)   |
             +-------+-------+
                     |
                     v
            +------------------+
            | MySQL Database   |
            +------------------+



## Installation Guide

 ### Clone Repository

bash git clone https://github.com/yourusername/Hospital-Management-System.git


 ### Open Project

Open the project in IntelliJ IDEA or Eclipse.

 ### Database Setup

* Install MySQL
* Create the project database
* Import the SQL file
* Update username and password in `conn.java`

 ### Run

Execute
Login.java


## Future Enhancements

* Role-Based Access Control
* Online Appointment Booking
* Email & SMS Notifications
* PDF Report Generation
* Cloud Database Integration
* REST API Support
* Responsive Web Version


## Author

**Sakshi Tarde**

Computer Engineering Student

•Java 
• MySQL
• JDBC
• SQL 
• Desktop Application Development



## Support

If you found this project useful, consider giving it a **Star ⭐** on GitHub.
