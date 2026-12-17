# Jenkins CI/CD Pipeline Automation

## Project Overview

This project demonstrates the implementation of an end-to-end CI/CD pipeline using Jenkins on an AWS EC2 Ubuntu instance.

The pipeline integrates multiple DevOps tools to automate application building, code quality analysis, artifact management, deployment and Docker image publishing.

## Technologies Used

- AWS EC2 – Cloud infrastructure
- Jenkins – CI/CD automation
- Git & GitHub – Version control
- Maven – Application build
- SonarQube – Code quality analysis
- Sonatype Nexus – Artifact management
- Apache Tomcat 9 – Application deployment
- Docker – Containerization
- Docker Hub – Image repository

## Pipeline Stages

1. Clone source code from GitHub
2. Build application using Maven
3. Perform SonarQube analysis
4. Verify Quality Gate
5. Publish WAR artifact to Nexus
6. Deploy application to Tomcat
7. Build Docker image
8. Push Docker image to Docker Hub

## Implementation

Configured Jenkins and integrated the required DevOps tools and credentials to automate the application delivery workflow.

The pipeline was executed successfully, covering the build, analysis, artifact publishing, deployment and Docker image publishing stages.

## Docker Hub

Image repository: anitajomon/mavenwebapp

## Project Structure

- Jenkinsfile
- Dockerfile
- README.md

## Learning Outcome

Gained hands-on experience in Jenkins pipeline configuration, AWS infrastructure, DevOps tool integration, automated deployment and containerization.

Note: The Maven web application used for this implementation was provided as part of institute training. The focus of this project was the CI/CD pipeline configuration and integration.
