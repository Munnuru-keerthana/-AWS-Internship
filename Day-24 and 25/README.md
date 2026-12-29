
# Internship Daily Report
 
**Student ID:** STU-00043  

# Day 24 & Day 25 – Jenkins Pipeline Parameters and Environment Variables
## 1. Objective

To understand Jenkins pipeline parameters and environment variables, configure a parameterized Jenkins pipeline, and learn how to use parameter values in Docker image creation, deployment and Docker Hub integration.

## 2. Topics Covered

### 1. Jenkins Pipeline Parameters

Jenkins pipeline parameters are used to provide input values before starting a pipeline build. They make the pipeline flexible and reusable. We learned about string parameters in Jenkins. In our practical, we created two parameters: `ImageName` and `ImageTag`. The default values were `workshop_app` and `1.0`. These parameters allow users to change the Docker image name and tag whenever required.

**Code:**

```groovy
parameters {
    string(name: 'ImageName', defaultValue: 'workshop_app')
    string(name: 'ImageTag', defaultValue: '1.0')
}
```

### 2. Environment Variables

Environment variables are used to store and access values throughout the Jenkins pipeline. They help us use parameter values in different pipeline stages. We learned how to assign parameter values to environment variables using the `environment` block. In our practical, we assigned `ImageName` and `ImageTag` to environment variables. These variables were used during Docker image creation, deployment and push operations.

**Code:**

```groovy
environment {
    ImageName = "${params.ImageName}"
    ImageTag = "${params.ImageTag}"
}
```

## 3. Practical Implementation

### Screenshot 1: Connecting to AWS EC2 Slave Instance

First, I connected to the AWS EC2 slave instance using SSH from Git Bash. SSH is used to securely connect to a remote Linux machine.

**Command:**

```bash
ssh -i "k.pem" ubuntu@<EC2-PUBLIC-IP>
```

After successful authentication, the Ubuntu terminal was opened.

<a href="https://github.com/user-attachments/assets/cfe62e11-2fe5-4750-a798-c793e6f65543" target="_blank">
  <img src="https://github.com/user-attachments/assets/cfe62e11-2fe5-4750-a798-c793e6f65543" width="940" alt="Screenshot 1">
</a>

---

### Screenshot 2: Checking Docker Images and Containers

I used Docker commands to check the available Docker images and running containers on the slave instance.

**Commands:**

```bash
docker images
docker ps -a
```

- `docker images` displays the available Docker images.
- `docker ps -a` displays all containers, including stopped containers.

<a href="https://github.com/user-attachments/assets/c9c05666-d84b-43f9-86c5-8dfcff98c1d5" target="_blank">
  <img src="https://github.com/user-attachments/assets/c9c05666-d84b-43f9-86c5-8dfcff98c1d5" width="940" alt="Screenshot 2">
</a>

---

### Screenshot 3: Configuring Jenkins Pipeline Parameters and Environment Variables

I configured parameters and environment variables in the Jenkinsfile to make the pipeline flexible and reusable.

Two string parameters were created:

- **ImageName:** Specifies the Docker image name. Default value: `workshop_app`.
- **ImageTag:** Specifies the Docker image version. Default value: `1.0`.

The environment block assigns parameter values to environment variables. These variables can be reused in different pipeline stages, such as Docker image creation, deployment and push operations.

**Code:**

```groovy
parameters {
    string(name: 'ImageName', defaultValue: 'workshop_app')
    string(name: 'ImageTag', defaultValue: '1.0')
}

environment {
    ImageName = "${params.ImageName}"
    ImageTag = "${params.ImageTag}"
}
```

<a href="https://github.com/user-attachments/assets/4264c394-958c-4a4a-b600-440c12dc853d" target="_blank">
  <img src="https://github.com/user-attachments/assets/4264c394-958c-4a4a-b600-440c12dc853d" width="940" alt="Screenshot 3">
</a>

---

### Screenshot 4: Docker Image, Deployment and Push Stages

In this step, I configured three important stages in the Jenkins pipeline.

**1. Docker Image Stage**

This stage removes the old image if available and creates a new Docker image.

```groovy
sh "docker rmi -f ${ImageName}:${ImageTag} || true"
sh "docker build -t ${ImageName}:${ImageTag} ."
```

**2. Docker Deploy Stage**

This stage removes the previous container and starts a new container using the Docker image.

```groovy
sh "docker rm -f workshop_app || true"
sh "docker run -d --name workshop_app -p 8081:8081 ${ImageName}:${ImageTag}"
```

**3. Docker Push Stage**

This stage logs in to Docker Hub, tags the image and pushes it to the repository.

```groovy
sh 'echo "$Docker_Pass" | docker login -u "$Docker_User" --password-stdin'
sh "docker tag ${ImageName}:${ImageTag} $Docker_User/${ImageName}:${ImageTag}"
sh "docker push $Docker_User/${ImageName}:${ImageTag}"
```

<a href="https://github.com/user-attachments/assets/e2fdf747-13fe-46d6-b38f-9247325f7d62" target="_blank">
  <img src="https://github.com/user-attachments/assets/e2fdf747-13fe-46d6-b38f-9247325f7d62" width="940" alt="Screenshot 4">
</a>

---

### Screenshot 5: Configuring Jenkins Post Actions

Post actions are executed after the pipeline stages are completed.

Three conditions were configured:

- **Success:** Displays a success message when the pipeline completes successfully.
- **Failure:** Displays a failure message if any stage fails.
- **Always:** Displays a message after every pipeline execution.

**Code:**

```groovy
post {
    success {
        echo "Build and deployment successful!"
    }

    failure {
        echo "Build or deployment failed!"
    }

    always {
        echo "Pipeline execution completed."
    }
}
```

<a href="https://github.com/user-attachments/assets/612e905c-ac55-403a-b26e-bf1389d56f37" target="_blank">
  <img src="https://github.com/user-attachments/assets/612e905c-ac55-403a-b26e-bf1389d56f37" width="940" alt="Screenshot 5">
</a>

---

### Screenshot 6: Saving Jenkins Pipeline Configuration

I opened the Jenkins pipeline configuration page and updated the Jenkinsfile.

After completing the configuration, I clicked the **Save** button to save the pipeline changes.

<a href="https://github.com/user-attachments/assets/262386e9-fa08-4df9-9456-cc7c56ec84d4" target="_blank">
  <img width="940" height="521" alt="image" src="https://github.com/user-attachments/assets/c3537b76-fd0b-49e0-b812-15eb04675b49" />
</a>

---

### Screenshot 7: Opening Manage Jenkins

I opened the Manage Jenkins section to manage Jenkins system settings and agent configurations.

The Nodes option was selected to manage the Jenkins master and slave nodes.

<a href="https://github.com/user-attachments/assets/262a8ef0-c534-4226-96ff-61beb52f8099" target="_blank">
  <img src="https://github.com/user-attachments/assets/262a8ef0-c534-4226-96ff-61beb52f8099" width="940" alt="Screenshot 7">
</a>

---

### Screenshot 8: Checking Jenkins Nodes

I opened the Nodes section to check the available Jenkins nodes.

The slave node was selected to verify its connection status and availability for pipeline execution.

<a href="https://github.com/user-attachments/assets/626f1df8-cab1-4c76-b271-f691b215495f" target="_blank">
  <img src="https://github.com/user-attachments/assets/626f1df8-cab1-4c76-b271-f691b215495f" width="940" alt="Screenshot 8">
</a>

---

### Screenshot 9: Checking Jenkins Agent Logs

I opened the log section of the Jenkins slave node.

The logs help identify connection details, authentication information and agent startup messages.

<a href="https://github.com/user-attachments/assets/00851cd7-3060-4b85-a2be-2c7ab0454f80" target="_blank">
  <img src="https://github.com/user-attachments/assets/00851cd7-3060-4b85-a2be-2c7ab0454f80" width="940" alt="Screenshot 9">
</a>

---

### Screenshot 10: Verifying Agent Connection

I checked the Jenkins agent logs to verify whether the slave node was connected successfully.

The log displayed the message:

```text
Agent successfully connected and online
```

This confirmed that the Jenkins master successfully established a connection with the slave agent.

<a href="https://github.com/user-attachments/assets/3d1ad9c8-3ab6-465a-b487-e67efea312b4" target="_blank">
  <img src="https://github.com/user-attachments/assets/3d1ad9c8-3ab6-465a-b487-e67efea312b4" width="940" alt="Screenshot 10">
</a>

---

### Screenshot 11: Opening Build with Parameters

I opened the Jenkins pipeline dashboard and selected **Build with Parameters**.

This option allows users to provide input values before starting a pipeline execution.

<a href="https://github.com/user-attachments/assets/37c2341a-c90c-4d0a-992f-fd6afdeb92d0" target="_blank">
  <img src="https://github.com/user-attachments/assets/37c2341a-c90c-4d0a-992f-fd6afdeb92d0" width="940" alt="Screenshot 11">
</a>

---

### Screenshot 12: Entering Pipeline Parameters

I entered the required parameter values before starting the pipeline.

- **ImageName:** `workshop_app`
- **ImageTag:** `1.0`

After entering the values, I clicked the Build button to execute the pipeline.

<a href="https://github.com/user-attachments/assets/45ae4963-9a04-4799-9513-8c22823915dc" target="_blank">
  <img src="https://github.com/user-attachments/assets/45ae4963-9a04-4799-9513-8c22823915dc" width="940" alt="Screenshot 12">
</a>

---

### Screenshot 13: Monitoring Pipeline Execution

After starting the build, I monitored the Jenkins Stage View.

The Stage View displays the execution status of different pipeline stages, such as:

1. Declarative Tool Install
2. Git Checkout
3. Test
4. Build
5. Docker Image
6. Docker Deploy
7. Docker Push

It helps identify successful and failed stages.

<a href="https://github.com/user-attachments/assets/2aa7e229-3944-47ef-98f0-1d9ec06540a2" target="_blank">
  <img src="https://github.com/user-attachments/assets/2aa7e229-3944-47ef-98f0-1d9ec06540a2" width="940" alt="Screenshot 13">
</a>

---

### Screenshot 14: Checking Pipeline Console Output

I opened the Console Output section to check the pipeline execution logs.

The console output displays the commands executed, stage results, success messages and error messages.

It helps in identifying and troubleshooting pipeline failures.

<a href="https://github.com/user-attachments/assets/acd322a1-e832-412e-9cea-e10a856b93a0" target="_blank">
  <img src="https://github.com/user-attachments/assets/acd322a1-e832-412e-9cea-e10a856b93a0" width="940" alt="Screenshot 14">
</a>

---

### Screenshot 15: Verifying Docker Hub Repositories

I opened Docker Hub and checked the repositories under my account.

I verified the Docker image repositories created for the application.

Docker Hub is used to store and share Docker images.

<a href="https://github.com/user-attachments/assets/be84d756-c6b6-4dc9-bebd-c8aee23f3730" target="_blank">
  <img src="https://github.com/user-attachments/assets/be84d756-c6b6-4dc9-bebd-c8aee23f3730" width="940" alt="Screenshot 15">
</a>

---

### Screenshot 16: Verifying Application Deployment

Finally, I opened the Course Registration Portal in the browser.

The application displayed the available courses with details such as:

- Course Code
- Course Name
- Duration
- Available Seats

A registration section was also displayed.

This confirmed that the application interface was accessible after deployment.

<a href="https://github.com/user-attachments/assets/cdb9bc06-e7c2-409d-aad0-f3f9bc30101f" target="_blank">
  <img src="https://github.com/user-attachments/assets/cdb9bc06-e7c2-409d-aad0-f3f9bc30101f" width="940" alt="Screenshot 16">
</a>


## 4. Important Commands Used

| Command | Purpose |
|---|---|
| `ssh -i "k.pem" ubuntu@<EC2-PUBLIC-IP>` | Connect to the EC2 instance |
| `docker images` | Display Docker images |
| `docker ps -a` | Display all containers |
| `docker rmi -f image:tag` | Remove a Docker image |
| `docker build -t image:tag .` | Build a Docker image |
| `docker rm -f workshop_app` | Remove an existing container |
| `docker run -d --name workshop_app -p 8081:8081 image:tag` | Run a container in detached mode |
| `docker login` | Log in to Docker Hub |
| `docker tag image:tag username/image:tag` | Tag an image for Docker Hub |
| `docker push username/image:tag` | Push an image to Docker Hub |

## 5. Key Learnings

1. Learned how to connect to an AWS EC2 slave instance using SSH.
2. Understood how to check Docker images and containers.
3. Learned how to configure string parameters in a Jenkins pipeline.
4. Understood the use of environment variables in Jenkins.
5. Learned how to create Docker images using Docker commands.
6. Practised deploying applications using Docker containers.
7. Learned how to integrate Jenkins with Docker Hub.
8. Understood the use of Jenkins credentials for secure authentication.
9. Learned how to configure post actions in Jenkins.
10. Understood how to monitor pipeline execution using Stage View and Console Output.
11. Learned how to check Jenkins agent connection logs.
12. Verified the deployed application through a web browser.

## 6. Outcome

Successfully gained practical knowledge of Jenkins pipeline parameters, environment variables, Docker image creation, container deployment and Docker Hub integration. Also understood how to monitor Jenkins agents, execute parameterized builds and verify application deployment.
