# SDLC Phases 
The Software engineering lifecycle phases are defined for the attendance app. A focus is given in DevSecOps and SRE as it will become a SaaS product. This page presents a high level view of the DevSecOps stages. The next page includes the detailed aspects of the DevSecOps lifecycle.

```mermaid
graph TD
    A[Planning] -->|Define goals and requirements| B[Development]
    B -->|Write code and build applications| C[Testing]
    C -->|Automated testing and CI| D[Integration]
    D -->|Code integration and CI| E[Deployment]
    E -->|Automated deployment and CD| F[Monitoring]
    F -->|Continuous monitoring| G[Feedback]
    G -->|Collect feedback and improve| A
```

## Planning:

Define the goals and requirements of the project.
Plan the development and deployment processes.

## Development:

Developers write code and build applications.
Version control systems are used to manage code changes.

## Testing:
Automated testing ensures the quality and functionality of the code.

## Release Management strategy
### Git Branching Strategy

Automated deployment tools deploy the application to different environments.
Continuous Deployment (CD) automates the release process.
### CI
Continuous Integration (CI) tools automate the testing process.
Integration:

Code changes are integrated into a shared repository.
CI tools automatically build and test the integrated code.

### Deployment:

## Monitoring:

Continuous monitoring of application performance and infrastructure.
Detect and address issues in real-time.

## Feedback:

Collect feedback from users and stakeholders.
Use feedback to improve future development cycles.


