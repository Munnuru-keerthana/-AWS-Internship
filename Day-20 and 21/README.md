# INTERNSHIP DAILY REPORT
## Day 20 & Day 21 – Jenkins Pipeline and Webhooks

**Student ID:** STU-00043  

## 1. Objective

The main objective of Day 20 and Day 21 was to understand Jenkins Pipeline Automation and GitHub Webhook Integration. The sessions focused on creating and executing Jenkins pipelines, understanding pipeline stages, and monitoring build results. I also learned how to connect GitHub with Jenkins using webhooks to trigger automated builds whenever changes are pushed to the repository.

## 2. Topics Covered

### 2.1 Jenkins Pipeline
Jenkins Pipeline is an automation feature used to build, test and deploy applications. It defines a sequence of tasks that Jenkins executes automatically. It reduces manual effort and makes the software development process easier. It also helps maintain a consistent workflow.

### 2.2 Jenkinsfile
A Jenkinsfile is a text file that contains instructions for executing a Jenkins Pipeline. It defines the stages and steps involved in the automation process. It helps store pipeline configurations along with the project source code. Jenkins reads this file and executes the defined workflow.

### 2.3 Groovy
Groovy is a programming language used to write Jenkins Pipeline scripts. It provides a simple syntax for defining pipeline instructions. Using Groovy, we can specify stages, steps and commands. It helps automate different activities in the software development process.

### 2.4 Pipeline Stages and Steps
A Jenkins Pipeline is divided into different stages, and each stage contains steps to perform a specific task. Stages help organise the workflow into smaller sections. Each stage performs an activity such as retrieving source code, testing or building an application. This makes pipeline execution easier to understand and monitor.

### 2.5 Git Checkout
Git Checkout is the process of retrieving source code from a Git repository into the Jenkins workspace. It allows Jenkins to access the latest project files required for the build process. A repository URL and branch are specified during checkout. It is generally the first stage in a Jenkins Pipeline.

### 2.6 Maven Build Automation
Maven is a build automation and dependency management tool mainly used for Java applications. It helps compile source code, manage project dependencies and execute test cases. Maven can also package an application into a distributable format. It simplifies and automates the application build process.

### 2.7 Java Environment Setup
Java provides the runtime and development environment required for Java-based applications. Jenkins uses Java to execute its operations, while Java development tools help compile application source code. A properly configured Java environment is important for successful pipeline execution. Version verification helps ensure the required tools are available.

### 2.8 Docker and Containerization
Docker is a platform used to package applications and their dependencies into containers. Containers provide an isolated environment in which applications can run consistently. Docker makes applications easier to build, distribute and deploy. It also helps reduce differences between development and deployment environments.

### 2.9 Docker Image and Dockerfile
A Docker image is a packaged template containing an application and its required dependencies. A Dockerfile contains instructions used to create the image. The image can be used to create and run Docker containers. Docker images help maintain consistency when deploying applications across different environments.

### 2.10 Jenkins Build Logs and Troubleshooting
Jenkins provides build logs to understand the execution of pipeline stages. Stage View displays the status of each stage, while Console Output provides detailed execution information. These logs help identify errors during testing, building and deployment. Troubleshooting helps locate problems and understand the reasons for pipeline failures.

### 2.11 GitHub Webhooks
A GitHub Webhook is used to send automatic notifications when specific events occur in a GitHub repository. It connects GitHub with external applications such as Jenkins. When changes are pushed to a repository, GitHub sends an event notification to the configured endpoint. This helps automate the software build process.

### 2.12 Jenkins GitHub Integration and Build Triggers
Jenkins can be integrated with GitHub to automatically start pipeline execution when repository changes occur. Build triggers define the events that initiate a Jenkins job. By enabling the GitHub hook trigger, Jenkins can respond to webhook notifications. This reduces the need to start builds manually.

### 2.13 Webhook Security
Webhook security ensures that communication between GitHub and Jenkins is protected from unauthorised requests. Correct endpoint configuration and secure communication are important for reliable integration. Webhook secrets can be used to verify incoming event notifications. Proper security helps protect the automation workflow and connected systems.

## 3. Practical Implementation

### 1. Jenkins Dashboard and Project Setup

Opened the Jenkins dashboard and accessed the project workspace. The GitHub repository was used as the source code for the Jenkins pipeline.

![Screenshot 1](https://github.com/user-attachments/assets/a051c234-621e-437d-b416-6cef3c6cebbd)

### 2. Creating a Jenkinsfile

Created a Jenkinsfile to define the automated pipeline. It contains the stages and steps required to build and deploy the application.

![Screenshot 2](https://github.com/user-attachments/assets/0c7c573d-6701-4210-a5c8-913b5043245e)

### 3. Jenkins Pipeline Configuration

Configured the Jenkins pipeline by connecting it with the GitHub repository and selecting the required pipeline settings.

![Screenshot 3](https://github.com/user-attachments/assets/3a72ad76-b4d0-4130-9d45-2b9152c2fae2)

### 4. Executing the Pipeline

Started the Jenkins pipeline and observed the execution of different stages. The initial execution showed an issue in the Test stage.

![Screenshot 4](https://github.com/user-attachments/assets/ee0dfeec-747b-49e4-b6eb-5b07a4fdd6cc)

### 5. Checking Console Output

Opened the Jenkins Console Output to examine the pipeline execution details and identify errors during the build process.

![Screenshot 5](https://github.com/user-attachments/assets/46647a6a-1199-4f03-b418-8caa2559265a)

### 6. Installing and Checking Java and Maven

Installed and checked the required Java and Maven environments to support the Jenkins build process.

```bash
sudo apt install maven
java --version
mvn -v
git --version
javac -version
sudo apt install openjdk-25-jdk-headless
```

![Screenshot 6](https://github.com/user-attachments/assets/9270638b-937e-4072-b64f-e8494b6cc137)

### 7. Installing Docker

Checked the Docker setup required for the pipeline's Docker stage. Docker installation and configuration were performed.

```bash
sudo apt install docker.io -y
docker -v
```

![Screenshot 7](https://github.com/user-attachments/assets/e5365ab8-3000-4158-a01a-fb1b78ee6aa9)

### 8. Checking Linux User Information

Checked Linux user information while troubleshooting the Docker and Jenkins environment.

```bash
getent passwd
groups jenkins
```

![Screenshot 8](https://github.com/user-attachments/assets/8fe10257-7e80-43bb-b490-84dc3ac4cf73)

### 9. Verifying Java and Maven Setup

Verified the installed Java and Maven versions to ensure that the required build tools were available.

```bash
java --version
mvn -v
git --version
```

![Screenshot 9](https://github.com/user-attachments/assets/e0d8e745-5dde-4d6e-bd11-ed436e2c7c15)

### 10. Troubleshooting Docker Build

Observed an error during the Docker build stage because the Dockerfile was not found in the expected Jenkins workspace location.

![Screenshot 10](https://github.com/user-attachments/assets/ddcdbe07-47bb-486b-b6f9-d00cca39f84a)

### 11. Checking Docker Images and Jenkins Workspace

Checked the available Docker images and inspected the Jenkins workspace to understand the project files and build environment.

```bash
sudo docker images
cd /var/lib/jenkins/workspace/Internship-pipeline
```

![Screenshot 11](https://github.com/user-attachments/assets/69ea811c-b31f-4482-aadf-9ce063890880)

### 12. Checking Jenkins Build Logs

Accessed the Jenkins build directory and examined the log file to understand the build execution and errors.

```bash
cd /var/lib/jenkins/jobs/Internship-pipeline/builds
cat log
```

![Screenshot 12](https://github.com/user-attachments/assets/7a529929-1622-44f8-98cb-be3c805b1b99)

### 13. Docker Build Error Analysis

Reviewed the Docker build error details and identified the issue related to the Dockerfile location.

![Screenshot 13](https://github.com/user-attachments/assets/e8a3d583-7d70-4494-b789-3e463bb0e2e7)

### 14. Inspecting Workspace and GitHub Repository

Inspected the Jenkins workspace and GitHub repository to verify the project files and their locations.

![Screenshot 14](https://github.com/user-attachments/assets/756d87a1-5be5-4a2a-8dfd-525f64833858)

### 15. Configuring GitHub Webhook

Opened the GitHub repository webhook settings and configured the Jenkins Payload URL. Selected JSON as the content type and push events as the trigger.

![Screenshot 15](https://github.com/user-attachments/assets/e9a78ad6-dcc0-4197-a9a0-cb8518addf02)

### 16. Saving the GitHub Webhook

Saved the webhook configuration and verified that the webhook was added to the GitHub repository.

![Screenshot 16](https://github.com/user-attachments/assets/e2f711e7-bc16-45b5-812b-10619b1b4895)

### 17. Enabling GitHub Webhook Trigger in Jenkins

Opened the Jenkins job configuration and enabled the GitHub hook trigger for GITScm polling.

![Screenshot 17](https://github.com/user-attachments/assets/4180f483-67cb-4d8e-a53e-0f908ef4b2be)

### 18. Configuring Build Retention

Configured the Jenkins build retention option using Discard Old Builds to manage the number of stored build records.

![Screenshot 18](https://github.com/user-attachments/assets/af1cb0c1-f575-41ea-9be8-79cf899b1394)

### 19. Updating the Docker Deployment Stage

Updated the Jenkins pipeline configuration to include the Docker Deploy stage and worked on the Docker image management process.

![Screenshot 19](https://github.com/user-attachments/assets/0019393d-e5fb-48da-ac46-43d56e58c01d)

### 20. Reviewing Jenkins Pipeline Stages

Viewed the Jenkins Stage View to monitor the execution status of the pipeline stages.

![Screenshot 20](https://github.com/user-attachments/assets/e32f361d-ce06-4b4c-992e-a9a1da66c454)

### 21. Checking Running Docker Containers

Used the Docker process list to check the containers running in the environment.

```bash
sudo docker ps
```

![Screenshot 21](https://github.com/user-attachments/assets/59c5b7e5-6d85-4893-989e-36e59aa91f2b)

### 22. Configuring AWS Security Group

Opened the AWS Security Group inbound rules and configured the required application port to allow access to the deployed application.

![Screenshot 22](https://github.com/user-attachments/assets/0a685d0b-26bb-4b8f-b7d7-d0f47bc116e7)

### 23. Verifying GitHub Webhook Settings

Revisited the GitHub webhook settings to verify the configured webhook and its event settings.

![Screenshot 23](https://github.com/user-attachments/assets/f11ed5ee-7a40-43b3-9b68-bc1acafdbcc6)

### 24. Saving the Updated Jenkins Pipeline

Reviewed and saved the updated Jenkins pipeline configuration containing the Docker Deploy stage.

![Screenshot 24](https://github.com/user-attachments/assets/3b183641-f0cc-4e24-89dc-c234f9a94b7f)

### 25. Managing Docker Images

Listed the available Docker images and removed the specified application image during the cleanup process.

```bash
sudo docker images
sudo docker rmi workshop_app:v1
sudo docker images
```

![Screenshot 25](https://github.com/user-attachments/assets/ddb1244c-8874-46d2-8ba0-88865025f5cf)

### 26. Monitoring Pipeline Execution

Checked the Jenkins Stage View to monitor the pipeline execution and the status of its different stages.

![Screenshot 26](https://github.com/user-attachments/assets/11de4096-a426-434d-8f43-41532f1fc50e)

### 27. Checking Docker Container Status

Checked the Docker container status to verify the running application container.

```bash
sudo docker ps
```

![Screenshot 27](https://github.com/user-attachments/assets/60d24f12-74ba-4dca-ba8b-f93dbc9c13f9)

### 28. Saving AWS Security Group Rules

Saved the configured inbound rules in the AWS Security Group to enable the required application access.

![Screenshot 28](https://github.com/user-attachments/assets/4344de28-872a-4db8-aee3-3dbbdf8123f4)

### 29. Checking Docker Image and Container Details

Reviewed the Docker image and container information as part of the deployment verification process.

![Screenshot 29](https://github.com/user-attachments/assets/afc82e53-8ae1-4723-b3f1-52d3bd2864be)

### 30. Verifying the Deployed Application

Opened the Course Registration Portal in the browser to check the application interface.

![Screenshot 30](https://github.com/user-attachments/assets/843d3068-3a29-4161-8715-69a108216b77)

### 31. Reviewing GitHub Source Code

Opened the GitHub repository and reviewed the application source code used in the Jenkins pipeline.

![Screenshot 31](https://github.com/user-attachments/assets/778ccca4-23ab-456b-8a4b-59f9bb414b8b)

### 32. Observing Webhook-Triggered Build

Observed a new Jenkins build triggered through the GitHub webhook. The build was shown in a pending state with a quiet-period message.

![Screenshot 32](https://github.com/user-attachments/assets/0bf13d4e-b440-4d4c-9333-e9f7bab98de3)

### 33. Reviewing the Final Jenkins Stage View

Finally, checked the Jenkins Stage View to review the pipeline execution after the webhook integration.

![Screenshot 33](https://github.com/user-attachments/assets/0c4a48d6-0eed-44ec-86a4-0fd60d92235e)

## 4. Key Learnings

1. Learned the basics of Jenkins Pipeline and its working process.
2. Understood how to create and use a Jenkinsfile.
3. Learned about Groovy, pipeline stages and steps.
4. Understood how Jenkins connects with GitHub repositories.
5. Learned to check Jenkins build logs and troubleshoot errors.
6. Practised Java, Maven and Docker environment setup.
7. Understood how Docker images and containers are managed.
8. Learned how to configure GitHub Webhooks with Jenkins.
9. Understood how webhooks automatically trigger Jenkins builds when code changes are pushed to GitHub.
10. Learned about AWS Security Group configuration for application access.

## 5. Final Outcome

Successfully explored Jenkins Pipeline creation and execution, Docker integration and GitHub Webhook configuration. Understood how GitHub changes can trigger automated Jenkins builds and how to monitor pipeline execution through the Jenkins dashboard.
