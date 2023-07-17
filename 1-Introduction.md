# 1. Introduction
This wiki describes the system. Includes the complete software requirements, design decisions, architectural design and the steps followed to implement the Class Attendance system.

The wiki is based on a class final project for the Masters degree of Service oriented computing in Auckland University of technology AUT. The report gives the implementation details of a composite web service that uses orchestration across several web services to mark the class attendance.

## 1.1 Purpose and Motivation
Developed to replace the manual attendance system, making it more secure and reliable. 

## 1.2 Scope
Attendance System allows the lecturers and students to maintain the attendance records from their mobile devices. It allows the lecturer to maintain all essential details related to a course and associate students with them. It allows the lecturer to edit details and maintain the records easily.  It allows the students to login into the application and mark thein attendance in a given time.

## 1.3 User Characteristics
The intended audience of this system are:

1. Students
2. Lecturers
3. Admin officer

The users are assumed to have smart phones or access to the computer and Internet browsing. This document includes sections which provide details on how to install and maintain the Attendance Webapp.

## 1.4 Approach

An initial brain-storming marked the commencement of the project. The Figure 1 represents current attendance sheet that was analyzed and the basic functionality required was recognized. Based on the analysis of the attendance sheet, a mind map, as represented in Figure 2, was created to understand how the same process could be automated and what services would be needed and how they could be called.

| ![original attendance sheet](https://imgur.com/wnlON03.png)|![first draft](https://imgur.com/HGKuEUQ.jpg) |
| :-----: |:-----:|
|  _Figure 1: Attendance Sheet | Figure2: Mind Map of the concept_ |

## Based on Figure 1
the process is paper based. The information found in the current sheet of paper is
Name of university
title verification attendance
Code of Class and name of Class or paper
year
code class again
Programme with empty info
stream
status
semester

student id, signature, name, date 

the paper sheet though effective is unclear and rather useless. a system can do a better job and impose more strictness plus it will be cool!

## Based on Figure 2
brainstorming of the high level architecture.
includes the web application and some API functionality exposed in AWS as the cloud provider

The next step taken was to determine the platform to be used to develop this project. It was unanimously decided to use Visual Studio Online and Scrum methodology was used to plan how to manage the work items. As an initial step, all the team members identified the different user stories that would be addressed in this project. Of all the identified user stories, the ones that were most relevant to the project were identified. Depending on the timeframe, the set of user stories were categorized in 3 iterations as can be seen in Figure 3.

![VisualStudioBackLog](https://imgur.com/PBpIT1x.png)

_Figure 3: Backlog for Attendance System_

 The different user stories were segregated and organized into sprints for delivery. Depending on which user story was accepted and assigned to a sprint, the board was updated. Figure 4 represents the scrum board.

![UserStories](images/2018/05/userstories.png)
_Figure 4: Scrum Board depicting Work in progress_

## 1.5 Assumptions and Dependencies

It is assumed that all the users of the system have sufficient knowledge of computers and internet access.

The internet connections are available.
