# INTERNSHIP DAILY REPORT

## Day 22 & Day 23 – Jenkins Master-Slave Architecture, Agent Configuration and Docker Integration

**Student ID:** STU-00043  

## 1. Objective

To understand Jenkins Master-Slave architecture and learn how to configure and connect Jenkins agents. To explore Jenkins tools, credentials and Docker integration for executing automated pipeline tasks on slave nodes.

## 2. Topics Covered

### 1. Jenkins Master-Slave Architecture
Learned how Jenkins works using a master and slave architecture. The master manages jobs, while slave nodes execute the assigned build tasks.

<img width="1280" height="720" alt="slave architecture" src="https://github.com/user-attachments/assets/a8070eac-96cb-43c0-a3e0-06ba3d9c535c" />


### 2. Jenkins Nodes and Agents
Understood the concept of Jenkins nodes and agents. Agents help distribute build tasks and reduce the workload on the master node.

### 3. Built-in Node
Learned about the built-in node in Jenkins. It is the default node available in Jenkins and can execute pipeline tasks.

### 4. Slave Node Configuration
Learned how to create and configure a new slave node in Jenkins. Understood the importance of remote root directory, labels and executors.

### 5. SSH Connection
Understood how Jenkins connects to slave nodes using SSH. Learned about SSH usernames and private keys for secure connections.

### 6. Jenkins Tools Configuration
Learned how to configure tools such as JDK in Jenkins. These tools are required for building and executing projects.

### 7. Build Parameters
Understood how build parameters are used to provide input values during pipeline execution. They help make pipelines flexible and reusable.

### 8. Environment Variables
Learned about environment variables and how they store values that can be accessed during pipeline execution.

### 9. Jenkins Credentials
Learned how to store usernames, passwords and private keys securely in Jenkins. These credentials help Jenkins connect with external services.

### 10. Docker Integration
Understood how Docker is integrated with Jenkins. Learned about Docker installation, Docker Hub repositories and pushing application images.

### 11. Jenkins Plugins
Learned how to search for and install Jenkins plugins. Plugins provide additional features and support different tools.

### 12. Pipeline Agent Configuration
Learned how to configure the agent section in a Jenkins pipeline. This helps specify which node should execute the pipeline tasks.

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

### 43. Launching the Jenkins Agent Again
Returned to the `jenkins_slave1` agent page and selected the launch option again. Checked the agent connection status after updating the configuration.

![day22_43](https://github.com/user-attachments/assets/d557eb93-45b1-4c64-9ef5-b6f817434fe8)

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
