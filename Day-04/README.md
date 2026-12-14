<div align="center">

# INTERNSHIP DAILY REPORT

## DAY 4 – AWS VPC AND NETWORKING FUNDAMENTALS

**Student ID: STU-00043**

---

</div>

## 1. OBJECTIVE

To understand Amazon Virtual Private Cloud (VPC) and learn how to create and configure a virtual network in AWS. The practical focuses on VPC creation, IPv4 addressing, CIDR blocks, Internet Gateways, public and private subnets, route tables and EC2 network connectivity.

---

## 2. TOPICS COVERED

### 2.1 Networking Fundamentals

A computer network is a group of connected devices that communicate and share information. These devices include computers, mobile phones, servers and other network equipment.

Devices use IP addresses to identify source and destination locations when exchanging data.

### 2.2 IP Addressing

An IP address is a numerical address assigned to a device or network interface. It helps devices communicate across networks.

**IPv4:**
- IPv4 uses 32 bits.
- It is represented using four decimal numbers separated by dots.
- Each number ranges from 0 to 255.
- Example: `192.168.1.10`

**IPv6:**
- IPv6 uses 128 bits.
- It is represented using hexadecimal groups separated by colons.
- Example: `2001:db8::10`
- It provides a much larger address space than IPv4.

#### Difference Between IPv4 and IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address Size | 32 bits | 128 bits |
| Format | Decimal | Hexadecimal |
| Separator | Dot (.) | Colon (:) |
| Example | 192.168.1.10 | 2001:db8::10 |
| Address Capacity | Smaller | Extremely large |

### 2.3 CIDR (Classless Inter-Domain Routing)

CIDR is a method of representing IP address ranges using an IP address followed by a prefix length.

**Example: `10.0.0.0/24`**

- `10.0.0.0` represents the network address.
- `/24` represents the number of network bits.
- A `/24` network contains 256 total IPv4 addresses.
- A `/26` network contains 64 total IPv4 addresses.

| CIDR Block | Total IPv4 Addresses |
|---|---:|
| 10.0.0.0/24 | 256 |
| 10.0.0.0/26 | 64 |

### 2.4 Amazon VPC

Amazon Virtual Private Cloud (VPC) is a logically isolated virtual network in AWS. It allows users to control IP address ranges, subnets, routing and network connectivity.

A VPC provides a private network environment where AWS resources such as EC2 instances can be launched.

### 2.5 Main VPC Components

| Component | Description |
|---|---|
| VPC | Main isolated virtual network in AWS. |
| Subnet | A smaller network segment inside a VPC. |
| Internet Gateway | Connects a VPC to the internet when properly configured. |
| Route Table | Contains rules that determine where network traffic is directed. |
| EC2 Instance | A virtual server launched inside a subnet. |
| Security Group | Acts as a virtual firewall for controlling traffic. |

### 2.6 Public and Private Subnets

**Public Subnet:** A subnet whose associated route table contains a route to an Internet Gateway. Resources also need suitable public IP addressing and security rules for direct internet communication.

**Private Subnet:** A subnet that does not have a direct route to an Internet Gateway. It is generally used for resources that should not have direct internet access.

### 2.7 Internet Gateway

An Internet Gateway (IGW) is a VPC component that enables communication between resources in a VPC and the internet when routing, public IP addressing and security settings are configured correctly.

### 2.8 Route Tables

A route table contains network routing rules called routes. Each route determines where network traffic should be sent based on its destination IP address.

Two route tables are used in this practical:

- Public Route Table – `my-public-rt`
- Private Route Table – `my-private-rt`

The public route table contains a default route to the Internet Gateway, while the private route table retains only the local VPC route.

---

## 3. PRACTICAL SCREENSHOTS

### 3.1 VPC Creation

**VPC Configuration**

| Configuration | Details |
|---|---|
| VPC Name | my-vpc-01 |
| Region | Asia Pacific (Sydney) |
| IPv4 CIDR Block | 10.0.0.0/24 |
| Tenancy | Default |

**Screenshot 1 – Opening the Amazon VPC Service in AWS Console**

<img width="700" alt="Screenshot-01" src="https://github.com/user-attachments/assets/82d07bc8-69a1-4fda-a694-f428b9102018" />

**Screenshot 2 – Amazon VPC Dashboard**

<img width="700" alt="Screenshot-02" src="https://github.com/user-attachments/assets/74cf1df3-23ee-4828-9cbc-1882af0759a8" />

**Screenshot 3 – Configuring VPC Creation Settings and IPv4 CIDR Block**

<img width="700" alt="Screenshot-03" src="https://github.com/user-attachments/assets/316828f5-0651-4591-9c18-ce20da012ac0" />

**Screenshot 4 – Successful Creation of the VPC**

<img width="700" alt="Screenshot-04" src="https://github.com/user-attachments/assets/f5d66296-00c8-4f49-a1dd-efe5695a0a40" />

---

### 3.2 Internet Gateway Configuration

**Screenshot 5 – Opening the Internet Gateways Section**

<img width="700" alt="Screenshot-05" src="https://github.com/user-attachments/assets/4e307c0a-6a17-49c5-8ad7-0dd459dcfa48" />

**Screenshot 6 – Creating an Internet Gateway**

<img width="700" alt="Screenshot-06" src="https://github.com/user-attachments/assets/6ce5f2e2-d5af-4146-8398-c632d87afdb0" />

**Screenshot 7 – Attaching the Internet Gateway to the VPC**

<img width="700" alt="Screenshot-07" src="https://github.com/user-attachments/assets/467e2258-b05f-40b7-92c5-fba25d25d096" />

**Screenshot 8 – Verifying the Internet Gateway Attachment**

<img width="700" alt="Screenshot-08" src="https://github.com/user-attachments/assets/533deb20-4bdb-4762-b36c-79c7475b1e6c" />

---

### 3.3 Subnet Configuration

The VPC network was divided into four subnets.

| Subnet Name | CIDR Block | Type |
|---|---|---|
| public-subnet-1 | 10.0.0.0/26 | Public |
| public-subnet-2 | 10.0.0.64/26 | Public |
| private-subnet-1 | 10.0.0.128/26 | Private |
| private-subnet-2 | 10.0.0.192/26 | Private |

**Screenshot 9 – Opening the Subnets Section**

<img width="700" alt="Screenshot-09" src="https://github.com/user-attachments/assets/6f98bfb8-4036-449f-a1bf-85297f296487" />

**Screenshot 10 – Configuring Public Subnet 1**

<img width="700" alt="Screenshot-10" src="https://github.com/user-attachments/assets/776f3b37-69d0-4e27-afdc-927d17fa96c5" />

**Screenshot 11 – Configuring Public Subnet 2**

<img width="700" alt="Screenshot-11" src="https://github.com/user-attachments/assets/178b5d91-d16e-426b-8496-09baddc67e44" />

**Screenshot 12 – Configuring Private Subnet 1**

<img width="700" alt="Screenshot-12" src="https://github.com/user-attachments/assets/1f1b78a6-9938-4312-aace-58d00f24cae0" />

**Screenshot 13 – Configuring Private Subnet 2**

<img width="700" alt="Screenshot-13" src="https://github.com/user-attachments/assets/fd31d966-fb01-44a3-99ba-636999f6aacc" />

**Screenshot 14 – Verifying All Four Created Subnets**

<img width="700" alt="Screenshot-14" src="https://github.com/user-attachments/assets/963210f1-8289-40b6-af39-c5f9eddfba46" />

---

### 3.4 Route Table Configuration

Two route tables were created:

- Public Route Table – `my-public-rt`
- Private Route Table – `my-private-rt`

The public route table contains a default route (`0.0.0.0/0`) pointing to the Internet Gateway. The private route table retains only the local VPC route.

**Screenshot 15 – Opening the Route Tables Section**

<img width="700" alt="Screenshot-15" src="https://github.com/user-attachments/assets/5eaf4dad-0444-4c57-ac64-a07ec15e4447" />

**Screenshot 16 – Creating the Public Route Table**

<img width="700" alt="Screenshot-16" src="https://github.com/user-attachments/assets/36b2c2c6-fa8a-4040-aaeb-c2527e1a44ed" />

**Screenshot 17 – Creating and Configuring the Route Table**

<img width="700" alt="Screenshot-17" src="https://github.com/user-attachments/assets/d1d15687-4e20-47a9-9b03-c68d0fc59b0f" />

**Screenshot 18 – Editing Routes and Adding the Default Route**

<img width="700" alt="Screenshot-18" src="https://github.com/user-attachments/assets/67c37024-e916-40e1-b75f-c8ff7031443d" />

**Screenshot 19 – Associating Public Subnets with the Public Route Table**

<img width="700" alt="Screenshot-19" src="https://github.com/user-attachments/assets/3c02e3f1-a6fd-411b-a521-93fa40f51496" />

**Screenshot 20 – Associating Private Subnets with the Private Route Table**

<img width="700" alt="Screenshot-20" src="https://github.com/user-attachments/assets/db5572a3-dbba-4e7f-8078-a9cee8603696" />

---

### 3.5 EC2 Instance and Network Testing

An Ubuntu EC2 instance was configured in the VPC. The network settings were selected to connect to the instance through SSH using Git Bash.

**Screenshot 21 – Opening the EC2 Instance Launch Page**

<img width="700" alt="Screenshot-21" src="https://github.com/user-attachments/assets/96329cdb-3bb0-4bb0-ab54-a92a184de82a" />

**Screenshot 22 – Configuring EC2 Network Settings**

<img width="700" alt="Screenshot-22" src="https://github.com/user-attachments/assets/161ffca5-4a56-4627-b143-dec0e3173143" />

**Screenshot 23 – Configuring the EC2 Instance**

<img width="700" alt="Screenshot-23" src="https://github.com/user-attachments/assets/b27b7fd4-3b75-4ac7-b128-cf1a400dbc0b" />

**Screenshot 24 – Verifying EC2 Instance Settings**

<img width="700" alt="Screenshot-24" src="https://github.com/user-attachments/assets/d372939a-108e-4c48-b4cb-dc867b88f6ce" />

**Screenshot 25 – Connecting to the Ubuntu EC2 Instance Using SSH through Git Bash**

<img width="700" alt="Screenshot-25" src="https://github.com/user-attachments/assets/206c9e4a-0556-4f22-8b64-f538c2578636" />

**Screenshot 26 – Testing Internet Connectivity Using the Ping Command**

<img width="700" alt="Screenshot-26" src="https://github.com/user-attachments/assets/5c45159f-a112-42c7-a543-31350875419e" />

---

## 4. KEY LEARNINGS

1. Understood the concept of Amazon VPC and how it provides an isolated virtual network in AWS.
2. Learned how to configure IPv4 CIDR blocks and create public and private subnets.
3. Understood the purpose of Internet Gateways and their role in providing internet connectivity.
4. Learned how to create route tables and associate them with the appropriate subnets.
5. Understood how to launch an EC2 instance in a public subnet and connect to it using SSH through Git Bash.

---

## 5. OUTCOME

Successfully understood the process of configuring a Virtual Private Cloud (VPC) in AWS. Learned how to create and organize public and private subnets, configure an Internet Gateway, set up route tables, and establish connectivity through an EC2 instance.

This practical session provided hands-on experience with the basic networking components of AWS.

---

<div align="center">

**END OF DAY 5 REPORT**

</div>
