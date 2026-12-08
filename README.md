# SKSSEMS: School Exams Management System

A Microsoft Access database application for planning and publishing school exam timetables. It stores students, teachers, classes and subjects, links them through relationships, and produces ready-to-print exam timetables for the whole school, for each class, for each student, and for each invigilator.

> **Note:** The data in this project is sample data. No real student or teacher information is published in this repository.

## Features

- **Main Menu and splash screen** for easy navigation between all parts of the system
- **Data-entry forms** for Classes, Students, Teachers and Subjects
- **Student enrollment form** that assigns students to classes, with a subform listing the members of each class
- **Exams timetable form** to schedule an exam by class, subject, invigilator, date, start time and stop time
- **Four printable reports:**
  - Overall Exams Timetable
  - Class Exam Timetable
  - Students Exam Timetable
  - Invigilators Exams Timetable
- **Saved queries** that combine data from several tables for the reports and forms

## Database Structure

| Table | Purpose | Key fields |
|---|---|---|
| `Classes` | List of classes (Form 1 to Form 4) | `ClassID`, `ClassName` |
| `Students` | Student records | `StudentID`, `StudentName` |
| `Teachers` | Teacher records (also used as invigilators) | `TeacherID`, `TeacherName` |
| `Subjects` | Subjects examined | `SubjectID`, `SubjectName` |
| `StudentClassEnrollment` | Links students to classes | `StudentID`, `ClassID` |
| `ExamsTimetable` | The exam schedule | `InvigilatorID`, `ClassID`, `SubjectID`, `ExamDate`, `ExamStartTime`, `ExamStopTime` |

### Relationships

- `StudentClassEnrollment.StudentID` references `Students.StudentID`
- `StudentClassEnrollment.ClassID` references `Classes.ClassID`
- `ExamsTimetable.ClassID` references `Classes.ClassID`
- `ExamsTimetable.SubjectID` references `Subjects.SubjectID`
- `ExamsTimetable.InvigilatorID` references `Teachers.TeacherID`

### Queries

- `Exams Table Query`
- `Students Class Enrollment Query`
- `StudentsExams Table Query`

## How It Works

1. Add the school's classes, subjects, teachers and students using the data-entry forms.
2. Enroll each student in a class using the enrollment form.
3. Schedule each exam in the exams timetable form by choosing the class, subject, invigilator, date and times.
4. Open the reports to view or print the timetable for the whole school, a class, a student or an invigilator.
<img width="731" height="392" alt="MainMenu" src="https://github.com/user-attachments/assets/7f8d3e84-32ff-4565-a993-b6855d25156b" />
<img width="634" height="377" alt="ExamTimetableReport" src="https://github.com/user-attachments/assets/63099603-7b45-4d58-8954-d4a00624a160" />
<img width="617" height="375" alt="StudentsExamTimetable" src="https://github.com/user-attachments/assets/cbd93463-f4e1-4e55-a48d-32e654870f48" />

## Tools Used

- Microsoft Access (tables, relationships, queries, forms and reports)

## What I Learned

- Designing a relational database with primary keys and foreign keys
- Building user-friendly forms and a main menu in Microsoft Access
- Using queries to combine data from several tables
- Producing clear, printable reports for different audiences

## Possible Improvements

- Warn about scheduling clashes (for example, one invigilator in two places at once)
- Add exam rooms and a seating plan
- Add a login for administrators
- Export timetables to PDF or Excel

## Repository Contents

```
SKSSEMS/
├── README.md
├── images/            # screenshots of forms and reports
└── sample-data/       # anonymised sample data (optional)
```

## Author

**Pambah Junior**
Statistics and Programming student, Kenyatta University
Nairobi, Kenya
jrpambah40@gmail.com
