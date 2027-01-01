# INTERNSHIP DAILY REPORT

## DAY 28 – GITLEAKS: SECRET DETECTION
  
**Student ID:** STU-00043  

---

## 1. OBJECTIVE

The main objective of this session was to understand secret detection in software development and learn how to use GitLeaks to identify sensitive information exposed in source code and Git repositories.

The session focused on identifying hardcoded credentials, API keys, passwords and private keys, understanding the security risks associated with exposed secrets, and learning how to protect sensitive information using secure coding practices.

---

## 2. TOPICS COVERED

### 2.1 Introduction to Secret Detection

Secret detection is the process of identifying sensitive information that has been accidentally exposed in source code, configuration files or Git repositories.

Secrets include passwords, API keys, access tokens, database credentials and private keys.

Exposing these details can allow unauthorized users to access applications, services and cloud resources.

### 2.2 Introduction to GitLeaks

GitLeaks is an open-source security tool used to detect hardcoded secrets in Git repositories and directories.

It scans project files and Git history to identify sensitive information that may have been accidentally committed.

### 2.3 Features of GitLeaks

- Detects hardcoded passwords and credentials.
- Identifies exposed API keys and access tokens.
- Scans Git repositories and directories.
- Detects private keys.
- Displays details about detected secrets.
- Helps developers improve application security.

### 2.4 Types of Exposed Secrets

The following types of sensitive information can be detected:

1. **AWS Access Keys:** Used to identify an AWS account or IAM identity.
2. **AWS Secret Access Keys:** Used to authenticate AWS requests.
3. **API Tokens:** Used to access applications and external services.
4. **Database Passwords:** Used to connect to databases.
5. **Private Keys:** Used for secure authentication and communication.

### 2.5 Working of GitLeaks

GitLeaks works by scanning repositories and directories for patterns that match sensitive credentials.

The general process involves:

1. Scanning the selected project.
2. Identifying suspicious secrets.
3. Displaying the affected file names and line numbers.
4. Removing or replacing exposed credentials.
5. Performing another scan to verify the changes.

### 2.6 Secret Remediation

Secret remediation is the process of fixing security issues identified during secret detection.

The following practices help protect sensitive information:

- Remove hardcoded secrets from source code.
- Use environment variables to store sensitive values.
- Use a secrets manager for secure credential storage.
- Revoke or rotate exposed credentials.
- Avoid committing sensitive information to Git repositories.
- Perform regular security scans.

---

## 3. KEY LEARNINGS

- Understood the importance of secret detection in DevSecOps.
- Learned about GitLeaks and its working process.
- Learned how to install GitLeaks on an Ubuntu EC2 instance.
- Understood how to scan Git repositories for exposed credentials.
- Learned how to identify hardcoded API keys, passwords and private keys.
- Understood how to use verbose mode to view detailed scan results.
- Learned how to open and edit Java files using the Nano editor.
- Understood the importance of environment variables for protecting sensitive information.
- Learned about secure coding practices and credential protection.

---

## 4. OUTCOMES

- Successfully connected to the AWS EC2 Ubuntu instance.
- Cloned the hackathon application repository from GitHub.
- Downloaded and installed GitLeaks version 8.30.1.
- Successfully performed an initial secret scan.
- Identified five potential secret exposures in the project.
- Inspected the detected findings using verbose mode.
- Opened the `AccountTokenService.java` file for remediation.
- Understood the importance of removing hardcoded secrets and protecting sensitive credentials.

---

## 5. CONCLUSION

In this session, I learned about GitLeaks and its importance in detecting exposed secrets in software repositories. I successfully installed GitLeaks on an AWS EC2 instance and scanned the hackathon application repository.

The scan identified potential security issues, including hardcoded token keys, API credentials and private keys. I also learned how to inspect affected files and understand the process of replacing hardcoded secrets with securely managed values.

This practical session helped me understand the importance of secret detection, credential protection and secure coding practices in DevSecOps.
