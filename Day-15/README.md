# INTERNSHIP DAILY REPORT

## Day 15 – AWS Identity and Access Management (IAM)

**Student ID:** STU-00043
---

## 1. OBJECTIVE

To understand AWS Identity and Access Management (IAM) and learn how it controls access to AWS resources. The session focused on managing identities and permissions securely. It covered IAM users, groups, roles, policies, authentication, authorization, Multi-Factor Authentication (MFA) and the Principle of Least Privilege.

The practical work involved creating an IAM user, selecting a permission policy and verifying the user's access settings.

---

## 2. TOPICS COVERED

### 1. Introduction to AWS IAM

AWS Identity and Access Management (IAM) is an AWS service used to manage identities and control access to AWS resources.

- It helps administrators decide who can access AWS services.
- IAM manages users, groups, roles and permission policies.
- It provides centralized access management.
- It helps protect AWS resources from unauthorized access.
- It allows administrators to assign permissions based on user requirements.

### 2. Why IAM is Required

IAM is required to control access to AWS services and protect cloud resources from unauthorized use.

- It helps administrators create and manage individual users.
- It provides permission management for different users.
- It supports authentication and authorization.
- It prevents unnecessary access to AWS resources.
- It improves account security and reduces security risks.

### 3. IAM Users

An IAM user represents an individual person or application that needs access to AWS resources.

- Each IAM user has a unique username.
- Users can receive permissions according to their responsibilities.
- IAM users can access the AWS Management Console.
- They can also use programmatic access when required.
- Permissions should be limited to the tasks they need to perform.

### 4. IAM Groups

An IAM group is a collection of IAM users who need similar permissions.

- Administrators can add multiple users to a group.
- Permissions can be assigned to the entire group.
- All group members receive the permissions assigned to that group.
- It reduces the need to assign permissions individually.
- Groups make access management easier in large organizations.

### 5. IAM Roles

An IAM role is an identity that provides a set of permissions to trusted users, applications or AWS services.

- Roles provide temporary security credentials.
- They do not require sharing permanent access keys.
- AWS services can use roles to access other services.
- For example, an EC2 instance can use an IAM role to access an S3 bucket.
- Roles improve security by providing controlled access.

### 6. IAM Policies

IAM policies are permission documents that define which actions are allowed or denied on AWS resources.

- IAM policies are generally written in JSON format.
- They define permissions for users, groups and roles.
- Policies contain statements describing access permissions.
- They specify allowed or denied actions.
- They help administrators control access to AWS resources.

### 7. Types of IAM Policies

AWS IAM provides different types of policies to manage permissions.

**a. AWS Managed Policies:** Created and maintained by AWS.

**b. Customer Managed Policies:** Created and managed by users according to organizational requirements.

**c. Inline Policies:** Directly attached to a specific IAM user, group or role.

These policy types help administrators organize and manage permissions effectively.

### 8. Authentication and Authorization

Authentication and authorization are important concepts in AWS security.

**Authentication:**
- Verifies the identity of a user.
- Checks login credentials.
- Confirms whether the user is genuine.
- Example: Signing in using a username and password.

**Authorization:**
- Determines what an authenticated user can access.
- Controls which actions are allowed.
- Defines permissions for AWS resources.
- Example: Allowing a user to view S3 objects but not delete them.

### 9. IAM Policy Structure

IAM policies are written in JSON format and contain different elements.

- **Version:** Specifies the policy language version.
- **Statement:** Contains the permission rules.
- **Effect:** Defines whether an action is Allow or Deny.
- **Action:** Specifies the AWS operations permitted or denied.
- **Resource:** Identifies the AWS resources covered by the policy.
- **Condition:** Specifies additional conditions for applying permissions.

### 10. Principle of Least Privilege

The Principle of Least Privilege means providing users with only the permissions required to complete their tasks.

- Users should receive minimum necessary permissions.
- Unnecessary administrative access should be avoided.
- It reduces accidental changes to resources.
- It limits the impact of compromised accounts.
- Permissions should be reviewed regularly.

### 11. Multi-Factor Authentication (MFA)

Multi-Factor Authentication adds an additional verification step during login.

- It provides an extra layer of account protection.
- Users must provide a second verification factor.
- This can include a code from an authenticator application.
- It protects accounts even if passwords are compromised.
- MFA is especially important for privileged accounts and the root user.

### 12. Root User and IAM User

AWS provides a root user and IAM users for account access.

**Root User:**
- Created when an AWS account is registered.
- Has full access to the AWS account.
- Should be protected carefully.
- Should not be used for everyday activities.

**IAM User:**
- Created by an administrator.
- Receives permissions through policies.
- Used for regular AWS activities.
- Access can be controlled according to responsibilities.

### 13. Advantages and Applications of IAM

IAM provides secure and centralized access management for AWS resources.

- Helps manage users, groups and roles.
- Provides fine-grained permission management.
- Supports Multi-Factor Authentication.
- Controls access to services such as EC2 and S3.
- Helps secure applications and cloud environments.

---

## 3. PRACTICAL IMPLEMENTATION

### Screenshot 1 – Opening IAM Users and Starting User Creation

The AWS Management Console was opened and the IAM service was selected. From the IAM navigation panel, the IAM Users section was opened. The Create User option was selected to begin the process of adding a new IAM user.

<p align="center">
  <img src="https://github.com/user-attachments/assets/321fa475-8a01-430c-8371-de8ffd3e3359" width="720" alt="Opening IAM Users">
</p>

### Screenshot 2 – Entering the IAM Username

In the Specify User Details step, the username `test` was entered in the username field. This name identifies the IAM user within the AWS account. After entering the username, the Next button was selected to continue to the permission settings.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c43e88c4-7e86-4cd4-bdff-40a5470f9279" width="720" alt="Entering IAM Username">
</p>

### Screenshot 3 – Selecting the Permission Option

In the Set Permissions step, the Attach Policies Directly option was selected. This option allows a managed IAM policy to be attached directly to the new user. The available policies were reviewed before proceeding to the next step.

<p align="center">
  <img src="https://github.com/user-attachments/assets/487ca269-c48a-48ec-b0d7-ff02384c004c" width="720" alt="Selecting IAM Permissions">
</p>

### Screenshot 4 – Reviewing the User Details

The Review and Create page was used to check the user details before completing the process. The username and selected settings were reviewed to make sure the information was correct. The Create User button was then selected to submit the user creation request.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8b7b77fd-d437-4816-a9cf-b79c847f9a06" width="720" alt="Reviewing IAM User Details">
</p>

### Screenshot 5 – Verifying Successful User Creation

The AWS IAM console displayed a successful user creation message. The newly created user named `test` was also visible in the IAM Users list. This confirmed that the user creation process had been completed successfully.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a2b297fa-1f0b-4017-8444-3793b5281369" width="720" alt="Successful IAM User Creation">
</p>

### Screenshot 6 – Checking the Attached IAM Policy

The newly created user's details page was opened and the Permissions tab was checked. The permissions list showed the AWS managed policy `AmazonS3ReadOnlyAccess` attached directly to the user. This policy provides read-only permissions for Amazon S3, allowing the user to view permitted S3 resources without granting full administrative access.

<p align="center">
  <img src="https://github.com/user-attachments/assets/43e1b032-103d-460c-a1e8-4d51fe0230c3" width="720" alt="Checking Attached IAM Policy">
</p>

---

## 4. KEY LEARNINGS

1. Understood the purpose of AWS IAM and how it controls access to AWS resources.
2. Learned the functions of IAM users, groups, roles and permission policies.
3. Understood the difference between authentication and authorization and the importance of least privilege.
4. Learned how MFA adds an extra layer of protection to AWS account sign-in.
5. Practised creating an IAM user and verifying the directly attached AmazonS3ReadOnlyAccess policy.

---

## 5. FINAL OUTCOME

Successfully created an IAM user named `test` in the AWS Management Console. The user creation process was completed and verified in the IAM Users list.

The Permissions tab was then checked, and the AWS managed policy `AmazonS3ReadOnlyAccess` was confirmed as directly attached to the user.

Through this practical, the process of creating an IAM user, selecting a permission policy and checking the assigned access was understood.
