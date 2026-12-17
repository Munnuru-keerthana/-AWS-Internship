
# INTERNSHIP DAILY REPORT
# DAY 9 – APACHE MAVEN

 
**Student ID:** STU-00043  


---

## 1. Objective

To understand Apache Maven and its role in Java project management and build automation. To learn Maven architecture, dependencies, POM configuration, and build lifecycle phases. To perform practical implementation by building, testing, packaging, and running a Java application on an AWS EC2 instance.

---

## 2. Topics Covered

### 1. Introduction to Apache Maven

Apache Maven is a build automation and project management tool mainly used for Java applications. It simplifies the software development process by automating compilation, testing, and packaging. It manages project dependencies automatically. Maven follows a standard project structure and helps developers maintain and build projects efficiently.

### 2. Maven Architecture

Maven architecture consists of different components that work together to build a project. The main components are the POM file, local repository, central repository, and build plugins. The local repository stores downloaded dependencies on the system. The central repository provides required libraries. Build plugins perform tasks such as compilation, testing, and packaging.

### 3. Project Object Model (POM.xml)

POM stands for Project Object Model. The `pom.xml` file is the main configuration file of a Maven project. It contains project details such as Group ID, Artifact ID, and Version. It also defines dependencies, plugins, and build configurations. Maven reads this file to understand how to build the project.

### 4. Maven Dependencies

Dependencies are external libraries required by a Java project. They provide ready-made classes and functionalities that can be used in the application. Maven downloads the required dependencies from remote repositories. These libraries are stored in the local repository. Dependency management reduces manual work and makes project development easier.

### 5. Maven Artifact Types

Maven supports different artifact types for packaging and managing projects. JAR is used to package Java classes and resources. WAR is used for web applications. EAR is used for enterprise applications. POM is used for project configuration and dependency management. In the practical session, a Java application was packaged into a JAR file.

### 6. Maven Build Lifecycle

The Maven build lifecycle consists of predefined phases used to build and manage a project. Important phases include clean, validate, compile, test, package, verify, and install. Each phase performs a specific task. Maven executes the required earlier phases automatically when a later phase is called. These phases help automate the complete build process.

### 7. Practical Implementation on AWS EC2

A new Ubuntu EC2 instance was used to perform the Maven practical. Connected to the instance using SSH through Git Bash. Installed Java JDK 21 and Apache Maven 3.9.12. Accessed the existing `workshop_app` project directory. Executed Maven commands to clean, validate, compile, test, package, and verify the application.

### 8. Running and Monitoring Java Applications

After packaging the project, the generated JAR file was used to start the Java application. The `nohup` command was used to run the application in the background. Commands such as `jobs`, `cat`, `tail`, and `ps` were used to monitor the application and view logs. The application was displayed in the web browser during testing. Finally, the background process was stopped using the `kill` command.

---

## 3. Maven Build Lifecycle Diagram

<img width="900" alt="Maven Build Lifecycle" src="https://github.com/user-attachments/assets/b8ef911e-392c-44d7-b1b9-ff16c64ac071" />

---

## 4. Practical Implementation

The practical session was performed on an Ubuntu-based AWS EC2 instance. Java JDK 21 and Apache Maven 3.9.12 were installed and verified successfully. The existing `workshop_app` project was accessed, and different Maven build lifecycle commands were executed to clean, validate, compile, test, package, and verify the application. The generated JAR file was used to run the Spring Boot application in the background. Linux commands were used to monitor application logs and manage the running process. The following screenshots show the step-by-step practical implementation and the results obtained.

### Screenshot 1: EC2 Instance Connection

Connected to the new Ubuntu EC2 instance through SSH using Git Bash. The AWS console screenshot shows the instance status and the SSH connection command.

<img width="850" alt="EC2 Instance Connection" src="https://github.com/user-attachments/assets/09da76ec-333c-4895-b427-a4ef592a770c" />

### Screenshot 2: Accessing the Project Directory

The existing `workshop_app` directory was accessed because it was already present on the EC2 instance. The `ls` command was used to view the project files, and `mvn clean` was started.

```bash
cd workshop_app
ls
mvn clean
```

<img width="650" alt="Project Directory" src="https://github.com/user-attachments/assets/550ac2c0-acbc-4266-a19d-312c9177e0a9" />

### Screenshot 3: Maven Clean

The terminal shows Maven downloading the required dependencies and completing the clean phase successfully. The BUILD SUCCESS message confirms that the command finished without errors.

```bash
mvn clean
```

<img width="850" alt="Maven Clean" src="https://github.com/user-attachments/assets/8cd29388-bacd-4721-86d7-410ba75ccfb6" />

### Screenshot 4: Maven Validate

Executed the `mvn validate` command to check the project configuration. Maven identified the workshop-app project from pom.xml and completed the validation successfully.

```bash
mvn validate
```

<img width="700" alt="Maven Validate" src="https://github.com/user-attachments/assets/db5e3f7d-04a9-4ff8-a988-e6330ab5387d" />

### Screenshot 5: Maven Compile

Executed the `mvn compile` command to compile the Java source files. Maven compiled 15 source files and displayed BUILD SUCCESS.

```bash
mvn compile
```

<img width="700" alt="Maven Compile" src="https://github.com/user-attachments/assets/0a5c51c0-6582-49f1-9047-faec6fc32f41" />

### Screenshot 6: Maven Test

Executed the `mvn test` command to run the project's test cases. All 11 tests passed with zero failures, zero errors, and zero skipped tests.

```bash
mvn test
```

<img width="850" alt="Maven Test" src="https://github.com/user-attachments/assets/f47e13c5-978b-4a07-b460-3f5ab0dbda03" />

### Screenshot 7: Maven Package

Executed the `mvn package` command to package the application. Maven generated the `workshop-app.jar` file and completed the build successfully.

```bash
mvn package
```

<img width="700" alt="Maven Package" src="https://github.com/user-attachments/assets/551ca2e0-6eff-41db-989d-b435f1653c3b" />

### Screenshot 8: Maven Verify and Application Startup

Executed `mvn verify` to check the packaged application. Then navigated to the target directory and used the nohup command to start the application in the background.

```bash
mvn verify
cd target
nohup java -jar workshop-app.jar > app.log &
```

<img width="850" alt="Maven Verify and Application Startup" src="https://github.com/user-attachments/assets/f044495e-3bec-4e23-b971-63f8b5275616" />

### Screenshot 9: Process Monitoring and Stopping

Used `ps` and `jobs` to check the running Java process and background job. The `kill %1` command was used to stop the background application, and `jobs` was run again to check its status.

```bash
ps
jobs
kill %1
jobs
```

<img width="700" alt="Process Monitoring" src="https://github.com/user-attachments/assets/74e3f12a-1c57-43f5-8fce-5240afb68335" />

### Screenshot 10: Browser Testing – Course Registration Portal

Opened the EC2 public IP address in a web browser. The Course Registration Portal page was displayed, showing the available courses and registration section.

<img width="850" alt="Course Registration Portal" src="https://github.com/user-attachments/assets/735fe4d7-ea4b-4d17-83f0-95441b53d5d8" />

### Screenshot 11: Browser Connection Check

A later attempt to access the EC2 public IP address showed a connection timeout. This indicated that browser connectivity was not consistently available and required further checking.

<img width="850" alt="Browser Connection Check" src="https://github.com/user-attachments/assets/85ecc77d-1294-421d-963b-0fd053496249" />

---

## 5. Key Learnings

1. Understood the fundamentals and architecture of Apache Maven.
2. Learned how to configure Java projects using the `pom.xml` file.
3. Practised Maven build lifecycle commands.
4. Gained practical knowledge of building and packaging Java applications.
5. Learned to run, monitor, and manage applications on AWS EC2.

---

## 6. Final Outcome

Successfully completed the Apache Maven practical on an AWS EC2 Ubuntu instance. Installed and verified Java and Maven, executed the Maven build lifecycle commands, and generated the application JAR file. Also practised running the application in the background and monitoring it using Linux commands.

---
