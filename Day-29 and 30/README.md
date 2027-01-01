# GIR-INTERNSHIP-MONTH-1

# Day 29 & 30 – Security Scanning Tools

**Student ID:** STU-00043

---

## 1. Objective

To understand the importance of security scanning in DevSecOps and learn how to identify vulnerabilities in application dependencies and Docker images. To explore OWASP Dependency-Check and Trivy, understand CVE details and severity levels, and learn how to identify and update vulnerable software components.

## 2. Topics Covered

### 1. Introduction to Security Scanning

Security scanning is used to identify vulnerabilities in software applications, dependencies and container images. It helps developers find security issues before deploying applications. Security scanning tools provide information about affected components and possible risks. It is an important practice in the DevSecOps process.

### 2. OWASP Dependency-Check

OWASP Dependency-Check is an open-source tool used to identify known vulnerabilities in application dependencies. It checks the libraries used in a project against vulnerability information available in databases such as NVD. It generates reports containing affected dependencies and CVE details. These reports help developers identify libraries that need to be updated.

### 3. NVD API Key Configuration

The National Vulnerability Database (NVD) provides information about publicly known security vulnerabilities. An API key can be generated from the NVD website to support vulnerability database updates. We learned how to request and validate an API key and configure it for Dependency-Check. The API key helps the tool retrieve vulnerability information from NVD.

### 4. Vulnerability Detection and Dependency Updates

Dependency-Check identifies vulnerable libraries and displays their CVE details and severity levels. We reviewed the scan reports to understand which dependencies were affected. We also checked and updated the version of a vulnerable library in the Maven `pom.xml` file. This helps reduce security risks in application dependencies.

### 5. Introduction to Trivy

Trivy is an open-source security scanning tool developed by Aqua Security. It is used to identify vulnerabilities in Docker images, software packages and configuration files. It checks the components against known vulnerability databases and displays the findings. It helps developers identify security issues before deploying container images.

### 6. Docker Image Vulnerability Scanning

Docker image scanning is used to identify vulnerable packages and dependencies present inside container images. Trivy checks the image and displays the detected vulnerabilities with their severity levels. We learned how to scan Docker images and review HIGH and CRITICAL findings. The results help identify images that require security improvements.

### 7. Dockerfile Security and Hardening

A Dockerfile defines how a Docker image is created. We learned to identify insecure practices such as outdated base images, hardcoded credentials, unnecessary packages and running containers as root. We also explored security improvements such as using a smaller Java runtime image, creating a non-root user, setting proper file permissions and adding a health check.

### 8. Security Scanning in DevSecOps

Security scanning helps detect vulnerabilities before an application is deployed. OWASP Dependency-Check focuses on application dependencies, while Trivy scans container images and other supported resources. Both tools can be used in CI/CD pipelines to identify security issues during development and improve application security.

## 3. Practical Screenshots

### Screenshot 1 – Requesting NVD API Key

Opened the National Vulnerability Database (NVD) website and entered the required organization details to request an API key. Accepted the terms of use and submitted the request.

<img width="940" src="https://github.com/user-attachments/assets/30d675c0-1d77-477f-8026-4c93ca6d467c" alt="Screenshot 1">

### Screenshot 2 – Confirming NVD API Key Request

Opened the API key confirmation page and entered the registered email address and UUID received through email. Confirmed the request to continue the API key generation process.

<img width="940" src="https://github.com/user-attachments/assets/9825903f-63cc-4b94-ae02-c5fa9299a305" alt="Screenshot 2">

### Screenshot 3 – Validating NVD API Key

Completed the API key validation process on the NVD website. The API key was generated successfully and prepared for use with OWASP Dependency-Check.

<img width="940" src="https://github.com/user-attachments/assets/2a0b2642-18d5-4ec3-8ef4-25438658669e" alt="Screenshot 3">

### Screenshot 4 – Configuring NVD API Key on EC2

Connected to the JenkinsMaster EC2 instance and created a directory for storing Dependency-Check data. Configured the directory permissions and exported the NVD API key as an environment variable.

**Commands:**

```bash
sudo mkdir -p /opt/dc-data
sudo chown ubuntu:jenkins /opt/dc-data
sudo chmod 2775 /opt/dc-data

read -s -p "Paste your NVD API key: " NVD_API_KEY; echo
export NVD_API_KEY
```

<img width="843" src="https://github.com/user-attachments/assets/a0f384f3-e1d6-4639-b3cc-8be385673643" alt="Screenshot 4">

### Screenshot 5 – Updating Dependency-Check Database

Executed the Maven Dependency-Check update command to download the required vulnerability database. Used the log file to monitor the database update process.

**Commands:**

```bash
nohup mvn -B dependency-check:update-only > ~/dc-update.log 2>&1 &
tail -f ~/dc-update.log
```

<img width="880" src="https://github.com/user-attachments/assets/96ca0a7a-5702-4dac-89d6-383cc550651c" alt="Screenshot 5">

### Screenshot 6 – Verifying Database Update

Monitored the Dependency-Check database update process. Checked the terminal output to verify that the database update and Maven execution were completed.

<img width="940" src="https://github.com/user-attachments/assets/001bd715-0cbd-46b8-94ee-4b2e672ab6a8" alt="Screenshot 6">

### Screenshot 7 – Configuring OWASP Dependency-Check Plugin

Configured the OWASP Dependency-Check plugin in the Maven `pom.xml` file. Added the required plugin settings to connect the project with vulnerability scanning.

<img width="940" src="https://github.com/user-attachments/assets/3b048199-7a5d-4da7-b167-0d2c804f1b34" alt="Screenshot 7">

### Screenshot 8 – Reviewing Maven Plugin Configuration

Reviewed the Dependency-Check plugin configuration, including the NVD API key environment variable and data directory settings. This configuration helps the plugin retrieve vulnerability information during scanning.

<img width="940" src="https://github.com/user-attachments/assets/2e6215ef-a04a-4d45-a15d-f7e4c0b79946" alt="Screenshot 8">

### Screenshot 9 – Executing Dependency-Check Analysis

Executed the Maven dependency analysis command to identify vulnerable libraries in the project. Reviewed the output generated during the scanning process.

**Command:**

```bash
mvn org.owasp:dependency-check-maven:check
```

<img width="940" src="https://github.com/user-attachments/assets/29672120-0d6c-42d4-ad76-6f5f8ed4d2f2" alt="Screenshot 9">

### Screenshot 10 – Identifying Vulnerable Dependencies

Reviewed the Dependency-Check results and identified libraries associated with known CVEs. Observed the vulnerability identifiers and severity information reported for the project dependencies.

<img width="940" src="https://github.com/user-attachments/assets/53c96c13-4de7-4c32-aa1b-12e6ffc55449" alt="Screenshot 10">

### Screenshot 11 – Checking Dependency Versions

Used terminal commands to check the existing `commons-text` dependency version in the Maven `pom.xml` file. Updated the dependency version to address the identified security issue.

**Commands:**

```bash
grep -n -A2 -B2 'version>1.9</version>' pom.xml

sed -i 's/<version>1.9<\/version>/<version>1.15.0<\/version>/' pom.xml

grep -n -A2 -B2 'version>1.15.0</version>' pom.xml
```

<img width="940" src="https://github.com/user-attachments/assets/94ff281f-e769-46ef-bcdc-e458a72066e2" alt="Screenshot 11">

### Screenshot 12 – Configuring Dependency-Check Suppression

Reviewed the Dependency-Check suppression configuration and project dependency settings. This configuration helps manage selected vulnerability findings during the analysis process.

<img width="940" src="https://github.com/user-attachments/assets/c342dc25-e689-4619-8c9c-9d9a1d3369bd" alt="Screenshot 12">

### Screenshot 13 – Reviewing Dependency-Check Output

Executed the Maven build and checked the Dependency-Check output after updating the dependency. Reviewed the reported vulnerability information and build messages.

<img width="940" src="https://github.com/user-attachments/assets/82708a67-3d7e-4875-8f81-5f784c2ab176" alt="Screenshot 13">

### Screenshot 14 – Extracting Vulnerability Details

Used the generated JSON report to extract dependency names, CVE identifiers, severity levels and CVSS scores. This helped in understanding the security issues affecting the application libraries.

**Command:**

```bash
jq -r '.dependencies[] | select(.vulnerabilities) |
.name as $n | .vulnerabilities[] |
[$n, .name, .severity, .cvssv3.baseScore] | @tsv' \
target/dependency-check-report.json
```

<img width="940" src="https://github.com/user-attachments/assets/59733d9f-16a6-471d-a52d-1b6d28c33995" alt="Screenshot 14">

### Screenshot 15 – Updating Ubuntu Package Information

Updated the Ubuntu package information before installing the Trivy security scanning tool. Prepared the EC2 instance for the installation process.

**Command:**

```bash
sudo apt-get update
```

<img width="940" src="https://github.com/user-attachments/assets/eb3493b3-ee6d-47e3-93e3-5dc3662b006b" alt="Screenshot 15">

### Screenshot 16 – Installing Trivy Security Scanner

Installed Trivy on the Ubuntu EC2 instance using the package manager. Trivy is used to scan container images and identify known security vulnerabilities.

**Command:**

```bash
sudo apt-get install -y trivy
```

<img width="940" src="https://github.com/user-attachments/assets/a918e6dc-2311-4ebc-b1a0-81c8b47b8a84" alt="Screenshot 16">

### Screenshot 17 – Verifying Trivy Installation

Checked the installed Trivy version to confirm that the installation was completed successfully.

**Command:**

```bash
trivy --version
```

<img width="940" src="https://github.com/user-attachments/assets/5d5259dd-d26f-4cd0-b89b-62fd9f551f06" alt="Screenshot 17">

### Screenshot 18 – Scanning Docker Image with Trivy

Executed Trivy to scan the Docker image and identify security vulnerabilities. Reviewed the detected issues and their severity levels.

**Command:**

```bash
sudo trivy image workshop_app:v1
```

<img width="940" src="https://github.com/user-attachments/assets/eeab17a5-cba1-4577-93c8-137046d041a5" alt="Screenshot 18">

### Screenshot 19 – Inspecting the Insecure Dockerfile

Opened and examined the intentionally insecure `Dockerfile-bad`. Identified security weaknesses such as an outdated base image, hardcoded credentials, unnecessary packages, insecure file permissions and the absence of a non-root user.

**Command:**

```bash
cat Dockerfile-bad
```

<img width="940" src="https://github.com/user-attachments/assets/e3af6695-b2a6-4451-b55c-363411d6a143" alt="Screenshot 19">

### Screenshot 20 – Building and Scanning the Insecure Docker Image

Built a Docker image using the intentionally insecure Dockerfile and assigned the tag `bad`. Listed the available images and used Trivy to check HIGH and CRITICAL vulnerabilities.

**Commands:**

```bash
sudo docker build -f Dockerfile-bad -t workshop-app:bad .

sudo docker images workshop-app

sudo TMPDIR=/opt/trivy-tmp trivy image -q --severity HIGH,CRITICAL workshop-app:bad | grep Total
```

<img width="940" src="https://github.com/user-attachments/assets/a1611f45-4133-4ef7-8da3-5895061e0ec9" alt="Screenshot 20">

### Screenshot 21 – Creating a Hardened Dockerfile

Opened the Dockerfile and replaced the insecure configuration with a hardened version. Used a smaller Java runtime image, created a non-root user, configured file ownership and added a health check.

**Command:**

```bash
nano Dockerfile
```

<img width="898" src="https://github.com/user-attachments/assets/ae5da9a5-e1bf-401a-93ec-a28eaad2fe0c" alt="Screenshot 21">

### Screenshot 22 – Reviewing Security Improvements

Reviewed the security scan results after making Dockerfile improvements. Observed the vulnerability information and configuration findings to understand the importance of using secure base images and running containers with non-root privileges.

<img width="940" src="https://github.com/user-attachments/assets/f148bde7-efaf-4937-bdf2-276a65a1d8dc" alt="Screenshot 22">


## 4. Key Learnings

- Understood the importance of security scanning in DevSecOps.
- Learned the purpose and working of OWASP Dependency-Check.
- Understood NVD, CVE and vulnerability reports.
- Learned how to configure an NVD API key for vulnerability database updates.
- Understood how to identify and update vulnerable Maven dependencies.
- Learned the installation and basic usage of Trivy.
- Understood Docker image scanning and vulnerability severity levels.
- Learned about insecure Dockerfile practices and container security.
- Understood the importance of using non-root users and secure base images.
- Learned how security scanning supports CI/CD pipelines.

## 5. Outcomes

- Gained practical knowledge of OWASP Dependency-Check and Trivy.
- Understood how to identify vulnerabilities in application dependencies.
- Learned how to review vulnerability reports and CVE details.
- Practised updating vulnerable dependencies in a Maven project.
- Gained knowledge of Docker image vulnerability scanning.
- Identified common security weaknesses in Dockerfiles.
- Understood basic Dockerfile hardening techniques.
- Learned how security scanning helps improve the security of applications and container images.

