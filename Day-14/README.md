# INTERNSHIP DAILY REPORT

# Day 14 – AWS NAT Gateway Configuration and Connectivity Testing

**Student ID:** STU-00043

---

## 1. OBJECTIVE

To understand how a NAT Gateway enables instances in a private subnet to access the internet without assigning public IP addresses to those instances.

The practical involved creating a VPC, Internet Gateway, public and private subnets, route tables and a public NAT Gateway, followed by launching EC2 instances and verifying private-subnet internet connectivity.

---

## 2. TOPICS COVERED

### 1. Amazon VPC

Amazon Virtual Private Cloud (VPC) provides an isolated network for AWS resources. A VPC named `my-vpc-nat` was created with the IPv4 CIDR block `10.0.0.0/24`. It was used as the network boundary for the public and private subnets.

### 2. Internet Gateway

An Internet Gateway provides a communication path between a VPC and the internet. The `my-igw` Internet Gateway was created and attached to `my-vpc-nat`. The public route table was configured to send internet-bound traffic through this gateway.

### 3. Public and Private Subnets

Subnets divide a VPC address range into smaller network segments. The public subnet `public-1a` uses `10.0.0.0/25`, while the private subnet `private-1a` uses `10.0.0.128/25`. The private EC2 instance was launched without a public IPv4 address.

### 4. Route Tables

Route tables determine where network traffic is directed. The `public-RT` route table was associated with the public subnet and configured with a default route to the Internet Gateway. The `private-RT` route table was associated with the private subnet and configured to send internet-bound traffic to the NAT Gateway.

### 5. NAT Gateway and Elastic IP

A public NAT Gateway allows instances in a private subnet to initiate outbound internet connections while keeping them without public IPv4 addresses. The `my-NAT` gateway was created in the public subnet and assigned an Elastic IP address.

### 6. Amazon EC2 and SSH

Two Ubuntu EC2 instances were used: one in the public subnet and one in the private subnet. The public instance acted as the access point to the private instance. SSH key permissions were restricted, and the private instance was reached through the public instance.

### 7. Connectivity Verification

Internet access from the private instance was checked using `apt update` and `ping`. The command `checkip.amazonaws.com` displayed the outbound public IP address. The returned address matched the NAT Gateway's Elastic IP, confirming NAT-based internet access.

---

## 3. PRACTICAL IMPLEMENTATION

### Screenshot 1 – Creating the VPC

The VPC creation page was used to create a VPC named `my-vpc-nat`. The IPv4 CIDR block was set to `10.0.0.0/24`, providing the private address range for the practical.

![Screenshot 1](https://github.com/user-attachments/assets/ebbac2bb-613e-4ccf-b15e-e4c7fbdbe9e0)

---

### Screenshot 2 – Reviewing the Internet Gateway

The Internet Gateway named `my-igw` was opened in the VPC console. Its details and tag were checked before attaching it to the newly created VPC.

![Screenshot 2](https://github.com/user-attachments/assets/9c9dce7d-3b0d-4787-b2f0-16d2ee6009c5)

---

### Screenshot 3 – Attaching the Internet Gateway to the VPC

The attach action was used to connect `my-igw` to `my-vpc-nat`. This attachment provides the VPC with an Internet Gateway for public-subnet routing.

![Screenshot 3](https://github.com/user-attachments/assets/7aee2d60-7eb3-40f3-a035-8593568dda61)

---

### Screenshot 4 – Verifying the Internet Gateway Attachment

The Internet Gateway details page displayed the attached state and the VPC association. This confirmed that the gateway was successfully connected to `my-vpc-nat`.

![Screenshot 4](https://github.com/user-attachments/assets/aba74f91-e03a-4cc0-99b6-39b9ea82a20b)

---

### Screenshot 5 – Creating the Public Subnet

A subnet named `public-1a` was created inside `my-vpc-nat`. The subnet uses CIDR block `10.0.0.0/25` and Availability Zone `ap-southeast-2a`.

![Screenshot 5](https://github.com/user-attachments/assets/b0f7fd68-bb95-4066-9dfc-b15625e76562)

---

### Screenshot 6 – Creating the Private Subnet

A second subnet named `private-1a` was created in the same VPC. It uses CIDR block `10.0.0.128/25`, separate from the public subnet address range.

![Screenshot 6](https://github.com/user-attachments/assets/b4d14e63-dffa-402e-8ba5-d6fe3b6d1929)

---

### Screenshot 7 – Checking the Created Subnets

The VPC Subnets page was used to review the created subnet entries and their available state. Both `public-1a` and `private-1a` were listed under the VPC.

![Screenshot 7](https://github.com/user-attachments/assets/86394243-fc5a-45d1-b198-6fd8969fd185)

---
### Screenshot 8 – Creating the Public Route Table

A custom route table named `public-RT` was created for the VPC. This route table was intended to control traffic leaving the public subnet.

![Screenshot 8](https://github.com/user-attachments/assets/4ae5428d-eecc-43dd-82f9-33e05d50ae78)

---

### Screenshot 9 – Adding the Internet Gateway Route

A default route was added to `public-RT` with destination `0.0.0.0/0` and target `my-igw`. This directs traffic for external IPv4 destinations to the Internet Gateway.

**Route Configuration:**

| Destination | Target |
|---|---|
| 0.0.0.0/0 | Internet Gateway (my-igw) |

![Screenshot 9](https://github.com/user-attachments/assets/03a9044e-172d-4249-a197-7e05afc47b8b)

---

### Screenshot 10 – Associating the Public Subnet

The subnet association page was used to associate `public-1a` with `public-RT`. This ensures that resources in the public subnet use the route table containing the Internet Gateway route.

![Screenshot 10](https://github.com/user-attachments/assets/4de236b3-a6bc-435a-b58c-ee8ad5a031f3)

---

### Screenshot 11 – Creating the Private Route Table

A separate route table named `private-RT` was created in `my-vpc-nat`. It was kept separate from the public route table so that private-subnet traffic could be routed through the NAT Gateway.

![Screenshot 11](https://github.com/user-attachments/assets/f226c75b-bea3-416f-b07b-336849a8b373)

---

### Screenshot 12 – Associating the Private Subnet

The private subnet association was configured for `private-1a`. This ensures that the private EC2 instance uses `private-RT` for its network traffic.

![Screenshot 12](https://github.com/user-attachments/assets/e3bbd6ae-84c3-45c4-939e-7d0a641b3262)

---

### Screenshot 13 – Creating the Public NAT Gateway

A NAT Gateway named `my-NAT` was created in `public-1a` with Public connectivity. An Elastic IP address was allocated and associated with the NAT Gateway.

![Screenshot 13](https://github.com/user-attachments/assets/ad7b8a83-6da0-4261-ae81-4317ee314282)

---

### Screenshot 14 – Adding the NAT Gateway Route

The private route table was updated with a default route pointing to `my-NAT`. This allows resources in `private-1a` to send outbound internet traffic through the NAT Gateway.

**Route Configuration:**

| Destination | Target |
|---|---|
| 0.0.0.0/0 | NAT Gateway (my-NAT) |

![Screenshot 14](https://github.com/user-attachments/assets/77be67a4-206d-4e4e-9ee7-b5879a04a9c6)

---
### Screenshot 15 – Launching the Public EC2 Instance

An Ubuntu EC2 instance named `public` was configured in the public subnet. It was launched as a `t3.micro` instance in `ap-southeast-2a` and used as the SSH access point for the private instance.

![Screenshot 15](https://github.com/user-attachments/assets/1d99c444-debb-4937-a378-462b120d87dd)

---

### Screenshot 16 – Configuring EC2 Network Settings

The EC2 network settings were reviewed to select the VPC, public subnet and security group. The public instance was configured to receive a public IPv4 address so it could be reached from the local computer.

![Screenshot 16](https://github.com/user-attachments/assets/c5fa463e-9808-4e8c-be13-e02de7c16fd5)

---

### Screenshot 17 – Launching the Private EC2 Instance

An Ubuntu EC2 instance named `private` was configured in `private-1a`. Auto-assign public IPv4 was disabled, so the instance retained only its private address, `10.0.0.169`.

![Screenshot 17](https://github.com/user-attachments/assets/5b8a32a9-5e85-483e-9928-c1c7180b51b4)

---

### Screenshot 18 – Testing Connectivity from the Private Instance

The terminal output shows the private instance responding to a Google ping test. Four packets were transmitted and received with no packet loss, confirming that the private instance could reach the internet through the configured NAT path.

**Command:**

```bash
ping -c 4 google.com
```
<img width="938" height="349" alt="image" src="https://github.com/user-attachments/assets/32c8e5ce-f20f-40d5-83b4-013fe5e60e6a" />

---

### Screenshot 19 – Copying and Securing the SSH Key on the Public Instance

The PEM key file was copied from the local Windows computer to the public EC2 instance. The file permissions were changed to 400 to allow only the owner to read the key securely.

**Commands:**
```bash
scp -i "k.pem" k.pem ubuntu@3.27.123.205:/home/ubuntu/
ls -l k.pem
chmod 400 k.pem
```
<img width="743" height="502" alt="image" src= "https://github.com/user-attachments/assets/ee083bda-6286-4178-9826-96a76c97a74c" />



### Screenshot 20 – Connecting to the Private Instance and Verifying NAT

The private EC2 instance was accessed from the public EC2 instance using SSH. Package lists were updated successfully, and Google connectivity was tested. The external IP check returned `13.55.35.203`, confirming that outbound internet traffic passed through the NAT Gateway.

**Commands:**
```bash
ssh -i "k.pem" ubuntu@10.0.0.169
sudo apt update
ping -c 4 google.com
curl -s https://checkip.amazonaws.com
```
<img width="986" height="697" alt="image" src="https://github.com/user-attachments/assets/104c34c4-beae-491b-9725-46c1c8ce89e2" />

## 4. KEY LEARNINGS

- Understood how to create a VPC and divide its CIDR range into public and private subnets.
- Learned how an Internet Gateway and route table provide internet routing for a public subnet.
- Understood how a public NAT Gateway and Elastic IP enable outbound internet access for private instances.
- Practised launching public and private EC2 instances and connecting to the private instance through the public instance using SSH.
- Verified private-subnet internet access using `apt update`, `ping` and the external IP check command.

---

## 5. FINAL OUTCOME

Successfully created and configured the VPC, Internet Gateway, public and private subnets, route tables and public NAT Gateway.

The public and private EC2 instances were launched, and SSH access from the public instance to the private instance was verified.

The private instance successfully updated its package lists and reached Google with no packet loss. The external IP check returned `13.55.35.203`, confirming that outbound internet traffic from the private instance passed through the NAT Gateway.

---
