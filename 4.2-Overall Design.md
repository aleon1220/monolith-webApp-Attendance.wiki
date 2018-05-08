## 4.2 Overall Design

The Attendance System makes use of five microservices. These are represented in figure 13.

There are 5 microservices in use. They are:

1. User
2. Registration
3. Paper
4. Room
5. Attendance

![MicroServicesAPI](images/2018/05/microservicesapi.png)

_Figure 13: Microservices involved in the Attendance Webapp System_

Each microservice performs a dedicated function unique to itself. The microservices are exposed in the mulesfot ESB running in a private cloud IaaS environment. The following sections describe the functionality of each of the microservices involved.

### 4.2.1 Attendance Microservice

The Attendance Microservice allows a user to register whether they will be present or absent from a paper.

#### Endpoint URI&#39;s

POST - [https://v7uvize1nc.execute-api.us-east-1.amazonaws.com/dev/attendance](https://v7uvize1nc.execute-api.us-east-1.amazonaws.com/dev/attendance) [
](https://v7uvize1nc.execute-api.us-east-1.amazonaws.com/dev/attendance) GET - [https://v7uvize1nc.execute-api.us-east-1.amazonaws.com/dev/attendance](https://v7uvize1nc.execute-api.us-east-1.amazonaws.com/dev/attendance)

#### Swagger Definition

```
---
swagger: &quot;2.0&quot;

info:

  version: &quot;2017-09-04T07:10:30Z&quot;

  title: &quot;dev-attendance-microservice&quot;

host: &quot;v7uvize1nc.execute-api.us-east-1.amazonaws.com&quot;

basePath: &quot;/dev&quot;

schemes:

- &quot;https&quot;

paths:

  /attendance:

    get:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Attendees&quot;

      security:

      - 1\_0Hd1KoM5a: []

    post:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;Attendance&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/Attendance&quot;

      responses:

        201:

          description: &quot;201 response&quot;

          schema:

            $ref: &quot;#/definitions/Attendance&quot;

      security:

      - 1\_0Hd1KoM5a: []

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;

securityDefinitions:

  1\_0Hd1KoM5a:

    type: &quot;apiKey&quot;

    name: &quot;Authorization&quot;

    in: &quot;header&quot;

    x-amazon-apigateway-authtype: &quot;cognito\_user\_pools&quot;

definitions:

  Attendance:

    type: &quot;object&quot;

    properties:

      studentId:

        type: &quot;string&quot;

        description: &quot;A unique student identifier.&quot;

      createdAt:

        type: &quot;string&quot;

        format: &quot;date-time&quot;

        description: &quot;Record creation date (read only).&quot;

      classDate:

        type: &quot;string&quot;

        format: &quot;date-time&quot;

        description: &quot;Class date date (read only).&quot;

      paperId:

        type: &quot;string&quot;

        description: &quot;A unique paper identifier.&quot;

      status:

        type: &quot;string&quot;

        description: &quot;Status of the user - present|absent.&quot;

    title: &quot;Attendance&quot;

  Attendees:

    title: &quot;Attendees&quot;

    type: &quot;array&quot;

    items:

      $ref: &quot;#/definitions/Attendance&quot;
```

#### Sample Payloads

Make sure header content-type is set to _application/json_.

##### HTTP POST

#### Register attendance for a student

N.B. call the Composite Service addAttendance function to register your attendance.

 HTTP GET

Header

Authorization:&lt;IdToken&gt;

#### List all attendances (filter parameters studentId=? and/or paperId=?)

![Validation](images/2018/05/validation.png)

_Figure 14: validation for student registration_

 The add paper orchestration allows an administrator to add a new course to the system, checking that the lecturer and room Id&#39;s passed are valid Id&#39;s in the system before creating the paper.

![AddPaper](images/2018/05/addpaper.png)

_Figure 15: Add paper Orchestration_

The add registration orchestration allows a student to register to take a particular paper in the system, first checking that they are a valid student and that the desired paper exists within the system.


![Orchestration](images/2018/05/orchestration.png)

_Figure 16:_ _Add registration orchestration_

The signup form allows a user to register an identity and link it to their user profile for access to the system. An administrator must&#39;ve first created their user record in the system. This orchestration will check for the existence of the user record, create their identity and assign it to an identity group based off information in the user record.

![serviceSignUp](images/2018/05/servicesignup.png)

##### _Figure17: Signup orchestration_

#### Endpoint URI&#39;s
```

POST [https://xgdeevdwh1.execute-api.us-east-1.amazonaws.com/addAttendance](https://xgdeevdwh1.execute-api.us-east-1.amazonaws.com/addAttendance)

POST [https://xgdeevdwh1.execute-api.us-east-1.amazonaws.com/addRegistration](https://xgdeevdwh1.execute-api.us-east-1.amazonaws.com/addRegistration)

POST [https://xgdeevdwh1.execute-api.us-east-1.amazonaws.com/addPaper](https://xgdeevdwh1.execute-api.us-east-1.amazonaws.com/addPaper)

POST [https://xgdeevdwh1.execute-api.us-east-1.amazonaws.com/signup](https://xgdeevdwh1.execute-api.us-east-1.amazonaws.com/signup)

#### Swagger Definition

---

swagger: &quot;2.0&quot;

info:

  version: &quot;2017-09-02T10:54:01Z&quot;

  title: &quot;dev-composite-service&quot;

host: &quot;xgdeevdwh1.execute-api.us-east-1.amazonaws.com&quot;

basePath: &quot;/dev&quot;

schemes:

- &quot;https&quot;

paths:

  /addAttendance:

    post:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Empty&quot;

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Empty&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;

  /addPaper:

    post:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Empty&quot;

options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Empty&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;

  /addRegistration:

    post:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Empty&quot;

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Empty&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;

  /signup:

    post:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Empty&quot;

definitions:

  Empty:

    type: &quot;object&quot;

    title: &quot;Empty Schema&quot;

#### Sample Payloads

Make sure header content-type is set to _application/json_.

##### HTTP POST

Header

Authorization:&lt;IdToken&gt;

#### Register attendance for a student

{

&quot;studentId&quot;: &quot;246810&quot;,

&quot;paperId&quot;: &quot;INFS808&quot;,

 &quot;status&quot;: &quot;present&quot;

}

#### Publish a new paper/course

{

&quot;id&quot;: &quot;INFS808&quot;,

&quot;lecturerId&quot;: &quot;246810&quot;,

&quot;name&quot;: &quot;A new course&quot;,

&quot;stream&quot;: &quot;30&quot;,

&quot;year&quot;: &quot;2017&quot;,

&quot;room&quot;: &quot;WT201&quot;

}

#### Register a student for a paper

{

&quot;studentId&quot;: &quot;246810&quot;,

&quot;paperId&quot;: &quot;INFS808&quot;

}

#### User sign-up

{

&quot;id&quot;: &quot;246810&quot;,

&quot;password&quot;: &quot;Value12#&quot;,

&quot;email&quot;: [jonathan.t@xtra.co.nz](mailto:jonathan.t@xtra.co.nz)

}

### 4.2.2 Identity Microservice

The Identity Microservice allows a user to login/logout/signup to the Attendance application.

#### Endpoint URI&#39;s

POST - [https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/login](https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/login) [
](https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/login) POST - [https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/identity](https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/identity) [
](https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/identity) POST - [https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/identity/{id}/group](https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/identity/%7Bid%7D/group) [
](https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/identity/%7Bid%7D/group) GET - [https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/session](https://ctpoixww04.execute-api.us-east-1.amazonaws.com/dev/session)

Swagger Definition

---swagger: &quot;2.0&quot;

info:  version: &quot;2017-09-01T22:11:06Z&quot;

title: &quot;dev-identity-microservice&quot;

host: &quot;ctpoixww04.execute-api.us-east-1.amazonaws.com&quot;

basePath: &quot;/dev&quot;

schemes:

- &quot;https&quot;

paths:

  /identity:

    post:

      consumes:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;CreateIdentityRequest&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/CreateIdentityRequest&quot;

      responses: {}

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;

  /identity/{id}/group:

    post:

      consumes:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;AddIdentityToGroupRequest&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/AddIdentityToGroupRequest&quot;

      responses: {}

    options:

      consumes:

- &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

     responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

/login:

    post:

      consumes:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;LoginRequest&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/LoginRequest&quot;

      responses: {}

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;

  /session:

   get:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Session&quot;

      security:

      - 1\_0Hd1KoM5a: []

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          headers:

Access-Control-Allow-Origin:

type: &quot;string&quot;

Access-Control-Allow-Methods:

type: &quot;string&quot;

Access-Control-Allow-Credentials:

type: &quot;string&quot;

 Access-Control-Allow-Headers:

type: &quot;string&quot;

  /token:

    post:

      consumes:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;TokenRequest&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/TokenRequest&quot;

      responses: {}

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description:

 &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

           Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

securityDefinitions:

  1\_0Hd1KoM5a:

    type: &quot;apiKey&quot;

    name: &quot;Authorization&quot;

    in: &quot;header&quot;

    x-amazon-apigateway-authtype: &quot;cognito\_user\_pools&quot;

definitions:

  CreateIdentityRequest:

    type: &quot;object&quot;

    required:

    - &quot;email&quot;

    - &quot;id&quot;

    - &quot;password&quot;

    properties:

      password:

        type: &quot;string&quot;

      id:

        type: &quot;string&quot;

      email:

        type: &quot;string&quot;

    title: &quot;CreateIdentityRequest&quot;

  TokenRequest:

    type: &quot;object&quot;

    required:

    - &quot;id&quot;

    - &quot;refreshToken&quot;

    properties:

      id:

        type: &quot;string&quot;

      refreshToken:

        type: &quot;string&quot;

    title: &quot;TokenRequest&quot;

  AddIdentityToGroupRequest:

  type: &quot;object&quot;

    required:

    - &quot;group&quot;

    properties:

      group:

        type: &quot;string&quot;

    title: &quot;AddIdentityToGroupRequest&quot;

  LoginRequest:

    type: &quot;object&quot;

    required:

    - &quot;id&quot;

    - &quot;password&quot;

    properties:

      password:

        type: &quot;string&quot;

      id:

        type: &quot;string&quot;

    title: &quot;LoginRequest&quot;

  Session:

    type: &quot;object&quot;

    properties:

      groups:

        type: &quot;string&quot;

        description:

 &quot;Group membership of current logged in User.&quot;

      username:

        type: &quot;string&quot;

        description:

 &quot;Current logged in User.&quot;

    title: &quot;Session&quot;

#### Sample Payloads

Make sure header content-type is set to _application/json_.

##### HTTP POST

#### User sign-up

_N.B. call the Composite Service sign up function to register your user id._

#### User login

{

&quot;id&quot;: &quot;246810&quot;,

&quot;password&quot;: &quot;Value12#&quot;,

}

##### HTTP GET

#### Validate session

Header

Authorization:&lt;IdToken&gt;

_no body_

### 4.2.3 Paper Microservice

The Paper Microservice allows users to create, update, query and delete papers/courses.

#### Endpoint URI&#39;s

POST - [https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper) [
](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper) GET - [https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/{id}](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/%7Bid%7D) [
](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/%7Bid%7D) GET - [https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper) [
](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper) PUT - [https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/{id}](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/%7Bid%7D) [
](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/%7Bid%7D) PATCH - [https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/{id}](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/%7Bid%7D) [
](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/%7Bid%7D) DELETE - [https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/{id}](https://m4pss0w907.execute-api.us-east-1.amazonaws.com/dev/paper/%7Bid%7D)

#### Swagger Definition

---swagger: &quot;2.0&quot;

info:

  version: &quot;2017-09-04T07:12:14Z&quot;

  title: &quot;dev-paper-microservice&quot;

host: &quot;m4pss0w907.execute-api.us-east-1.amazonaws.com&quot;

basePath: &quot;/dev&quot;

schemes:

- &quot;https&quot;

paths:

  /paper:

    get:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Papers&quot;

      security:

      - 1\_0Hd1KoM5a: []

    post:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;Paper&quot;

       required: true

        schema:

          $ref: &quot;#/definitions/Paper&quot;

      responses:

        201:

          description: &quot;201 response&quot;

          schema:

            $ref: &quot;#/definitions/Paper&quot;

     security:

      - 1\_0Hd1KoM5a: []

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;

  /paper/{id}:

    get:

      produces:

      - &quot;application/json&quot;

     responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Paper&quot;

      security:

      - 1\_0Hd1KoM5a: []

    put:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;Paper&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/Paper&quot;

      responses:

        201:

          description: &quot;201 response&quot;

          schema:

            $ref: &quot;#/definitions/Paper&quot;

      security:

      - 1\_0Hd1KoM5a: []

    delete:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Paper&quot;

      security:

      - 1\_0Hd1KoM5a: []

    options:

      consumes:

      - &quot;application/json&quot;

     produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

           Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;

    patch:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;Paper&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/Paper&quot;

     responses:

        201:

          description: &quot;201 response&quot;

          schema:

            $ref: &quot;#/definitions/Paper&quot;

      security:

      - 1\_0Hd1KoM5a: []

securityDefinitions:

  1\_0Hd1KoM5a:

    type: &quot;apiKey&quot;

    name: &quot;Authorization&quot;

    in: &quot;header&quot;

    x-amazon-apigateway-authtype: &quot;cognito\_user\_pools&quot;definitions:

  Papers:

   title: &quot;Papers&quot;

    type: &quot;array&quot;

    items:

      $ref: &quot;#/definitions/Paper&quot;

  Paper:

   type: &quot;object&quot;

    properties:

      lecturerId:

        type: &quot;string&quot;

       description: &quot;A unique lecturer identifier.&quot;

      createdAt:

        type: &quot;string&quot;

       format: &quot;date-time&quot;

        description: &quot;Record creation date (read only).&quot;

      stream:

        type: &quot;string&quot;

        description: &quot;Stream of the paper&quot;

      year:

        type: &quot;string&quot;

        description: &quot;Semester of the paper.&quot;

      name:

        type: &quot;string&quot;

        description: &quot;Descriptive name of the paper.&quot;

     id:

        type: &quot;string&quot;

        description: &quot;A unique paper identifier.&quot;

      room:

        type: &quot;string&quot;

        description: &quot;Reference to the building and room location of the paper.&quot;

      status:

        type: &quot;string&quot;

        description: &quot;Status of the paper - active|inactive.&quot;

     updatedAt:

        type: &quot;string&quot;

        format: &quot;date-time&quot;

        description: &quot;Record update date (read only).&quot;

####     title: &quot;Paper&quot;
Sample Payloads

Make sure header content-type is set to _application/json_.

##### HTTP POST

#### Register a new paper

_N.B. call the Composite Service addPaper  function to register your new course._

### 4.2.4 Registration Microservice

The Registration Microservice allows a user to register to attend a paper.

#### Endpoint URI&#39;s

POST - [https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration](https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration) [
](https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration) GET - [https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration/{id}](https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration/%7Bid%7D) [
](https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration/%7Bid%7D) GET - [https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration](https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration) [
](https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration) DELETE - [https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration/{id}](https://tsom3l8zzg.execute-api.us-east-1.amazonaws.com/dev/registration/%7Bid%7D)

#### Swagger Definition

---

swagger: &quot;2.0&quot;

info:  version: &quot;2017-09-04T07:14:01Z&quot;

  title: &quot;dev-registration-microservice&quot;

host: &quot;tsom3l8zzg.execute-api.us-east-1.amazonaws.com&quot;

basePath: &quot;/dev&quot;

schemes:

- &quot;https&quot;

paths:

  /registration:

    get:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Registrations&quot;

      security:

      - 1\_0Hd1KoM5a: []

    post:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;Registration&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/Registration&quot;

      responses:

        201:

         description: &quot;201 response&quot;

         schema:

            $ref: &quot;#/definitions/Registration&quot;

     security:

      - 1\_0Hd1KoM5a: []

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

       200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;  /registration/{id}:

    get:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Registration&quot;

     security:

      - 1\_0Hd1KoM5a: []

   delete:

      produces:

      - &quot;application/json&quot;

     responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Registration&quot;

     security:

      - 1\_0Hd1KoM5a: []

    options:

     consumes:

      - &quot;application/json&quot;

     produces:

      - &quot;application/json&quot;

     responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;securityDefinitions:

  1\_0Hd1KoM5a:

    type: &quot;apiKey&quot;

    name: &quot;Authorization&quot;

    in: &quot;header&quot;

    x-amazon-apigateway-authtype: &quot;cognito\_user\_pools&quot;

definitions:

  Registrations:

    title: &quot;Registrations&quot;

    type: &quot;array&quot;

    items:

      $ref: &quot;#/definitions/Registration&quot;

  Registration:

    type: &quot;object&quot;

   properties:

      studentId:

        type: &quot;string&quot;

        description: &quot;A unique student identifier.&quot;

     createdAt:

        type: &quot;string&quot;

        format: &quot;date-time&quot;

        description: &quot;Record creation date (read only).&quot;

      paperId:

        type: &quot;string&quot;

        description: &quot;A unique paper identifier.&quot;

      status:

       type: &quot;string&quot;

        description: &quot;Status of the user - active|inactive.&quot;

      updatedAt:

        type: &quot;string&quot;

        format: &quot;date-time&quot;

       description: &quot;Record update date (read only).&quot;

    title: &quot;Registration&quot;

#### Sample Payloads

Make sure header content-type is set to _application/json_.

Header

Authorization:&lt;IdToken&gt;

#### Register course for a student

_N.B. call the Composite Service addRegistration  function to register a student  for a new course._

### 4.2.5 Room Microservice

The Room Microservice allows users to create and query classrooms.

#### Endpoint URI&#39;s

POST - [https://rcd471phrl.execute-api.us-east-1.amazonaws.com/dev/room](https://rcd471phrl.execute-api.us-east-1.amazonaws.com/dev/room) [
](https://rcd471phrl.execute-api.us-east-1.amazonaws.com/dev/room) GET - [https://rcd471phrl.execute-api.us-east-1.amazonaws.com/dev/room/{id}](https://rcd471phrl.execute-api.us-east-1.amazonaws.com/dev/room/%7Bid%7D) [
](https://rcd471phrl.execute-api.us-east-1.amazonaws.com/dev/room/%7Bid%7D) GET - [https://rcd471phrl.execute-api.us-east-1.amazonaws.com/dev/room](https://rcd471phrl.execute-api.us-east-1.amazonaws.com/dev/room)

#### Swagger Definition

---

swagger:

 &quot;2.0&quot;

info:

  version: &quot;2017-09-04T07:15:15Z&quot;

  title: &quot;dev-room-microservice&quot;

host: &quot;rcd471phrl.execute-api.us-east-1.amazonaws.com&quot;

basePath: &quot;/dev&quot;

schemes:

- &quot;https&quot;

paths:

  /room:

    get:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Rooms&quot;

      security:

      - 1\_0Hd1KoM5a: []

    post:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;Room&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/Room&quot;

      responses:

        201:

          description: &quot;201 response&quot;

          schema:

            $ref: &quot;#/definitions/Room&quot;

      security:

      - 1\_0Hd1KoM5a: []

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;

  /room/{id}:

    get:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Room&quot;

      security:

      - 1\_0Hd1KoM5a: []

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;securityDefinitions:

  1\_0Hd1KoM5a:

    type: &quot;apiKey&quot;

    name: &quot;Authorization&quot;

    in: &quot;header&quot;

    x-amazon-apigateway-authtype: &quot;cognito\_user\_pools&quot;

definitions:

  Room:

    type: &quot;object&quot;

    properties:

      createdAt:

        type: &quot;string&quot;

        format: &quot;date-time&quot;

        description: &quot;Record creation date (read only).&quot;

      description:

        type: &quot;string&quot;

        description: &quot;A unique descriptor for the room.&quot;

      id:

        type: &quot;string&quot;

        description: &quot;A unique room identifier.&quot;

    title: &quot;Room&quot;

  Rooms:

    title: &quot;Rooms&quot;

    type: &quot;array&quot;

    items:

      $ref: &quot;#/definitions/Room&quot;

#### Sample Payloads

Make sure header content-type is set to _application/json_.

##### HTTP POST

Header

Authorization:&lt;IdToken&gt;

#### Create a new room record

{

  &quot;id&quot;: &quot;WT201&quot;,

  &quot;description&quot;: &quot;A class room in the WT building&quot;

}

### 4.2.6 User Microservice

The User Microservice allows us to create/update/get/list a User from the Attendance application.

#### Endpoint URI&#39;s

POST - [https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user) [
](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user) GET - [https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/{id}](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/%7Bid%7D) [
](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/%7Bid%7D) GET - [https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user) [
](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user) PUT - [https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/{id}](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/%7Bid%7D) [
](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/%7Bid%7D) PATCH - [https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/{id}](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/%7Bid%7D) [
](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/%7Bid%7D) DELETE - [https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/{id}](https://fahze41owc.execute-api.us-east-1.amazonaws.com/dev/user/%7Bid%7D)

#### Swagger Definition

---

swagger: &quot;2.0&quot;

info:  version: &quot;2017-09-04T07:16:51Z&quot;

  title: &quot;dev-user-microservice&quot;

host: &quot;fahze41owc.execute-api.us-east-1.amazonaws.com&quot;

basePath: &quot;/dev&quot;schemes:

- &quot;https&quot;paths:

  /user:

    get:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/Users&quot;

      security:

      - 1\_0Hd1KoM5a: []

    post:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;User&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/User&quot;

      responses:

        201:

          description: &quot;201 response&quot;

          schema:

            $ref: &quot;#/definitions/User&quot;

      security:

      - 1\_0Hd1KoM5a: []

    options:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;  /user/{id}:

    get:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/User&quot;

    put:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;User&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/User&quot;

      responses:

        201:

          description: &quot;201 response&quot;

          schema:

            $ref: &quot;#/definitions/User&quot;

      security:

      - 1\_0Hd1KoM5a: []

    delete:

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/User&quot;

      security:

      - 1\_0Hd1KoM5a: []

    options:

     consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          headers:

            Access-Control-Allow-Origin:

              type: &quot;string&quot;

            Access-Control-Allow-Methods:

              type: &quot;string&quot;

            Access-Control-Allow-Credentials:

              type: &quot;string&quot;

            Access-Control-Allow-Headers:

              type: &quot;string&quot;

    patch:

      consumes:

      - &quot;application/json&quot;

      produces:

      - &quot;application/json&quot;

      parameters:

      - in: &quot;body&quot;

        name: &quot;User&quot;

        required: true

        schema:

          $ref: &quot;#/definitions/User&quot;

      responses:

        200:

          description: &quot;200 response&quot;

          schema:

            $ref: &quot;#/definitions/User&quot;

      security:

      - 1\_0Hd1KoM5a: []

securityDefinitions:  1\_0Hd1KoM5a:

    type: &quot;apiKey&quot;

    name: &quot;Authorization&quot;

    in: &quot;header&quot;

    x-amazon-apigateway-authtype: &quot;cognito\_user\_pools&quot;

definitions:

  User:

    type:

 &quot;object&quot;

    properties:

      firstName:

        type: &quot;string&quot;

      lastName:

        type: &quot;string&quot;

      createdAt:

        type: &quot;string&quot;

        format: &quot;date-time&quot;

        description: &quot;Record creation date (read only).&quot;

      id:

        type: &quot;string&quot;

        description: &quot;A unique user identifier.&quot;

      type:

        type: &quot;string&quot;

        description: &quot;Type of user - student|lecturer|administrator.&quot;

     status:

        type: &quot;string&quot;

       description: &quot;Status of the user - active|inactive.&quot;

      updatedAt:

        type: &quot;string&quot;

        format: &quot;date-time&quot;

        description: &quot;Record update date (read only).&quot;

    title:

 &quot;User&quot;

 Users:

    title: &quot;Users&quot;

   type: &quot;array&quot;

    items:

      $ref: &quot;#/definitions/User&quot;

#### Sample Payloads

Make sure header content-type is set to _application/json_.

##### HTTP GET

#### List users ( **no** user id passed in URI)

[{

&quot;id&quot;: &quot;102030&quot;

      &quot;firstName&quot;: &quot;Julito&quot;,

      &quot;lastName&quot;: &quot;Schwartzenegger&quot;,

      &quot;type&quot;: &quot;administrator&quot;,

      &quot;status&quot;: &quot;active&quot;,

      &quot;createdAt&quot;: &quot;2017-08-31T00:10:38.357Z&quot;,

      &quot;updatedAt&quot;: &quot;2017-08-31T00:10:38.357Z&quot;},

{

&quot;id&quot;: &quot;103460&quot;

      &quot;firstName&quot;: &quot;Barrack&quot;,

      &quot;lastName&quot;: &quot;Obama&quot;,

      &quot;type&quot;: &quot;student&quot;,

      &quot;status&quot;: &quot;inactive&quot;,

      &quot;createdAt&quot;: &quot;2017-08-31T00:10:38.357Z&quot;,

      &quot;updatedAt&quot;: &quot;2017-08-31T00:10:38.357Z&quot;},

         _etc …_]

#### Retrieve user (user id passed in URI)

{

 &quot;id&quot;: &quot;102030&quot;

      &quot;firstName&quot;: &quot;Julito&quot;,

      &quot;lastName&quot;: &quot;Schwartzenegger&quot;,

      &quot;type&quot;: &quot;administrator&quot;,

      &quot;status&quot;: &quot;active&quot;,

      &quot;createdAt&quot;: &quot;2017-08-31T00:10:38.357Z&quot;,

      &quot;updatedAt&quot;: &quot;2017-08-31T00:10:38.357Z&quot;

}

HTTP POST

Header

Authorization:&lt;IdToken&gt;

Request body with &quot;id&quot;

{

      &quot;id&quot;: &quot;10295765&quot;,

      &quot;firstName&quot;: &quot;Arnold&quot;,

      &quot;lastName&quot;: &quot;Schwartzenegger&quot;,

      &quot;type&quot;: &quot;administrator&quot;

}

Request body no &quot;id&quot; (will be autogenerated)

{

      &quot;firstName&quot;: &quot;Arnold&quot;,

      &quot;lastName&quot;: &quot;Schwartzenegger&quot;,

      &quot;type&quot;: &quot;administrator&quot;

}

Request body fail Scenario

{

    &quot;firstName&quot;: &quot;Arnold&quot;,

      &quot;lastName&quot;: &quot;Schwartzenegger&quot;,

      &quot;type&quot;: &quot;trapeze artist&quot;

}

HTTP PUT

Header

Authorization:&lt;IdToken&gt;

Request body activate user (user id passed in URI)

{

    &quot;firstName&quot;: &quot;Jack&quot;,

      &quot;lastName&quot;: &quot;Black&quot;,

      &quot;type&quot;: &quot;lecturer&quot;,

     &quot;status&quot;: &quot;active&quot;

}

Request body deactivate user (user id passed in URI)

{

  &quot;firstName&quot;: &quot;Jack&quot;,

      &quot;lastName&quot;: &quot;Black&quot;,

      &quot;type&quot;: &quot;lecturer&quot;,

     &quot;status&quot;: &quot;inactive&quot;

}

Request body fail scenario (user id passed in URI)

{

 &quot;firstName&quot;: &quot;Jack&quot;,

      &quot;lastName&quot;: &quot;Black&quot;,

     &quot;type&quot;: &quot;lecturer&quot;,

      &quot;status&quot;: &quot;off&quot;

}

```

### 4.2.7 Composite Service

The Composite Service will provide composite functionality (processes) to drive Microservice operations. As the atomic Microservice functions are fine grained and loosely coupled, something is required to drive logic over the top of them. The composite service implements this functionality using Mulesoft as a process orchestrator. Mulesoft is an ESB and centralizes the invocations from different sources to perform simple data processing and transformation and eventually invoke AWS API apigateway again. The purpose of this is to allow the maximum interoperability and the interaction between an ESB for services and an API Gateway for microservices.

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
