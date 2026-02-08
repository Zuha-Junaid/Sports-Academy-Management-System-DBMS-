Sports Academy Management System

Project Overview

The Sports Academy Management System is a database-driven application designed to streamline the operations of a multisport training academy. The system facilitates the management of athlete registrations, coaching schedules, facility usage, and performance tracking. It serves as a central platform for communication between athletes, coaches, and academy management.


Key Features

Athlete Management: Registration, profile management, and progress tracking.


Coach Management: Registration and scheduling for training sessions.



Session & Facility Booking: Tools for scheduling training sessions and managing facility availability.


Attendance & Performance: Real-time tracking of athlete attendance and performance logging.



Financial Handling: Management of payments and transaction history.


Role-Based Access Control: Different access levels for Admins, Staff, and Subscribers.



Event Management: Organization and tracking of tournaments and sports events.

Target Audience

Academy Managers: Oversee registrations, payments, and facility logistics.


Coaches: Manage training sessions and evaluate athlete performance.


Athletes: Enroll in programs and monitor their own training progress.

Technical Architecture

Database Schema

The system utilizes a relational database (MySQL) with a normalized schema to ensure data integrity.


Core Tables:

Athletes: Stores personal details, sport preference, and age group.



Coaches: Information on trainers and their specializations.



Programs: Details of sports programs, including duration and assigned coaches.



Sessions: Specific scheduled training times and locations.



Payments: Records of all financial transactions.



Attendance: Logs for athlete presence in scheduled sessions.



Performance: Qualitative remarks on athlete progress.



Facilities: Tracks the availability of various sports venues.



Users: Manages system authentication for different roles.

Normalization

The database has been designed following normalization principles up to Third Normal Form (3NF) to minimize redundancy. For instance:


Transitive dependencies in the Performance table were resolved by removing the sport attribute, as it is derived from the athlete's enrollment.

All tables utilize primary keys (e.g., athlete_id, coach_id) and foreign keys to maintain relational links.

Installation & Setup

Database Configuration: Import the provided SQL scripts into your MySQL environment (e.g., via phpMyAdmin).
