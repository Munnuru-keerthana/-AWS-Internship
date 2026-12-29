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

## 3. Practical Implementation

### 1. Opening the Jenkins Dashboard

Opened the Jenkins server in the browser and reached the Jenkins login page. This was the starting point for accessing the Jenkins environment.

![Screenshot 1](https://github.com/user-attachments/assets/a051c234-621e-437d-b416-6cef3c6cebbd)

### 2. Viewing the Jenkins Pipeline Dashboard

After logging in, opened the `Internship-pipeline` job and viewed its Stage View. The pipeline displayed stages such as Git Checkout, Build, Test and Deploy.

![Screenshot 2](https://github.com/user-attachments/assets/0c7c573d-6701-4210-a5c8-913b5043245e)

### 3. Connecting the GitHub Repository

Opened the GitHub repository `workshop_app` and checked the repository details. The repository was used as the source code for the Jenkins pipeline.

![Screenshot 3](https://github.com/user-attachments/assets/3a72ad76-b4d0-4130-9d45-2b9152c2fae2)

### 4. Creating the Jenkinsfile

Created and edited the Jenkinsfile in Visual Studio Code. The file defined the pipeline stages, including Git Checkout, Test, Build and Docker Image.

![Screenshot 4](https://github.com/user-attachments/assets/ee0dfeec-747b-49e4-b6eb-5b07a4fdd6cc)

### 5. Configuring the Jenkins Pipeline

Opened the Jenkins job configuration and added the pipeline script. Enabled the Groovy pipeline script configuration and saved the settings.

![Screenshot 5](https://github.com/user-attachments/assets/46647a6a-1199-4f03-b418-8caa2559265a)

### 6. Executing the Jenkins Pipeline

Started the Jenkins pipeline and observed the execution of its stages. The Stage View showed that the Test, Build and Docker Image stages failed during this execution.

![Screenshot 6](https://github.com/user-attachments/assets/9270638b-937e-4072-b64f-e8494b6cc137)

### 7. Checking the Test Stage Logs

Opened the Test stage logs to identify the reason for the failure. The log showed that the Maven command was not found in the Jenkins environment.

![Screenshot 7](https://github.com/user-attachments/assets/e5365ab8-3000-4158-a01a-fb1b78ee6aa9)

### 8. Checking Jenkins Console Output

Opened the Jenkins Console Output to examine the pipeline execution details. Reviewed the Git checkout process and other build information.

![Screenshot 8](https://github.com/user-attachments/assets/8fe10257-7e80-43bb-b490-84dc3ac4cf73)

### 9. Installing Maven

Installed Maven in the Linux environment to provide the required build tool for the Jenkins pipeline.

```bash
sudo apt install maven
```

![Screenshot 9](https://github.com/user-attachments/assets/e0d8e745-5dde-4d6e-bd11-ed436e2c7c15)

### 10. Checking Java and Installing the Required JDK

Checked the Java environment on the Jenkins server to verify the installed Java version. Initially, the Java command showed an error, so I checked the available JDK packages and attempted to install OpenJDK 25 to support the Jenkins build process.

```bash
java --version
sudo apt install openjdk-25-jdk-headless
```

<img width="960" alt="day20_10" src="https://github.com/user-attachments/assets/ddcdbe07-47bb-486b-b6f9-d00cca39f84a" />

### 11. Monitoring Jenkins Pipeline and Checking Build Stages

Opened the Jenkins Stage View to monitor the pipeline execution. Observed the status and execution time of the Git Checkout, Test, Build and Docker Image stages. Some stages showed failures, which helped identify issues in the build process.

<img width="960" alt="day20_11" src="https://github.com/user-attachments/assets/69ea811c-b31f-4482-aadf-9ce063890880" />

### 12. Checking Jenkins Build Logs

Accessed the Jenkins build directory and examined the build logs to understand the pipeline execution details and identify errors.

```bash
cd /var/lib/jenkins/jobs/Internship-pipeline/builds
cat log
```

<img width="960" alt="day20_12" src="https://github.com/user-attachments/assets/7a529929-1622-44f8-98cb-be3c805b1b99" />

### 13. Installing Docker

Checked whether Docker was available on the Jenkins server. Since Docker was not installed, installed the Docker package to support the Docker image creation stage in the Jenkins pipeline.

```bash
docker -v
sudo apt install docker.io -y
```

<img width="592" alt="day20_13" src="https://github.com/user-attachments/assets/e8a3d583-7d70-4494-b789-3e463bb0e2e7" />

### 14. Identifying the Docker Build Error

Reviewed the Jenkins Docker Image stage log and identified an error indicating that the Dockerfile could not be found in the expected Jenkins workspace location. This helped identify a problem with the Dockerfile path or build context.

<img width="960" alt="day20_14" src="https://github.com/user-attachments/assets/756d87a1-5be5-4a2a-8dfd-525f64833858" />

### 15. Checking Jenkins User and System Accounts

Used the Linux system account information to inspect the available users and their login details on the Jenkins server. This helped understand the system user configuration.

```bash
getent passwd
```

<img width="480" alt="day20_15" src="https://github.com/user-attachments/assets/e9a78ad6-dcc0-4197-a9a0-cb8518addf02" />

### 16. Checking Jenkins Directories and Build Files

Checked the Jenkins user groups and explored the Jenkins directories. Inspected the job folder and build files to understand where Jenkins stores pipeline execution records and logs.

```bash
groups jenkins
sudo newgrp docker
cd /var/lib/jenkins/jobs/Internship-pipeline
ls
cd builds
ls
cat log
```

<img width="480" alt="day20_16" src="https://github.com/user-attachments/assets/e2f711e7-bc16-45b5-812b-10619b1b4895" />

### 17. Reviewing Jenkins Pipeline Build Output

Reviewed the Jenkins pipeline console output after execution. Checked the completion information and pipeline stage messages to understand the build execution result.

![Screenshot 17](https://github.com/user-attachments/assets/4180f483-67cb-4d8e-a53e-0f908ef4b2be)

### 18. Checking Docker Images and Jenkins Directories

Listed the available Docker images and explored the Jenkins directories to understand the workspace and build environment.

```bash
sudo docker images
cd /var/lib/jenkins
ls
```

![Screenshot 18](https://github.com/user-attachments/assets/af1cb0c1-f575-41ea-9be8-79cf899b1394)

### 19. Reviewing GitHub Repository Settings

Opened the GitHub repository settings and navigated to the Webhooks section as part of the Jenkins integration process.

![Screenshot 19](https://github.com/user-attachments/assets/0019393d-e5fb-48da-ac46-43d56e58c01d)

### 20. Configuring GitHub Webhook

Entered the Jenkins Payload URL and selected JSON as the content type. Configured the webhook to receive repository events from GitHub.

![Screenshot 20](https://github.com/user-attachments/assets/e32f361d-ce06-4b4c-992e-a9a1da66c454)

### 21. Verifying GitHub Webhook Delivery

Checked the GitHub Webhooks page and reviewed the configured webhook. Observed the successful delivery status, confirming communication between GitHub and Jenkins.

![Screenshot 21](https://github.com/user-attachments/assets/59c5b7e5-6d85-4893-989e-36e59aa91f2b)

### 22. Enabling GitHub Hook Trigger in Jenkins

Opened the Jenkins job configuration and enabled the GitHub hook trigger for GITScm polling option to support automatic build triggering.

![Screenshot 22](https://github.com/user-attachments/assets/0a685d0b-26bb-4b8f-b7d7-d0f47bc116e7)

### 23. Configuring Jenkins Build Retention

Enabled the Discard Old Builds option in Jenkins and configured the maximum number of build records to keep as 3. This helps manage stored build history.

![Screenshot 23](https://github.com/user-attachments/assets/f11ed5ee-7a40-43b3-9b68-bc1acafdbcc6)

### 24. Updating the Jenkins Pipeline

Updated the Jenkins pipeline script by adding a Docker Deploy stage. This stage is used to run the application using the Docker image created during the pipeline execution.

![Screenshot 24](https://github.com/user-attachments/assets/3b183641-f0cc-4e24-89dc-c234f9a94b7f)

### 25. Managing Docker Images

Listed the available Docker images and removed the application image named `workshop_app:v1`. Checked the image list again after removal.

```bash
sudo docker images
sudo docker rmi workshop_app:v1
sudo docker images
```

![Screenshot 25](https://github.com/user-attachments/assets/ddb1244c-8874-46d2-8ba0-88865025f5cf)

### 26. Monitoring Jenkins Pipeline Execution

Opened the Jenkins Stage View and monitored the execution status of Git Checkout, Test, Build, Docker Image and Docker Deploy stages.

![Screenshot 26](https://github.com/user-attachments/assets/11de4096-a426-434d-8f43-41532f1fc50e)

### 27. Checking Docker Container Status

Used the Docker process list to check the running application container and its port mapping.

```bash
sudo docker ps
```

![Screenshot 27](https://github.com/user-attachments/assets/60d24f12-74ba-4dca-ba8b-f93dbc9c13f9)

### 28. Configuring AWS Security Group

Opened the AWS EC2 Security Group inbound rules and configured the required application port to allow access to the deployed application.

![Screenshot 28](https://github.com/user-attachments/assets/4344de28-872a-4db8-aee3-3dbbdf8123f4)

### 29. Verifying the Deployed Application

Opened the Course Registration Portal in the browser using the server's public IP address and application port. Checked the application interface and registration section.

![Screenshot 29](https://github.com/user-attachments/assets/afc82e53-8ae1-4723-b3f1-52d3bd2864be)

### 30. Reviewing Application Test Code

Opened the GitHub repository and reviewed the `WebLayerTests.java` file. Observed the test cases used to check application functionality and registration validation.

![Screenshot 30](https://github.com/user-attachments/assets/0c4a48d6-0eed-44ec-86a4-0fd60d92235e)

### 31. Reviewing GitHub Source Code

Opened the GitHub repository and reviewed the application source code used in the Jenkins pipeline.

![Screenshot 31](https://github.com/user-attachments/assets/843d3068-3a29-4161-8715-69a108216b77)

### 32. Observing a Webhook-Triggered Jenkins Build

Opened the Jenkins build history and observed a new build in the pending state. The build was waiting for the configured quiet period before execution.

![Screenshot 32](https://github.com/user-attachments/assets/778ccca4-23ab-456b-8a4b-59f9bb414b8b)

### 33. Reviewing Jenkins Pipeline Execution

Reviewed the Jenkins Stage View to observe the pipeline execution after configuring GitHub webhook integration. Checked the status of the different pipeline stages.

<img width="940" height="499" alt="image" src="https://github.com/user-attachments/assets/00909fd2-1ff4-48e7-a250-bfc426b26b85" />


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
