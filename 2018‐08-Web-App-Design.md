## 4.5 Web Application Design

### 4.5.1 Login for the Attendance Web application

![J2EE userID Login](images/2018/05/j2ee-userid-login.png)

_Figure 40: Login Screen for attendance Web Application for the Student and the lecturer_

### 4.5.2 The Login Module for Lecturer

![lectures Login](images/2018/05/lectures-login.png)

_Figure 41: Generate Attendance code  screen for the lecturer_

#### 4.5.2.1 The Generate Attendance Code Screen

![Random Code Generation](images/2018/05/random-code-generation.png)

_Figure 42: Generated Attendance code  screen for the lecturer_




### 4.5.3 Attendance System for the Student


![student menu](images/2018/05/student-menu.png)

_Figure 43: Login to the Attendance screen for the student_

#### 4.5.3.1 The Logging of attendance by the student

![web student attendance](images/2018/05/web-student-attendance.png)

_Figure 44: Logging of Attendance by the student_

#### 4.5.3.2 Confirmation of Registration

![success Login](images/2018/05/success-login.png)

_Figure 45: Confirmation of attendance registration_

### 4.5.4  Prompting for failure

![Login Failure](images/2018/05/login-failure.png)

_Figure 46: Failure of attendance registration_

## 4.6 Mulesoft Orchestration

Mulesoft ESB simply orchestrates some functionalities from AWS, Google cloud and random web service providers. It uses the activities to transform output result from one data type JSON to an object and then to text.

![MuleSoft ESB](images/2018/05/mulesoft-esb.png)

_Figure 46: MuleSoft orchestration ESB services_

## 4.7 Technology and Tools

The different technologies, frameworks and programming languages were used to develop the Attendance Webapp System.

| **TECHNOLOGY** | **PURPOSE** |
| --- | --- |
| MS Visio | Diagramming tool. |
| Draw.io | Online diagramming tool. |
| Swagger | Microservice interface specifications are written using Swagger YAML files. |
| Postman | Client for testing the REST Microservice interfaces. |
| J2EE | Front end programming with PrimeFaces |
| Maven | Used for build and packaging of the Java Web Application and Mule composite service. |
| Tomcat | Server |
| IntelliJ | Java IDE Editor |
| Microsoft Visual Studio Online | Integrated cloud environment for Agile project management, source control, continuous integration and deployment. |
| Mulesoft | Composite application for orchestrating interactions with the atomic Microservices, I.e. sign-up form, registering attendance, etc... |
| Server less Framework | Framework for development and deployment of server less functions (in NodeJS) on the AWS public cloud services. |
| AWS Lambda | Runtime execution environment for the Microservice functions. |
| AWS API Gateway | REST API control point for the Microservice functions and composite application. |
| AWS Cognito | Application for managing user identities used to log into and secure the Microservice applications. |
| AWS DynamoDB | NoSQL database used for persistence of Microservice entities. |
| NodeJS (w/express &amp; handlebars) | Development framework used for development of the atomic Microservices, front-end admin application and mobile application. |
