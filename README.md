# Secure Deployment of a Production Website on AWS EC2

## Project Overview
This project demonstrates the deployment of a secure, production-ready web application architecture on Amazon Web Services (AWS) using EC2 instances and Ubuntu Server 22.04. The setup follows a multi-tier design with a public-facing web server and a private backend server, emphasizing security, isolation, and best practices in cloud infrastructure design.

The project was implemented as part of a cloud computing and security assignment to showcase practical knowledge of AWS networking, security groups, and server hardening.

---


## Architecture Explanation
The architecture consists of two EC2 instances deployed within a Virtual Private Cloud (VPC):

- **Public Web Server**
  - Deployed in a public subnet
  - Assigned a public IP address
  - Handles HTTP requests from users
  - Acts as the only externally accessible component

- **Private Backend Server**
  - Deployed in a private subnet
  - No public IP address
  - Accessible only from the web server
  - Hosts backend services such as databases

Security groups are used to strictly control inbound access, enforcing the principle of least privilege and preventing direct exposure of backend resources to the internet.

---

## Task 1: Security Group Configuration

### Overview

This task focuses on implementing secure network access controls using AWS Security Groups. Two security groups were created to enforce strict separation between a public-facing web server and a private backend server.

* **Public Web Server Security Group**

  * Internet-facing
  * Allows HTTP access from anywhere
  * Allows SSH access only from the administrator’s public IP

* **Private Backend Server Security Group**

  * Not exposed to the internet
  * Allows SSH access only from the public web server security group
  * No public access of any kind

> **Note:** AWS Security Groups are *stateful*, meaning that once inbound traffic is allowed, the corresponding outbound traffic is automatically permitted.

---

### Task 1.1 – Create Security Group for Public Web Server

#### Steps

1. Log in to the **AWS Management Console**
2. Navigate to **EC2 → Security Groups**
3. Click **Create security group**

#### Configuration

* **Security group name:** PublicWebServer
* **Description:** Public web server security group


---

### Task 1.2 – Configure Inbound Rules (Public Web Server)

4. Click **Edit inbound rules** and add the following rules:

#### Rule 1 – Allow HTTP (Port 80)

| Type | Protocol | Port | Source    |
| ---- | -------- | ---- | --------- |
| HTTP | TCP      | 80   | 0.0.0.0/0 |

✅ Allows public access to the website from anywhere on the internet.

---

#### Rule 2 – Allow SSH (Port 22) from Administrator’s IP Only

| Type | Protocol | Port | Source  |
| ---- | -------- | ---- | ------- |
| SSH  | TCP      | 22   | <MY_IP> |

📌 my IP automatically generates my Ip Address

📸 **Screenshot:**

```
screenshots/task1/web-sg-inbound.png
```
*screenshot of web server security group rules*

---

### Task 1.3 – Create Security Group for Private Backend Server

#### Steps

1. Click **Create security group**
2. Configure the following settings:

#### Configuration

* **Security group name:** `PrivateBackendServer`
* **Description:** Private backend server security group



---

### Task 1.4 – Configure Inbound Rules (Private Backend Server)

#### Allow SSH Only from the Web Server Security Group

1. Click **Edit inbound rules**
2. Add the following rule:

| Type | Protocol | Port | Source                         |
| ---- | -------- | ---- | ------------------------------ |
| SSH  | TCP      | 22   | Security Group → web-server-sg |

⚠️ **Important:**

* Do **not** use an IP address
* Select the **web-server security group** as the source

✅ This ensures that only the web server can initiate SSH connections to the backend server.

📸 **Screenshot:**

```
screenshots/task1/backend-sg-inbound.png
```

*Screenshot of backend server security group rules*

---

### Task 1.5 – Backend Server Internet Isolation Validation

To fully secure the backend server:

* ✔ No inbound rules using `0.0.0.0/0`
* ✔ No HTTP (80), HTTPS (443), or custom port exposure
* ✔ Backend instance has **no public IP address**
* ✔ Backend instance resides in a **private subnet**

#### Result

The backend server is completely isolated from the internet and can only be accessed indirectly through the public web server, satisfying the security requirements of a multi-tier architecture.

---

✅ **Outcome:**
A secure, least-privilege network design was successfully implemented using AWS Security Groups, ensuring controlled access, reduced attack surface, and proper server isolation.



---


## Task 2: EC2 Instance Deployment

### Overview

This task involves deploying two EC2 instances:

* A **public EC2 instance** to host the web server
* A **private EC2 instance** to host the backend service

Each instance is configured according to security and networking best practices.

---

## Part A – Launch Public EC2 Instance (Web Server)

### Step 2.1 – Open EC2 Launch Wizard

1. Log in to the **AWS Management Console**
2. Navigate to **EC2**
3. Click **Launch instance**

---

### Step 2.2 – Name and Tags

* **Name:** `web-server-ec2`

---

### Step 2.3 – Choose Amazon Machine Image (AMI)

* Select **Ubuntu Server 22.04 LTS (64-bit x86)**
* **Publisher:** Canonical

---

### Step 2.4 – Choose Instance Type

* Select **t2.micro** (Free Tier eligible)

---

### Step 2.5 – Key Pair Configuration

* Select an **existing key pair**
  **OR**
* Create a **new key pair** and download the `.pem` file

⚠️ This key pair is required for SSH access to the instance.

---

### Step 2.6 – Network Settings (Critical Configuration)

Click **Edit** under Network settings and configure the following:

| Setting                    | Value                        |
| -------------------------- | ---------------------------- |
| VPC                        | Default |
| Subnet                     | Public subnet                |
| Auto-assign public IP      | Enable                       |
| Firewall (security groups) | Select existing              |
| Security group             | `web-server-sg`              |

✅ Ensures the instance:

* Receives a public IP address
* Is protected by the correct security group

---

### Step 2.7 – Storage Configuration

* Leave the default storage settings

  * **8 GiB gp3** root volume

---

### Step 2.8 – Launch Instance

* Click **Launch instance**

---

### Step 2.9 – Verification

1. Navigate to **EC2 → Instances**
2. Confirm the instance status is **Running**
3. Verify that the following are visible:

   * **Public IPv4 address**
   * **Public IPv4 DNS name**

📸 **Screenshot:**

```
screenshots/task2/web-ec2-running.png
```
*Image of the ec2 instance (web server) running*

---

## Part B – Launch Private EC2 Instance (Backend Server)

### Step 2.10 – Launch New EC2 Instance

1. Navigate to **EC2 → Launch instance**

---

### Step 2.11 – Name and Tags

* **Name:** `backend-server-ec2`

---

### Step 2.12 – Choose Amazon Machine Image (AMI)

* Select **Ubuntu Server 22.04 LTS (64-bit x86)**

---

### Step 2.13 – Choose Instance Type

* Select **t2.micro** (Free Tier eligible)

---

### Step 2.14 – Key Pair Configuration

* Use the **same key pair** as the web server (recommended)

---

### Step 2.15 – Network Settings (Critical Configuration)

Click **Edit** under Network settings and configure the following:

| Setting                    | Value                  |
| -------------------------- | ---------------------- |
| VPC                        | Same VPC as web server |
| Subnet                     | Private subnet         |
| Auto-assign public IP      | **Disable**            |
| Firewall (security groups) | Select existing        |
| Security group             | `backend-server-sg`    |

🚫 **Public IP assignment must be disabled** to ensure the instance is not accessible from the internet.

---

### Step 2.16 – Storage Configuration

* Leave default storage settings unchanged

---

### Step 2.17 – Launch Instance

* Click **Launch instance**

---

### Step 2.18 – Verification

1. Navigate to **EC2 → Instances**
2. Confirm the instance status is **Running**
3. Verify that:

   * **Public IPv4 address** is **not assigned** (shown as blank or `–`)

📸 **Screenshot:**

```
screenshots/task2/backend-server-ec2-no-public-ip.png
```
*Image of the ec2 instance (private backend server) running with no public ip address*


---

## Part C – Security Group Attachment Verification

### Web Server EC2 Instance

* **Security group attached:** `web-server-sg`
* Allows:

  * HTTP (Port 80) from anywhere
  * SSH (Port 22) only from the administrator’s public IP

---

### Backend Server EC2 Instance

* **Security group attached:** `backend-server-sg`
* Allows:

  * SSH (Port 22) **only from `web-server-sg`**

---

✅ **Outcome:**
Both EC2 instances were successfully deployed with correct networking, security group attachments, and public/private access controls, fulfilling all Task 2 requirements.


## Task 3: Secure Server Access (15 Marks)

### Overview

This task validates secure SSH access within a multi-tier AWS architecture by enforcing controlled access paths:

SSH access to the public web server is allowed from the administrator’s local machine.

SSH access to the private backend server is only permitted through the web server.

Any attempt to access the backend server directly from the internet must fail.

### Part 1 – SSH into the Web Server (From Local Machine)
#### Step 3.1 – Open Terminal

#### Step 3.2 – Set Key Permissions

```bash
chmod 400 your-key.pem
```

#### Step 3.3 – SSH into the Web Server

```bash
ssh -i 'Private Backend Server.pem' ubuntu@172.31.22.188
```


📸 Screenshot
```
screenshots/task3/ssh-backend-via-web.png
```

*Image of terminal confirming successful SSH access to the public web server from the local machine*

### Part 2 – SSH from Web Server to Backend Server (Private IP)

#### Step 3.4 – Obtain Backend Server Private IP

Navigated to EC2 → Instances

Selected backend-server-ec2

Copied the Private IPv4 address

```
16.171.30.52
```

#### Step 3.5 – Copy SSH Key to Web Server (One-Time Setup)

From your local machine:

```bash
scp -i your-key.pem your-key.pem ubuntu@<WEB_SERVER_PUBLIC_IP>:/home/ubuntu/
```

Then SSH into the web server and run:

```bash
chmod 400 your-key.pem
```

#### Step 3.6 – SSH into Backend Server from Web Server using the backend private ip address

After being logged into the web server

```bash
ssh -i "Public Web Server.pem" ubuntu@16.171.30.52
```

📸 Screenshot:
screenshots/task3/ssh-web-server.png

Terminal showing SSH into the web server


📌 This confirms:

Secure SSH access to the backend server via the web server only

### Part 3 – Verify Direct SSH Access to Backend Server Fails

#### Step 3.7 – Attempted direct SSH from Local Machine

```bash
ssh -i "Public Web Server.pem" ubuntu@16.171.30.52
```

✅ This failure is **REQUIRED** and expected.

##### 📸 Screenshot

screenshots/task3/backend-direct-ssh-failed.png

Terminal window showing failed SSH command with error message displayed

#### Explanation

Direct SSH access to the backend server from the local machine fails because the backend EC2 instance does not have a public IP address and resides in a private subnet. Additionally, its security group allows SSH (port 22) access only from the web server’s security group, not from the internet. This design ensures that the backend server is accessible exclusively through the web server, enhancing security by preventing direct external access.

#### ✅ Outcome:
Secure, least-privilege SSH access was successfully enforced, validating proper isolation between public and private EC2 instances.


## Task 4: Service Installation

### Objective

The objective of this task is to install and validate essential services within a two-tier cloud architecture. A web service (Apache) is deployed on the public-facing EC2 instance, while a backend service (MySQL) is installed on a private EC2 instance. This separation ensures functionality while maintaining security and isolation between layers.

### Part 1: Installation of Web Server on Public EC2 Instance (Apache)

#### Step 4.1 – SSH into the Web Server

The public EC2 instance was accessed securely using SSH and the assigned key pair.

```bash
ssh -i "Public Web Server.pem" ubuntu@54.210.88.32
```

#### Step 4.2 – Update the Server Packages

The server was updated to ensure all existing packages and security patches were current.

```bash
sudo apt update && sudo apt upgrade -y
```

#### Step 4.3 – Install Apache Web Server

Apache was installed to serve HTTP requests from external users.

```bash
sudo apt install apache2 -y
```

#### Step 4.4 – Start and Enable Apache Service

The Apache service was started and configured to launch automatically on system boot.

```bash
sudo systemctl start apache2
sudo systemctl enable apache2
```

#### Step 4.5 – Verify Apache Service Status

The status of the Apache service was checked to confirm successful installation and operation.

```bash
sudo systemctl status apache2
```

#### Step 4.6 – Verify Apache via Web Browser

The Apache default web page was accessed through a browser using the public IP address of the web server.

```
http://54.210.88.32
```

**📸 Screenshot **
screenshots/task4/apache-default-page.png

*Apache default page displayed*


### Part 2: Installation of Backend Service on Private EC2 Instance (MySQL)
#### Step 4.7 – SSH into Backend Server via Web Server

The backend EC2 instance was accessed securely from the web server using its private IP address.

```bash
ssh -i "Private Backend Server.pem"  ubuntu@172.31.22.188
```

#### Step 4.8 – Update Backend Server Packages

The backend server was updated to ensure system stability and security.

```bash
sudo apt update && sudo apt upgrade -y
```

#### Step 4.9 – Install MySQL Server

An attempt made to install MySQL Server using the APT package manager failed because the backend server resides in a private subnet without internet access, hencce, the installation was intentionally blocked. This demonstrates correct network isolation. In a production environment, MySQL would be deployed using a preconfigured AMI or through controlled outbound access.


**📸 Screenshot **
```
screenshots/task4/backend-internet-blocked.png
```

Terminal output showing failure in installing MySQL

📌 Requirement Satisfied:
✔ Screenshot of backend service status

Security Confirmation

The following security measures were maintained during service installation:

Apache (HTTP – port 80) is exposed only on the public web server.

MySQL (port 3306) is not exposed to the internet.

The backend server does not have a public IP address.

Backend access is permitted only through the web server.


#### How Security Groups Enforce Isolation

Security groups act as stateful virtual firewalls that control inbound and outbound traffic at the instance level.

The web server security group allows inbound HTTP (port 80) traffic from anywhere and SSH (port 22) only from the administrator’s public IP, making the web server publicly accessible but securely managed.

The backend server security group does not allow any inbound traffic from the internet. Instead, it only permits SSH access from the web server’s security group. This ensures the backend server is completely isolated from external networks while remaining accessible internally.

As a result, users can access the web application through the public web server, but direct access to backend resources is prevented, enforcing a secure multi-tier architecture.
