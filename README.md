Hospital Management System (Java + MySQL)

A simple console-based Hospital Management System built using Java, MySQL, and JDBC.
This project allows managing patients, doctors, and appointments with full database connectivity.

📌 Features

Add new patient

View all patients

View all doctors

Book appointments

Prevent double booking

Validate patient and doctor IDs

🛠 Technologies Used

Java

JDBC

MySQL

IntelliJ IDEA

🗄 Database Setup

Run the following SQL:

CREATE DATABASE IF NOT EXISTS hospital;
USE hospital;

DROP TABLE IF EXISTS appointments;
DROP TABLE IF EXISTS doctors;
DROP TABLE IF EXISTS patients;

CREATE TABLE patients (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    age INT,
    gender VARCHAR(10)
);

CREATE TABLE doctors (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255),
    specialization VARCHAR(255)
);

CREATE TABLE appointments (
    id INT AUTO_INCREMENT PRIMARY KEY,
    patient_id INT,
    doctor_id INT,
    appointment_date DATE,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (doctor_id) REFERENCES doctors(id)
);

INSERT INTO doctors (name, specialization) VALUES
('Pankaj Jain', 'Physician'),
('Harshit Amod', 'Neurosurgeon');

▶️ How to Run

Open the project in IntelliJ IDEA

Add MySQL Connector/J to project dependencies

Make sure the database name is hospital

Run the file:

HospitalManagementSystem.java

📤 Sample Console Output
HOSPITAL MANAGEMENT SYSTEM 
1. Add Patient
2. View Patients
3. View Doctors
4. Book Appointment
5. Exit
Enter your choice:

📁 Project Structure
src/
 └── HospitalManagementSystem/
      ├── HospitalManagementSystem.java
      ├── Patient.java
      └── Doctor.java

✔️ Author

Munish
📥 How to Clone the Project

Run this command in your terminal:

git clone https://github.com/munsh019/HospitalManagementSystem.git


Then open the project folder in IntelliJ IDEA.
