# AWS Zero to Hero – Day 1
## Introduction to AWS and Public Cloud

## 1. What I Learned

Today, I started learning about AWS and the concept of public cloud.

Before understanding AWS services, I wanted to understand what cloud actually means, why companies moved from traditional infrastructure to cloud platforms, and how AWS became one of the leading cloud providers.

The topics I covered today are:

1. What is Cloud Computing?
2. Traditional / On-Premises Infrastructure
3. What is a Data Center?
4. Problems with Physical Servers
5. Virtualization
6. Private Cloud
7. Public Cloud
8. Private Cloud vs Public Cloud
9. Why Public Cloud is Popular
10. AWS and its Services
11. Why AWS is Popular
12. Cloud Repatriation
13. Creating an AWS Account

---

## 2. What is Cloud Computing?

The simplest way I understand cloud computing is:

**Cloud computing means using computing resources over the internet without physically owning and managing the underlying infrastructure myself.**

For example, imagine I am a developer and I want to deploy an application.

Traditionally, I would need to purchase a physical server and manage everything myself.

But with cloud computing, I can simply request a server from a cloud provider like AWS.

### Traditional Approach

```text
Buy Physical Server
        |
        v
Create Data Center
        |
        v
Configure Networking
        |
        v
Provide Electricity and Cooling
        |
        v
Maintain Server
        |
        v
Deploy Application
```

### Cloud Approach

```text
        Me
         |
         v
        AWS
         |
         v
    EC2 Instance
         |
         v
    My Application
```

The main difference is that I don't need to physically purchase and maintain the server.

I can use computing resources provided by AWS over the internet.

---

## 3. Traditional / On-Premises Infrastructure

Before cloud computing became popular, organizations generally purchased their own physical servers.

For example, if a company needed 15 servers, it had to purchase those servers from hardware providers such as IBM or HP.

After purchasing them, the company had to install and manage the servers within its own infrastructure.

This is called **On-Premises Infrastructure**.

In simple words:

**On-Premises means the organization owns or controls the physical infrastructure and manages it at its own location or facility.**

---

## 4. What is a Data Center?

I understood a data center as a special building or room where physical servers and the infrastructure required to operate them are maintained.

A data center contains:

```text
Servers
   +
Networking
   +
Electricity
   +
Cooling Systems
   +
Temperature Control
   +
Physical Security
   +
Maintenance
```

Servers generate heat while operating, so proper cooling systems are necessary.

I also need to make sure:

- Electricity is available.
- Servers are protected.
- Network connectivity is working.
- Hardware is maintained.
- Physical security is maintained.

So, managing a data center requires a lot of money, effort, and maintenance.

---

## 5. Problems with Physical Servers

Now, I understood why traditional infrastructure can become expensive.

Let's consider an example.

Suppose my company purchases a physical server with:

```text
100 GB RAM
100 CPU Units
```

But my application requires only:

```text
1 GB RAM
1 CPU Unit
```

My application uses only a small portion of the available resources.

```text
Total RAM = 100 GB
Used RAM  = 1 GB

Unused RAM = 99 GB
```

Similarly, most of the CPU resources remain unused.

This creates resource wastage.

If the company needs more servers for additional applications, it may have to purchase more physical hardware.

This creates two major problems:

1. High infrastructure costs.
2. Poor resource utilization.

This is one of the problems that virtualization helps solve.

---

## 6. What is Virtualization?

To solve the resource wastage problem, the concept of virtualization was introduced.

Suppose I have one physical server with:

```text
Physical Server
100 GB RAM
100 CPU Units
```

Instead of running only one application directly on that server, I can divide its available resources and create multiple virtual machines.

For example:

```text
             Physical Server
             100 GB RAM
             100 CPU Units
                    |
          ---------------------
          |         |         |
          v         v         v
         VM1       VM2       VM3
          |         |         |
          v         v         v
        App 1     App 2     App 3
```

Each virtual machine behaves like an independent computer.

This allows me to run multiple applications on a single physical server.

### Simple Definition

**Virtualization means creating multiple virtual machines on top of a physical server so that the available hardware resources can be utilized more efficiently.**

For example, instead of purchasing 15 physical servers, I may be able to run 15 virtual machines on fewer physical servers, depending on the available resources and workload requirements.

---

## 7. How Does Virtualization Lead to Cloud Computing?

Now, imagine my organization has physical servers and uses virtualization technology.

A developer approaches the system administrator and says:

"I need five servers for my application."

The administrator can create five virtual machines.

```text
Developer
    |
    v
System Administrator
    |
    v
Virtualization Platform
    |
    +---- VM1
    |
    +---- VM2
    |
    +---- VM3
    |
    +---- VM4
    |
    +---- VM5
```

The administrator provides the required server details and IP addresses to the developer.

The developer doesn't necessarily need to know where the physical server is located.

They simply use the virtual machines.

The physical infrastructure works behind the scenes.

This is one of the important ideas behind cloud computing.

---

## 8. What is Private Cloud?

Now, imagine all the infrastructure belongs to my organization.

My organization owns and manages the infrastructure.

```text
My Organization
       |
       v
   Data Center
       |
       v
 Physical Servers
       |
       v
 Virtual Machines
       |
       v
  Applications
```

The infrastructure is dedicated to the organization rather than being generally available to other customers.

This is called a **Private Cloud**.

### Simple Definition

**Private Cloud is cloud infrastructure dedicated to and managed for a particular organization.**

The main thing I need to remember is:

**Private Cloud = Infrastructure dedicated to my organization.**

---

## 9. What is Public Cloud?

Now, this is where AWS comes into the picture.

Instead of every company building its own data center, cloud providers like AWS build and manage large-scale infrastructure.

AWS has data centers in different geographical regions around the world.

Customers can request computing resources from AWS whenever they need them.

For example, if I need a server, I can create an EC2 instance.

```text
       Developer
           |
           v
          AWS
           |
           v
     Request Server
           |
           v
      EC2 Instance
           |
           v
     My Application
```

An EC2 instance is a virtual server provided by AWS.

### Simple Definition

**Public Cloud means using computing infrastructure and services provided by cloud providers such as AWS, Microsoft Azure, and Google Cloud.**

---

## 10. Why is it Called Public Cloud?

I understood that public cloud providers make their infrastructure available to multiple customers.

For example:

```text
Company A --------|
Company B --------|
Company C --------|----> AWS
Company D --------|
Developer --------|
```

All these customers can use AWS services through their respective accounts.

Similarly, other public cloud providers include:

- Microsoft Azure
- Google Cloud Platform (GCP)
- Oracle Cloud
- DigitalOcean

The important point is that multiple customers can use the cloud provider's infrastructure, with their resources logically isolated according to the provider's architecture.

---

## 11. Private Cloud vs Public Cloud

This is an important concept for interviews.

| Private Cloud | Public Cloud |
|---|---|
| Infrastructure is dedicated to an organization. | Infrastructure is provided by a cloud provider to multiple customers. |
| Organization manages its infrastructure. | Cloud provider manages the underlying physical infrastructure. |
| Organization is responsible for data center maintenance. | Cloud provider maintains its data centers. |
| Requires infrastructure management. | Reduces the need to manage physical infrastructure. |
| Infrastructure is dedicated to the organization. | Resources are provisioned through the cloud provider. |

### Easy Way to Remember

**Private Cloud:**

"I build and manage the infrastructure for my organization."

**Public Cloud:**

"AWS manages the underlying infrastructure, and I use the resources provided by AWS."

---

## 12. Why is Public Cloud Popular?

Now, imagine a startup with 50 employees.

Suppose the company wants to build its own data center.

It needs:

```text
Physical Servers
Networking
Electricity
Cooling Systems
Security
Data Center Space
System Administrators
Server Maintenance
Patching
Monitoring
Hardware Replacement
```

This requires a lot of money and effort.

The company may also need a dedicated team to manage the infrastructure.

This becomes an additional responsibility for the organization.

There are two major challenges.

### 1. Cost

The company needs to spend money on:

- Physical servers.
- Networking equipment.
- Data center space.
- Electricity.
- Cooling systems.
- Hardware and other equipment.

### 2. Maintenance

The company needs people to:

- Maintain servers.
- Apply security patches.
- Monitor infrastructure.
- Handle hardware failures.
- Manage security.
- Maintain the data center.

For startups and medium-sized organizations, managing all these things can be difficult.

---

## 13. How Does Public Cloud Solve This Problem?

Instead of building everything from scratch, a company can create an AWS account and start using the required resources.

### Traditional Approach

```text
Company
   |
   v
Build Data Center
   |
   v
Purchase Servers
   |
   v
Configure Infrastructure
   |
   v
Maintain Everything
```

### Public Cloud Approach

```text
Company
   |
   v
Create AWS Account
   |
   v
Request Resources
   |
   v
Use AWS Services
```

AWS manages the underlying physical infrastructure.

The company can focus more on developing and deploying its applications rather than managing physical servers and data centers.

This is one of the major reasons why public cloud became popular.

---

## 14. What is an AWS Service?

I learned that AWS provides different services to customers.

A service is basically a capability provided by AWS to perform a particular task.

For example:

### Amazon EC2

Used for computing and virtual servers.

```text
EC2 = Virtual Server
```

### Storage Services

Used to store files, objects, and other data.

### Database Services

Used to create and manage databases.

### Amazon EKS

Used for managed Kubernetes clusters.

The basic idea I understood is:

**Instead of setting up and managing everything manually, I can use services provided by AWS to simplify infrastructure management.**

---

## 15. AWS vs Azure vs GCP

The three major cloud providers I learned about are:

```text
AWS
Azure
GCP
```

There are also other cloud providers, such as Oracle Cloud and DigitalOcean.

AWS is one of the major and widely adopted cloud platforms.

An important thing I understood is that the core cloud concepts are similar across different cloud providers.

For example:

- Virtual Machines
- Networking
- Storage
- Databases
- Security
- Containers
- Kubernetes

However, service names, interfaces, terminology, and implementation can differ.

For example:

| AWS | Azure | GCP |
|---|---|---|
| EC2 | Azure Virtual Machines | Compute Engine |

All three provide virtual machine capabilities, but the service names and implementations differ.

**My Understanding:** If I understand one cloud platform and its core concepts properly, learning another cloud platform becomes easier.

---

## 16. Why is AWS Popular?

One of the reasons discussed was AWS's early entry into commercial cloud computing.

AWS entered the cloud market early and gained a large customer base.

Many organizations started their cloud journey using AWS.

For example:

```text
Company
   |
   v
Starts Cloud Journey
   |
   v
Chooses AWS
   |
   v
Builds Applications
   |
   v
Continues Using AWS
```

Once a company builds its applications and infrastructure on a particular cloud platform, migrating everything to another platform can require significant time, effort, and cost.

This is one reason why many organizations continue using their existing cloud provider.

### Connection Between AWS and Job Opportunities

I also understood how AWS adoption is connected to cloud and DevOps jobs.

```text
More Companies Use AWS
         |
         v
More AWS Infrastructure
         |
         v
Need for Skilled Engineers
         |
         v
Cloud and DevOps Opportunities
```

This is one of the reasons I decided to learn AWS as part of my Cloud and DevOps journey.

---

## 17. Are AWS, Azure and GCP Completely Different?

No.

The core concepts are largely similar across these platforms.

For example:

```text
Cloud Computing
Virtual Machines
Networking
Storage
Databases
Security
Containers
Kubernetes
```

These concepts exist across different cloud providers.

However, the following things can differ:

- Service names.
- User interfaces.
- Terminology.
- Implementation.
- Configuration methods.

For example:

```text
AWS       Azure       GCP
 |          |          |
EC2         VM     Compute Engine
```

**My Understanding:** Learning the fundamentals of one cloud platform will make it easier to understand other cloud platforms.

---

## 18. What is Cloud Repatriation?

Normally, organizations move their workloads from traditional infrastructure to public cloud.

```text
On-Premises Infrastructure
          |
          v
      Public Cloud
```

But sometimes, organizations decide to move workloads back from public cloud to their own infrastructure.

```text
Public Cloud
      |
      v
On-Premises / Private Infrastructure
```

This process is called **Cloud Repatriation**.

### Simple Definition

**Cloud Repatriation means moving workloads from public cloud back to on-premises or private infrastructure.**

### Why Do Companies Move Back?

Some possible reasons include:

**1. Security Requirements**

Some organizations have specific security or compliance requirements.

**2. Cost**

Some companies may find that their cloud expenses are higher than expected for certain workloads.

**3. Business Requirements**

Some workloads may be more suitable for on-premises infrastructure.

The important thing I understood is that cloud repatriation does not mean every company is leaving AWS.

It simply means that some organizations may move particular workloads back to their own infrastructure when it makes more sense for their requirements.

---

## 19. Creating an AWS Account

At the end of Day 1, I started understanding the AWS account creation process.

The general registration flow is:

```text
Create AWS Account
        |
        v
Enter Email Address
        |
        v
Verify Email
        |
        v
Create Password
        |
        v
Select Account Type
        |
        v
Provide Contact Information
        |
        v
Add Payment Method
        |
        v
Complete Verification
        |
        v
AWS Account Created
```

### What is a Root User?

When I initially create an AWS account, AWS provides a primary identity called the **Root User**.

The root user has complete access to the AWS account.

Later, I will learn about IAM (Identity and Access Management), which helps manage users, permissions, and access to AWS resources.

---

## 20. Important AWS Billing Point

One important thing I need to remember while practising AWS is that adding a payment method does not mean every service is free.

If I use paid AWS resources or exceed applicable free usage allowances, AWS may charge my payment method according to its billing terms.

Therefore, I should always:

- Check whether a resource is eligible for free usage.
- Understand its pricing.
- Monitor my AWS billing.
- Avoid unnecessary paid resources.
- Delete resources when I finish practising.

I should develop good cost-management habits from the beginning of my AWS journey.

---

## 21. Quick Revision – Day 1

| Concept | What I Learned |
|---|---|
| Cloud Computing | Using computing resources over the internet. |
| Data Center | A facility where servers and supporting infrastructure are maintained. |
| On-Premises | Infrastructure owned or controlled and managed by an organization. |
| Virtualization | Creating multiple virtual machines using physical hardware. |
| Private Cloud | Cloud infrastructure dedicated to an organization. |
| Public Cloud | Cloud infrastructure provided by companies like AWS, Azure, and GCP. |
| AWS | Amazon's cloud computing platform. |
| Cloud Repatriation | Moving workloads from public cloud back to private infrastructure. |
| Root User | The primary identity created when an AWS account is opened. |

---

## 22. Important Interview Questions

### Q1. What is Cloud Computing?

Cloud computing means using computing resources such as servers, storage, databases, and networking over the internet without physically owning and managing the underlying infrastructure.

### Q2. What is a Data Center?

A data center is a facility that contains physical servers, networking equipment, storage systems, cooling systems, and other infrastructure required to operate computing resources.

### Q3. What is Virtualization?

Virtualization is the process of creating multiple virtual machines on a physical server to utilize hardware resources efficiently.

### Q4. What is Private Cloud?

Private cloud is cloud infrastructure dedicated to a particular organization.

### Q5. What is Public Cloud?

Public cloud is a cloud computing model where providers such as AWS, Azure, and GCP offer computing resources and services to multiple customers.

### Q6. What is the difference between Private Cloud and Public Cloud?

Private cloud infrastructure is dedicated to an organization, whereas public cloud infrastructure is provided by cloud providers to multiple customers.

### Q7. Why do companies use Public Cloud?

Companies use public cloud because it reduces the need to purchase physical servers, build data centers, and manage underlying physical infrastructure themselves.

### Q8. What is Cloud Repatriation?

Cloud repatriation is the process of moving workloads from public cloud back to on-premises or private infrastructure.

### Q9. What is AWS?

AWS (Amazon Web Services) is a cloud computing platform that provides services such as computing, storage, networking, databases, and security.

### Q10. What is a Root User in AWS?

The root user is the primary identity associated with an AWS account. It has full access to the account and should be protected carefully.

---

## 23. What I Actually Need to Remember From Day 1

I don't need to memorize every line. I need to understand how cloud computing evolved.

Initially, companies purchased physical servers and built their own data centers. This required a lot of money and maintenance.

Later, virtualization allowed multiple virtual machines to run on a single physical server, improving resource utilization.

Organizations could use this infrastructure to build private clouds.

Cloud providers like AWS, Azure, and GCP took this concept further by building and managing large-scale infrastructure and allowing customers to provision resources over the internet.

This became the public cloud model.

### My Day 1 Mental Model

```text
Physical Servers
       |
       v
   Data Center
       |
       v
Problems:
Cost + Maintenance + Resource Wastage
       |
       v
  Virtualization
       |
       v
Multiple Virtual Machines
       |
       v
   Private Cloud
       |
       v
Cloud Providers
       |
       v
AWS / Azure / GCP
       |
       v
   Public Cloud
       |
       v
Customers Provision Resources
```

---

## Final Takeaway

The biggest thing I learned today is how companies moved from traditional infrastructure to cloud computing.

I now understand why organizations use cloud platforms instead of building and maintaining everything themselves.

I also understood the basic differences between private cloud and public cloud, how virtualization works, why AWS became popular, and what cloud repatriation means.

**Day 1 Core Concept:**

Physical Infrastructure → Virtualization → Private Cloud → Public Cloud → AWS

*Documented as part of my AWS and DevOps learning journey.*
