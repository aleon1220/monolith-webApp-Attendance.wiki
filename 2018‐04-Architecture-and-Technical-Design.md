# 4. Architecture and Technical Design

## 4.1 Overall Architecture

Figure 12 represents the overall architecture of the Attendance System.

The different software components included in the system include the following:

1. Microsoft SaaS Cloud – Visual Studio Online

2. Amazon AWS Public Cloud

	2.1 API Gateway

	2.2 DynamoDB

	2.3 Cognito

	2.4 Lambda

3. Google Public Cloud

	3.1 J2EE using PrimeFaces

	3.2 WSDL and REST Invocation to a random web service provider

4. Private Cloud contains user interface developed in javascript for mobile access and another instance of the J2EE main Web App primeFaces as a BackUp

5. Mulesoft

![Architecture](https://imgur.com/LDVqx71.png)

_Figure 12 represents the overall architecture of the Attendance System_
