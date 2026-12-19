# INTERNSHIP DAILY REPORT
# Day 11 – Dockerfile Creation and Application Containerization
**Student ID:** STU-00043  
## 1. OBJECTIVE

To understand Dockerfile creation and application containerization using Docker. To build a Docker image using a Maven base image, deploy a Spring Boot application inside a Docker container on an AWS EC2 instance, and access the application through a web browser.

## 2. TOPICS COVERED

### 1. Introduction to Dockerfile

A Dockerfile is a text file that contains instructions required to build a Docker image. It defines the base image, working directory, application files and commands needed to run an application. Docker uses these instructions to automate the image-building process.

### 2. Exploring Maven Images on Docker Hub

Docker Hub is a platform used to find and download Docker images. The official Maven image was searched on Docker Hub for building the Spring Boot application. Different image versions and tags were explored to select a suitable base image.

### 3. Pulling the Maven Base Image

The selected Maven image was downloaded from Docker Hub to the AWS EC2 instance using the Docker pull command. The image provides the Maven build tool and Java environment required for the application.

### 4. Creating and Configuring a Dockerfile

A new Dockerfile was created using the Nano text editor. Instructions such as FROM, LABEL, WORKDIR, COPY, RUN, EXPOSE and ENTRYPOINT were added to define the application build process and execution inside the container.

### 5. Building the Docker Image

The Docker build command was used to create a custom image from the Dockerfile. During this process, Docker copied the project files and executed the Maven build command to generate the application JAR file.

### 6. Running and Managing Docker Containers

A container was created using the custom Docker image. The Docker run command was used to start the container in detached mode. The Docker ps command was used to verify the running container.

### 7. Docker Port Mapping and Application Deployment

Port mapping connects a port on the EC2 instance to a port inside the Docker container. In this practical, port 8081 was mapped to make the Spring Boot application accessible through a web browser.

### 8. Accessing the Running Container

The Docker exec command was used to access the running container through an interactive Bash shell. This provided access to the internal environment of the container.

### 9. Verifying Application Files and Java Version

The ls command was used to inspect the files inside the container. The application JAR file was verified, and the Java version was checked using the java -version command.

### 10. Deploying the Spring Boot Application

The containerized Spring Boot application was accessed through a web browser using the public IP address of the EC2 instance and port 8081.

### 11. Checking Docker Container Logs

The Docker logs command was used to check the application startup information and verify that the Spring Boot application was running successfully.
## 3. PRACTICAL IMPLEMENTATION

### Screenshot 1 – Exploring Maven Images on Docker Hub

Docker Hub was opened to search for the official Maven image required for building the Spring Boot application. The available Maven images were reviewed to select a suitable base image for the Dockerfile.

<img width="940" height="521" alt="Screenshot 1" src="https://github.com/user-attachments/assets/b772b00c-9233-4f1a-bd51-f216f06110d8" />

---

### Screenshot 2 – Selecting the Maven Base Image

The Maven image tags were examined to select the required version, `maven:4.0.0-rc-7-eclipse-temurin-25-alpine`. This image provides Maven and the Java runtime environment required to build the application.

<img width="940" height="498" alt="Screenshot 2" src="https://github.com/user-attachments/assets/1b993624-9e92-44f1-8aec-bd7fa893424b" />

---

### Screenshot 3 – Connecting to the AWS EC2 Instance

The Ubuntu-based AWS EC2 instance was accessed through SSH using Git Bash and the private key file. After establishing the connection, the existing `workshop_app` project directory was opened.

**Commands:**
ssh -i "k.pem" ubuntu@16.179.158.7

cd ~/workshop_app

ls

<img width="983" height="652" alt="image" src="https://github.com/user-attachments/assets/68c39f65-8be5-46eb-bee0-8478e0e61e9b" />

---

### Screenshot 4 – Renaming the Existing Dockerfile

The existing Dockerfile was renamed to `Dockerfile-ORJF` to preserve the previous configuration. This allowed a new Dockerfile to be created for the Maven-based application build.

**Command:**
mv Dockerfile Dockerfile-ORJF

<img width="826" height="102" alt="image" src="https://github.com/user-attachments/assets/39a7d58b-79a9-4d8c-a846-9cd57453b42f" />

---

### Screenshot 5 -  Creating and Configuring the Dockerfile 

A new Dockerfile was created with the selected Maven base image. Instructions such as FROM, LABEL, WORKDIR, COPY, RUN, EXPOSE and ENTRYPOINT were added to define the application build process and execution inside the container.

<img width="844" height="421" alt="image" src="https://github.com/user-attachments/assets/8569ea47-d6c1-412e-aab1-96df1f07d890" />

---

### Screenshot 6 – Building the Docker Image

The Docker image was built using the newly created Dockerfile. During this process, Docker used the Maven base image, copied the project files and executed the Maven package command to generate the application JAR file.

**Command:**

sudo docker build -t workshop:v2 

<img width="940" height="402" alt="image" src="https://github.com/user-attachments/assets/ef711b81-3d1c-4df3-80ca-4c2fa0acdd5b" />

---

### Screenshot 7 - Verifying the Docker Images 

The available Docker images were listed to verify that the newly created image, `workshop:v2`, was successfully generated. The Maven base image and other existing images were also displayed.

**Commands:**

sudo docker images

sudo docker run -d --name workshop-container -p 8081:8081 workshop:v2

sudo docker ps

<img width="940" height="524" alt="image" src="https://github.com/user-attachments/assets/1988f81f-f6de-4c33-925e-d80173f72a0e" />

---

### Screenshot 8 – Accessing the Course Registration Portal

The containerized Spring Boot application was accessed through a web browser using the public IP address of the AWS EC2 instance and port 8081. The Course Registration Portal was successfully displayed, showing the available courses, course details, duration, seat availability and student registration form. This confirmed that the application was successfully deployed and accessible from outside the Docker container.

**Application URL:**

http://16.179.158.7:8081 

<img width="940" height="525" alt="image" src="https://github.com/user-attachments/assets/0acce063-cee2-4164-ab5d-1a755f3be159" />

### Screenshot 9 – Checking Spring Boot Application Logs

The Docker logs command was used to check the output generated by the running container. The logs displayed the Spring Boot application startup information, database connection status and embedded Tomcat server initialization. The output confirmed that the Spring Boot application started successfully and was running on port 8081 without any startup errors.

**Command:**

sudo docker logs workshop-container

<img width="939" height="255" alt="image" src="https://github.com/user-attachments/assets/28775669-5d66-43b9-bd8a-0869b830c579" />

## 4. KEY LEARNINGS

- Understood how to select and pull Maven images from Docker Hub.
- Learned to create and configure a Dockerfile for a Maven-based application.
- Practiced building Docker images and running containers.
- Understood Docker port mapping and application deployment on AWS EC2.
- Learned to access a running container and verify its files and Java environment.

## 5. FINAL OUTCOME

Successfully created a new Dockerfile using a Maven base image and built a custom Docker image named `workshop:v2`. The application was deployed inside a Docker container on an AWS EC2 instance. The running container was verified, application logs were checked, and the Course Registration Portal was successfully accessed through a web browser.
