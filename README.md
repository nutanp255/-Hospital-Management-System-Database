# Hospital Management System Database

## Project Overview

A MySQL-based database project focused on organizing hospital information and answering practical operational questions through SQL queries. It covers patient records, appointments, doctors, departments, admissions, rooms and billing.

## Business Problem

Hospital information is maintained across areas such as patient registration, appointments, departments, admissions and billing. Without a structured database, retrieving connected information and preparing useful summaries can be difficult. This project uses related tables and SQL queries to make these records easier to access and analyze.

## Project Objectives

- Organize hospital information using a relational database.
- Retrieve patient, doctor and appointment details.
- Analyze doctor distribution across departments.
- Review patient admissions by room type.
- Calculate hospital billing totals.
- Practise SQL on practical hospital-related requirements.

## Project Documentation

[View Project Documentation (PDF)](https://github.com/nutanp255/-Hospital-Management-System-Database/blob/main/%F0%9F%8F%A5%20Hospital%20Management%20System%20Database.pdf)

## Tools & Technologies

| **Tool / Technology** | **Purpose**                                   |
| --------------------- | --------------------------------------------- |
| MySQL                 | Database creation, storage and querying       |
| MySQL Workbench       | SQL execution and result inspection           |
| SQL                   | Data retrieval, filtering, joins and analysis |
| GitHub                | Project files and documentation               |

## Database Information

| **Detail**    | **Description**                                                           |
| ------------- | ------------------------------------------------------------------------- |
| Database Name | db_lab4                                                                   |
| Database Type | Relational Database                                                       |
| DBMS          | MySQL                                                                     |
| Total Tables  | 17                                                                        |
| Main Entities | Patient, Department, Employee, Doctor, Appointment, Admission, Room, Bill |
| Relationships | Primary Keys (PK) and Foreign Keys (FK)                                   |

Tables: Patient, Department, Employee, Receptionist, Doctor, Appointment, Diagnosis, Treatment, Room, Admission, Nurse, Prescription, PrescriptionMedicine, Lab, Test, Medical_History and Bill.

[View SQL Dataset](https://github.com/nutanp255/-Hospital-Management-System-Database/blob/main/Hospital%20Management%20System%20DataBase%20SQL%20Queries.sql)

## Key Performance Indicators (KPIs)

| **KPI**                         | **Result** |
| ------------------------------- | ---------- |
| Total Registered Patients       | 40         |
| Completed Appointments          | 11         |
| Cardiology Doctors              | 2          |
| Doctors in Emergency Department | 3          |
| Total Hospital Bill Amount      | • 1,36,400 |
| Pending Discharges              | 0          |

## Room-wise Patient Admissions

| **Room Type** | **Admissions** |
| ------------- | -------------- |
| General       | 11             |
| ICU           | 10             |
| Private       | 9              |

## KPI Dashboard
[View KPI Dashboard](https://github.com/nutanp255/-Hospital-Management-System-Database/blob/main/images/Hospital_management_KPI_Summary.png)

## Entity Relationship Diagram (ER Diagram)

The ER diagram shows how hospital entities are connected through their keys and relationships, including patient, doctor, department, appointment, admission, room and billing records.

[View Full-Size ER Diagram](https://github.com/nutanp255/-Hospital-Management-System-Database/blob/main/images/Hosiptal_Database_ERDiagram.png)

## Business Requirements & SQL Analysis

1. Display all patient details.
2. Find the total number of registered patients.
3. Display completed appointments.
4. Retrieve doctors from the Cardiology specialization.
5. Display the top 5 doctors by appointment count.
6. Calculate total revenue from the Bill table.
7. Display patient names with doctor names and appointment dates.
8. Find admitted patients who have not yet been discharged.
9. Identify the department with the highest number of doctors.
10. Analyze patient admissions by room type in descending order.

## Key Findings

- 40 patient records are registered in the database.
- 11 appointments are marked as completed.
- Cardiology has 2 doctors; Emergency has the highest count with 3 doctors.
- The total bill amount reported by the query is ■1,36,400.
- General rooms have 11 admissions, followed by ICU with 10 and Private rooms with 9.
- No records with a pending discharge were returned by the query.

## SQL Concepts Used

SELECT, WHERE, INNER JOIN, ON, COUNT(), SUM(), GROUP BY, ORDER BY, DESC, LIMIT and IS NULL.

## How to Run the Project

- Install MySQL Server and MySQL Workbench.
- Download the SQL dataset from the repository.
- Open the SQL file in MySQL Workbench.
- Execute the database/table creation statements, followed by the insert statements.
- Run the business requirement queries and review the result grids.

## Future Scope

The project can be extended with more hospital records, Power BI dashboards, further appointment/admission/billing analysis and a simple application interface for hospital staff.

## Conclusion

This project provided practical experience in designing and working with a relational database using MySQL. By analysing hospital-related data through SQL queries, I explored patient records, doctor distribution, appointments, room admissions and billing information. The project helped me strengthen my understanding of SQL concepts and understand how structured data can support hospital operations and decision-making.

## Author

### Nutan Padekar

[GitHub Profile](https://github.com/nutanp255) | [LinkedIn Profile](https://www.linkedin.com/in/nutan-padekar-b0885522a)