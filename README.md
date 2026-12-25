
# Student Result — Jenkins CI Pipeline

A Python application demonstrating student result calculation, automated unit testing and continuous integration using Jenkins.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-Continuous_Integration-orange?style=for-the-badge)

## Overview

This project demonstrates continuous integration through a Python-based student result calculation application.

Jenkins is used to automate test execution and help identify errors introduced during software development.

## Objectives

- Develop a Python application for student result calculation.
- Implement automated unit tests.
- Configure a Jenkins pipeline.
- Understand continuous integration workflows.
- Detect and correct software defects.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Jenkins | Continuous integration |
| Git | Version control |
| GitHub | Remote repository |
| Unit testing | Automated validation |

## Pipeline Architecture

```mermaid
flowchart TD
    A[Developer] --> B[Git Commit and Push]
    B --> C[GitHub Repository]
    C --> D[Jenkins Pipeline]
    D --> E[Source Code Checkout]
    E --> F[Python Test Execution]
    F --> G{Test Result}
    G -->|Pass| H[Successful Build]
    G -->|Fail| I[Failed Build]
    I --> J[Debug and Fix]
    J --> B
```

## Repository Structure

```text
Student-Result-CI/
├── Jenkinsfile
├── result.py
├── test_result.py
├── .gitignore
└── README.md
```

## Getting Started

```bash
git clone https://github.com/Nehaka-del/Student-Result-CI.git
cd Student-Result-CI
```

Review the application and testing files before running the Python program or configuring the Jenkins pipeline.

## Jenkins Pipeline Setup

1. Install and configure Jenkins.
2. Create a new Pipeline job.
3. Configure Pipeline script from SCM.
4. Select Git as the source control system.
5. Enter the repository URL.
6. Configure the appropriate branch.
7. Set the script path to Jenkinsfile.
8. Save the pipeline and select Build Now.
9. Review the console output.

## Learning Outcomes

- Jenkins pipeline configuration
- Continuous integration principles
- Python unit testing
- Build failure analysis
- Git and GitHub integration

## Future Improvements

- Cross-platform pipeline configuration
- Code coverage reporting
- Automated linting
- Continuous delivery integration

## Author

[Neha K A](https://github.com/Nehaka-del)
