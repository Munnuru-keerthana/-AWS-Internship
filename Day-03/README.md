<img width="1375" height="299" alt="Screenshot_13" src="https://github.com/user-attachments/assets/380dfa5d-37e0-4aa4-8761-436c6c35d6a3" />
<img width="1380" height="564" alt="Screenshot_12" src="https://github.com/user-attachments/assets/ced109e0-dad1-4bb9-90c0-3b69068e10a7" />
<img width="1380" height="581" alt="Screenshot_11" src="https://github.com/user-attachments/assets/2e37285b-154c-4b20-bcfc-18f036d67b6c" />
<img width="1380" height="507" alt="Screenshot_10" src="https://github.com/user-attachments/assets/d7b002b4-ddc3-4e8e-b683-e97925a2e247" />
<img width="1378" height="653" alt="Screenshot_09" src="https://github.com/user-attachments/assets/7723c177-c24d-46d1-baeb-67337e599119" />
<img width="1380" height="572" alt="Screenshot_08" src="https://github.com/user-attachments/assets/c7f4a317-4d01-49b6-ad76-3436e680f012" />
<img width="1379" height="610" alt="Screenshot_07" src="https://github.com/user-attachments/assets/53c2793e-76ff-4641-bff4-7a3f43d8bdf2" />
<img width="1380" height="485" alt="Screenshot_06" src="https://github.com/user-attachments/assets/cb5a51c5-b7f3-419e-9147-83bc10080ad1" />
<img width="1379" height="476" alt="Screenshot_05" src="https://github.com/user-attachments/assets/05230791-3ab3-4a93-b4e9-c564e23b6713" />
<img width="1253" height="618" alt="Screenshot_04" src="https://github.com/user-attachments/assets/088a32b7-6608-42d2-b4fc-e207f8f7e961" />
<img width="1253" height="616" alt="Screenshot_03" src="https://github.com/user-attachments/assets/59373f67-ac9a-412a-9e04-664b16441668" />
<img width="1380" height="682" alt="Screenshot_02" src="https://github.com/user-attachments/assets/f676b6c5-6373-4ae7-8515-91acf71d8ae7" />
<img width="1380" height="669" alt="Screenshot_01" src="https://github.com/user-attachments/assets/2d442f4c-3ce2-4069-b50a-cd7c3ab3d903" />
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
