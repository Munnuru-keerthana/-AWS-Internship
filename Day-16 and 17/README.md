# Day 16 & Day 17 – AWS IAM User Management, AWS CLI and Amazon S3 Permissions

**Student ID:** STU-00043

## 1. OBJECTIVE

The main objective of these two days was to understand how AWS manages users, access and permissions. We learned about IAM users, roles, trust policies and AWS STS. We also worked with AWS CLI and practised creating an S3 bucket, checking its permissions and uploading a file.

## 2. TOPICS COVERED

### 1. Introduction to AWS IAM

AWS IAM stands for Identity and Access Management. It helps us manage users and control who can access AWS services. Using IAM, we can decide what actions a user is allowed to perform.

### 2. IAM Users and Permissions

An IAM user is created for a person or application that needs to access AWS. We can assign permissions to each user based on their work. This helps prevent users from accessing services they do not need.

### 3. IAM Roles

An IAM role provides temporary permissions to a user or service. An authorized user or service can assume a role and use its permissions for a limited time.

### 4. Trust Policies

A trust policy tells AWS who is allowed to assume a particular IAM role. It defines which users or services can use that role.

### 5. Permission Policies

Permission policies define what actions a user or role can perform. They can allow or deny actions such as reading, uploading or deleting files in an S3 bucket.

### 6. AWS Security Token Service (STS)

AWS STS generates temporary security credentials. When a user successfully assumes a role, STS provides temporary credentials, including an access key, secret access key and session token. These credentials expire after a specific time.

### 7. sts:AssumeRole

The `sts:AssumeRole` action allows an authorized user or service to request temporary access to an IAM role. The user must have the required permission, and the role must trust that user.

### 8. Same-Account Role Assumption

Same-account role assumption means a user can assume a role within the same AWS account. The user's permissions and the role's trust policy work together to allow access.

### 9. AWS CLI

AWS CLI stands for AWS Command Line Interface. It allows us to work with AWS services using commands in a terminal instead of performing every operation through the AWS Console.

### 10. Amazon S3 Buckets and Objects

Amazon S3 is a storage service provided by AWS. It stores data in the form of objects inside buckets. We can upload, download and manage files using the AWS Console or AWS CLI.

### 11. S3 Object Ownership and Public Access Settings

S3 ownership settings help manage who owns the objects stored in a bucket. Public access settings help control whether people outside the AWS account can access the bucket or its objects.

### 12. Access Control Lists (ACLs)

ACL stands for Access Control List. It is used to provide permissions to AWS accounts or predefined groups. For example, a public-read ACL allows everyone to read the permitted bucket or object when public access is enabled.

## 3. PRACTICAL IMPLEMENTATION

### Screenshot 1 – AWS CLI Installation

First, we explored the AWS CLI installation page and learned how to install AWS CLI on a Windows system.

<img width="960" alt="AWS CLI Installation" src="https://github.com/user-attachments/assets/55fbbc56-fcb3-4eb9-9042-d0bcb007a11d" />

### Screenshot 2 – Opening IAM Users

We opened the AWS Management Console, searched for IAM and selected the Users section. Then we clicked Create user to start creating a new IAM user.

<img width="960" alt="Opening IAM Users" src="https://github.com/user-attachments/assets/6b0000a5-f820-44f4-a80e-e0d07b30fa04" />

### Screenshot 3 – Entering the IAM Username

We entered `DEV` as the username. This name is used to identify the IAM user in our AWS account.

<img width="960" alt="Entering IAM Username" src="https://github.com/user-attachments/assets/1ed454b5-28de-4cb5-a64e-5fa89c044a97" />

### Screenshot 4 – Selecting IAM Permissions

In this step, we selected **Attach policies directly** and chose the required permission policy for the user.

<img width="960" alt="Selecting IAM Permissions" src="https://github.com/user-attachments/assets/a26f9079-9e4a-4191-a9d3-95f64344aeb8" />

### Screenshot 5 – Reviewing and Creating the IAM User

Before creating the user, we checked the entered username and selected permissions. After reviewing the details, we clicked Create user.

<img width="960" alt="Reviewing IAM User Details" src="https://github.com/user-attachments/assets/a1123c6f-c458-454b-b597-66e889fd5178" />

### Screenshot 6 – Verifying IAM User Creation

The AWS Console displayed a success message, and the newly created IAM user was visible in the Users list. This confirmed that the user was created successfully.

<img width="960" alt="Successful IAM User Creation" src="https://github.com/user-attachments/assets/5e9537ac-82a9-4b21-bdfd-ddfdcf1a1f16" />

### Screenshot 7 – Creating an IAM Access Key

Next, we opened the Security credentials section of the IAM user and started the process of creating an access key for AWS CLI.

<img width="960" alt="Creating IAM Access Key" src="https://github.com/user-attachments/assets/37dd2334-66e3-4c94-8a53-9d670a126a13" />

### Screenshot 8 – Selecting the Access Key Use Case

We selected the appropriate use case for using the access key through the AWS Command Line Interface.

<img width="779" alt="Selecting Access Key Use Case" src="https://github.com/user-attachments/assets/a5303a85-0353-4cef-a085-cda86de518af" />

### Screenshot 9 – Adding an Access Key Description

We entered a description for the access key so that we could identify its purpose later.

<img width="960" alt="Adding Access Key Description" src="https://github.com/user-attachments/assets/0fc3630c-ea90-43a5-b176-2f4517908730" />

### Screenshot 10 – Generating the Access Key

After completing the steps, AWS generated the access key credentials. We learned that the secret access key is displayed only once, so it must be saved securely.

<img width="960" alt="Access Key Generation" src="https://github.com/user-attachments/assets/e00ea7a9-4967-4681-826d-eae9cd77b3a9" />

### Screenshot 11 – Viewing the Amazon S3 Bucket Dashboard

We opened the Amazon S3 service in the AWS Management Console and viewed the available buckets. We also located the Create bucket option to start creating a new S3 bucket.

<img width="960" alt="Amazon S3 Bucket Dashboard" src="https://github.com/user-attachments/assets/bb530f26-9ecf-4471-b851-fe7f0a882db1" />

### Screenshot 12 – Configuring AWS CLI and Verifying IAM Identity

We opened Git Bash and used the following command to configure AWS CLI.

```bash
aws configure
```

The configuration process asked for the access key, secret access key, default region and output format.

After configuration, we used the following command to verify the identity connected to AWS CLI.

```bash
aws sts get-caller-identity
```

It displayed the account ID and ARN of the active IAM identity.

<img width="470" alt="AWS CLI Configuration and Identity Verification" src="https://github.com/user-attachments/assets/7b85e402-b745-41ff-8bff-8ae9823bc771" />

### Screenshot 13 – Configuring a New S3 Bucket

We selected Create bucket in the Amazon S3 console. The bucket creation page was opened, and we reviewed the bucket type, namespace and bucket name settings before creating the bucket.

<img width="960" alt="S3 Bucket Creation Settings" src="https://github.com/user-attachments/assets/ad8ed8b6-81dd-42b4-915d-4a6daea9cf55" />

### Screenshot 14 – Creating an S3 Bucket Using AWS CLI

We created an S3 bucket using the following command. We specified the Sydney region, `ap-southeast-2`.

```bash
aws s3api create-bucket --bucket s3-demo-bucket-26-12 --region ap-southeast-2 --create-bucket-configuration LocationConstraint=ap-southeast-2
```

The command returned the bucket location and ARN, confirming that the bucket was created.

<img width="444" alt="Creating S3 Bucket Using AWS CLI" src="https://github.com/user-attachments/assets/82c6861d-b633-4c47-ace2-63f0f69a2d4b" />

### Screenshot 15 – Listing S3 Buckets and Checking Bucket Settings

We used the following command to list the S3 buckets available in our AWS account.

```bash
aws s3 ls
```

We also explored the bucket ownership settings using AWS CLI.

<img width="454" alt="Listing S3 Buckets" src="https://github.com/user-attachments/assets/07561be1-06fb-4653-8289-b74bf412bc68" />

### Screenshot 16 – Checking S3 Object Ownership

We checked the ownership settings of our S3 bucket using the following command.

```bash
aws s3api get-bucket-ownership-controls --bucket s3-demo-bucket-26-12
```

This helped us understand how S3 manages ownership of uploaded objects.

<img width="960" alt="Checking S3 Object Ownership" src="https://github.com/user-attachments/assets/87e8d814-207f-4e60-b315-2a313869d65f" />

### Screenshot 17 – Checking the S3 Public Access Block

We checked the public access block settings of our bucket using the following command.

```bash
aws s3api get-public-access-block --bucket s3-demo-bucket-26-12
```

This helped us understand the settings used to control public access to an S3 bucket.

<img width="396" alt="Checking S3 Public Access Block" src="https://github.com/user-attachments/assets/85e523a8-ded2-46e0-bc62-208367536f43" />

### Screenshot 18 – Reviewing S3 Bucket Permissions

We opened the Permissions tab of the S3 bucket and reviewed its public access settings in the AWS Management Console.

<img width="961" alt="Reviewing S3 Bucket Permissions" src="https://github.com/user-attachments/assets/8a01a8ce-c938-4b91-aa1c-23fcbfdf19c8" />

### Screenshot 19 – Checking the Bucket ACL

We used the following command to check the permissions assigned to our S3 bucket.

```bash
aws s3api get-bucket-acl --bucket s3-demo-bucket-26-12
```

The output showed that the bucket owner had FULL_CONTROL permission.

<img width="535" alt="Checking Bucket ACL" src="https://github.com/user-attachments/assets/066e8056-8a33-4456-a7ac-48fd80d15502" />

### Screenshot 20 – Updating the Bucket ACL

We used the following command to give public-read permission to the training bucket.

```bash
aws s3api put-bucket-acl --bucket s3-demo-bucket-26-12 --acl public-read
```

After that, we checked the permissions again.

```bash
aws s3api get-bucket-acl --bucket s3-demo-bucket-26-12
```

The output showed READ permission for the AllUsers group.

<img width="442" alt="Updating Bucket ACL" src="https://github.com/user-attachments/assets/1a601617-9334-40b8-9bfd-be7cffac8ef7" />

### Screenshot 21 – Preparing the HTML File for S3 Upload

We opened Git Bash in the `git-demo` folder and used the `ls` command to check the available files. We prepared `s1.html` as the sample file for uploading to S3.

<img width="960" alt="Preparing HTML File" src="https://github.com/user-attachments/assets/c5e6a21e-a176-40f0-bcfc-4ee94803c47b" />

### Screenshot 22 – Uploading the HTML File to S3

We uploaded the `s1.html` file from our local folder to the S3 bucket using the following command.

```bash
aws s3 cp s1.html s3://s3-demo-bucket-26-12/
```

The command successfully copied the file to our bucket.

<img width="555" alt="Uploading HTML File to S3" src="https://github.com/user-attachments/assets/568d3ac4-ba12-46f4-a8bb-28f2528b8f35" />

### Screenshot 23 – Checking and Updating the S3 Object ACL

Finally, we checked the permissions of the uploaded `s1.html` file.

```bash
aws s3api get-object-acl --bucket s3-demo-bucket-26-12 --key s1.html
```

Then we applied public-read permission to the object.

```bash
aws s3api put-object-acl --bucket s3-demo-bucket-26-12 --key s1.html --acl public-read
```

We checked the ACL again to verify the changes.

```bash
aws s3api get-object-acl --bucket s3-demo-bucket-26-12 --key s1.html
```

The output showed the READ permission granted to the AllUsers group.

<img width="960" alt="Checking and Updating Object ACL" src="https://github.com/user-attachments/assets/eec77ed6-7afc-4ddf-8e7a-7b12faab6d28" />

## 4. KEY LEARNINGS

- Learned how IAM helps manage users and permissions in AWS.
- Understood the difference between IAM users and IAM roles.
- Learned how trust policies and permission policies work.
- Understood how AWS STS provides temporary credentials.
- Practised configuring AWS CLI and checking the active AWS identity.
- Learned how to create and manage S3 buckets.
- Practised checking bucket permissions and uploading files to S3.
- Understood how bucket ACLs and object ACLs work.

## 5. FINAL OUTCOME

During these two days, I learned how AWS IAM manages access and how AWS STS provides temporary credentials. I also gained practical experience with AWS CLI and Amazon S3.

I successfully created an IAM user, configured AWS CLI, verified my AWS identity, created an S3 bucket, checked its permissions and uploaded an HTML file. This practical helped me understand how AWS access management and storage permissions work.
