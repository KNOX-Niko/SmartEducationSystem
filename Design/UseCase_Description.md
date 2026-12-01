Actor Identification:
| Actor          | Description                                                                                              |
|----------------|----------------------------------------------------------------------------------------------------------|
| Visitor        | Someone who visits the site first and doesn't logged in yet                                              |
| Student        | A learner who uses the site to find a teacher and book study sessions                                    |
| Teacher/ Tutor | A helper or tutor who checks student requests, runs sessions, and sees their stat                        |
| Administrator  | A person who manages users, checks tutor applications, and keeps the platform safe and running smoothly  |

Use Case Description by Module: 

Module 1 : Home and Account
| ID    | Use Case                      | Actors                            | Description                                               |
|-------|-------------------------------|-----------------------------------|-----------------------------------------------------------|
| UC-01 | View Home Page                | Visitor, Student, Teacher / Tutor | Look at the main front page of the website                |
| UC-02 | Log In or Sign Up             | Visitor, Student, Teacher / Tutor | Sign into an existing account or make a new account       |
| UC-03 | Pick Role: Student or Teacher | Visitor                           | Choose whether you want to join as a Student or a Teacher |
| UC-04 | Set Up Profile                | Student, Teacher / Tutor          | Fill in your basic details on your profile page           |

Module 2 : Dashboard and Menu:
| ID    | Use Case                      | Actors                   | Description                                               |
|-------|-------------------------------|--------------------------|-----------------------------------------------------------|
| UC-05 | View Dashboard                | Student, Teacher / Tutor | Open your main home screen inside the app                 |
| UC-06 | Open Mobile Menu              | Student, Teacher / Tutor | Open the menu on a phone screen                           |
| UC-03 | Pick Role: Student or Teacher | Visitor                  | Choose whether you want to join as a Student or a Teacher |
| UC-04 | Set Up Profile                | Student, Teacher / Tutor | Fill in your basic details on your profile page           |

Module 3 : Finding Tutor and Booking
| ID    | Use Case           | Actors  | Description                                                      |
|-------|--------------------|---------|------------------------------------------------------------------|
| UC-07 | Find Tutors        | Student | Look for teachers who can help you study                         |
| UC-08 | Search Tutors      | Student | Type words to search for a specific teacher                      |
| UC-09 | Filter by Subject  | Student | Show only teachers for a subject you pick (like Math or Science) |
| UC-10 | View Tutor Profile | Student | Open a teacher's page to see their details                       |
| UC-11 | Request Session    | Student | Ask a teacher for a study session                                |

Module 4 : Request, Session and Review
| ID    | Use Case              | Actors          | Description                                  |
|-------|-----------------------|-----------------|----------------------------------------------|
| UC-12 | View My Sessions      | Student         | Look at the list of your own study sessions  |
| UC-13 | Join Session          | Student         | Enter a study session when it is time        |
| UC-14 | Reschedule Session    | Student         | Change a study session to another time       |
| UC-15 | Cancel Session        | Student         | Cancel a study session so it does not happen |
| UC-16 | Book Again            | Student         | Book another session with the same teacher   |
| UC-17 | Leave Review          | Student         | Write a review or rating after a session     |
| UC-18 | View Session Requests | Teacher / Tutor | See session requests sent by students        |
| UC-19 | Accept Request        | Teacher / Tutor | Approve to a student's session request     |
| UC-20 | Decline Request       | Teacher / Tutor | Reject to a student's session request      |
| UC-21 | View Sessions         | Teacher / Tutor | Look at the list of sessions for the teacher |
| UC-22 | Start Session         | Teacher / Tutor | Start a session when it is time to teach     |
| UC-23 | View Impact Stats     | Teacher / Tutor | See numbers showing how much help you gave   |

Module 5 : Administrator Module
| ID    | Use Case          | Actors        | Description                                  |
|-------|-------------------|---------------|----------------------------------------------|
| UC-24 | Manage Users      | Administrator | View student and teacher accounts.           |
| UC-25 | Approve Tutor     | Administrator | Approve to a tutor account.                  |
| UC-26 | Reject Tutor      | Administrator | Reject to a tutor account.                   |
| UC-27 | View All Sessions | Administrator | Check tutoring sessions across the platform. |

Module 6 : Navigation Module
| ID    | Use Case            | Actors                                         | Description                          |
|-------|---------------------|------------------------------------------------|--------------------------------------|
| UC-28 | Go to Browse Tutors | Student                                        | Move to the find/browse tutors page. |
| UC-29 | Go to Sessions      | Student, Teacher / Tutor                       | Move to the sessions page.           |
| UC-30 | Return to Dashboard | Student, Teacher / Tutor, Administrator        | Go back to your main dashboard.      |
| UC-31 | Return to Home      | Visitor, Student, Teacher/Tutor, Administrator | Go back to the main home page.       |
| UC-32 | Open Mobile Menu    | Student, Teacher/Tutor, Administrator          | Open the menu on a phone screen.     |
