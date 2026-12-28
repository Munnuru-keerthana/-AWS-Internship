# INTERNSHIP DAILY REPORT

# Day 19 – Jenkins Installation, Setup and Pipeline

**Student ID:** STU-00043

---

## 1. OBJECTIVE

To understand how Jenkins is installed and configured on an Ubuntu cloud server and how it is used to automate software development tasks.

The session focused on preparing an AWS EC2 instance, connecting through SSH, installing the required Java runtime, completing Jenkins setup, exploring plugins, and creating and executing a basic Jenkins pipeline using a Jenkinsfile.

---

## 2. TOPICS COVERED

### 1. Introduction to Jenkins

Jenkins is an open-source automation server used to automate software building, testing and deployment activities.

- Reduces repetitive manual work.
- Saves time during software development.
- Helps automate build and testing processes.
- Supports Continuous Integration and Continuous Delivery.
- Integrates with tools such as Git, GitHub, Maven, Docker and SonarQube.

### 2. AWS EC2 and Ubuntu

Amazon EC2 provides virtual servers in the cloud.

- EC2 instances are used to host applications and services.
- Ubuntu is a Linux-based operating system.
- Jenkins can be installed and operated on an Ubuntu EC2 instance.
- Security groups control network access to the instance.

### 3. SSH Connection

SSH stands for Secure Shell.

- It is used to connect securely to remote Linux servers.
- A private key file is used for authentication.
- It allows users to execute Linux commands remotely.

### 4. Java Runtime

Jenkins requires Java to run.

- Java provides the runtime environment for Jenkins.
- The required Java version must be installed before running Jenkins.
- Java installation can be verified using terminal commands.

### 5. Jenkins Service

Jenkins runs as a service on the Ubuntu server.

- It can be started and stopped using system commands.
- Its status can be checked to verify whether it is running.
- Jenkins provides a web-based interface through a browser.

### 6. Jenkins Initial Setup

The initial setup includes:

- Unlocking Jenkins using the initial administrator password.
- Installing suggested plugins.
- Creating the first administrator user.
- Configuring the Jenkins URL.
- Completing the initial setup process.

### 7. Jenkins Dashboard and Plugins

The Jenkins dashboard is the main interface used to manage jobs and pipelines.

Plugins are additional components that extend Jenkins functionality.

Common plugins include:

- Git Plugin
- GitHub Plugin
- Pipeline Plugin
- Maven Integration Plugin
- Docker Pipeline Plugin

### 8. Jenkins Pipeline

A Jenkins pipeline is a sequence of automated steps used to build, test and deploy applications.

A pipeline is divided into different stages.

Each stage performs a particular task in the software development process.

### 9. Jenkinsfile 

A Jenkinsfile is a text file that contains instructions for executing a Jenkins pipeline.

Jenkins Pipeline uses Groovy-based syntax.

**Important Jenkinsfile keywords:**

- `pipeline` – Defines the complete pipeline.
- `agent` – Specifies where the pipeline should run.
- `stages` – Contains all pipeline stages.
- `stage` – Defines an individual stage.
- `steps` – Contains the commands or actions performed inside a stage.
- `echo` – Displays a message in the build console.

**Basic Jenkinsfile used in the practical:**

```groovy
pipeline {
    agent any

    stages {
        stage("Git Checkout") {
            steps {
                echo "Git Checkout"
            }
        }

        stage("Build") {
            steps {
                echo "Build success"
            }
        }

        stage("Test") {
            steps {
                echo "Test success"
            }
        }

        stage("Deploy") {
            steps {
                echo "Deploy success"
            }
        }
    }
}
```

**Pipeline Stages:**

1. Git Checkout – Gets the source code.
2. Build – Builds the application.
3. Test – Performs testing.
4. Deploy – Represents the deployment stage.

### 10. Build Logs and Stage Results

- Console output displays messages generated during pipeline execution.
- Stage View displays the status of individual pipeline stages.
- Build results help identify successful and failed stages.
- Logs help developers identify and troubleshoot errors.

---

## 3. PRACTICAL IMPLEMENTATION

### Screenshot 1 – Launching the EC2 Instance

We started the EC2 instance creation process by entering an instance name and selecting the Ubuntu Amazon Machine Image (AMI) for the Jenkins server.

<img width="1005" src="https://github.com/user-attachments/assets/d9498272-ed9f-400b-bd0d-fb7aaabd395c" alt="Launching EC2 Instance">

### Screenshot 2 – Selecting the EC2 Instance Type and Key Pair

We selected the required EC2 instance type and configured a key pair for secure SSH access to the instance.

<img width="1005" src="https://github.com/user-attachments/assets/7dbf2b63-38ea-42cc-9e68-d8bf3bf88dfa" alt="Selecting EC2 Instance Type and Key Pair">

### Screenshot 3 – Configuring Security Group and Storage

We reviewed the security group settings and storage configuration required for the Jenkins server. The inbound rules were configured to allow the required network connections.

<img width="1005" src="https://github.com/user-attachments/assets/9135864e-d822-4b88-b2a5-fd345cbab483" alt="Configuring Security Group and Storage">

### Screenshot 4 – Connecting to the Ubuntu EC2 Instance Through SSH

We opened Git Bash and changed to the Downloads folder where the private key file was available.

**Commands used:**

```bash
cd ~/Downloads
ssh -i "k.pem" ubuntu@<EC2-PUBLIC-DNS>
```

We connected to the Ubuntu EC2 instance using SSH and the private key file.

<img width="1005" src="https://github.com/user-attachments/assets/27848687-0be1-4e4c-b637-a3ac2112c5d9" alt="Connecting to Ubuntu EC2 Through SSH">

### Screenshot 5 – Setting the Jenkins Server Hostname

We configured the hostname of the Ubuntu server as `JenkinsMaster`.

**Commands used:**

```bash
sudo hostnamectl set-hostname JenkinsMaster
exit
```

After changing the hostname, we reconnected to the EC2 instance using SSH.

```bash
ssh -i "k.pem" ubuntu@<EC2-PUBLIC-DNS>
```

This helped us verify the updated hostname.

<img width="1005" src="https://github.com/user-attachments/assets/9b327f86-8c5c-4870-8b6d-ba61efa4f921" alt="Setting Jenkins Server Hostname">

### Screenshot 6 – Updating Ubuntu Package Lists

We updated the Ubuntu package lists before installing the required software.

**Command used:**

```bash
sudo apt update
```

This command retrieves the latest package information from the configured repositories.

<img width="1005" src="https://github.com/user-attachments/assets/d6f16bc5-acf8-4457-923c-70851999ea48" alt="Updating Ubuntu Package Lists">

### Screenshot 7 – Checking and Installing Java

We checked the Java environment and installed the required Java runtime.

**Commands used:**

```bash
java -v
sudo apt install openjdk-25-jre-headless
```

Java provides the runtime environment required to execute Jenkins.

<img width="1005" src="https://github.com/user-attachments/assets/35064de9-f47e-4b28-a656-45475c84de7f" alt="Checking and Installing Java">

### Screenshot 8 – Verifying the Jenkins Service Status

We checked the Jenkins service status to verify whether Jenkins was running successfully on the Ubuntu EC2 instance.

**Command used:**

```bash
sudo systemctl status jenkins
```

The service status helped us check the availability of Jenkins.

<img width="1005" src="https://github.com/user-attachments/assets/ef50a384-4c46-4f1b-9be6-a7ba8a483c8a" alt="Verifying Jenkins Service Status">

### Screenshot 9 – Locating the Jenkins Initial Administrator Password

We navigated to the Jenkins configuration directory and located the initial administrator password file.

**Commands used:**

```bash
cd /var
cd lib
cd jenkins
sudo su
cd secrets
ls -la
cat initialAdminPassword
```

The password file is used during the initial Jenkins setup to unlock the Jenkins dashboard.

**Security note:** Never share the actual administrator password publicly.

<!-- Replace this image URL with a redacted screenshot before publishing publicly. -->
<!-- Screenshot 9: Replace with the redacted GitHub image URL. -->

### Screenshot 10 – Unlocking Jenkins

We opened the Jenkins web interface and entered the initial administrator password to unlock Jenkins and continue the setup process.

<img width="1005" src="https://github.com/user-attachments/assets/36805867-20cd-43b2-997e-2a0b0801cf3e" alt="Unlocking Jenkins">

### Screenshot 11 – Choosing the Suggested Plugins Installation Option

We selected the option to install suggested Jenkins plugins. This allowed Jenkins to install commonly used plugins required for its basic functionality.

<img width="1005" src="https://github.com/user-attachments/assets/cf3f49f8-5548-4e5c-a75a-4e6ee2735118" alt="Installing Suggested Jenkins Plugins">

### Screenshot 12 – Creating the First Jenkins Administrator User

We entered the administrator account details to create the first Jenkins user. This account can be used to manage Jenkins and its configurations.

<img width="1005" src="https://github.com/user-attachments/assets/feb60487-9abf-4ade-82ca-0da25af813b1" alt="Creating Jenkins Administrator User">

### Screenshot 13 – Configuring the Jenkins Instance URL

We reviewed and configured the Jenkins URL used to access the Jenkins server through a web browser.

<img width="1005" src="https://github.com/user-attachments/assets/4b81051b-f204-45e4-809d-0099e2000b8b" alt="Configuring Jenkins URL">

### Screenshot 14 – Completing the Jenkins Initial Setup

After completing the configuration steps, we finished the Jenkins setup process.

<img width="1005" src="https://github.com/user-attachments/assets/2b16d37a-fecd-4dc4-ad76-7967d5c5ab98" alt="Completing Jenkins Setup">

### Screenshot 15 – Opening the Jenkins Dashboard

The Jenkins dashboard was displayed after completing the initial setup. This confirmed that Jenkins was ready to use.

<img width="1005" src="https://github.com/user-attachments/assets/8c17a030-5c79-44e2-8ade-765eaf1dc5b9" alt="Jenkins Dashboard">

### Screenshot 16 – Opening Manage Jenkins

We opened the Manage Jenkins section to explore the administrative settings and configuration options available in Jenkins.

<img width="1005" src="https://github.com/user-attachments/assets/e1d3cc51-02b0-4166-9f9c-5e5b665d64ca" alt="Opening Manage Jenkins">

### Screenshot 17 – Exploring the Jenkins Plugin Manager

We opened the Plugin Manager and explored the available plugins that can extend Jenkins functionality and integrate it with other DevOps tools.

<img width="1005" src="https://github.com/user-attachments/assets/df2a74d9-5cd3-4813-8b15-26e2c5067810" alt="Jenkins Plugin Manager">

### Screenshot 18 – Creating a New Jenkins Pipeline Item

We started creating a new Jenkins item and selected the Pipeline project type to define an automated workflow.

<img width="1005" src="https://github.com/user-attachments/assets/2f1a78c9-63c8-4010-b1fb-b58a660bbf87" alt="Creating Jenkins Pipeline Item">

### Screenshot 19 – Writing the Jenkinsfile in Visual Studio Code

We used Visual Studio Code to write the Jenkinsfile. It contains the pipeline definition with four stages: Git Checkout, Build, Test and Deploy.

<img width="1005" src="https://github.com/user-attachments/assets/c46dc292-8863-4d16-a048-8668791c7cb4" alt="Writing Jenkinsfile in VS Code">

### Screenshot 20 – Configuring the Pipeline Script in Jenkins

We configured the pipeline script in the Jenkins job's Pipeline section. This allowed Jenkins to read and execute the pipeline definition.

<img width="1005" src="https://github.com/user-attachments/assets/e73e976f-3093-4b7f-aaa1-69da083f9fec" alt="Configuring Jenkins Pipeline Script">

### Screenshot 21 – Viewing the Jenkins Pipeline Build Console Output

We opened the build console output to review the messages generated while Jenkins executed the pipeline.

<img width="1005" src="https://github.com/user-attachments/assets/9688124c-c42e-4147-a9c3-9ae369eeab6f" alt="Jenkins Pipeline Console Output">

### Screenshot 22 – Reviewing the Jenkins Pipeline Stage View

We reviewed the Stage View to understand the progress and status of individual stages in the pipeline.

<img width="1005" src="https://github.com/user-attachments/assets/f3a7b6f5-6ff0-43a2-a55d-c8a38c2e9131" alt="Jenkins Pipeline Stage View">

### Screenshot 23 – Reviewing Pipeline Stage Results and Build Status

Finally, we checked the pipeline stage results and build status to identify completed stages and any stages that required troubleshooting.

<img width="1005" src="https://github.com/user-attachments/assets/84a8b818-99cd-446b-b00e-2e5fb7d86cdd" alt="Pipeline Stage Results">

---

## 4. KEY LEARNINGS

1. Learned how to launch and configure an Ubuntu EC2 instance for hosting Jenkins.
2. Practised connecting to a remote Linux server using SSH and a private key.
3. Understood why Java is required to run Jenkins.
4. Learned how to check the Jenkins service status.
5. Understood the steps involved in unlocking Jenkins and completing its initial configuration.
6. Explored the Jenkins dashboard, Manage Jenkins section and Plugin Manager.
7. Learned how to create a Jenkins Pipeline item.
8. Understood how a Jenkinsfile defines stages and steps.
9. Learned how to review console logs, pipeline stages and build results.

---

## 5. FINAL OUTCOME

Successfully prepared an Ubuntu EC2 instance for Jenkins, connected to it through SSH, installed the required Java runtime and verified the Jenkins service.

The initial Jenkins setup was completed, and the Jenkins dashboard and Plugin Manager were explored.

A basic Jenkins Pipeline item was created, and a Jenkinsfile containing Git Checkout, Build, Test and Deploy stages was written and configured.

The pipeline execution, console output and stage results were reviewed.

Overall, this practical provided an understanding of Jenkins installation, configuration and basic pipeline automation used in DevOps.
