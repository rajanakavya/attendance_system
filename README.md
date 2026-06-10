 Student Attendance Management System

A Python and SQLite based command-line application designed to manage student records, course enrollment, attendance tracking, and performance analysis.

Features
Student registration (Add / Update / Delete)
Course creation
Student enrollment into courses
Daily attendance marking
Attendance history tracking
Attendance percentage calculation
Absent student reports
Course-wise attendance report
Monthly attendance summaries
Low attendance detection (below 75%)

Technologies Used
Python 3
SQLite (built-in database)
SQL (JOIN, LEFT JOIN, GROUP BY, COUNT, aggregate functions)
Command Line Interface (CLI)

Project Structure
student-attendance-system/
│
├── main.py
├── database.py
├── schema.sql
├── requirements.txt
├── README.md
│
├── data/
│   └── attendance.db
│
├── reports/
│   ├── attendance_report.txt
│   ├── absent_students.txt
│   ├── monthly_summary.txt
│   └── low_attendance.txt
│
└── screenshots/

Database Schema

The project uses SQLite with the following tables:

CREATE TABLE IF NOT EXISTS students (
    student_id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT UNIQUE,
    phone TEXT
);

CREATE TABLE IF NOT EXISTS courses (
    course_id INTEGER PRIMARY KEY AUTOINCREMENT,
    course_name TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS enrollments (
    enrollment_id INTEGER PRIMARY KEY AUTOINCREMENT,
    student_id INTEGER,
    course_id INTEGER,
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);

CREATE TABLE IF NOT EXISTS attendance (
    attendance_id INTEGER PRIMARY KEY AUTOINCREMENT,
    student_id INTEGER,
    course_id INTEGER,
    date TEXT,
    status TEXT CHECK(status IN ('Present','Absent')),
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id)
);

How to Run
1. Clone the repository
git clone https://github.com/your-username/student-attendance-system.git
2. Navigate to project folder
cd student-attendance-system
3. Run the application
python main.py

Example Menu
1. Student Registration
2. Update Student
3. Delete Student
4. Course Creation
5. Enroll Student
6. Mark Attendance
7. Attendance History
8. Attendance Percentage
9. Absent Student Report
10. Course-wise Report
11. Monthly Summary
12. Low Attendance Report
13. Exit

Reports Generated
Daily attendance tracking
Student performance analysis
Course-wise participation report
Monthly attendance summary
Students below 75% attendance

Future Improvements
Web-based dashboard using Flask
Graphical analytics using Matplotlib
Role-based login system (Admin/Teacher)
Mobile application version
Face recognition attendance system

Author
Your Name
GitHub: https://github.com/your-username

Status

This project is fully completed and ready for:

College submission
GitHub portfolio
Resume showcase
Interview demonstration