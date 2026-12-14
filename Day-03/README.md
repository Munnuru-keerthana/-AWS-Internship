# INTERNSHIP DAILY REPORT

## DAY 3 – Amazon S3 (Buckets and Objects)

### STU-00043

## 1. Objective

To understand Amazon Simple Storage Service (Amazon S3), its object-level storage model, bucket types, bucket naming namespaces, access control concepts and the practical process of creating buckets and uploading objects through the AWS Management Console.

## 2. Topics Covered

### Amazon S3 (Simple Storage Service)

Amazon S3 is an AWS storage service used to store and retrieve data from anywhere through the internet. It is designed for scalable, durable and secure storage.

### Object-Level Storage

S3 stores data as objects rather than as files inside a traditional disk-based file system. An object consists of the data, a key (the object's name), and metadata. Objects are stored inside buckets.

### Purpose of S3

S3 can be used to store documents, images, videos, application files, backups, logs and other data. It is useful when applications need scalable storage and convenient access to stored data.

### Buckets and Objects

A bucket is a container in which objects are stored. An object is an individual item of data uploaded to a bucket. A bucket must be created before objects can be uploaded to it.

### Global Namespace and Account-Regional Namespace

Bucket names in the global namespace must be unique across the relevant AWS partition. The account-regional namespace scopes bucket-name uniqueness to an AWS account and Region. The practical session included creating buckets using the naming options shown in the console.

### Write Once, Read Many (WORM)

WORM is a data-protection approach in which stored data can be written and then read, but cannot be changed or deleted during the protected retention period. In Amazon S3, this type of protection is provided through S3 Object Lock when it is configured.

### Access Control Lists (ACLs)

ACLs are a way to grant access permissions to buckets and objects. During bucket creation, the console also showed the Object Ownership setting. With Bucket owner enforced, ACLs are disabled and access is managed using policies and other supported access controls.

## 3. Practical Screenshots

The following screenshots are taken from the practical work document provided for Day 3. They show the S3 service page, bucket creation settings, bucket creation, file upload and object details.

### Screenshot 1 – AWS Management Console and Searching for Amazon S3 Service

<img width="600" alt="Screenshot 1" src="PASTE_IMAGE_URL_1_HERE" />

### Screenshot 2 – Amazon S3 Dashboard and Create Bucket Option

<img width="600" alt="Screenshot 2" src="PASTE_IMAGE_URL_2_HERE" />

### Screenshot 3 – Bucket Type Selection, Namespace Configuration and Bucket Name Entry

<img width="600" alt="Screenshot 3" src="PASTE_IMAGE_URL_3_HERE" />

### Screenshot 4 – Object Ownership Configuration and Block Public Access Settings

<img width="600" alt="Screenshot 4" src="PASTE_IMAGE_URL_4_HERE" />

### Screenshot 5 – Default Encryption, Server-Side Encryption and Storage Class Configuration

<img width="600" alt="Screenshot 5" src="PASTE_IMAGE_URL_5_HERE" />

### Screenshot 6 – Successful Creation of the First S3 Bucket

<img width="600" alt="Screenshot 6" src="PASTE_IMAGE_URL_6_HERE" />

### Screenshot 7 – Creating the Second S3 Bucket Using Account Regional Namespace

<img width="600" alt="Screenshot 7" src="PASTE_IMAGE_URL_7_HERE" />

### Screenshot 8 – Successful Creation of the Second S3 Bucket with a Custom Name

<img width="600" alt="Screenshot 8" src="PASTE_IMAGE_URL_8_HERE" />

### Screenshot 9 – Opening the S3 Bucket and Selecting the Upload Option to Add an Object

<img width="600" alt="Screenshot 9" src="PASTE_IMAGE_URL_9_HERE" />

### Screenshot 10 – Selecting a File from the Computer and Configuring the Upload Destination

<img width="600" alt="Screenshot 10" src="PASTE_IMAGE_URL_10_HERE" />

### Screenshot 11 – Successful File Upload and Upload Status Confirmation

<img width="600" alt="Screenshot 11" src="PASTE_IMAGE_URL_11_HERE" />

### Screenshot 12 – Viewing the Uploaded S3 Object and Checking Its Properties and Details

<img width="600" alt="Screenshot 12" src="PASTE_IMAGE_URL_12_HERE" />

### Screenshot 13 – Accessing the Uploaded Object's URL Through a Web Browser

<img width="600" alt="Screenshot 13" src="PASTE_IMAGE_URL_13_HERE" />

## 4. Key Learnings

- Understood that Amazon S3 is an object-level storage service used to store and retrieve data.
- Learned the difference between an S3 bucket and an object, and the purpose of buckets.
- Understood the General purpose and Directory bucket types and the two bucket namespace options.
- Learned the purpose of ACLs, Object Ownership and Block Public Access settings.
- Practised creating S3 buckets, uploading an object and viewing its properties in the AWS Console.

## 5. Outcome

Successfully explored Amazon S3 and its main storage concepts. Created S3 buckets through the AWS Management Console, reviewed important security and configuration settings, uploaded a file as an object and viewed the uploaded object's details.
