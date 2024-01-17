# Analysis Phase

# Planning Phase

## goals and security
This involves identifying the security risks and vulnerabilities that your application might face, and setting goals for how you will mitigate them.

### Conduct threat modeling
This is a proactive process of identifying and understanding potential threats to your system, so you can take steps to prevent them.

## Software Requirements

### Use Cases
| Lecturer | Student | University Staff | Application | Factual Implementation  |
|----------|---------|------------------|-------------|---|
| generate class attendance | register attendance | Load Period classes | create one time QR code |   |
| see all  reports | see absence report for semester |  see all reports                |             |   |
| manually update attendance records |  | manually update attendance records |            |   |

### Lecture Scheduling

* The system could include a feature for scheduling lectures and classes, allowing students to see their upcoming classes in advance

## Attendance Tracking and Reporting

* The system should maintain a record of attendance data for each class and each student.
* The system should generate attendance reports for lecturers and administrative staff to review and analyze attendance patterns.

### Absence Management

The system should allow students to provide reasons for their absence, along with supporting documents if necessary.
Lecturers and administrative staff should have access to view and manage student absences

Analytics and Insights:

Provide data analytics and insights on attendance trends, class participation, and overall student engagement.
Real-Time Monitoring:

Enable real-time monitoring for lecturers and administrative staff to see attendance confirmations as they happen

## Admin Module
* Enable students
* Start Class Attendance
* List Professors
* Web services integration: REST and SOAP
* error handling
* Confirmation notifications via email and SMS
* The system could send notifications to students as a reminder to confirm their attendance within the specified timeframe.
* Notifications could also be sent to students who haven't confirmed attendance after a certain period to ensure they are aware of their status

### Role-Based Access Control

Implement role-based access control to ensure that only authorized users, such as lecturers and administrative staff, have access to certain features and functionalities.

# Development process
* after learning about testing paradigm in java: code the system requirements described in this page
* document smoke testing of the system
* emphasize Test Driven development
* test locally with docker compose
* deploy to Azure cloud Compute VM with docker compose
* write the IaaC module for the App, User directory and No SQL DB

## Plan the development and deployment processes
## Development process
### Establish security standards and guidelines
Coding practices, vulnerability scanning tools, and incident response procedures.

## CI/CD Process planning


* Login to LDAP
* Generate QR code and attendance number for a specific class
* Provide one-time authentication code for students to log their class attendance. 
* Time Limit for Confirmation: It is mandatory for the students to confirm their attendance within a 1-minute timeframe from entering the code
* Mark attendance in a Non SQL DB
* Generate Reports related to attendance and classes
* Application must be responsive and accessible via PC, Laptop, Tablet and mobile devices

# Development process

Git Branching Strategy
CI Build stage

CD Deployment process

## Windows development process
* leverage WSL
* try IntelliJ

## Linux development process
