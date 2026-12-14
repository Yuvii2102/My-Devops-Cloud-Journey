# AWS Zero to Hero – Day 3
## Amazon EC2 (Elastic Compute Cloud)

## 1. What I Learned

Today, I learned about Amazon EC2 (Elastic Compute Cloud).

In the previous days, I understood what cloud computing is and how IAM helps manage access to AWS resources.

Now I want to understand how to create and use a virtual server in AWS.

The topics I covered today are:

1. What is EC2?
2. Why do we need EC2?
3. EC2 Instance Types
4. AWS Regions
5. Availability Zones
6. Region vs Availability Zone
7. Creating an EC2 Instance
8. Key Pairs
9. Public IP vs Private IP
10. Connecting to EC2 using SSH
11. Basic Linux Commands
12. Installing Java
13. Installing Jenkins on EC2

---

## 2. What is EC2?

EC2 stands for **Elastic Compute Cloud**.

The simplest way I understand EC2 is:

**EC2 is an AWS service that allows me to create and use virtual servers in the cloud.**

For example, suppose I want a server to deploy my application.

Traditionally, I would need to purchase a physical server, install an operating system, configure it, and maintain it.

But using AWS EC2, I can simply launch a virtual server.

```text
          Me
           |
           v
          AWS
           |
           v
          EC2
           |
           v
     Virtual Server
           |
           v
     My Application
```

So, instead of purchasing physical hardware, I can use virtual servers provided by AWS.

---

## 3. Understanding EC2 – Elastic, Cloud and Compute

My teacher divided EC2 into three words.

```text
              EC2
               |
       -----------------
       |       |       |
       v       v       v
    Elastic  Cloud  Compute
```

Let's understand each one.

### Compute

Compute means computing resources.

An EC2 instance provides resources such as:

```text
EC2 Instance
    |
    +---- CPU
    |
    +---- RAM
    |
    +---- Storage
    |
    +---- Operating System
    |
    +---- Networking
```

So, when I create an EC2 instance, I am requesting computing resources from AWS.

### Cloud

The virtual servers run on AWS's cloud infrastructure.

AWS has physical infrastructure in different geographical locations around the world.

I don't need to purchase or physically maintain those servers.

### Elastic

Elastic means the ability to adjust resources according to requirements.

For example:

```text
Small Workload
      |
      v
Small Instance
      |
      v
Workload Increases
      |
      v
Larger Instance
```

I can choose a different instance size when my application requires more resources.

**My Understanding: EC2 provides configurable virtual computing resources through AWS.**

---

## 4. Why Do We Need EC2?

Now I understood why EC2 is useful.

Imagine I am a DevOps Engineer and my company needs 1,000 virtual servers.

If I build everything myself, I need:

```text
Physical Servers
       |
       v
   Hypervisor
       |
       v
 Virtual Machines
       |
       v
   Networking
       |
       v
    Security
       |
       v
    Updates
       |
       v
  Maintenance
```

Creating servers is not the only responsibility.

I also need to maintain them continuously.

### The Maintenance Problem

Suppose I have 1,000 servers.

I need to regularly check:

- Are the servers running?
- Are the operating systems updated?
- Are there any security issues?
- Are the packages outdated?
- Has any server failed?
- Are there any vulnerabilities?

Managing all this infrastructure requires a lot of time and effort.

With EC2, AWS manages the underlying physical infrastructure, and I can focus on managing my virtual servers and applications.

---

## 5. What Does AWS Manage and What Do I Manage?

This is an important concept.

When I use EC2, AWS manages the underlying physical infrastructure.

For example:

```text
AWS
 |
 v
Physical Servers
 |
 v
Networking Hardware
 |
 v
Data Center Infrastructure
```

But I am still responsible for managing things inside my EC2 instance.

For example:

```text
My EC2 Instance
       |
       v
 Operating System
       |
       v
   OS Updates
       |
       v
   Packages
       |
       v
 Applications
       |
       v
 My Workloads
```

So I understood that EC2 does not mean AWS manages everything for me.

I still need to maintain the operating system, install dependencies, configure applications, and manage my workloads.

---

## 6. Cost Advantage of EC2

Another important reason to use EC2 is cost flexibility.

Suppose I purchase a physical server.

I need to pay for it whether I use it continuously or not.

But cloud computing provides a pay-as-you-go model for many resources.

```text
Create EC2
     |
     v
Use Resources
     |
     v
Pay According to Applicable Pricing
```

I can create resources when I need them instead of purchasing physical hardware in advance.

### Example: Day and Night

Suppose my application is needed only during working hours.

During the day:

```text
EC2 Running
     |
     v
Application Available
```

At night:

```text
EC2 Stopped
     |
     v
Compute Usage Stops
```

This can help reduce compute costs.

**Important:** Stopping an EC2 instance does not necessarily stop all charges. Attached EBS storage and other associated resources may still incur charges.

---

## 7. Main EC2 Instance Categories

I learned that different applications require different computing resources.

For example:

- Some applications need more CPU.
- Some applications need more RAM.
- Some applications need high storage performance.
- Some applications need GPUs.

AWS provides different EC2 instance categories to handle these requirements.

The five main categories I learned are:

1. General Purpose
2. Compute Optimized
3. Memory Optimized
4. Storage Optimized
5. Accelerated Computing

### 1. General Purpose

General Purpose instances provide a balanced combination of CPU, RAM, and networking resources.

They are suitable for general workloads.

```text
Normal Workload
      |
      v
General Purpose
```

### 2. Compute Optimized

Compute Optimized instances are designed for applications that require high CPU performance.

Examples:

- CPU-intensive applications.
- Batch processing.
- High-performance computing workloads.

```text
CPU-Intensive Workload
         |
         v
  Compute Optimized
```

### 3. Memory Optimized

Memory Optimized instances are designed for applications that require large amounts of RAM.

They are useful when applications process large datasets in memory.

```text
RAM-Intensive Workload
          |
          v
   Memory Optimized
```

### 4. Storage Optimized

Storage Optimized instances are designed for workloads that require high-performance storage and disk I/O.

```text
Storage-Intensive Workload
            |
            v
     Storage Optimized
```

### 5. Accelerated Computing

Accelerated Computing instances use specialized hardware such as GPUs and other accelerators.

They are useful for:

- Machine Learning.
- Artificial Intelligence.
- Graphics processing.
- Specialized computations.

```text
GPU / Accelerator Workload
            |
            v
    Accelerated Computing
```

### Quick Revision

| Instance Category | Main Purpose |
|---|---|
| General Purpose | Balanced CPU and RAM |
| Compute Optimized | CPU-intensive workloads |
| Memory Optimized | RAM-intensive workloads |
| Storage Optimized | High storage performance |
| Accelerated Computing | GPU and specialized computing |

**My Understanding:** I should choose an EC2 instance type according to the resource requirements of my application.

---

## 8. What is an AWS Region?

AWS has infrastructure in different parts of the world.

For example:

- India
- USA
- Europe
- Singapore
- Australia

AWS divides its global infrastructure into geographical areas called **Regions**.

### Simple Definition

**An AWS Region is a geographical area where AWS operates its infrastructure.**

Examples include:

```text
Mumbai
Frankfurt
North Virginia
Ohio
Oregon
Sydney
Singapore
```

Each Region operates independently from other Regions.

---

## 9. Why Do I Need to Choose a Region?

I understood two important reasons for selecting an AWS Region.

### 1. Data Requirements and Compliance

Suppose I am working with a European bank.

The organization may have regulatory or business requirements that require certain data to remain within a particular geographical area.

In that situation, I need to select an appropriate AWS Region.

```text
European Customer
       |
       v
European AWS Region
```

### 2. Latency

Another important reason is latency.

**Latency is the time taken for data or a request to travel between the client and the server.**

For example, suppose I am in India.

If my application server is located in Mumbai, the communication distance may be shorter compared to a server located in the USA.

```text
User in India
      |
      v
Mumbai Server
      |
      v
Shorter Network Distance
```

But:

```text
User in India
      |
      v
USA Server
      |
      v
Longer Network Distance
```

A longer network distance can increase latency.

Therefore, selecting a Region closer to my users can help improve application response times, although actual latency also depends on network routing and other factors.

**My Understanding: Region selection matters for latency, data residency, compliance, and cost.**

---

## 10. What is an Availability Zone?

Inside an AWS Region, there are multiple Availability Zones.

An Availability Zone consists of one or more discrete data centers with redundant power, networking, and connectivity.

I can understand the structure like this:

```text
                 AWS Region
                      |
          -------------------------
          |           |           |
          v           v           v
         AZ-A        AZ-B        AZ-C
```

The important relationship is:

**One Region contains multiple Availability Zones.**

---

## 11. Why Do We Need Availability Zones?

Suppose I deploy my entire application in only one Availability Zone.

```text
AWS Region
     |
     v
   AZ-A
     |
     v
 Application
```

If that Availability Zone experiences a failure, my application may become unavailable.

To improve availability and resilience, I can deploy my application across multiple Availability Zones.

For example:

```text
                  AWS Region
                       |
                ---------------
                |             |
                v             v
               AZ-A          AZ-B
                |             |
                v             v
             App-1          App-2
```

If one Availability Zone experiences a problem, the application in another Availability Zone may continue serving users, depending on how the application is designed.

This helps reduce the risk of a single point of failure.

---

## 12. Region vs Availability Zone

This is an important interview question.

| Region | Availability Zone |
|---|---|
| A geographical area. | An isolated location within a Region. |
| Contains multiple Availability Zones. | Belongs to one Region. |
| Used for geographical placement. | Used to improve availability and resilience. |
| Example: Mumbai Region. | An individual AZ within Mumbai Region. |

### Easy Way to Remember

**Region = Geographical area.**

**Availability Zone = Isolated infrastructure location inside a Region.**

---

## 13. Practical – Creating an EC2 Instance

After understanding the concepts, I moved to the practical.

I followed these steps to create my first EC2 instance.

### Step 1: Open AWS Console

I logged in to the AWS Management Console.

Then I searched for:

```text
EC2
```

I opened the EC2 service.

### Step 2: Launch Instance

I navigated to:

```text
EC2
 |
 v
Instances
 |
 v
Launch Instance
```

### Step 3: Give the Instance a Name

I provided a name to identify my instance.

For example:

```text
my-first-ec2
```

### Step 4: Choose an Operating System

An EC2 instance needs an operating system.

Some available options include:

- Ubuntu.
- Amazon Linux.
- Windows.

For this practical, I selected Ubuntu.

### Step 5: Choose Instance Type

Next, I selected an instance type.

For basic practicals, I generally use a suitable General Purpose instance.

The instance type determines resources such as:

- vCPU.
- Memory.
- Network performance.

It also affects the cost.

### Step 6: Configure Key Pair

AWS asks me to create or select a key pair.

This is important because I need it to connect securely to my EC2 instance.

### Step 7: Configure Networking

For this practical, I followed the networking configuration demonstrated in the lesson.

I will understand VPCs, subnets, security groups, and routing in more detail in upcoming lessons.

### Step 8: Configure Storage

I also selected the required storage size.

For example:

```text
8 GB
20 GB
50 GB
100 GB
```

The available options depend on the selected configuration.

### Step 9: Launch Instance

After configuring everything, I clicked:

```text
Launch Instance
```

AWS started creating my EC2 instance.

Initially, its state may show:

```text
Pending
```

After successful creation:

```text
Running
```

---

## 14. What is an EC2 Key Pair?

A key pair is commonly used to securely authenticate when connecting to an EC2 instance.

It contains two keys:

1. Public Key.
2. Private Key.

```text
          Key Pair
              |
       -------------
       |           |
       v           v
   Public Key  Private Key
```

The public key is stored on the EC2 instance, while I keep the private key securely on my computer.

When I connect using SSH, these keys work together to authenticate me.

### Public Key

The public key is associated with the EC2 instance.

### Private Key

The private key stays with me.

For example:

```text
AWS EC2
   |
   v
Public Key
```

```text
My Computer
     |
     v
Private Key (.pem)
```

---

## 15. Why Should I Protect My .pem File?

During the practical, AWS downloaded a private key file.

For example:

```text
AWS-login.pem
```

This file is sensitive because it is used for authentication.

I should never:

- Upload it publicly.
- Commit it to GitHub.
- Share it with strangers.
- Store it inside a public application repository.

I should keep my private key secure.

---

## 16. What is a Public IP Address?

After launching my EC2 instance, I can see its public IPv4 address.

A public IP address can be used to communicate with the EC2 instance from external networks when the network and security configuration allows it.

For example:

```text
My Laptop
    |
    v
Internet
    |
    v
Public IP
    |
    v
EC2 Instance
```

I use this address when connecting to my EC2 instance from my laptop.

---

## 17. What is a Private IP Address?

A private IP address is used for communication within private networking environments.

For example:

```text
AWS Network
     |
     v
Private IP
     |
     v
EC2 Instance
```

### Public IP vs Private IP

| Public IP | Private IP |
|---|---|
| Used for external network communication. | Used for private network communication. |
| Can be reachable over the internet when properly configured. | Not directly reachable from the public internet. |
| Useful for external access. | Useful for internal AWS communication. |

**My Understanding:**

Public IP = External connectivity.

Private IP = Internal network communication.

---

## 18. How Do I Connect to EC2?

After my EC2 instance is running, I need to connect to it.

The connection method depends on my operating system.

For example:

**Mac/Linux:**
- Terminal.

**Windows:**
- PowerShell or Windows Terminal.
- PuTTY.
- MobaXterm.

For the Ubuntu EC2 instance, I use SSH.

---

## 19. What is SSH?

SSH stands for **Secure Shell**.

It is a network protocol used to securely connect to and manage remote machines.

For my EC2 practical, I use SSH to connect from my laptop to the Ubuntu server.

The command is:

```bash
ssh -i AWS-login.pem ubuntu@PUBLIC_IP
```

Let's understand each part.

| Command | Meaning |
|---|---|
| `ssh` | Secure Shell connection. |
| `-i` | Specifies the private key file. |
| `AWS-login.pem` | My private key file. |
| `ubuntu` | Username of the remote server. |
| `PUBLIC_IP` | Public IP address of my EC2 instance. |

The general command structure is:

```bash
ssh -i key.pem username@server-ip
```

---

## 20. Why Do I Use Ubuntu as the Username?

Because I selected an Ubuntu operating system while creating my EC2 instance.

Ubuntu images generally use:

```text
ubuntu
```

as their default login username.

Therefore:

```text
ubuntu@PUBLIC_IP
```

means I am connecting to the server using the Ubuntu user.

Different operating system images may have different default usernames.

---

## 21. What is chmod 600?

Sometimes, when I try connecting to EC2, SSH displays an error saying that the private key permissions are too open.

For example:

```text
Permissions for 'AWS-login.pem' are too open
```

This happens because SSH expects the private key to be protected from access by other users.

To fix this, I use:

```bash
chmod 600 AWS-login.pem
```

### Understanding 600

```text
600
 |
 +---- Owner  → Read + Write
 |
 +---- Group  → No Permission
 |
 +---- Others → No Permission
```

In Linux permission format:

```text
Owner  → rw-
Group  → ---
Others → ---
```

This makes the private key accessible only to its owner for reading and writing.

After changing the permissions, I connect again:

```bash
ssh -i AWS-login.pem ubuntu@PUBLIC_IP
```

If the username, key, network, and security configuration are correct, the SSH connection should succeed.

---

## 22. Now I Am Inside the EC2 Instance

After connecting successfully, my terminal is now interacting with the remote Ubuntu server.

To check which user I am logged in as, I use:

```bash
whoami
```

Output:

```text
ubuntu
```

This confirms that I am logged in as the Ubuntu user.

---

## 23. What is sudo?

I also learned about `sudo`.

`sudo` allows an authorized user to execute commands with elevated privileges.

For example:

```bash
sudo apt update
```

This runs the package update command with elevated privileges.

### Switching to Root

The teacher also demonstrated:

```bash
sudo su -
```

This switches to a root shell.

Root has very high privileges, so I should use it carefully.

**My Understanding:**

- `sudo` = Execute a command with elevated privileges.
- `root` = The superuser with extensive system privileges.

---

## 24. Updating Ubuntu Packages

After connecting to a new Ubuntu EC2 instance, I first update the package information.

Command:

```bash
sudo apt update
```

If I am already logged in as root, I can use:

```bash
apt update
```

This refreshes the package information from the configured repositories.

It helps me install the required packages using the latest available repository information.

---

## 25. Installing Java

The application I am going to deploy in this practical is Jenkins.

Jenkins requires Java to run.

So, I first install Java.

The command demonstrated in the lesson is:

```bash
sudo apt install openjdk-11-jdk
```

After installation, I verify the Java version:

```bash
java --version
```

If Java is installed successfully, I should see its version information.

---

## 26. Installing Jenkins on EC2

After installing Java, I move to Jenkins installation.

The overall process is:

```text
EC2 Instance
     |
     v
Ubuntu
     |
     v
Update Packages
     |
     v
Install Java
     |
     v
Install Jenkins
```

I learned that Jenkins can be installed directly inside an EC2 instance.

This is a common example of deploying a DevOps tool on a cloud server.

---

## 27. Checking Jenkins Status

After installing Jenkins, I need to verify whether the service is running.

I use:

```bash
systemctl status jenkins
```

This command displays the current status of the Jenkins service.

For example:

```text
Active: active (running)
```

This indicates that Jenkins is running.

Other possible states include:

- Active.
- Inactive.
- Failed.

This is useful when troubleshooting services on Linux servers.

---

## 28. Accessing Jenkins From My Browser

Now Jenkins is running inside my EC2 instance.

But I want to access it from my laptop browser.

The basic architecture looks like this:

```text
My Laptop
    |
    v
Internet
    |
    v
EC2 Public IP
    |
    v
Allowed Network Port
    |
    v
Jenkins Application
```

For external access, the required network traffic must be allowed.

This includes configuring the appropriate Security Group inbound rule and ensuring Jenkins is listening on the expected port.

If Jenkins is running correctly but the required traffic is blocked, I may not be able to access it from my browser.

I will learn more about Security Groups and AWS networking in upcoming lessons.

---

## 29. Complete Day 3 Practical Flow

This is the complete process I followed today.

```text
AWS Management Console
          |
          v
         EC2
          |
          v
    Launch Instance
          |
          v
    Choose Ubuntu
          |
          v
  Choose Instance Type
          |
          v
     Create Key Pair
          |
          v
  Configure Networking
          |
          v
   Configure Storage
          |
          v
    Launch Instance
          |
          v
    Instance Running
          |
          v
      Get Public IP
          |
          v
     Connect Using SSH
          |
          v
       Ubuntu Server
          |
          v
      Update Packages
          |
          v
      Install Java
          |
          v
     Install Jenkins
          |
          v
    Check Jenkins Status
          |
          v
   Configure External Access
          |
          v
     Open Jenkins Browser
```

---

## 30. Day 3 – Quick Revision

| Concept | What I Learned |
|---|---|
| EC2 | AWS service for creating virtual servers. |
| Elastic | Ability to adjust resources according to requirements. |
| Compute | CPU, RAM, storage, and computing resources. |
| Instance Types | Different configurations for different workloads. |
| Region | Geographical area containing AWS infrastructure. |
| Availability Zone | Isolated infrastructure location within a Region. |
| Key Pair | Public and private keys used for authentication. |
| Public IP | Address used for external network communication. |
| Private IP | Address used for private network communication. |
| SSH | Secure Shell protocol for remote connections. |
| chmod 600 | Restricts file access to the owner. |
| sudo | Executes commands with elevated privileges. |
| apt update | Refreshes package information. |
| Jenkins | DevOps automation server installed on EC2. |

---

## 31. Cloud Support / DevOps Interview Questions

### Q1. What is EC2?

EC2 stands for Elastic Compute Cloud. It is an AWS service that provides virtual servers in the cloud.

### Q2. Why do we use EC2?

We use EC2 to provision virtual servers without purchasing and managing the underlying physical server infrastructure ourselves.

### Q3. What are the five main EC2 instance categories?

General Purpose, Compute Optimized, Memory Optimized, Storage Optimized, and Accelerated Computing.

### Q4. What is an AWS Region?

An AWS Region is a geographical area where AWS operates its infrastructure.

### Q5. What is an Availability Zone?

An Availability Zone is an isolated location within an AWS Region that helps improve application availability and resilience.

### Q6. Why do we deploy applications across multiple Availability Zones?

To improve availability and reduce the impact of a failure in a single Availability Zone.

### Q7. What is latency?

Latency is the time taken for data or a request to travel between the client and the server.

### Q8. What is a key pair in EC2?

An EC2 key pair consists of a public key and a private key, commonly used to authenticate connections to an EC2 instance.

### Q9. Why should we protect the .pem file?

Because it contains the private key used for authentication. It should never be publicly exposed or uploaded to GitHub.

### Q10. What does chmod 600 do?

It gives the owner read and write permissions while removing permissions for the group and other users.

### Q11. What is SSH?

SSH stands for Secure Shell. It is a protocol used to securely connect to remote machines.

### Q12. What is the difference between a public IP and a private IP?

A public IP is used for external network communication, while a private IP is used for communication within private networks.

### Q13. What is sudo?

`sudo` allows an authorized user to execute commands with elevated privileges.

### Q14. How do you check whether Jenkins is running on Ubuntu?

I use:

```bash
systemctl status jenkins
```

### Q15. What happens when I stop an EC2 instance?

The compute usage stops, but other associated resources, such as EBS volumes, may continue generating charges.

---

## 32. Important Things I Should Remember

While practising EC2, I should follow these habits:

1. Always protect my private key.
2. Never upload `.pem` files to GitHub.
3. Choose the appropriate EC2 instance type.
4. Select a suitable AWS Region.
5. Understand the difference between Regions and Availability Zones.
6. Monitor AWS usage and billing.
7. Stop or delete resources when I no longer need them.
8. Use `sudo` carefully.
9. Check service status when troubleshooting Linux applications.
10. Configure only the network access required by my application.

---

## 33. My Final Understanding of EC2

I want to understand EC2 as a complete process rather than memorizing random definitions.

EC2 allows me to create virtual servers in AWS without purchasing physical hardware.

I first select an AWS Region, choose an operating system and instance type, configure storage and networking, and create a key pair.

After launching the instance, I get its IP addresses.

Then I connect to the Ubuntu server using SSH and my private key.

Once connected, I can manage the operating system, install dependencies, and deploy applications.

In today's practical, I used an EC2 instance to install Java and Jenkins.

### My Final Mental Model

```text
                   AWS
                    |
                    v
                   EC2
                    |
                    v
              Virtual Server
                    |
          ---------------------
          |                   |
          v                   v
       Region           Instance Type
          |                   |
          v                   v
    Availability Zone      CPU + RAM
          |
          v
     EC2 Instance
          |
          v
       Key Pair
          |
          v
      Public IP
          |
          v
         SSH
          |
          v
       Ubuntu
          |
          v
      Linux Commands
          |
          v
         Java
          |
          v
        Jenkins
          |
          v
    Browser Access
```

## Final Takeaway

The biggest thing I learned today is how to create a virtual server in AWS and use it to deploy an application.

I now understand EC2, its instance categories, Regions, Availability Zones, key pairs, IP addresses, SSH connections, and the basic process of installing Jenkins on an Ubuntu server.

**My main takeaway: EC2 = A virtual computer in AWS that I can configure, connect to, and use to run my applications.**

*Documented as part of my AWS and DevOps learning journey.*
