

# AWS Zero to Hero – Day 7: Deploying an Application in Private Subnets Using VPC, Auto Scaling Group and Load Balancer

## 1. Introduction

Today, I learned how to implement a real-world AWS architecture by combining the concepts I learned in previous days.

In this project, I am deploying an application inside private subnets and accessing it through an Application Load Balancer.

I will use:

- Amazon VPC
- Public and Private Subnets
- Availability Zones
- Internet Gateway
- NAT Gateway
- Elastic IP
- EC2 Instances
- Auto Scaling Group
- Launch Template
- Bastion Host
- Application Load Balancer
- Target Groups
- Security Groups

The main goal is to understand how applications are deployed securely in a production-style AWS environment.

## 2. Project Architecture

The architecture contains one VPC with public and private subnets distributed across two Availability Zones.

```text
                         INTERNET
                            |
                            |
                     Internet Gateway
                            |
              ---------------------------
              |                         |
         Public Subnet A           Public Subnet B
              |                         |
        Load Balancer              NAT Gateway
              |                         |
              |                   Elastic IP
              |
       ---------------------
       |                   |
  Private Subnet A    Private Subnet B
       |                   |
    EC2 Instance        EC2 Instance
       |                   |
       ---------------------
          Auto Scaling Group
```

A Bastion Host is also created inside a public subnet to securely access EC2 instances in private subnets.

### How the architecture works

1. Users access the application through the Internet Gateway.
2. The traffic reaches the Application Load Balancer in the public subnets.
3. The Load Balancer forwards requests to EC2 instances in the private subnets.
4. The EC2 instances host the application.
5. If the private instances need internet access, they use the NAT Gateway.
6. The Bastion Host allows administrators to connect to private EC2 instances through SSH.

**Important:** The application servers are placed in private subnets, so they do not need public IP addresses.

## 3. Important Concepts Before Implementation

Before creating the architecture, I need to understand four important concepts.

### 3.1 Auto Scaling Group (ASG)

An Auto Scaling Group automatically manages the number of EC2 instances based on the configuration and scaling policies.

For example:

Suppose my application is running on two EC2 instances.

Each instance can handle 100 requests.

Now imagine that 200 requests increase to 400 requests.

The Auto Scaling Group can launch additional EC2 instances to handle the increased traffic, depending on the configured scaling policies.

Important configurations:

- **Desired Capacity:** The number of instances I want to maintain.
- **Minimum Capacity:** The minimum number of instances allowed.
- **Maximum Capacity:** The maximum number of instances allowed.

Example:

```text
Minimum Capacity = 2
Desired Capacity = 2
Maximum Capacity = 4
```

The Auto Scaling Group maintains the desired capacity and can scale out or scale in according to its configuration.

### 3.2 Load Balancer

A Load Balancer distributes incoming traffic across multiple servers.

For example, suppose two EC2 instances are hosting the same application.

```text
             Load Balancer
                   |
          -------------------
          |                 |
      EC2 Instance 1    EC2 Instance 2
```

If 100 requests arrive, the Load Balancer distributes them across the available instances.

The distribution does not necessarily have to be exactly 50-50. It depends on the load balancing algorithm and configuration.

Other features include:

- Path-based routing
- Host-based routing
- Health checks
- Traffic distribution

### 3.3 Bastion Host (Jump Server)

A Bastion Host is an EC2 instance placed in a public subnet.

It acts as an intermediate server that allows administrators to connect to EC2 instances inside private subnets.

Why do I need it?

Private EC2 instances do not have public IP addresses, so I cannot directly SSH into them from my local machine over the internet.

Instead, I follow this approach:

```text
My Laptop
    |
    | SSH
    |
Bastion Host
(Public Subnet)
    |
    | SSH
    |
Private EC2 Instance
(Private Subnet)
```

Advantages:

- Provides controlled access to private servers.
- Helps with logging and auditing.
- Reduces direct exposure of private instances.
- Provides a central point for SSH access.

### 3.4 Elastic IP

An Elastic IP is a static public IPv4 address provided by AWS.

Normally, an EC2 public IP address can change when an instance is stopped and started.

An Elastic IP remains associated with my AWS account until I release it or reassign it.

In this project, the Elastic IP is associated with the NAT Gateway.

It allows private instances to access the internet through the NAT Gateway's public IP address.

---

# 4. Step 1 – Create a VPC

First, I open the AWS Console.

1. Search for **VPC**.
2. Open the VPC service.
3. Click **Create VPC**.
4. Select **VPC and more**.

I am choosing VPC and more because AWS can automatically create the required networking resources.

### VPC Configuration

I configure the following:

| Configuration | Value |
|---|---|
| Name | AWS-prod-example |
| IPv4 CIDR | Default suggested CIDR |
| IPv6 | No IPv6 |
| Availability Zones | 2 |
| Public Subnets | 2 |
| Private Subnets | 2 |
| NAT Gateway | 1 per Availability Zone |
| VPC Endpoint | None |

For the project, I use two Availability Zones:

- us-east-1a
- us-east-1b

### Why Two Availability Zones?

In production environments, we use multiple Availability Zones for high availability.

Suppose one Availability Zone becomes unavailable.

The other Availability Zone can continue serving traffic.

```text
              AWS Region
                  |
          -----------------
          |               |
        AZ-1A           AZ-1B
          |               |
      Public Subnet   Public Subnet
          |               |
      Private Subnet  Private Subnet
```

This helps improve application availability.

### Resources Created by VPC and More

AWS creates the following resources:

- One VPC
- Two public subnets
- Two private subnets
- Route tables
- Internet Gateway
- NAT Gateways
- Elastic IP addresses

### Route Table Configuration

**Public Subnet Route Table**

The public subnet route table contains a route to the Internet Gateway.

```text
Destination        Target
0.0.0.0/0          Internet Gateway
```

This allows resources in the public subnet to communicate with the internet, subject to their networking and security configuration.

**Private Subnet Route Table**

The private subnet route table contains a route to the NAT Gateway for outbound internet access.

```text
Destination        Target
0.0.0.0/0          NAT Gateway
```

The private instances can use the NAT Gateway to initiate internet connections without requiring public IP addresses.

### Important: NAT Gateway

A NAT Gateway allows resources in private subnets to access the internet.

For example, a private EC2 instance might need to download software packages or access an external API.

The traffic flows like this:

```text
Private EC2 Instance
        |
        |
   NAT Gateway
        |
        |
     Internet
```

The NAT Gateway uses its public IP address for internet communication.

### Important: Elastic IP Limit

During VPC creation, I may receive an error saying that the maximum number of Elastic IP addresses has been reached.

If this happens:

1. Open the EC2 Console.
2. Search for Elastic IP addresses.
3. Check the previously allocated addresses.
4. Release unused Elastic IP addresses if they are no longer needed.
5. Retry VPC creation.

I should be careful because releasing an Elastic IP can affect resources that are using it.

Once the VPC is created, I verify the resources under the VPC console.

---

# 5. Step 2 – Create a Launch Template

Next, I need to create EC2 instances inside private subnets.

Instead of creating instances manually, I use an Auto Scaling Group.

An Auto Scaling Group requires a Launch Template.

A Launch Template contains the configuration required to launch EC2 instances.

### Why Do I Need a Launch Template?

It acts as a reusable configuration.

It contains details such as:

- AMI
- Instance type
- Key pair
- Security groups
- Storage configuration

The Auto Scaling Group uses this template whenever it launches new instances.

### Create Launch Template

1. Open the EC2 Console.
2. Find **Launch Templates**.
3. Click **Create launch template**.

Configure the following:

| Configuration | Value |
|---|---|
| Launch Template Name | AWS-prod-example |
| AMI | Ubuntu |
| Instance Type | Free-tier eligible instance type |
| Key Pair | Select an existing key pair |
| VPC | Newly created VPC |
| Security Group | Create a new security group |

### Security Group Configuration

I configure the security group for the application instances.

The project uses:

| Type | Port | Purpose |
|---|---:|---|
| SSH | 22 | SSH access |
| Custom TCP | 8000 | Python application |

The application will run on port 8000.

I should remember that opening SSH or application ports to anywhere is suitable only for a controlled demonstration, not a recommended production security configuration.

In production, I should restrict SSH access to the Bastion Host and application traffic to the Load Balancer security group.

After configuring everything, I click **Create launch template**.

---

# 6. Step 3 – Create an Auto Scaling Group

Now I create an Auto Scaling Group using the Launch Template.

1. Open the EC2 Console.
2. Find **Auto Scaling Groups**.
3. Click **Create Auto Scaling Group**.
4. Enter the Auto Scaling Group name.
5. Select the Launch Template created earlier.

### Choose VPC and Subnets

Select the VPC created in Step 1.

Under Availability Zones and subnets, select both private subnets:

- Private Subnet in us-east-1a
- Private Subnet in us-east-1b

**Important:** I select private subnets because my application EC2 instances should not be directly exposed to the internet.

### Load Balancer Configuration

For this practical, I will create and attach the Load Balancer separately.

So I do not attach a Load Balancer during Auto Scaling Group creation.

### Configure Group Size

I use the following example configuration:

| Configuration | Value |
|---|---:|
| Desired Capacity | 2 |
| Minimum Capacity | 2 |
| Maximum Capacity | 4 |

For this demonstration, I keep the scaling policies unconfigured.

I can configure scaling policies later based on CPU utilization or other metrics.

After completing the configuration, I create the Auto Scaling Group.

### Verify EC2 Instances

After a short wait:

1. Open the EC2 Console.
2. Click **Instances**.
3. Verify that two EC2 instances have been created.

Check the Availability Zone of each instance.

Expected result:

```text
EC2 Instance 1 → us-east-1a
EC2 Instance 2 → us-east-1b
```

Both instances should be inside private subnets.

They should not have public IP addresses.

---

# 7. Step 4 – Create a Bastion Host

Now I need to access the private EC2 instances and install my application.

But these instances do not have public IP addresses.

This is where the Bastion Host comes into the picture.

### Create Bastion Host

1. Open the EC2 Console.
2. Click **Launch Instance**.
3. Enter the name:

```text
Bastion Host
```

4. Select Ubuntu as the AMI.
5. Select an appropriate instance type.
6. Select the required key pair.
7. Configure the security group to allow SSH access.

### Important Network Configuration

Under Network Settings:

- Select the VPC created earlier.
- Select a public subnet.
- Enable Auto-assign Public IP.

The Bastion Host must be in the same VPC as the private instances so that it can communicate with them through the VPC network.

Now launch the instance.

After it starts, I should see three EC2 instances:

```text
Bastion Host
EC2 Instance 1
EC2 Instance 2
```

The Bastion Host has a public IP address, while the application instances remain private.

---

# 8. Step 5 – Copy the PEM File to the Bastion Host

I need to SSH from my laptop to the Bastion Host.

After that, I need to SSH from the Bastion Host to the private EC2 instances.

For this second connection, the Bastion Host needs access to the private instances' SSH key.

In this demonstration, I use the SCP command to copy the PEM file to the Bastion Host.

### What is SCP?

SCP stands for Secure Copy Protocol.

It is used to securely copy files between computers over SSH.

### Copy PEM File

From my local terminal, I use a command like this:

```bash
scp -i /path/to/bastion-key.pem \
/path/to/private-key.pem \
ubuntu@BASTION_PUBLIC_IP:/home/ubuntu/
```

Here:

- `scp` is the secure copy command.
- `-i` specifies the identity file used to connect to the Bastion Host.
- `/path/to/private-key.pem` is the PEM file for the private EC2 instances.
- `BASTION_PUBLIC_IP` is the public IP address of the Bastion Host.

After copying the file, I connect to the Bastion Host:

```bash
ssh -i /path/to/bastion-key.pem ubuntu@BASTION_PUBLIC_IP
```

Inside the Bastion Host, I check:

```bash
ls
```

I should see the copied PEM file.

**Security note:** Copying a private key onto a Bastion Host is demonstrated here to explain the SSH process. In production, I should prefer safer approaches such as SSH agent forwarding or AWS Systems Manager Session Manager, and avoid storing private keys on shared servers.

---

# 9. Step 6 – SSH From Bastion Host to Private EC2

Now I need the private IP address of one of my EC2 instances.

I can find it from the EC2 Console.

From the Bastion Host, I run:

```bash
ssh -i /home/ubuntu/private-key.pem ubuntu@PRIVATE_IP
```

For example:

```bash
ssh -i /home/ubuntu/private-key.pem ubuntu@10.0.1.109
```

If everything is configured correctly, I should connect to the private EC2 instance.

The complete SSH flow is:

```text
My Laptop
    |
    | SSH using Bastion key
    |
Bastion Host
    |
    | SSH using Private EC2 key
    |
Private EC2 Instance
```

Now I can install and run my application inside the private EC2 instance.

---

# 10. Step 7 – Deploy a Python Application

For this demonstration, I use a simple Python HTTP server.

First, I create an HTML file.

```bash
nano index.html
```

Inside the file, I add a simple HTML page.

For example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First AWS Project</title>
</head>
<body>
    <h1>My First AWS Project</h1>
    <p>This application is running inside a private subnet.</p>
</body>
</html>
```

Save the file.

Now I start the Python HTTP server:

```bash
python3 -m http.server 8000
```

My application is now running on port 8000.

I have deployed the application on only one EC2 instance.

I intentionally leave the second EC2 instance without the application for the initial demonstration.

This will help me understand how Target Group health checks work.

---

# 11. Step 8 – Create an Application Load Balancer

Now I need to allow users to access the application from the internet.

I use an Application Load Balancer.

### What is an Application Load Balancer?

An Application Load Balancer works at Layer 7 of the OSI model.

It supports HTTP and HTTPS traffic.

It can distribute traffic across multiple targets and supports features such as:

- Path-based routing
- Host-based routing
- Health checks

### Create Application Load Balancer

1. Open the EC2 Console.
2. Find **Load Balancers**.
3. Click **Create Load Balancer**.
4. Select **Application Load Balancer**.

Configure the following:

| Configuration | Value |
|---|---|
| Name | AWS-prod-example |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | Newly created VPC |
| Availability Zones | Both Availability Zones |
| Subnets | Both public subnets |

### Why Public Subnets?

The Load Balancer needs to receive incoming requests from users over the internet.

Therefore, I place it in public subnets.

The application EC2 instances remain in private subnets.

### Security Group

The Load Balancer needs permission to receive HTTP traffic.

I configure:

```text
Type: HTTP
Protocol: TCP
Port: 80
Source: 0.0.0.0/0
```

This allows internet users to access the HTTP listener.

For production applications, HTTPS should be configured with an appropriate TLS certificate.

---

# 12. Step 9 – Create a Target Group

A Target Group defines which resources should receive traffic from the Load Balancer.

In this project, my targets are the two EC2 instances created by the Auto Scaling Group.

### Create Target Group

1. Open the EC2 Console.
2. Find **Target Groups**.
3. Click **Create Target Group**.
4. Select **Instances** as the target type.

Configure:

| Configuration | Value |
|---|---|
| Target Group Name | AWS-prod-example |
| Protocol | HTTP |
| Port | 8000 |
| VPC | Newly created VPC |
| Health Check Protocol | HTTP |

The application is running on port 8000, so I configure the Target Group to use port 8000.

### Register EC2 Instances

Select both EC2 instances.

- EC2 Instance 1
- EC2 Instance 2

Add them as targets and create the Target Group.

Now the Target Group monitors the health of both instances.

**Important:** The Target Group port must match the port on which the application is running.

For this project:

```text
Application Port = 8000
Target Group Port = 8000
```

If I configure port 80 instead, but the application is running on port 8000, the health checks will fail.

---

# 13. Step 10 – Attach the Target Group to the Load Balancer

Now I connect the Target Group to the Application Load Balancer.

During Load Balancer creation, I configure the listener:

```text
Listener Protocol: HTTP
Listener Port: 80
Forward To: AWS-prod-example Target Group
```

The traffic flow becomes:

```text
User
 |
 |
Load Balancer
(Port 80)
 |
 |
Target Group
(Port 8000)
 |
 -------------------
 |                 |
EC2 Instance 1   EC2 Instance 2
```

The Load Balancer receives requests on port 80 and forwards them to the registered instances on port 8000.

After completing the configuration, I create the Load Balancer.

It may take a few minutes to become active.

---

# 14. Step 11 – Configure the Load Balancer Security Group

Initially, I may not be able to access the Load Balancer from the internet.

One possible reason is that its security group does not allow incoming HTTP traffic.

To fix this:

1. Open the EC2 Console.
2. Find Security Groups.
3. Select the Load Balancer security group.
4. Open Inbound Rules.
5. Click Edit Inbound Rules.
6. Add an HTTP rule.

Configure:

```text
Type: HTTP
Protocol: TCP
Port: 80
Source: 0.0.0.0/0
```

Save the rules.

After the configuration is applied, the Load Balancer should be able to receive HTTP requests from the internet.

---

# 15. Step 12 – Access the Application Through the Load Balancer

Now I go to the Load Balancer section.

1. Select my Application Load Balancer.
2. Copy its DNS name.
3. Open a browser.
4. Paste the DNS name.

For example:

```text
http://my-load-balancer.amazonaws.com
```

If everything is configured correctly, I should see my HTML page.

The request follows this path:

```text
Browser
   |
   |
Internet Gateway
   |
   |
Application Load Balancer
   |
   |
Target Group
   |
   |
Private EC2 Instance
   |
   |
Python Application
   |
   |
HTML Response
```

This demonstrates how users can access an application hosted inside private subnets without directly exposing the application servers to the internet.

---

# 16. Understanding Target Group Health Checks

This is an important concept I learned during the practical.

Initially, I deployed the Python application on only one EC2 instance.

The second EC2 instance did not have the application running.

When I checked the Target Group, I noticed:

```text
EC2 Instance 1 → Healthy
EC2 Instance 2 → Unhealthy
```

### Why Does This Happen?

The Target Group continuously performs health checks on registered targets.

It checks whether the application is responding correctly on the configured port and health check path.

In this project:

- One instance has the Python application running on port 8000.
- The other instance does not have the application running.

Therefore, one instance becomes healthy and the other becomes unhealthy.

By default, the Load Balancer forwards traffic to healthy targets.

That is why I kept receiving the response from the first instance.

### How Can I Demonstrate Load Balancing?

I can deploy a different HTML page on the second EC2 instance.

For example:

**EC2 Instance 1:**

```html
<h1>This is my first AWS project</h1>
```

**EC2 Instance 2:**

```html
<h1>This is my second AWS project</h1>
```

Now both instances should run the Python application on port 8000.

The Target Group should show:

```text
EC2 Instance 1 → Healthy
EC2 Instance 2 → Healthy
```

When I access the Load Balancer DNS name, requests can be distributed across both healthy instances.

I can observe different responses from the two instances.

This is a practical way to understand Load Balancing.

---

# 17. Complete Project Architecture and Traffic Flow

Now I can understand the complete architecture.

### Incoming Traffic

```text
Internet User
     |
     |
Internet Gateway
     |
     |
Application Load Balancer
(Public Subnet)
     |
     |
Target Group
     |
     |
-------------------------
|                       |
Private EC2 1       Private EC2 2
|                       |
Application          Application
```

### Outgoing Traffic From Private Instances

If an application inside a private subnet needs to access the internet:

```text
Private EC2 Instance
        |
        |
   NAT Gateway
        |
        |
   Elastic IP
        |
        |
     Internet
```

### Administrative Access

```text
My Laptop
    |
    |
Bastion Host
(Public Subnet)
    |
    |
Private EC2 Instance
```

These are three different traffic flows that I should understand:

1. Users access applications through the Load Balancer.
2. Private instances access the internet through the NAT Gateway.
3. Administrators access private instances through the Bastion Host.

---

# 18. Important Troubleshooting

During this practical, I may face different issues.

### Problem 1: Elastic IP Limit Reached

**Possible reason:** My AWS account has reached its Elastic IP allocation limit.

**Solution:**

- Open EC2.
- Go to Elastic IP addresses.
- Check unused addresses.
- Release addresses that are no longer required.
- Retry VPC creation.

### Problem 2: Private EC2 Instance Does Not Have a Public IP

This is expected.

The application instances are inside private subnets.

I should connect through the Bastion Host instead.

### Problem 3: Cannot SSH Into Private EC2

Check:

- Is the Bastion Host running?
- Is it in the same VPC?
- Is the private EC2 instance running?
- Is the correct private IP being used?
- Is the correct PEM key available?
- Does the private instance security group allow SSH from the Bastion Host security group?
- Are the SSH key permissions correct?

### Problem 4: Load Balancer Is Not Accessible

Check:

- Is the Load Balancer active?
- Is it internet-facing?
- Is it deployed in public subnets?
- Is the Internet Gateway attached?
- Does the Load Balancer security group allow HTTP traffic on port 80?
- Are the subnet route tables configured correctly?

### Problem 5: Target Group Shows Unhealthy Instances

Check:

- Is the application running?
- Is the application listening on port 8000?
- Is the Target Group using port 8000?
- Is the health check path correct?
- Does the EC2 security group allow traffic from the Load Balancer security group?
- Is the application returning a successful health check response?

Useful commands:

```bash
# Check whether the Python server is running
ps aux | grep http.server
```

```bash
# Check listening ports
sudo ss -tulnp
```

```bash
# Test the application locally
curl http://localhost:8000
```

---

# 19. Important Commands Used in This Project

| Command | Purpose |
|---|---|
| `ssh -i key.pem user@IP` | Connect to a server using SSH |
| `scp -i key.pem file user@IP:/path` | Securely copy a file |
| `ls` | List files and directories |
| `chmod 400 key.pem` | Restrict private key permissions |
| `nano index.html` | Create or edit an HTML file |
| `python3 -m http.server 8000` | Start a simple Python HTTP server on port 8000 |
| `ps aux` | View running processes |
| `ss -tulnp` | View listening network ports |
| `curl http://localhost:8000` | Test the local application |

---

# 20. Quick Revision

| AWS Service / Concept | What I Learned |
|---|---|
| VPC | Creates an isolated network in AWS |
| Public Subnet | Hosts resources that need direct internet connectivity |
| Private Subnet | Hosts resources that should not be directly accessible from the internet |
| Availability Zone | Helps improve availability |
| Internet Gateway | Enables internet connectivity for resources in public subnets |
| NAT Gateway | Allows private resources to initiate internet connections |
| Elastic IP | Provides a static public IPv4 address |
| Launch Template | Stores EC2 launch configuration |
| Auto Scaling Group | Automatically manages EC2 instance capacity |
| Bastion Host | Provides SSH access to private instances |
| Application Load Balancer | Distributes HTTP/HTTPS traffic |
| Target Group | Defines the targets that receive Load Balancer traffic |
| Health Check | Checks whether a target is healthy |

---

# 21. Interview Questions and Answers

### Q1. Why do we use public and private subnets?

Public subnets are used for resources that need direct internet connectivity, such as an internet-facing Load Balancer.

Private subnets are used for application servers and other resources that should not be directly exposed to the internet.

### Q2. Why do we use two Availability Zones?

We use multiple Availability Zones to improve high availability.

If one Availability Zone becomes unavailable, resources in another Availability Zone can continue serving traffic.

### Q3. What is an Auto Scaling Group?

An Auto Scaling Group automatically manages the number of EC2 instances based on configured capacity and scaling policies.

It helps applications handle changing traffic.

### Q4. What is a Launch Template?

A Launch Template stores the configuration required to launch EC2 instances, such as AMI, instance type, key pair, and security groups.

### Q5. Why do we use a Bastion Host?

A Bastion Host provides a controlled way to connect to EC2 instances inside private subnets.

It acts as an intermediate server for SSH access.

### Q6. What is a NAT Gateway?

A NAT Gateway allows instances in private subnets to initiate connections to the internet without requiring public IP addresses.

### Q7. What is an Elastic IP?

An Elastic IP is a static public IPv4 address that can be associated with AWS resources.

### Q8. Why do we use an Application Load Balancer?

An Application Load Balancer distributes HTTP and HTTPS requests across multiple targets.

It also supports path-based routing, host-based routing, and health checks.

### Q9. What is a Target Group?

A Target Group contains the registered targets, such as EC2 instances, to which the Load Balancer forwards traffic.

### Q10. What is a Health Check?

A Health Check monitors whether a target is working properly.

The Load Balancer uses the health status to decide which targets should receive traffic.

### Q11. Why can't I directly SSH into a private EC2 instance?

A private EC2 instance does not have a public IP address for direct internet access.

I can connect through a Bastion Host or use AWS Systems Manager Session Manager.

### Q12. What happens if one Availability Zone goes down?

Resources in another Availability Zone can continue serving traffic, provided the application and networking are configured for high availability.

---

# 22. Final Understanding

Today, I learned how different AWS services work together to create a secure and highly available application architecture.

The complete project flow is:

```text
Create VPC
    |
    |
Create Public and Private Subnets
    |
    |
Configure Internet Gateway and NAT Gateway
    |
    |
Create Launch Template
    |
    |
Create Auto Scaling Group
    |
    |
Launch EC2 Instances in Private Subnets
    |
    |
Create Bastion Host
    |
    |
SSH Into Private EC2
    |
    |
Deploy Python Application
    |
    |
Create Target Group
    |
    |
Create Application Load Balancer
    |
    |
Configure Security Groups
    |
    |
Access Application Through Load Balancer
```

The most important thing I learned is that **application servers do not need to be directly exposed to the internet.**

I can keep them inside private subnets and allow users to access them through a public Application Load Balancer.

I also understood how NAT Gateway, Bastion Host, Auto Scaling Group, and Target Groups work together in a real AWS deployment.

This practical helped me connect the AWS concepts I learned from Day 0 to Day 6 into one complete project.

