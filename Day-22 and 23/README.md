# INTERNSHIP DAILY REPORT

## Day 22 & Day 23 – Jenkins Master-Slave Architecture, Agent Configuration and Docker Integration

**Student ID:** STU-00043

## 1. Objective

To understand Jenkins Master-Slave architecture and learn how to configure and connect Jenkins agents. To explore Jenkins tools, credentials and Docker integration for executing automated pipeline tasks on slave nodes.

## 2. Topics Covered

### 1. Jenkins Master-Slave Architecture

Learned how Jenkins works using Master-Slave architecture. The master node controls and manages the entire build process. Slave nodes perform the tasks assigned by the master. This architecture helps distribute workloads between multiple machines. It also improves the efficiency of CI/CD pipeline execution.

<img width="500" alt="Jenkins Master-Slave Architecture" src="https://github.com/user-attachments/assets/a8070eac-96cb-43c0-a3e0-06ba3d9c535c" />

### 2. Jenkins Nodes and Agents

Learned about Jenkins nodes and agents and their importance in distributed builds. A node is a machine where Jenkins performs tasks. An agent is a program that runs on a node and executes the assigned jobs. Agents help distribute workloads instead of running every task on the master. This makes pipeline execution more flexible and efficient.

### 3. Built-in Node

Learned about the built-in node, which is available by default in Jenkins. It is the machine where the Jenkins controller runs. It can also execute build jobs and pipeline tasks. Understood that additional agent nodes can be created to share the workload. This helps manage build execution across different machines.

### 4. Slave Node Configuration

Learned how to create a new slave node in Jenkins using the Manage Jenkins section. Understood how to provide a node name and select the Permanent Agent option. Also learned about remote root directory, number of executors and labels. These settings help Jenkins identify and manage the agent. The configured agent can execute pipeline tasks assigned by the master.

### 5. SSH Connection

Learned how Jenkins connects to remote EC2 instances using SSH. Understood the role of SSH usernames and private keys in secure authentication. Practised connecting to an EC2 instance using Git Bash. Also learned how Jenkins uses SSH credentials to launch an agent. This connection allows the master to communicate with the slave node.

### 6. Jenkins Tools Configuration

Learned how to configure tools required for pipeline execution in Jenkins. Explored the Tools section under Manage Jenkins. Understood how to configure JDK and Maven installations. These tools are required to compile, test and build Java applications. Proper tool configuration helps Jenkins execute pipeline stages correctly.

### 7. Build Parameters

Learned about build parameters and their purpose in Jenkins pipelines. Parameters allow users to provide input values before starting a build. They can be used to select branches, environments or other build options. This makes pipeline execution more flexible. Parameters also help reuse the same pipeline for different requirements.

### 8. Environment Variables

Learned about environment variables and their use in Jenkins pipelines. They store values that can be accessed during pipeline execution. These variables help manage configuration details and application settings. They can also be used to pass information between pipeline steps. Environment variables make pipeline scripts easier to manage.

### 9. Jenkins Credentials

Learned how Jenkins stores sensitive information securely using the Credentials section. Explored different credential types, including username and password and SSH private key. Understood how credentials are used to connect with external services. Practised adding Docker Hub login details in Jenkins. These credentials help avoid writing passwords directly inside pipeline scripts.

### 10. Docker Integration

Learned how Docker is integrated with Jenkins for application deployment. Understood how Docker images are created using a Dockerfile. Explored Docker Hub repositories for storing application images. Also learned how Jenkins can log in to Docker Hub and push images using stored credentials. This integration helps automate application packaging and deployment.

### 11. Jenkins Plugins

Learned about Jenkins plugins and their importance in extending Jenkins functionality. Explored the Plugin Manager under Manage Jenkins. Understood how to search for required plugins in the Available Plugins section. Practised selecting and installing a plugin. Plugins provide additional support for tools and technologies used in CI/CD pipelines.

### 12. Pipeline Agent Configuration

Learned how to configure the agent section in a Jenkins pipeline script. Understood how labels are used to select a particular Jenkins agent. Practised assigning pipeline tasks to the slave node using its label. Also learned how to update and save pipeline configurations. This allows Jenkins to execute pipeline stages on the selected agent instead of the built-in node.

## 3. Practical Implementation

### 1. Checking Available Elastic IP Addresses
Opened the AWS EC2 dashboard and selected Elastic IP Addresses. Checked the available Elastic IP addresses for the Jenkins master instance.

![day22_1](https://github.com/user-attachments/assets/9053e368-24f5-435f-9090-ed894569dd27)

### 2. Selecting an Elastic IP Address
Selected an Elastic IP address and reviewed its network settings before associating it with the EC2 instance.

![day22_2](https://github.com/user-attachments/assets/32e4639b-6d52-43fa-adb3-a0f6321fcc16)

### 3. Allocating the Elastic IP Address
Allocated the Elastic IP address and checked the success message displayed by AWS.

![day22_3](https://github.com/user-attachments/assets/9ba753c8-8970-45d2-b871-a1329311486e)

### 4. Associating the Elastic IP with EC2
Selected the EC2 instance and its network interface to associate the Elastic IP address with the Jenkins master.

![day22_4](https://github.com/user-attachments/assets/4ff8a8c4-3640-47bf-b1ca-87166c8f27e0)

### 5. Verifying Elastic IP Association
Checked the Elastic IP page and confirmed that the selected public IP address was associated with the EC2 instance.

![day22_5](https://github.com/user-attachments/assets/1c683131-3004-4a00-882a-b647fc181aac)

### 6. Checking EC2 Instances
Opened the EC2 Instances page and checked the Jenkins master instance and its public IP address.

![day22_6](https://github.com/user-attachments/assets/2233da33-4423-469f-9607-96c0ef757451)

### 7. Adding the Docker Push Stage
Opened the Jenkinsfile in VS Code and added a Docker Push stage. This stage uses Jenkins credentials to log in to Docker Hub and push the application image to the repository.

![day22_7](https://github.com/user-attachments/assets/818e07e9-44c2-49ad-8a1e-63045e4316dd)

### 8. Checking Jenkins and Docker Status
Opened Git Bash and connected to the Jenkins master. Checked the Jenkins service, available Docker images and running containers.

**Commands:**
```bash
sudo systemctl status jenkins
sudo docker images
sudo docker ps
```

![day22_8](https://github.com/user-attachments/assets/7c0b704a-450f-43bf-b23d-9a98d1f19f24)

### 9. Saving the Updated Jenkinsfile
Opened the Jenkins pipeline configuration and checked the Docker Push stage. Saved the updated pipeline script.

![day22_9](https://github.com/user-attachments/assets/6a3b137f-29df-42e1-96d6-c0ed5a2e7faa)

### 10. Checking Pipeline Execution
Opened the Jenkins Stage View and checked the execution status of the Git Checkout, Test, Build, Docker Image and Docker Deploy stages.

![day22_10](https://github.com/user-attachments/assets/3f21be30-100a-49b0-9d2a-09b1eebd7ba5)

### 11. Opening Jenkins Credentials
Opened Manage Jenkins and selected Credentials. This section is used to store usernames and passwords securely.

![day22_11](https://github.com/user-attachments/assets/78a09ca6-91d5-4385-a91e-2133b592df68)

### 12. Adding New Credentials
Opened the Credentials page and selected Add Credentials to create credentials for Docker Hub.

![day22_12](https://github.com/user-attachments/assets/0c1da687-7840-441e-8038-428cdcc45648)

### 13. Selecting Credential Type
Selected Username with password as the credential type. This allows Jenkins to store the Docker Hub login details.

![day22_13](https://github.com/user-attachments/assets/693d306c-5d40-4796-a8c2-6648c5ca226b)

### 14. Entering Docker Hub Details
Entered the Docker Hub username and password. Added a credential ID and description, then clicked Create.

![day22_14](https://github.com/user-attachments/assets/c1440191-95b2-46c5-8434-d7751eba401e)

### 15. Checking Saved Credentials
Returned to the Credentials page and checked whether the Docker Hub credentials were saved successfully.

![day22_15](https://github.com/user-attachments/assets/c459dbbb-b5ff-4f21-9614-9318c5927688)

### 16. Checking Docker Push Stage
Opened Jenkins Stage View and checked the pipeline after adding Docker Hub credentials. Observed the status of the Docker Push stage.

![day22_16](https://github.com/user-attachments/assets/448db095-9631-4272-a75b-57c276eabf29)

### 17. Checking Docker Hub Repositories
Opened Docker Hub and checked the available repositories. Viewed the repositories used to store the application Docker image.

![day22_17](https://github.com/user-attachments/assets/4c222462-e4f1-41fd-8be0-eb6ba31a8029)

### 18. Launching a New EC2 Instance
Opened the AWS EC2 Launch Instance page to create a new instance for the Jenkins agent. Entered the instance name and selected the required operating system.

![day22_18](https://github.com/user-attachments/assets/7779aa5d-bedd-4a97-9eb1-51450700b3ce)

### 19. Selecting Instance Type and Key Pair
Selected the required EC2 instance type and configured the key pair. The key pair is used to connect securely to the instance.

![day22_19](https://github.com/user-attachments/assets/48e28698-afd1-4db3-8fc6-6d95c9156576)

### 20. Configuring Network Settings
Configured the network settings and selected the required security group for the new EC2 instance.

![day22_20](https://github.com/user-attachments/assets/831b2219-1f5e-403b-be21-5fbb1b3fb229)

### 21. Configuring Storage and Launching the Instance
Checked the storage settings and reviewed the instance configuration. Clicked Launch Instance to create the new EC2 instance.

![day22_21](https://github.com/user-attachments/assets/a232ba07-e1b9-4fb9-9f0b-23cb471f9bca)

### 22. Checking the New EC2 Instance
Opened the EC2 Instances page and checked the newly created instance and its status.

![day22_22](https://github.com/user-attachments/assets/7bae908f-c781-4c03-b643-bde348fe5d91)

### 23. Connecting to the EC2 Agent Using SSH
Opened Git Bash and changed the hostname of the new EC2 instance to `slave1`. Reconnected to the instance using SSH and checked the connection.

**Commands:**
```bash
sudo hostnamectl set-hostname slave1
exit
ssh -i <key-file.pem> ubuntu@<public-ip>
```

![day22_23](https://github.com/user-attachments/assets/744c5ac7-e48c-4670-99f7-5c1c1c19e500)

### 24. Opening Jenkins Nodes
Opened Manage Jenkins and selected Nodes. Clicked New Node to add the newly created EC2 instance as a Jenkins agent.

![day22_24](https://github.com/user-attachments/assets/b0ef7473-948f-4906-971f-468e0510f1f4)

### 25. Creating a Jenkins Agent
Entered the node name as `jenkins_slave1` and selected Permanent Agent. This creates a separate machine to perform Jenkins build tasks.

![day22_25](https://github.com/user-attachments/assets/3ce8805d-1473-4993-af30-f677293b9157)

### 26. Configuring Jenkins Agent Details
Entered the agent details, including the remote root directory, number of executors and labels. Selected the required launch method and availability settings.

![day22_26](https://github.com/user-attachments/assets/2d706f42-ffe4-48a5-89a2-aeffc839328a)

### 27. Selecting SSH Credentials
Selected SSH Username with private key as the credential type. This method is used to connect Jenkins with the agent securely.

![day22_27](https://github.com/user-attachments/assets/44c1ae70-2376-41a8-a131-75c571ff20c6)

### 28. Adding the Agent Private Key
Entered the SSH username and added the private key. Created the credential for connecting the Jenkins controller to the agent.

![day22_28](https://github.com/user-attachments/assets/ec6b1306-d683-4649-b961-d3cb6e42fec2)

### 29. Checking Jenkins Nodes
Opened the Nodes page and checked the available Jenkins nodes. Verified that `jenkins_slave1` was added to the list.

![day22_29](https://github.com/user-attachments/assets/0dbb136a-38c3-4d3e-94f5-60c013bd12db)

### 30. Opening the Jenkins Agent
Opened the `jenkins_slave1` agent page and checked its details. Selected Launch agent to start the connection process.

![day22_30](https://github.com/user-attachments/assets/57be9bae-a955-49bb-8628-e92d799d12ba)

### 31. Checking Agent Connection
Tried to connect the Jenkins agent using the launch option. Checked the displayed message and connection details.

![day22_31](https://github.com/user-attachments/assets/3671165c-52db-4c5b-a4b4-5da7c1cdd96e)

### 32. Observing Agent Status
Checked the Jenkins agent page and observed the connection warning. The agent was not yet connected successfully.

![day22_32](https://github.com/user-attachments/assets/6d2c6bb5-5808-40f2-8cfc-af5c1ef7bd3f)

### 33. Checking Java and Maven Installation
Opened Git Bash and connected to the slave node. Checked whether Java and Maven were installed. The terminal showed that these commands were not available.

**Commands:**
```bash
mvn -v
java -v
sudo apt update
```

![day22_33](https://github.com/user-attachments/assets/76644797-2f99-4b2c-a38a-30b583358e47)

### 34. Installing Docker on the Agent
Started installing Docker on the slave node. Docker is required to run container-related tasks on the agent.

**Command:**
```bash
sudo apt install docker.io -y
```

![day22_34](https://github.com/user-attachments/assets/4eff0634-0858-444d-8c8b-ca675b3c51f6)

### 35. Adding the User to the Docker Group
Added the Ubuntu user to the Docker group and checked the group membership. This allows the user to access Docker with the required permissions.

**Commands:**
```bash
sudo usermod -aG docker ubuntu
groups ubuntu
sudo docker ps
```

![day22_35](https://github.com/user-attachments/assets/9e79c327-c271-499a-b8ce-2017ab4ab13a)

### 36. Opening Jenkins Tool Configuration
Opened Manage Jenkins and selected Tools. This section is used to configure tools required for pipeline execution.

![day22_36](https://github.com/user-attachments/assets/982f2b8c-7e12-46dc-b465-30ea2ed4eebe)

### 37. Configuring JDK in Jenkins Tools
Opened the JDK installations section and added a JDK configuration. Entered the required name and installation details.

![day22_37](https://github.com/user-attachments/assets/5511482c-9958-40f6-be83-ffff91ccf7f4)

### 38. Opening Jenkins Plugin Manager
Returned to Manage Jenkins and selected Plugins. This section is used to install additional Jenkins plugins.

![day22_38](https://github.com/user-attachments/assets/5721695f-bf13-4e54-9fc5-946e124aad0f)

### 39. Searching for the Required Plugin
Opened Available Plugins and searched for the required plugin. Selected the plugin and started the installation process.

![day22_39](https://github.com/user-attachments/assets/00e8e6c0-4c93-4a09-aa0e-0b74f787ed3c)

### 40. Checking Plugin Installation
Opened Download Progress and checked the plugin installation status. Observed the progress and installation messages.

![day22_40](https://github.com/user-attachments/assets/ffda3615-30a4-4ac0-9c77-79aaa60c8904)

### 41. Configuring JDK Installation
Opened Jenkins Tools and added the JDK installation details. Entered the JDK name and Java installation path, then saved the configuration.

![day22_41](https://github.com/user-attachments/assets/98afd7ab-12e8-4767-91f3-eb05f76eb9c8)

### 42. Updating the Jenkins Pipeline Agent
Opened the Jenkins pipeline configuration and updated the agent section in the pipeline script. Saved the changes to apply the new agent configuration.

![day22_42](https://github.com/user-attachments/assets/a6585862-4424-408f-9a05-38cfd58de50a)

### 43. Updating Packages and Installing Java

Connected to the Jenkins slave node using Git Bash. Updated the Ubuntu package list using `sudo apt update` and started installing OpenJDK 21. Java is required to run the Jenkins agent process on the slave machine.

<img width="940" height="281" alt="Java Installation" src="https://github.com/user-attachments/assets/953f7930-1d76-48f8-941d-3e09f6793d8a" />

### 44. Verifying Java and Docker Services

Verified the Java installation using `java --version`. Also checked the Docker service using `sudo systemctl status docker`. Confirmed that Java 21 was installed and Docker was active and running.

<img width="940" height="787" alt="Java and Docker Verification" src="https://github.com/user-attachments/assets/e5b31de8-49d0-4701-a5d4-7fc9a06637c0" />

### 45. Opening Jenkins Node Configuration

Opened Manage Jenkins and selected the Nodes section. This section is used to manage Jenkins built-in nodes and additional agent nodes.

<img width="940" height="464" alt="Jenkins Node Configuration" src="https://github.com/user-attachments/assets/93d9d9ce-7d36-4538-91b5-b748f7d8e673" />

### 46. Checking Jenkins Agent Logs

Opened the Log section of `jenkins_slave1` to monitor the SSH connection and agent startup process. Checked the connection details and authentication messages.

<img width="940" height="526" alt="Jenkins Agent Logs" src="https://github.com/user-attachments/assets/b710d7d5-cadb-428b-a618-9a144cafbf75" />

### 47. Verifying Successful Agent Connection

Checked the Jenkins agent log and verified the message "Agent successfully connected and online". This confirmed that the Jenkins master successfully established communication with the slave node.

<img width="940" height="523" alt="Agent Successfully Connected" src="https://github.com/user-attachments/assets/8eb013da-19be-44ca-a15f-47566e1995cf" />

### 48. Verifying Successful Jenkins Pipeline Execution

Opened the Jenkins Stage View and checked Build #16. All seven pipeline stages, including Tool Install, Git Checkout, Test, Build, Docker Image, Docker Deploy and Docker Push, completed successfully.

<img width="940" height="454" alt="Successful Jenkins Pipeline Execution" src="https://github.com/user-attachments/assets/ee4517f9-9e94-4920-9793-8774597aa09e" />

## 4. Key Learnings

1. Learned about Jenkins Master-Slave architecture and how build tasks are distributed between nodes.
2. Understood the role of Jenkins agents in executing pipeline tasks.
3. Learned how to allocate and associate Elastic IP addresses with AWS EC2 instances.
4. Practised creating and configuring a Jenkins agent on an EC2 instance.
5. Learned how to connect to an EC2 instance using SSH.
6. Understood how to configure SSH credentials for secure agent connections.
7. Learned how to store Docker Hub credentials securely in Jenkins.
8. Practised adding a Docker Push stage to a Jenkins pipeline.
9. Learned how to install Docker and configure Docker permissions on the agent.
10. Practised configuring JDK and Jenkins plugins.
11. Understood how to update the Jenkins pipeline agent configuration.

## 5. Outcomes

1. Gained practical knowledge of Jenkins Master-Slave architecture.
2. Understood the process of creating and configuring Jenkins agents.
3. Gained experience in working with AWS EC2 and SSH connections.
4. Learned how to integrate Jenkins pipelines with Docker Hub.
5. Improved practical knowledge of Jenkins credentials, tools and plugins.
6. Understood how agents help execute CI/CD pipeline tasks on separate machines.
7. Improved hands-on skills in AWS, Jenkins, Docker and Git Bash.
