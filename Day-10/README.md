# INTERNSHIP DAILY REPORT

## DAY 10 – DOCKER FUNDAMENTALS AND IMPLEMENTATION 

**Student ID:** STU-00043 

## 1. Objective

The objective of Day 10 was to understand the fundamentals of Docker and containerization. The session focused on understanding containers, comparing Docker with Virtual Machines, learning about Docker architecture, Docker Registry, Docker Hub and container lifecycle operations.

Practical implementation was also performed by installing Docker on an AWS EC2 instance, running containers and deploying a Spring Boot application using a custom Docker image.

## 2. Topics Covered

### 2.1 Containerization

Containerization is a technology used to package an application along with its required libraries, dependencies and configuration files into a single unit called a container.

It helps applications run consistently across different environments. Containers provide isolated environments for applications and make deployment easier. They also reduce compatibility issues between development and production environments.

### 2.2 Container

A container is a lightweight and isolated environment used to run an application. It contains the application code and all the necessary dependencies required for execution.

Containers share the host operating system kernel but operate independently from other containers. They are portable, lightweight and can be started or stopped quickly.

**Features of Containers:**

- Lightweight and portable.
- Provide application isolation.
- Start and stop quickly.
- Use system resources efficiently.
- Support consistent application deployment.

### 2.3 Docker and Its Importance

Docker is an open-source containerization platform used to develop, package, deploy and manage applications inside containers.

It simplifies the application deployment process by ensuring that applications run consistently across different environments.

Docker helps developers avoid environment-related problems and makes application deployment, scaling and management easier.

### 2.4 Docker vs Virtual Machines

Docker containers and Virtual Machines are used to run applications in isolated environments, but they follow different approaches.

A Virtual Machine runs its own guest operating system on virtualized hardware, whereas Docker containers share the host operating system kernel.

| Docker Containers | Virtual Machines |
|---|---|
| Lightweight | Comparatively heavy |
| Share the host OS kernel | Run a separate guest OS |
| Start quickly | Take more time to start |
| Use fewer resources | Require more resources |
| Suitable for application deployment | Suitable for complete OS-level isolation |

**Advantages of Docker:**

1. Containers are lightweight and start quickly.
2. Applications can run consistently across different environments.

**Disadvantages of Docker:**

1. Containers share the host OS kernel.
2. Managing container networking and storage can become complex.

**Advantages of Virtual Machines:**

1. Provide strong isolation through separate guest operating systems.
2. Support different operating systems on the same physical machine.

**Disadvantages of Virtual Machines:**

1. Require more memory and storage.
2. Take more time to boot and consume more system resources.

### 2.5 Hypervisor and Resource Allocation

A Hypervisor is a software layer used to create and manage Virtual Machines. It allocates physical hardware resources such as CPU, memory and storage to different Virtual Machines.

It allows multiple operating systems to run independently on a single physical machine.

Unlike Virtual Machines, Docker containers share the host operating system kernel and do not require a separate guest operating system for every container.

### 2.7 Docker Architecture

Docker follows a client-server architecture. It consists of the Docker Client, Docker Daemon and Docker Registry.

**Docker Client:**

The Docker Client is the interface through which users interact with Docker. Users execute commands such as docker pull, docker run and docker build.

**Docker Daemon:**

The Docker Daemon (dockerd) runs in the background and manages Docker objects such as images, containers, networks and volumes.

**Docker REST API:**

The REST API allows communication between the Docker Client and Docker Daemon.

**Docker Engine:**

Docker Engine is the core technology responsible for building, running and managing containers.

**Docker Architecture Diagram:**

<p align="center">
  <img width="700" alt="Docker Architecture" src="https://github.com/user-attachments/assets/33c7cc2d-c305-4177-8203-17c81eab4018" />
</p>

### 2.8 Docker Registry

A Docker Registry is a storage system used to store and distribute Docker images. It allows users to upload, download and share images.

Docker uses registries to make application images available for deployment.

### 2.9 Docker Hub

Docker Hub is a cloud-based image registry used to store and share Docker images.

It provides access to official images such as Nginx and Hello World. Users can download images using the docker pull command.

**For example:**

```bash
sudo docker pull nginx
```

This command downloads the Nginx image from Docker Hub.

### 2.10 Docker Container Lifecycle

The Docker container lifecycle describes the different stages involved in managing containers.

A container can be created, started, paused, resumed, stopped and removed using Docker commands.

**Docker Container Lifecycle Diagram:**

<p align="center">
  <img width="700" alt="Docker Container Lifecycle" src="https://github.com/user-attachments/assets/3e7e88eb-f014-4880-aca2-5095cf6bf583" />
</p>

## 3. Practical Implementation

The practical session was performed using an Ubuntu-based AWS EC2 instance. Docker was installed and configured, followed by image management, container lifecycle operations and deployment of a Spring Boot application.

### Screenshot 1 – AWS EC2 Instance Details

The AWS EC2 instance used for the Docker practical was checked in the AWS Management Console. The instance state and network details were reviewed before connecting to the Ubuntu server.

<p align="center">
  <img width="600" alt="AWS EC2 Instance Details" src="https://github.com/user-attachments/assets/af8e8b3a-8da4-4e73-bbce-94232cb03916" />
</p>

### Screenshot 2 – SSH Connection and Accessing the Project

The EC2 instance was accessed through SSH using Git Bash and the private key file. The existing workshop_app project directory was opened, and its files, including Dockerfile, README.md, pom.xml, src and target, were checked.

**Commands:**

```bash
ssh -i "k.pem" ubuntu@13.55.182.124
cd workshop_app
ls
```

**SSH Connection:**

<p align="center">
  <img width="600" alt="SSH Connection" src="https://github.com/user-attachments/assets/56242ec0-5d2b-4ba5-b89e-282a7a64005f" />
</p>

**Project Directory:**

<p align="center">
  <img width="600" alt="Project Directory" src="https://github.com/user-attachments/assets/81ad8afb-f4d9-45f9-906b-f0f0aa002cfc" />
</p>

### Screenshot 3 – Docker Installation and Service Configuration

Docker was initially unavailable on the EC2 instance, so it was installed using the Ubuntu package manager. The Docker service was started, enabled to launch automatically and checked to confirm that it was active.

**Commands:**

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker
docker --version
```

**Docker Installation:**

<p align="center">
  <img width="600" alt="Docker Installation" src="https://github.com/user-attachments/assets/3bae949b-ba6e-4cd6-98a1-00d1d469b291" />
</p>

**Docker Service Status:**

<p align="center">
  <img width="600" alt="Docker Service Status" src="https://github.com/user-attachments/assets/e9f48525-54b1-4ed4-a2d0-8367844bd1e4" />
</p>

### Screenshot 4 – Running the Hello World Container

The hello-world image was downloaded from Docker Hub and executed to verify that Docker was installed and working correctly. The terminal displayed the message "Hello from Docker!".

**Command:**

```bash
sudo docker run hello-world
```

<p align="center">
  <img width="600" alt="Hello World Container" src="https://github.com/user-attachments/assets/5933d894-e31f-4bad-875b-95b4d0cc48c4" />
</p>

### Screenshot 5 – Nginx Container Deployment and Network Configuration

The Nginx image was downloaded from Docker Hub and used to create a container with host port 8080 mapped to container port 80. An inbound security group rule was configured for port 8080, and the Nginx welcome page was opened using the EC2 public IP address.

**Commands:**

```bash
sudo docker pull nginx
sudo docker images
sudo docker run -d --name my-nginx -p 8080:80 nginx
sudo docker ps
```

**Security Group Configuration:**

<p align="center">
  <img width="600" alt="Security Group Rule" src="https://github.com/user-attachments/assets/0b95b168-0d83-4c11-a085-613fd24a9341" />
</p>

**Nginx Browser Testing:**

<p align="center">
  <img width="600" alt="Nginx Browser Test" src="https://github.com/user-attachments/assets/a038f43a-ba82-48f5-ac33-deb76b9e581f" />
</p>

### Screenshot 6 – Checking Nginx Container Logs

The logs of the running Nginx container were examined to verify that the web server started successfully and to view browser requests received by the server.

**Command:**

```bash
sudo docker logs my-nginx
```

<p align="center">
  <img width="600" alt="Nginx Container Logs" src="https://github.com/user-attachments/assets/8c5c0480-1648-4f13-b220-ec8a5771877a" />
</p>

### Screenshot 7 – Accessing the Nginx Container and Web Files

The running Nginx container was accessed using the Docker exec command. The container's Linux directories and the Nginx web directory were explored, and the default index.html file was displayed.

**Commands:**

```bash
sudo docker exec -it my-nginx sh
ls
cd /usr/share/nginx/html
ls
cat index.html
exit
```

<p align="center">
  <img width="600" alt="Accessing Nginx Container Files" src="https://github.com/user-attachments/assets/725b9854-b9fb-489a-86a1-17f4739eaca9" />
</p>

### Screenshot 8 – Docker Container Lifecycle and Image Management

The Nginx container was stopped, started and restarted to understand container lifecycle operations. The container was then removed, and the Nginx image was deleted after checking the available Docker images.

**Commands:**

```bash
sudo docker stop my-nginx
sudo docker ps -a
sudo docker start my-nginx
sudo docker restart my-nginx
sudo docker stop my-nginx
sudo docker rm my-nginx
sudo docker images
sudo docker rmi nginx
```

<p align="center">
  <img width="600" alt="Container Lifecycle Commands" src="https://github.com/user-attachments/assets/32593a91-0497-4cef-abfb-7aa8dfaf1d59" />
</p>

### Screenshot 9 – Building and Running a Custom Docker Image

A custom Docker image named workshop-app was built using the Dockerfile available in the workshop_app project. A container named workshop-container was created from the image, and its status and Spring Boot application logs were checked.

**Commands:**

```bash
sudo docker build -t workshop-app .
sudo docker images
sudo docker run -d --name workshop-container -p 8081:8081 workshop-app
sudo docker ps
sudo docker logs workshop-container
```

**Building Custom Docker Image:**

<p align="center">
  <img width="600" alt="Building Custom Docker Image" src="https://github.com/user-attachments/assets/9858258a-b5de-437a-911a-8768012f0a7e" />
</p>

**Spring Boot Application Logs:**

<p align="center">
  <img width="600" alt="Spring Boot Container Logs" src="https://github.com/user-attachments/assets/5c1cf9d0-225c-42fd-84ca-aa39de71077b" />
</p>

### Screenshot 10 – Custom Application Browser Testing and Final Verification

The Spring Boot Course Registration Portal was accessed through the EC2 public IP address on port 8081. The browser displayed the available courses and registration form. The final container status was checked and showed that workshop-container was running with a healthy status.

**Command:**

```bash
sudo docker ps
```

**Application URL:**

http://13.55.182.124:8081

**Course Registration Portal:**

<p align="center">
  <img width="600" alt="Course Registration Portal" src="https://github.com/user-attachments/assets/bcf7f808-9312-4aaf-8842-6ccaec1d4c79" />
</p>

**Final Container Status:**

<p align="center">
  <img width="600" alt="Final Container Status" src="https://github.com/user-attachments/assets/5e1d0eec-4f96-44b0-9bfc-fee6c14e25f1" />
</p>

## 4. Key Learnings

- Understood the fundamentals of Docker, containerization and the features of containers.
- Learned the differences between Docker containers and Virtual Machines, including the role of a Hypervisor.
- Understood Docker architecture, Docker Registry and Docker Hub.
- Practiced Docker image management and container lifecycle commands.
- Gained practical experience in building a custom Docker image and deploying a Spring Boot application on AWS EC2.

## 5. Final Outcome

Successfully installed and configured Docker on an Ubuntu EC2 instance. Downloaded and executed Docker images, deployed an Nginx container and performed different container lifecycle operations.

A custom Docker image was also built using the project's Dockerfile, and the Spring Boot application was successfully deployed and accessed through a web browser.
