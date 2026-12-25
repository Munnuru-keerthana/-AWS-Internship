# INTERNSHIP DAILY REPORT

# Day 18 – Jenkins Fundamentals and Architecture
 
**Student ID:** STU-00043  
---

## 1. OBJECTIVE

To learn about Jenkins and understand how it is used in DevOps.

The main objective was to understand how Jenkins helps automate the process of building, testing and deploying applications. I also learned about CI/CD and different Jenkins features.

---

## 2. TOPICS COVERED

### 1. Introduction to Jenkins

Jenkins is an open-source automation tool used in DevOps. It helps automate tasks like building, testing and deploying applications.

Instead of doing these tasks manually every time, Jenkins can perform them automatically. It also works with tools like GitHub, Maven, SonarQube and Docker.

### 2. Why Do We Need Automation?

Automation means making tasks happen automatically without doing everything manually.

In software development, developers make code changes regularly. Checking and building the application manually every time takes more time.

**Importance of Automation:**

- Reduces manual work.
- Saves time.
- Reduces human errors.
- Helps find bugs early.
- Improves software quality.
- Makes the development process faster.

### 3. Continuous Integration (CI)

Continuous Integration means regularly adding code changes to a shared repository like GitHub.

Whenever a developer pushes new code to GitHub, Jenkins can automatically take the updated code, build the application and run tests.

**Working of CI:**

1. Developers write or update the code.
2. They push the code to GitHub.
3. Jenkins detects the changes.
4. Jenkins takes the latest code.
5. The application is built.
6. Tests are performed automatically.
7. The results are shown to developers.

CI helps developers find errors early and fix them quickly.

### 4. Continuous Delivery and Continuous Deployment (CD)

CD means Continuous Delivery or Continuous Deployment. Both help automate the software release process.

**A. Continuous Delivery**

Continuous Delivery means keeping the application ready for release.

The application is built and tested automatically. But before releasing it to production, manual approval is generally required.

**B. Continuous Deployment**

Continuous Deployment means automatically releasing the application to production after all tests are successful.

**Difference Between Continuous Delivery and Continuous Deployment:**

| Continuous Delivery | Continuous Deployment |
|---|---|
| Application is kept ready for release. | Application is released automatically. |
| Manual approval is generally required. | No manual approval is needed for production release. |
| Release is controlled by a person. | Release happens automatically after successful tests. |

### 5. How Jenkins Works

Jenkins connects different tools and helps automate software development tasks.

The main components are:

**GitHub:** It is used to store and manage source code.

**Application Code:** It contains the features and functions developed by programmers.

**Jenkinsfile:** It is a file that contains instructions for running a Jenkins pipeline.

A Jenkinsfile tells Jenkins what tasks to perform, such as building, testing and deploying an application.

### 6. Jenkins Pipeline

A Jenkins pipeline is a series of steps that Jenkins follows to complete a task automatically.

It helps perform different software development activities in the correct order.

**Basic Pipeline Flow:**

1. Get the source code from GitHub.
2. Build the application.
3. Test the application.
4. Check code quality.
5. Create a Docker image.
6. Scan the Docker image.
7. Deploy the application.

If any important step fails, Jenkins can stop the pipeline until the problem is fixed.

<img width="2172" height="724" alt="image" src="https://github.com/user-attachments/assets/ee29660a-b6f0-4693-8d60-80217b2fd865" />


### 7. GitHub Webhooks and Jenkins

A webhook is a way for one application to send a notification to another application when something happens.

GitHub webhooks are used to notify Jenkins whenever a developer pushes new code to a GitHub repository.

**How Webhooks Work:**

1. A developer makes changes to the code.
2. The developer pushes the code to GitHub.
3. GitHub detects the changes.
4. GitHub sends a notification to Jenkins.
5. Jenkins receives the notification.
6. The Jenkins pipeline starts automatically.
7. Jenkins builds and tests the updated code.

Webhooks help start the Jenkins process automatically without manually running a build.

### 8. Jenkins Architecture

Jenkins uses Controller-Agent architecture. It was previously called Master-Slave architecture.

<img width="1752" height="897" alt="image" src="https://github.com/user-attachments/assets/88ed4161-22e1-4040-92fa-8fbfdbe2173f" />


It has two main components.

**A. Jenkins Controller**

The controller manages the Jenkins system and controls the work.

Its main responsibilities are:

- Manages jobs and pipelines.
- Receives build requests.
- Assigns tasks to agents.
- Monitors the pipeline.
- Stores build results and logs.

**B. Jenkins Agent**

Agents are machines that perform the tasks assigned by the controller.

They help with:

- Building applications.
- Running tests.
- Checking code quality.
- Creating Docker images.
- Deploying applications.

**Why Do We Need Multiple Agents?**

When many developers work on different projects, several tasks may need to run at the same time.

A single machine may not have enough resources to handle all the work.

Multiple agents help share the workload and complete tasks more efficiently.

### 9. Jenkins Plugins

Plugins are additional tools that add more features to Jenkins.

They help Jenkins connect with other tools used in software development.

**Common Jenkins Plugins:**

| Plugin | Purpose |
|---|---|
| Git Plugin | Connects Jenkins with Git repositories. |
| GitHub Plugin | Connects Jenkins with GitHub. |
| Pipeline Plugin | Helps create and run pipelines. |
| Maven Integration Plugin | Helps build Maven projects. |
| SonarQube Scanner Plugin | Checks code quality. |
| Docker Pipeline Plugin | Helps perform Docker operations. |

### 10. Advantages of Jenkins

- Jenkins is free and open-source.
- It reduces manual work.
- It saves time.
- It helps find errors early.
- It automates building, testing and deployment.
- It supports CI/CD.
- It works with different DevOps tools.
- It supports multiple agents.
- Plugins help add more features.
- It improves software quality.

---

## 3. KEY LEARNINGS

- Learned what Jenkins is and why it is used.
- Understood the importance of automation in DevOps.
- Learned about Continuous Integration and Continuous Delivery or Deployment.
- Understood Jenkins pipelines and Jenkinsfiles.
- Learned how GitHub webhooks work with Jenkins.
- Understood Jenkins Controller and Agent architecture.
- Learned why multiple agents are needed.
- Understood Jenkins plugins and their uses.
- Learned how Jenkins helps automate software development.

---

## 4. FINAL OUTCOME

In this session, I learned about Jenkins and its importance in DevOps. I understood how Jenkins helps automate application building, testing and deployment.

I also learned about CI/CD, Jenkins pipelines, GitHub webhooks, Controller-Agent architecture and plugins.

Overall, this session helped me understand how Jenkins reduces manual work, saves time and makes software development easier and faster.
