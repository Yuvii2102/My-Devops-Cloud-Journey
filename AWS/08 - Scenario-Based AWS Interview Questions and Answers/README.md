

# AWS Zero to Hero – Day 8: 10 Scenario-Based AWS Interview Questions and Answers

## 1. Introduction

Today, I learned 10 important scenario-based AWS interview questions from the topics I covered between Day 0 and Day 7.

In interviews, knowing definitions is not enough. Interviewers also want to know how I would handle real-world problems using AWS services.

The main topics covered today are:

- VPC
- Public and Private Subnets
- Route Tables
- Internet Gateway
- NAT Gateway
- Security Groups
- Network ACLs
- EC2
- Auto Scaling Groups
- Load Balancers
- IAM
- Bastion Host
- VPC Endpoints

Let's go through the questions one by one.

---

## Q1. How would you design a highly available and scalable VPC architecture for a two-tier application?

### My Understanding

First, I need to understand two important requirements:

- **High Availability:** The application should continue working even if one Availability Zone goes down.
- **Scalability:** The application should handle increasing traffic without affecting performance.

### My Approach

I would create a VPC with public and private subnets across two Availability Zones.

**Public Subnets:**
- Deploy an Application Load Balancer.
- Allow users to access the application through the Load Balancer.

**Private Subnets:**
- Deploy application EC2 instances.
- Use an Auto Scaling Group to manage the instances.

I would distribute the application instances across two Availability Zones.

### Architecture

```text
                  Internet
                     |
                     |
              Internet Gateway
                     |
             Load Balancer
                     |
          ---------------------
          |                   |
      AZ - 1A              AZ - 1B
          |                   |
     Public Subnet       Public Subnet
          |                   |
     Private Subnet      Private Subnet
          |                   |
        EC2-1               EC2-2
          |                   |
          ---------------------
             Auto Scaling Group
```

### Interview Answer

"I would create a VPC with public and private subnets across two Availability Zones. I would place an Application Load Balancer in the public subnets and deploy the application servers in the private subnets.

To achieve high availability, I would distribute the EC2 instances across multiple Availability Zones. To achieve scalability, I would use an Auto Scaling Group that can automatically increase or decrease the number of instances based on traffic or configured scaling policies."

### Important Points

- High Availability → Multiple Availability Zones.
- Scalability → Auto Scaling Group.
- Traffic Distribution → Load Balancer.
- Application Security → Private Subnets.

---

## Q2. Your organization has multiple subnets in a VPC. You want to restrict outbound internet access for resources in one subnet but allow it for another. How would you achieve this?

### My Understanding

In this scenario, I have multiple subnets, but I want to control which subnet can access the internet.

For example:

- Subnet A should have internet access.
- Subnet B should not have internet access.

### My Approach

I would check the route tables associated with both subnets.

A route table controls where network traffic is directed.

For example, a public subnet may have this route:

```text
Destination       Target
0.0.0.0/0         Internet Gateway
```

If I want to remove direct internet access from a subnet, I can remove its default route to the Internet Gateway.

If the subnet has another route to a NAT Gateway, I also need to check that route because it can still provide outbound internet access.

### Interview Answer

"I would identify the route table associated with the subnet where I want to restrict internet access. Then I would review its routes and remove the route that allows internet access, such as the default route to the Internet Gateway or NAT Gateway, depending on the configuration.

This would prevent resources in that subnet from accessing the internet through those gateways. I would also check the security groups and Network ACLs to make sure the required traffic is restricted."

### Important Points

- Route Tables → Control traffic routing.
- Internet Gateway → Provides internet connectivity for public subnet resources.
- NAT Gateway → Provides outbound internet connectivity for private subnet resources.
- Security Groups and NACLs → Control network traffic.

---

## Q3. EC2 instances in a private subnet need internet access for software updates. How would you allow internet access?

### My Understanding

Private EC2 instances do not have public IP addresses.

But sometimes they need internet access to:

- Download software packages.
- Install updates.
- Access external APIs.
- Download dependencies.

I should not make these instances directly accessible from the internet.

### My Approach

I would use a NAT Gateway.

I would place the NAT Gateway in a public subnet and associate it with an Elastic IP.

Then I would update the private subnet's route table.

Example:

```text
Destination       Target
0.0.0.0/0         NAT Gateway
```

### Architecture

```text
Private EC2 Instance
         |
         |
    NAT Gateway
    (Public Subnet)
         |
         |
    Internet Gateway
         |
         |
      Internet
```

### How Does NAT Gateway Work?

Suppose my private EC2 instance wants to download a software package.

1. The EC2 instance sends a request to the internet.
2. The request goes through the NAT Gateway.
3. The NAT Gateway translates the source private IP address to its public IP address.
4. The request reaches the internet.
5. The response comes back through the NAT Gateway to the private instance.

The external service sees the NAT Gateway's public IP rather than the private instance's private IP.

### Interview Answer

"I would create a NAT Gateway in a public subnet and associate an Elastic IP with it. Then I would update the route table of the private subnet and add a default route pointing to the NAT Gateway.

This allows private EC2 instances to initiate outbound internet connections without requiring public IP addresses or allowing direct inbound internet connections."

### Important Points

- NAT Gateway → Outbound internet access.
- Public Subnet → NAT Gateway placement.
- Private Subnet → Uses NAT Gateway.
- Elastic IP → Public IP associated with NAT Gateway.

---

## Q4. You have two EC2 instances in a VPC and want them to communicate with each other using private IP addresses. What steps would you take?

### My Understanding

Suppose I have two EC2 instances:

```text
Instance A
Private IP: 10.0.1.10

Instance B
Private IP: 10.0.2.20
```

I want Instance A to communicate with Instance B using private IP addresses.

### My Approach

First, I would check whether both instances are inside the same VPC.

If they are in the same VPC, I would check the following:

1. Both instances should have valid private IP addresses.
2. The route tables should allow communication between their subnets.
3. Security groups should allow the required inbound and outbound traffic.
4. Network ACLs should allow the required traffic.

By default, a VPC has a local route that allows communication between its subnets, provided network security rules allow it.

### What If the Instances Are in Different VPCs?

In that case, I can use **VPC Peering**.

VPC Peering allows two VPCs to communicate privately.

I need to:

1. Create a VPC Peering connection.
2. Accept the peering request.
3. Update the route tables in both VPCs.
4. Configure security groups and NACLs to allow the required traffic.

### Interview Answer

"First, I would check whether both EC2 instances are in the same VPC. If they are, I would verify the local route in the route table and check their security groups and Network ACLs.

If the instances are in different VPCs, I can establish a VPC Peering connection and update the route tables to allow private communication between them."

### Important Points

- Same VPC → Local route.
- Different VPCs → VPC Peering, if appropriate.
- Security Groups → Control instance-level traffic.
- Route Tables → Control traffic destinations.

---

## Q5. Your organization requires strict network access control for a VPC. How would you achieve this?

### My Understanding

In this scenario, the organization wants to improve network security and control which traffic is allowed or denied.

For this, I would use:

- Security Groups
- Network ACLs (NACLs)

### My Approach

**1. Security Groups**

Security Groups work at the EC2 instance or network interface level.

They are stateful, which means if an incoming request is allowed, the response traffic is automatically allowed.

I can configure:

- Inbound rules.
- Outbound rules.
- Allowed ports.
- Allowed IP addresses or security group sources.

**2. Network ACLs**

Network ACLs work at the subnet level.

They are stateless, which means I need to configure both inbound and outbound rules.

I can use NACLs to:

- Allow specific IP addresses.
- Deny specific IP addresses.
- Allow specific ports.
- Restrict traffic entering or leaving a subnet.

### Comparison

| Feature | Security Group | Network ACL |
|---|---|---|
| Level | Instance / Network Interface | Subnet |
| Type | Stateful | Stateless |
| Allow Rules | Yes | Yes |
| Deny Rules | No | Yes |
| Rule Evaluation | All applicable rules | Rules evaluated by number |
| Default Behavior | Allows no inbound traffic by default | Default NACL allows all traffic |

### Interview Answer

"I would use Security Groups and Network ACLs together.

Security Groups provide instance-level access control, while Network ACLs provide subnet-level access control. Security Groups are stateful, whereas Network ACLs are stateless.

Using both gives an additional layer of network security."

### Important Points

- Security Groups → Instance-level security.
- NACLs → Subnet-level security.
- Security Groups → Stateful.
- NACLs → Stateless.

---

## Q6. Your organization requires an isolated environment inside a VPC for sensitive workloads. How would you set it up?

### My Understanding

Sometimes an organization has sensitive applications or workloads that should not have direct internet access.

For example:

- Internal applications.
- Sensitive company data.
- Private backend services.

In this scenario, I need to create an isolated environment inside the VPC.

### My Approach

I would create a separate private subnet for those sensitive workloads.

I would make sure:

- There is no route to an Internet Gateway.
- There is no route to a NAT Gateway if outbound internet access is not required.
- Security Groups allow only the required traffic.
- Network ACLs provide additional subnet-level restrictions.
- Administrative access is restricted.

### Architecture

```text
              VPC
               |
      -------------------
      |                 |
 Public Subnet      Isolated Subnet
      |                 |
 Load Balancer      Sensitive EC2
      |                 |
      |              No Internet
      |
   Internet
```

An isolated subnet should not have a route to an Internet Gateway or NAT Gateway.

If administrators need access, I would use a controlled private access method, such as AWS Systems Manager, depending on the requirements.

### Interview Answer

"I would create a separate isolated private subnet inside the VPC for sensitive workloads. I would avoid adding routes to the Internet Gateway or NAT Gateway if internet access is not required.

I would also configure Security Groups and Network ACLs to restrict access and allow only the required internal communication."

### Important Points

- Isolated Subnet → No direct internet route.
- Security Groups → Restrict instance traffic.
- NACLs → Restrict subnet traffic.
- Private Access → Use controlled administrative access.

---

## Q7. Your application needs to access AWS services such as S3 securely from within a VPC. How would you achieve this?

### My Understanding

Suppose I have an EC2 instance inside a private subnet.

My application needs to access an S3 bucket.

I want this communication to happen without sending traffic through the public internet.

### My Approach

I would use a **VPC Endpoint**.

A VPC Endpoint allows resources inside a VPC to communicate with supported AWS services privately.

For example, I can create an S3 Gateway Endpoint.

### What Is an S3 Gateway Endpoint?

A Gateway Endpoint allows resources in a VPC to access Amazon S3 through the AWS network without requiring an Internet Gateway or NAT Gateway for that S3 traffic.

### Architecture

```text
Private EC2 Instance
         |
         |
    Route Table
         |
         |
  S3 Gateway Endpoint
         |
         |
      Amazon S3
```

### Interview Answer

"I would create an S3 Gateway VPC Endpoint and associate it with the route tables used by the private subnets.

This allows EC2 instances in those subnets to access S3 privately without requiring internet access through a NAT Gateway or Internet Gateway. I would also configure the required IAM permissions and S3 bucket policies."

### Important Points

- VPC Endpoint → Private connectivity to supported AWS services.
- S3 Gateway Endpoint → Used for private S3 access.
- IAM Policies → Control permissions.
- Bucket Policies → Control access to S3 buckets.

---

## Q8. What is the difference between Security Groups and Network ACLs?

### My Understanding

Both Security Groups and Network ACLs are used to control network traffic in AWS.

But they work at different levels.

### Security Groups

Security Groups work at the instance or network interface level.

They are stateful.

For example, if I allow incoming HTTP traffic on port 80, the response traffic is automatically allowed.

I don't need to create a separate outbound rule for that response.

### Network ACLs

Network ACLs work at the subnet level.

They are stateless.

This means I need to configure both inbound and outbound rules.

For example, if I allow outbound HTTP traffic, I also need to allow the corresponding inbound response traffic through the NACL.

### Comparison

| Feature | Security Groups | Network ACLs |
|---|---|---|
| Works At | Instance / Network Interface | Subnet |
| Stateful or Stateless | Stateful | Stateless |
| Allow Rules | Yes | Yes |
| Deny Rules | No | Yes |
| Rules | All applicable rules | Evaluated by rule number |
| Return Traffic | Automatically allowed | Must be explicitly allowed |

### Example

Suppose my EC2 instance wants to access `google.com` using HTTP.

**With Security Groups:**

If the outbound request is allowed, the response traffic is automatically allowed because Security Groups are stateful.

**With Network ACLs:**

I need to allow outbound traffic and also allow the corresponding inbound response traffic, including the required ephemeral port range.

### Interview Answer

"Security Groups work at the instance level, whereas Network ACLs work at the subnet level.

Security Groups are stateful, meaning return traffic is automatically allowed. Network ACLs are stateless, so I need to configure both inbound and outbound rules.

Security Groups support allow rules, while Network ACLs support both allow and deny rules."

### Important Points

- Security Groups → Instance-level.
- NACLs → Subnet-level.
- Security Groups → Stateful.
- NACLs → Stateless.
- Best Practice → Use both where appropriate.

---

## Q9. What is the difference between IAM Users, Groups, Roles and Policies?

### My Understanding

IAM stands for Identity and Access Management.

It helps me manage authentication and authorization in AWS.

- **Authentication:** Verifies who I am.
- **Authorization:** Determines what I am allowed to do.

Let's understand the four IAM components.

### 1. IAM Users

An IAM User represents an identity that can access AWS.

For example, when a new developer joins my organization, I can create an IAM User for that person.

### 2. IAM Groups

An IAM Group is a collection of IAM Users.

Instead of assigning permissions individually to every developer, I can create a group called `Developers` and attach the required policies to that group.

For example:

```text
Developers Group
       |
  ---------------
  |      |      |
User 1 User 2 User 3
```

When I update the group's permissions, its users inherit those permissions.

### 3. IAM Policies

IAM Policies define permissions.

They specify which actions are allowed or denied on which AWS resources.

For example, I can create a policy that allows users to read objects from an S3 bucket.

### 4. IAM Roles

IAM Roles provide temporary credentials to trusted users or AWS services.

For example, suppose an application running on an EC2 instance needs to access an S3 bucket.

Instead of storing AWS access keys inside the application, I can attach an IAM Role to the EC2 instance.

The application can then use the temporary credentials provided through the role.

### Comparison

| IAM Component | Purpose |
|---|---|
| User | Represents an individual identity |
| Group | Organizes users and manages their permissions together |
| Policy | Defines permissions |
| Role | Provides temporary credentials to trusted identities or services |

### Example

```text
IAM Group: Developers
        |
   IAM Users
        |
   IAM Policies
        |
  AWS Permissions
```

For an EC2 application:

```text
EC2 Instance
      |
      |
   IAM Role
      |
      |
  IAM Policy
      |
      |
   S3 Access
```

### Interview Answer

"IAM Users represent individual identities, and IAM Groups help manage permissions for multiple users together.

IAM Policies define what actions are allowed or denied on AWS resources.

IAM Roles provide temporary credentials to trusted users or AWS services. For example, if an EC2 application needs S3 access, I can attach an IAM Role to the instance instead of storing access keys inside the application."

### Important Points

- User → Identity.
- Group → Collection of users.
- Policy → Permissions.
- Role → Temporary credentials.

---

## Q10. You have EC2 instances in a private subnet that should not have direct internet access. However, administrators still need to access them securely. How would you set this up?

### My Understanding

In this scenario:

- EC2 instances are inside private subnets.
- They do not have public IP addresses.
- They should not be directly accessible from the internet.
- Administrators still need SSH access to manage them.

### My Approach

I would use a Bastion Host, also called a Jump Server.

I would create the Bastion Host inside a public subnet.

Then I would connect to the Bastion Host from my laptop and use it to access the private EC2 instances.

### Architecture

```text
              My Laptop
                  |
                  |
                 SSH
                  |
                  |
             Bastion Host
             Public Subnet
                  |
                  |
                 SSH
                  |
                  |
           Private EC2 Instance
             Private Subnet
```

### Steps

1. Create a Bastion Host in a public subnet.
2. Assign it a public IP address.
3. Allow SSH access to the Bastion Host only from trusted administrator IP addresses.
4. Configure the private EC2 security group to allow SSH from the Bastion Host security group.
5. Connect to the Bastion Host.
6. From there, connect to the private EC2 instance.

For Linux instances, I use SSH.

For Windows instances, I commonly use RDP.

### Advantages of Bastion Host

- Provides controlled access to private instances.
- Reduces direct exposure of application servers.
- Can help with logging and auditing.
- Provides a central point for administrative access.

For production environments, I can also consider AWS Systems Manager Session Manager to access private instances without managing SSH keys or exposing SSH access.

### Interview Answer

"I would create a Bastion Host in a public subnet and use it as an intermediate server to access EC2 instances in private subnets.

I would restrict SSH access to the Bastion Host to trusted administrator IP addresses and allow SSH to the private instances only from the Bastion Host security group.

This provides controlled administrative access without exposing the private EC2 instances directly to the internet."

### Important Points

- Bastion Host → Public Subnet.
- Application EC2 → Private Subnet.
- Linux → SSH.
- Windows → RDP.
- Security Groups → Restrict access.

---

# 11. Quick Revision – All 10 Questions

| No. | Scenario | Main AWS Concept |
|---:|---|---|
| 1 | Highly available and scalable VPC architecture | Multi-AZ, Auto Scaling, Load Balancer |
| 2 | Restrict internet access for a subnet | Route Tables |
| 3 | Private EC2 needs internet access | NAT Gateway |
| 4 | Two EC2 instances need private communication | Local Routes, Security Groups, VPC Peering |
| 5 | Strict network access control | Security Groups and NACLs |
| 6 | Isolated environment for sensitive workloads | Isolated Private Subnet |
| 7 | Private access to S3 | VPC Endpoint |
| 8 | Difference between Security Groups and NACLs | Stateful vs Stateless |
| 9 | Difference between IAM Users, Groups, Roles and Policies | IAM |
| 10 | Secure administrative access to private EC2 | Bastion Host |

---

# 12. My Final Understanding

Today, I learned that AWS interviews are not only about remembering definitions. I also need to understand how to apply AWS concepts to real-world situations.

The important concepts I revised today are:

- How to design a highly available VPC.
- How to control internet access using route tables.
- How private EC2 instances access the internet through NAT Gateway.
- How EC2 instances communicate using private IP addresses.
- How Security Groups and NACLs protect network resources.
- How to create isolated environments using private subnets.
- How VPC Endpoints provide private access to AWS services.
- How IAM Users, Groups, Roles and Policies work.
- How Bastion Hosts provide secure access to private instances.

My main takeaway is that I should not just memorize the answers. I should understand the problem, identify the AWS service that solves it, and explain why I would use that service.

That is how I can become more confident when answering scenario-based AWS interview questions.

