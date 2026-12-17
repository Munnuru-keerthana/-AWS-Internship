# INTERNSHIP DAILY REPORT

# DAY 8 – SPRING BOOT APPLICATION DEPLOYMENT ON AWS EC2

**Student ID:** STU-00043

---

## 1. Objective

The objective of Day 8 was to understand how to deploy a Spring Boot
application on an AWS EC2 instance. The practical involved creating
an EC2 instance, connecting to it through SSH, installing Java and
Maven, cloning the application from GitHub, building the project
and running the application on the cloud server.

---

## 2. Topics Covered

### 1. Amazon EC2 Introduction
Amazon EC2 is a cloud computing service provided by AWS. It allows
users to create virtual machines called instances. These instances
are used to run applications on cloud servers.

### 2. EC2 Instance Creation
Created a new EC2 instance using the Ubuntu operating system.
Selected the instance type, key pair and storage configuration.
Launched the instance successfully.

### 3. SSH Connection
Learned how to connect to an EC2 instance using SSH. Used Git Bash
and a private key file (k.pem) to establish a secure connection.
Accessed the Ubuntu terminal remotely.

### 4. Basic Linux Commands
Practised Linux commands such as pwd, ls, cd and mkdir.
These commands help navigate directories and manage files.
Used them to access the application folder.

### 5. Maven Installation
Installed Apache Maven on the Ubuntu EC2 instance. Maven is a
build automation tool used for Java projects. Verified the
installation using the mvn -version command.

### 6. Java JDK Installation
Installed Java 21 JDK on the EC2 instance. Verified the Java
runtime and compiler using java -version and javac -version.

### 7. Spring Boot Project Structure
Explored the Spring Boot project structure. Identified important
files and folders such as pom.xml, src and target.
Understood their role in application development.

### 8. GitHub Repository Cloning
Used the git clone command to download the Spring Boot workshop
application from GitHub. Accessed the project directory and
checked the application files.

### 9. Maven Build Process
Used the mvn clean package command to build the Spring Boot
application. Maven downloaded the required dependencies,
compiled the source code and completed the build successfully.

### 10. JAR File Generation
Generated an executable JAR file during the Maven build process.
The file was available inside the target directory.
This JAR file was used to run the Spring Boot application.

### 11. Spring Boot Application Execution
Executed the generated JAR file using the Java command.
The embedded Apache Tomcat server started successfully on
port 8081. This made the application available through EC2.

### 12. AWS Security Group Configuration
Configured inbound rules in the EC2 security group.
Allowed application access through custom TCP port 8081.
Used the required source IP address for access.

### 13. Application Testing Through Browser
Opened Google Chrome and entered the EC2 public IP address
with port 8081. Verified that the Course Registration Portal
was accessible and tested the registration process.

---

## 3. Practical Screenshots

### Screenshot 1: Launching an EC2 Instance

Opened the AWS EC2 console and started creating a new virtual
machine. Entered the instance name and selected Ubuntu as
the operating system.

![EC2 Instance Creation](https://github.com/user-attachments/assets/a283548c-fdac-49b1-b2f0-3e722de95a0e)

### Screenshot 2: Selecting Instance Type and Key Pair

Selected the required EC2 instance type and configured the
key pair named k.pem for secure SSH access.

![Instance Type and Key Pair](https://github.com/user-attachments/assets/5d7c54a2-5132-4bab-87ad-2495f3d89ac9)

### Screenshot 3: Configuring Network and Storage Settings

Reviewed the network settings, storage configuration and
other instance options before launching the EC2 instance.

![Network and Storage Configuration](https://github.com/user-attachments/assets/ef7db7e4-39b4-46c6-8c4e-04935fcf64e3)

### Screenshot 4: Connecting to EC2 Using SSH

Used Git Bash to connect to the Ubuntu EC2 instance through
SSH with the downloaded private key.

![SSH Connection](https://github.com/user-attachments/assets/05b23e10-fdd3-4923-855d-075518fababe)

### Screenshot 5: Cloning the GitHub Repository

Cloned the workshop application repository from GitHub and
accessed the project directory containing the Spring Boot
source files.

![GitHub Repository Cloning](https://github.com/user-attachments/assets/a2492c77-f63d-49c6-bc5f-950c5f12050a)

### Screenshot 6: Downloading Maven Dependencies

Executed the Maven build process. Maven downloaded the
required dependencies and plugins from the central repository.

![Maven Dependencies](https://github.com/user-attachments/assets/cfa05d35-3c0f-4c78-996e-0d2041a8fa90)

### Screenshot 7: Building and Running the Spring Boot Application

Successfully executed mvn clean package and generated the
executable JAR file. Started the application using the
Java command.

![Maven Build and JAR Execution](https://github.com/user-attachments/assets/afea1d7d-c020-47d0-be3b-4a2f559a1275)

### Screenshot 8: Checking EC2 Instance Details

Verified the EC2 instance status and reviewed its configuration
details in the AWS Management Console.

![EC2 Instance Details](https://github.com/user-attachments/assets/99d25acf-848a-4ae9-8e07-82dcc276113a)

### Screenshot 9: Configuring Security Group Rules

Opened the security group settings and accessed the inbound
rules to configure application access.

![Security Group Rules](https://github.com/user-attachments/assets/c1a00c39-1cf4-4a42-b6c7-84956e8fa2c5)

### Screenshot 10: Updating Inbound Rules

Added the required custom TCP port rule to allow access to
the Spring Boot application.

![Inbound Rules Update](https://github.com/user-attachments/assets/844bfe94-ebc6-4985-89f1-06959ab9edb6)

### Screenshot 11: Accessing the Course Registration Portal

Opened the deployed application in Chrome using the EC2
public IP address and port 8081. Verified that the available
courses and registration form were displayed.

![Course Registration Portal](https://github.com/user-attachments/assets/5ae1207c-9ca8-416f-9542-a285debc9479)

### Screenshot 12: Verifying Registration Confirmation

Submitted the registration form and verified that the
application displayed the registration confirmation page
with the selected course and student details.

![Registration Confirmation](https://github.com/user-attachments/assets/069c7b73-7307-479e-9243-aa9bfba0b898)

---

## 4. Commands Used

| S.No | Command | Explanation |
|------|---------|-------------|
| 1 | `sudo apt update` | Updates the Ubuntu package list and retrieves the latest available package information. |
| 2 | `sudo apt install openjdk-21-jdk -y` | Installs Java 21 JDK required to compile and run the Spring Boot application. |
| 3 | `java -version` | Displays the installed Java runtime version. |
| 4 | `javac -version` | Checks the Java compiler version. |
| 5 | `mvn -version` | Displays the Maven version and the Java version used by Maven. |
| 6 | `git clone https://github.com/chethan-vinayak/workshop_app.git` | Downloads the workshop application source code from GitHub to the EC2 instance. |
| 7 | `cd workshop_app` | Moves into the Spring Boot project directory. |
| 8 | `ls` | Lists the files and folders available in the current directory. |
| 9 | `mvn clean package` | Removes previous build files, compiles the source code and packages the application into an executable JAR file. |
| 10 | `ls -lh target/*.jar` | Displays the generated JAR file along with its file size and other details. |
| 11 | `java -jar target/workshop-app.jar` | Starts the Spring Boot application by executing the generated JAR file. |
| 12 | `curl http://localhost:8081` | Sends a local HTTP request to check whether the application is responding on port 8081. |

---

## 5. Key Learnings

- Learned how to create and configure an Ubuntu EC2 instance on AWS.
- Understood how to connect to a cloud instance using SSH through Git Bash.
- Learned how to install Java 21 and Maven in the Ubuntu environment.
- Understood how to clone a GitHub repository and build a Spring Boot application using Maven.
- Learned how to generate and execute an executable JAR file.
- Understood how to configure AWS Security Group inbound rules to access a web application.
- Learned how to deploy and test a Spring Boot application using a public IP address and port 8081.

---

## 6. Outcome

Successfully deployed the Spring Boot Course Registration
application on an AWS EC2 Ubuntu instance. Built the application
using Maven, generated the executable JAR file, configured the
required security group rules and accessed the registration
portal through a web browser.

Successfully tested the registration process and viewed
the registration confirmation page.

---
