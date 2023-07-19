# 3.Business Design

This section defines the design functions and operations to be incorporated in the system being designed. The output of this section describes the new system

## 3.1 AS –IS Process

As seen in the Figure 9, the administrator creates the attendance sheet, gives it to the Lecturer. Lecturer then takes the attendance sheet to the class, gives the attendance sheet to the student to mark attendance. Students fill in the attendance sheet with the date and signature. Lecturer then sends it back to the administrator. The attendance information is then stored into the system by the administrator.

![AS-IS Process BPMN](images/2018/05/as-is-process-bpmn.png)

_Figure 9: Swim lane diagram for AS-IS System Functionality_

A detailed functionality can be represented as follows:



![Detail Process diagram](images/2018/05/detail-process-diagram.png)

_Figure 10: A detailed BPMN diagram of the Figure 9._

## 3.2 TO-BE Process

To automate the attendance system, the TO -  BE process was formulated. According to this system, the Lecturer logs into the J2EE Attendance Webapp with the requisite username and password. The Lecturer then generates a code which is displayed on the screen. Each student then logs into the J2EE Attendance Webapp system using their username and password. They need to select their class name and then they need to enter the generated code (given by the lecturer). It is mandatory that the students confirm attendance within 1 minute timeframe. Then the student can log out once finished. This functionality is represented in the figure 11.

![TOBeProcess](images/2018/05/tobeprocess.png)

_Figure 11: Swim lane diagram for TO-BE Attendance Webapp System Functionality_
