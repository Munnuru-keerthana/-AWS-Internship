# INTERNSHIP DAILY REPORT

# Day 13 – SonarQube Setup and Code Quality Analysis

**Student ID:** STU-00043

---

## 1. OBJECTIVE

To understand how SonarQube can be used to inspect software code quality. The practical involved finding the SonarQube Community image on Docker Hub, configuring access to the SonarQube web server on an AWS EC2 instance, running SonarQube in a Docker container, creating an authentication token, and analysing the Maven-based workshop_app project.

## 2. TOPICS COVERED

### 1. SonarQube

SonarQube is a code quality and security analysis platform. It examines source code and presents analysis results through a web dashboard.

### 2. Docker Hub and SonarQube Image

Docker Hub is a registry for container images. The SonarQube Community image was located so that it could be downloaded and run as a Docker container.

### 3. Docker Port Mapping

The container uses port 9000 for the SonarQube web interface. Port mapping makes the container service reachable through port 9000 on the EC2 host.

### 4. AWS Security Group

An inbound rule was checked/added to allow TCP traffic on port 9000, so the SonarQube web interface could be opened from a browser.

### 5. SonarQube Authentication

The initial SonarQube login was used to access the server and update the default password. A token was generated under the Security settings for authenticating the analysis request.

### 6. Maven Build and Analysis

Maven was used to clean the project, compile and verify it, and invoke the SonarQube scanner goal. The project key identifies the project in the SonarQube dashboard.

### 7. Environment Variables

SONAR_HOST_URL stores the SonarQube server address, while SONAR_TOKEN stores the authentication token in the current terminal session. The token input is hidden to avoid displaying it.

### 8. SonarQube Code Quality Issues

Inspected the issues detected by SonarQube during the initial code analysis. Identified security-related issues in the Java source files.

### 9. TLS Protocol Improvement

Updated the SSLContext configuration in `PartnerApiConfig.java` by replacing the outdated TLSv1 protocol with TLSv1.2 to improve connection security.

### 10. SQL Query Parameterization

Modified the search query in `StudentRepository.java` by using a parameterized SQL statement with a placeholder (?) instead of directly concatenating user input.

### 11. Maven Rebuild and Re-analysis

After fixing the identified issues, executed the Maven command again to rebuild the application, run tests, and perform SonarQube analysis.

### 12. Quality Gate and Final Analysis

Reviewed the final SonarQube dashboard and verified that the project passed the Quality Gate with zero security, reliability, and maintainability issues.

---
## 3. PRACTICAL IMPLEMENTATION

### Screenshot 1 – Searching for SonarQube on Docker Hub

Docker Hub was opened in the browser to search for the SonarQube Community image. The available image was reviewed before using it in the practical.

<img width="780" height="383" alt="Screenshot 1 - Searching for SonarQube on Docker Hub" src="https://github.com/user-attachments/assets/6ead8c77-47e0-4253-b969-ab2fa2d9d5b9" />

### Screenshot 2 – Reviewing SonarQube Docker Configuration

The SonarQube documentation was reviewed to understand the Docker configuration. The port-binding example showed how the container's port 9000 can be mapped to port 9000 on the host. The documentation also introduced the database and long-term-active-version configuration notes.

**Command:**


docker run --name sonarqube-custom -p 9000:9000 sonarqube:community

<img width="824" height="368" alt="Screenshot 2" src="https://github.com/user-attachments/assets/8badb5a6-b8ec-4454-80fd-e22207cb9436" />


### Screenshot 3 – Configuring the EC2 Security Group

The inbound rules of the EC2 instance's security group were opened in the AWS console. A rule for TCP port 9000 was present so that the SonarQube web interface could be accessed through the EC2 public address.

<img width="799" height="413" alt="Screenshot 3 - Configuring the EC2 Security Group" src="https://github.com/user-attachments/assets/3db316b0-b3e1-494b-a935-2a3eea42cc6f" />

### Screenshot 4 – Connecting to the Ubuntu EC2 Instance

Git Bash was used to connect to the Ubuntu EC2 instance through SSH with the private key file. After the connection was established, the terminal displayed the Ubuntu system information.

**Commands:**

```bash
cd ~/Downloads
ssh -i "k.pem" ubuntu@ec2-3-25-152-93.ap-southeast-2.compute.amazonaws.com
```

<img width="879" height="541" alt="Screenshot 4 - Connecting to the Ubuntu EC2 Instance" src="https://github.com/user-attachments/assets/185578cd-ef8e-4267-9171-edace93f5941" />

### Screenshot 5 – Pulling and Starting the SonarQube Container

The SonarQube Community image was downloaded and the container was started with port 9000 mapped from the EC2 host to the container. The terminal output showed Docker pulling the required image layers and the SonarQube startup process.

**Commands:**

```bash
sudo docker run --name sonarqube -p 9000:9000 sonarqube:community
sudo docker ps
```

<img width="949" height="471" alt="Screenshot 5 - Pulling and Starting the SonarQube Container" src="https://github.com/user-attachments/assets/d5d4d952-c4d3-42c1-8915-12e736ee7a4d" />

### Screenshot 6 – Opening the SonarQube Login Page

After the SonarQube server started, its web interface was opened in a browser using the EC2 public IP address and port 9000. The welcome page displayed the username and password fields for signing in.

**URL:**

http://3.25.152.93:9000

<img width="942" height="435" alt="Screenshot 6 - Opening the SonarQube Login Page" src="https://github.com/user-attachments/assets/87d8ae08-501d-4caf-8afd-ce9431fc5bf5" />

### Screenshot 7 – Updating the Default SonarQube Password

The initial login required the default account password to be changed. A new password was entered and confirmed to secure the SonarQube administrator account.

<img width="956" height="448" alt="Screenshot 7 - Updating the Default SonarQube Password" src="https://github.com/user-attachments/assets/bf3ffce9-6a1f-41a9-9546-3d5b5148e52f" />

### Screenshot 8 – Generating a SonarQube Authentication Token

The Security section in SonarQube was opened and a new token was generated. This token is used by Maven to authenticate the analysis request with the SonarQube server. The token should be copied securely when it is generated and must not be shared in screenshots or source files.

<img width="1005" height="530" alt="Screenshot 8 - Generating a SonarQube Authentication Token" src="https://github.com/user-attachments/assets/18dc99e4-5ef9-4851-8680-87148ffa8d8f" />

### Screenshot 9 – Configuring the SonarQube URL and Running Maven Analysis

The SonarQube server address was stored in an environment variable. The authentication token was entered through hidden terminal input and checked without printing the full token. The terminal then moved into the workshop_app directory and started the Maven build and SonarQube analysis.

**Commands:**

```bash
export SONAR_HOST_URL="http://3.25.152.93:9000"

read -s -p "Enter SonarQube Token: " SONAR_TOKEN

if [ -n "$SONAR_TOKEN" ]; then
    echo "Token configured successfully"
else
    echo "Token not configured"
fi

cd ~/workshop_app


```

<img width="997" height="140" alt="image" src="https://github.com/user-attachments/assets/b9561e4b-37a7-4a03-a053-6713e10eb171" />




---
### Screenshot 10 – Identifying Code Quality Issues

SonarQube detected two security-related code issues during the initial analysis. One issue was related to the use of a weak TLS protocol, and the other was related to a dynamically formatted SQL query.

<img width="1059" alt="SonarQube detected code quality issues" src="https://github.com/user-attachments/assets/a7719dec-53ca-4014-838f-224ad701dafc" />

### Screenshot 11 – Inspecting the TLS Security Issue

Opened the detected issue in SonarQube and inspected the recommendation. The analysis suggested replacing the outdated TLS protocol with a stronger version, such as TLS 1.2.

<img width="1059" alt="TLS security issue details in SonarQube" src="https://github.com/user-attachments/assets/062ce374-4e64-46d7-9c06-74353b6a1e16" />

### Screenshot 12 – Fixing the TLS Protocol

Updated the SSLContext configuration by replacing TLSv1 with TLSv1.2 to improve the security of the HTTPS connection.

<img width="1059" alt="Updated TLS protocol in PartnerApiConfig.java" src="https://github.com/user-attachments/assets/676e9832-4099-4c3c-bfb5-b5794ad03c8d" />

### Screenshot 13 – Fixing the SQL Query Issue

Modified the search query to use a parameterized SQL statement instead of directly concatenating user input. Used a placeholder (?) and passed the firstName parameter separately through JdbcTemplate.

<img width="1059" height="622" alt="image" src="https://github.com/user-attachments/assets/20961d18-b216-4f5e-8a01-abad17dc0c7f" />


### Screenshot 14 – Final SonarQube Analysis

After correcting the identified issues, reran the Maven build and SonarQube analysis. The project successfully passed the Quality Gate with zero security, reliability, and maintainability issues.

- Quality Gate: Passed
- Security Issues: 0
- Reliability Issues: 0
- Maintainability Issues: 0
- Code Coverage: 80.4%
- Code Duplications: 0.0%

<img width="1059" alt="Final SonarQube project dashboard" src="https://github.com/user-attachments/assets/c83c6d5e-76af-4724-81b3-685e9f72ae38" />

### Screenshot 15 – Re-running Maven and SonarQube Analysis

After fixing the identified code quality issues, executed the following Maven command to rebuild the Java application and perform SonarQube analysis.

**Commands:**

```bash
mvn -B clean verify sonar:sonar -Dsonar.projectKey=workshop-app -Dsonar.projectName=workshop-app -Dsonar.host.url="$SONAR_HOST_URL" -Dsonar.token="$SONAR_TOKEN"
```
<img width="997" height="131" alt="Maven SonarQube analysis" src="https://github.com/user-attachments/assets/5706e676-f534-4309-a15a-30fa1e5c3a45" />


### Screenshot 16 – Verifying Successful SonarQube Analysis

The Maven output confirmed that the analysis report was generated and uploaded to the SonarQube server. The terminal displayed the analysis dashboard address, reported that the SonarScanner Engine completed successfully, and ended with BUILD SUCCESS.

<img width="998" height="246" alt="Screenshot 10 - Verifying Successful SonarQube Analysis" src="https://github.com/user-attachments/assets/7360f570-2cfc-4915-b5ec-616f95d1c524" />


## 3. KEY LEARNINGS

1. Understood how to find and use the SonarQube Community Docker image.
2. Learned how Docker port mapping and AWS security group inbound rules allow access to a web service.
3. Practised starting SonarQube on an Ubuntu EC2 instance and opening its web interface.
4. Learned how to update the default password and generate an authentication token in SonarQube.
5. Practised running Maven build, verification and SonarQube analysis using environment variables.

## 4. OUTCOME

Successfully started the SonarQube Community server in a Docker container on the AWS EC2 instance, accessed its web interface, updated the default password and generated an authentication token. The SonarQube server URL and token were configured in the terminal environment, and the Maven analysis was executed for the workshop_app project. The terminal confirmed that the analysis report was uploaded and displayed BUILD SUCCESS.
