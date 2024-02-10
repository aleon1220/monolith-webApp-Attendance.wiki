# Implementation Details

# Planning Phase
- Use of Primefaces as the UX framework with JEE MVC
- local development with docker-compose for the LDAP, NonSQL DB

## Goals and security
This involves identifying the security risks and vulnerabilities that your application might face, and setting goals for how you will mitigate them.

- Versioning of Java and vulnerabilities in it
- a pipeline can be set up in ADO to run security scans
- pipeline Conducts threat modeling as a proactive process of identifying and understanding potential threats to the system (local and prod)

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
