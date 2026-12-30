# INTERNSHIP DAILY REPORT

**Student ID:** STU-00043

# Day 27 – AWS Lambda Fundamentals

## Objective

To understand the fundamentals of serverless computing and AWS Lambda. To learn how to create, configure and execute Lambda functions using Python. To perform practical operations, test functions using event JSON and understand execution roles and CloudWatch monitoring.

## Topics Covered

### 1. Serverless Computing

Serverless computing is a cloud computing model where we do not need to manage physical or virtual servers. The cloud provider manages the infrastructure, scaling and maintenance. Developers can focus on writing and executing application code. AWS Lambda is an example of serverless computing.

### 2. AWS Lambda

AWS Lambda is a serverless computing service provided by AWS. It allows us to run code without managing servers. We created Lambda functions through the AWS Management Console. In our practical, we created functions to perform mathematical operations such as addition, subtraction, multiplication and division.

### 3. Runtime

A runtime provides the environment required to execute the code in a Lambda function. AWS Lambda supports different programming languages. During our practical, we selected Python 3.15 as the runtime while creating the Lambda function. It provides the required environment to execute Python code.

### 4. Handler

A handler is the entry point of an AWS Lambda function. It receives the event and context as input parameters and executes the required code. In our practical, we used `lambda_handler(event, context)` to perform mathematical operations. The function reads input values and the operation from the event JSON.

### 5. Execution Role

An execution role is an IAM role that gives an AWS Lambda function permission to access other AWS services. It defines what actions the function is allowed to perform. AWS Lambda uses this role while executing the function. It helps provide the required permissions securely.

### 6. CloudWatch

Amazon CloudWatch is an AWS monitoring service used to monitor Lambda function execution. It collects logs and execution information. We learned how Lambda execution logs can be viewed through CloudWatch. These logs help us understand function execution and identify errors.

## 3. Practical Implementation

### Screenshot 1 – Opening AWS Lambda
Opened the AWS Management Console and searched for the Lambda service. Selected AWS Lambda to start working with serverless functions.

<img width="940" src="https://github.com/user-attachments/assets/f1f7f1c8-fe86-4923-899a-95dfdf78cdd3" />

### Screenshot 2 – AWS Lambda Dashboard
Opened the AWS Lambda dashboard and explored the option to create a new Lambda function. This service allows us to run code without managing servers.

<img width="940" src="https://github.com/user-attachments/assets/aa1fb973-1605-465f-9280-850a66f504f1" />

### Screenshot 3 – Creating a Lambda Function
Started creating a Lambda function from scratch. Entered the function name, selected the Python runtime and configured the basic settings.

<img width="940" src="https://github.com/user-attachments/assets/854568b4-b357-455e-a4d6-1b39ac6d85aa" />

### Screenshot 4 – Creating the Function
Reviewed the additional configuration settings and clicked the Create Function button to create the Lambda function.

<img width="940" src="https://github.com/user-attachments/assets/ebef89fd-79b8-4818-b696-a26189595236" />

### Screenshot 5 – Lambda Function Created
The Lambda function was successfully created. Opened the function page and accessed the Code and Test options.

<img width="940" src="https://github.com/user-attachments/assets/4ba2d9e2-704a-4199-a66e-1189a15d5d5a" />

### Screenshot 6 – Configuring the Test Event
Opened the Test tab and selected the option to create a new test event. Configured the event name and synchronous invocation type.

<img width="940" src="https://github.com/user-attachments/assets/62068396-c757-49ba-a0e9-3fbcee07bea2" />

### Screenshot 7 – Entering Event JSON
Entered the event JSON in the test configuration. This JSON provides input data to the Lambda function during execution.

<img width="940" src="https://github.com/user-attachments/assets/c691461e-faaa-4b4a-9713-7713090fc6bf" />

### Screenshot 8 – Creating Another Lambda Function
Started creating another Lambda function named `operations`. Selected Python 3.15 as the runtime for executing the function.

<img width="940" src="https://github.com/user-attachments/assets/c6ed19c2-cac1-4e1d-aff2-227ed4e940de" />

### Screenshot 9 – Configuring Function Settings
Reviewed the configuration options and clicked Create Function. This created the Lambda function for performing operations.

<img width="940" src="https://github.com/user-attachments/assets/6f30964c-0477-4a0f-9902-6f75ac0370e5" />

### Screenshot 10 – Writing Lambda Function Code
Added Python code using the `lambda_handler(event, context)` function. The code accepts two numbers and an operation as input.

<img width="940" src="https://github.com/user-attachments/assets/a0613c0a-2180-43bb-ac4f-202a84720356" />

### Screenshot 11 – Updating Function Code
Reviewed the Lambda function code and its configuration. The code was updated to perform the required mathematical operations.

<img width="940" src="https://github.com/user-attachments/assets/c88ed4c6-27c2-49ce-bb1e-5d63a32e5082" />

### Screenshot 12 – Testing the Operations Function
Opened the Test tab and configured a new test event for the `operations` function. Selected the event settings before testing.

<img width="940" src="https://github.com/user-attachments/assets/d96b69eb-cc29-4e55-a230-6c6b63422ea8" />

### Screenshot 13 – Entering Operation Test Data
Provided the required input values and operation details in the Event JSON. These values are passed to the Lambda function for processing.

<img width="940" src="https://github.com/user-attachments/assets/a4d1a7a5-5cbf-4ced-963a-b324f5264ce1" />

### Screenshot 14 – Saving Test Event Configuration
Saved the test event configuration for the Lambda function. This event can be used to provide input during function testing.

<img width="940" src="https://github.com/user-attachments/assets/e66f3b5a-12e3-4956-96d3-de50b36ce8e9" />

### Screenshot 15 – Executing the Lambda Function
Executed the Lambda function using the configured test event. The test response was displayed in the AWS Lambda console.

<img width="940" src="https://github.com/user-attachments/assets/ff8a0078-ad4c-4434-8077-2ef129c19a16" />

### Screenshot 16 – Checking Execution Results
Viewed the Lambda function execution result and response details. This helped verify the function's execution status.

<img width="940" src="https://github.com/user-attachments/assets/010a87b8-79a5-405c-8e3d-1ac9ed00f76f" />

### Screenshot 17 – Reviewing Function Output
Checked the output generated by the Lambda function after execution. The response and execution details were displayed in the console.

<img width="940" src="https://github.com/user-attachments/assets/aee72a57-81b4-4b54-94ce-2061419b067d" />

### Screenshot 18 – Checking Execution Logs
Viewed the execution logs to understand the function's runtime activity. These logs help monitor execution and identify errors.

<img width="940" src="https://github.com/user-attachments/assets/e0428ec5-846d-47dc-a33f-0f57fb64333d" />

### Screenshot 19 – Opening Function URL Settings
Opened the Configuration tab and selected Function URL. This option is used to configure an HTTP endpoint for the Lambda function.

<img width="940" src="https://github.com/user-attachments/assets/523b47ce-c00b-48a5-8a23-c48e91c3393c" />

### Screenshot 20 – Configuring Function URL
Configured the Function URL settings and reviewed the authentication options. Selected the required authentication setting for the endpoint.

<img width="940" src="https://github.com/user-attachments/assets/2616456e-2c95-4c4b-b04e-eabf86574d15" />

### Screenshot 21 – Function URL Created
The Function URL was successfully created and displayed in the configuration section. It provides an HTTP endpoint to invoke the Lambda function.

<img width="940" src="https://github.com/user-attachments/assets/b63187e5-da68-412d-97f5-2fd35d867255" />

## 4. Key Learnings

- Understood the concept of serverless computing.
- Learned the working of AWS Lambda.
- Understood the purpose of runtime, handler and execution roles.
- Learned how to write Python code for Lambda functions.
- Understood how CloudWatch monitors Lambda execution logs.
- Learned about Lambda Function URLs and their usage.

## 5. Outcomes

- Successfully created AWS Lambda functions using Python.
- Practised addition, subtraction, multiplication and division operations.
- Executed Lambda functions using test event JSON.
- Observed function responses and execution results.
- Learned to check execution logs for monitoring and troubleshooting.
- Configured a Function URL for a Lambda function.
