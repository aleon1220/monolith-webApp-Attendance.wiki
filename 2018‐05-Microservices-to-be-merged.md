## 4.2 Microservices Design

The Attendance System makes use of five microservices. These are represented in figure 13.

There are 5 microservices in use. They are:

1. Attendance
2. Registration
3. Paper
4. Room
5. User

![MicroServicesAPI](images/2018/05/microservicesapi.png)

_Figure 13: Microservices involved in the Attendance Webapp System_

Each microservice performs a dedicated function unique to itself. The microservices are exposed in the mulesfot ESB running in a private cloud IaaS environment. The following sections describe the functionality of each of the microservices involved.

### 4.2.7 Composite Service

The Composite Service will provide composite functionality (processes) to drive Microservice operations. As the atomic Microservice functions are fine grained and loosely coupled, something is required to drive logic over the top of them. The composite service implements this functionality using Mulesoft as a process orchestrator. Mulesoft is an ESB and centralizes the invocations from different sources to perform simple data processing and transformation and eventually invoke AWS API Gateway again. The purpose of this is to allow the maximum interoperability and the interaction between an ESB for services and an API Gateway for microservices.

#### Exposed Services functionalities:

![MuleSoft Project](/images/2018/05/soaproject-composite-service.jpg)

_Figure: shows the services that are being orchestrated in AnyPoint IDE for MuleSoft_

1. post:/signup:application/json:composite-config: creates user in AWS API Gateway invocation.

![SignUp](images/2018/05/signup.png)

_Figure: sign up microservice functionality_

2. post:/addAttendance:application/json:composite-config: creates attendance record by sending the token with the ID of the authenticated user.

![AddAttendance](images/2018/05/addattendance.png)

_Figure: Adds student attendance_

3. post:/addPaper:application/json:composite-config: creates a record in Amazon Dynamo DB of a new Paper taught by a lecturer in a Room.

![addPaperToDB](images/2018/05/addpapertodb.png)

_Figure: Adds a record to DynamoDB in AWS API GateWay invocation_

4. post:/addRegistration:application/json:composite-config: registers a student to a paper or class.

![RegistersStudent](images/2018/05/registersstudent.png)

_Figure: Adds registration of a student by invoking the microservice functionality._

##### Error handling and excetption

when HTTP codes are generated due to an event the ESB is configured to take some HTTP codes and send back a customized message as a response.

![ErrorHandling](images/2018/05/errorhandling.png)

_Figure: Error handling and customized HTTP response._
