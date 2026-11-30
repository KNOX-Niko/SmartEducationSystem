# Smart Education System

## Project Overview

The Smart Education System is a digital platform that streamlines the management of academic activities within an educational institution. It brings key student and lecturer processes into one centralized system, making academic information better organized, easier to access, and more efficient to manage.

The system's core function is attendance management. Lecturers can record, monitor, and review attendance digitally, which reduces reliance on manual methods and lowers the risk of errors. Students can view their own attendance records at any time and stay informed about their participation requirements. With accurate and well-organized attendance data, the system gives institutions a clearer picture of student engagement and academic progress.

As part of this project, the team is developing an interactive Figma prototype to showcase the system's proposed features and user experience. The prototype demonstrates how users navigate the system, interact with its functions, and complete common tasks. This allows the team to evaluate the design and gather feedback before full development begins.

The system is built around the workflows of both students and lecturers. For students, it offers convenient access to attendance information and related academic details. For lecturers, it supports efficient attendance recording, monitoring, and management. By addressing the needs of both user groups, the Smart Education System aims to be a practical, user-friendly, and effective solution for modern educational environments.

## Project Objectives

The Smart Education System aims to achieve the following objectives:

- Objective 1: Improve Attendance Recording
To provide lecturers with a fast and simple digital method for recording student attendance during each class session, replacing paper sheets and manual roll calls.
- Objective 2: Make Attendance Information Accessible
To allow students and lecturers to view attendance records at any time, so that students stay aware of their participation status and lecturers can retrieve data whenever needed.
- Objective 3: Reduce Manual Recording Errors
To minimize mistakes such as missing entries, incorrect marks, and duplicated records by automating data entry and storing attendance in a single, consistent system.
- Objective 4: Make Attendance Monitoring Easier for Lecturers
To give lecturers a clear overview of attendance by class, student, and session, so they can quickly identify absences and students at risk of falling below attendance requirements.
- Objective 5: Provide a More Organised Attendance Process
To keep all attendance data in one centralized location with a consistent structure, making it easier to manage, update, and review throughout the semester.

## Target Users

### Student
Students are the learners enrolled in a course who use the system to keep track of their own attendance. They can log in to view their personal attendance records for each subject, including the sessions they attended, the sessions they missed, and their overall attendance percentage. This helps them stay aware of their participation status and any attendance requirements they need to meet. Students have view-only access: they can only see their own attendance records and cannot view other students' data, edit entries, or change any attendance information.

### Lecturer
Lecturers are the academic staff who teach the courses and are responsible for managing attendance. They can record attendance for each class session, review and update records when corrections are needed, and monitor attendance by class, by student, or by session. They can also identify students with frequent absences or low attendance, so that they can follow up early. Lecturers manage attendance only for the classes they teach.

## System Features

### Feature 1: QR Code Attendance with 2-Minute Refresh
The QR code refreshes automatically every two minutes throughout the active lecture session. Once the lecture session ends, QR attendance is no longer available. Because each code is replaced regularly, old screenshots become less useful for marking attendance. However, this does not completely prevent a code from being shared in real time while it is still valid.

### Feature 2: Administrator Role Removed
The system now has only two roles: Student and Lecturer. Tasks that were previously handled by administrators are either performed by lecturers or automated by the system, which simplifies the design and reduces the number of use cases.

### Feature 3: Course Registration Code and Enrolment Approval
Enrolment follows this workflow:
1. The lecturer creates or provides a course registration code.
2. The student enters the code and submits an enrolment request.
3. The lecturer reviews and approves the request.
4. The student becomes enrolled in the course.
5. Only enrolled students can access that course's attendance functions.

### Feature 4: Attendance Percentage Calculation
The system automatically calculates each student's attendance percentage using this formula:

`Attendance Percentage = (Sessions Attended ÷ Total Sessions Held) × 100`

`Sessions Attended` includes sessions where the student is marked as **Present** or **Late**. Students see their own percentage, and lecturers use it to identify students at risk of falling below the attendance requirement.

## Technology Stack

- **UI/UX Design and Prototyping:** Figma
- **System Modelling and UML Diagrams:** diagrams.net (draw.io)
- **Documentation:** Microsoft Word / Google Docs
- **Version Control:** GitHub and GitHub Desktop
- **Project Management:** GitHub Projects

## Project Structure

SmartEducationSystem/
│
├── Planning/
│   └── Project-Plan.md
│
├── Requirements/
│   └── Requirements-Specification
│
├── Design/
│   ├── Architecture/
│   ├── UseCase/
│   └── UI-Design/
│       ├── Wireframes/
│       ├── Mockups/
│       └── Figma-Evidence/
│
├── Test/
│   ├── Test-Plan/
│   ├── Test-Cases/
│   └── Test-Results/
│
├── Final/
│
├── README.md
└── .gitignore

## Installation & Execution



## Team Members