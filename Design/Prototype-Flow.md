# Smart Education — Prototype Navigation

Use these connections within each page. The starting frame is **01 Student Login**. For each connection, use **On click → Navigate to → Instant** in Figma's Prototype panel.

| Source frame | Button or link | Destination frame |
| --- | --- | --- |
| 01 Student Login | Log in | 04 Student Dashboard |
| 01 Student Login | Create an account | 03 Student Registration |
| 01 Student Login | Teacher login (sidebar) | 02 Teacher Login |
| 02 Teacher Login | Log in | 08 Tutor Dashboard |
| 02 Teacher Login | Student login | 01 Student Login |
| 03 Student Registration | Create account | 01 Student Login |
| 03 Student Registration | Log in | 01 Student Login |
| 04 Student Dashboard | Find a tutor / Browse tutors | 05 Browse Tutors |
| 04 Student Dashboard | View all / My sessions | 07 My Sessions |
| 05 Browse Tutors | Sarah Johnson — View profile | 06 Book Session |
| 06 Book Session | Back to tutors | 05 Browse Tutors |
| 06 Book Session | Send session request | 07 My Sessions |

Student sidebar navigation links **Dashboard**, **Browse tutors** and **My sessions** to frames 04, 05 and 07 respectively. Access-screen sidebars link to frames 01, 02 and 03.

The book-session frame represents Sarah Johnson's profile. The other tutor profiles are not additional frames in this initial draft. The sessions and tutor dashboards show a sample pending booking.

In the HTML preview, accepting or declining a request updates local demonstration state. Those state changes are not additional Figma frames in this package. Keep using the browser preview to demonstrate form validation, filters and request-state changes.
