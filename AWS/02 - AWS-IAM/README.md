# AWS Zero to Hero – Day 2
## AWS IAM (Identity and Access Management)

## 1. What I Learned

Today, I learned about AWS IAM (Identity and Access Management).

Before this, I understood how to create an AWS account and use AWS services. But now I need to understand something important:

**Who can access my AWS account, and what are they allowed to do?**

This is where IAM comes in.

The two most important concepts I learned today are:

1. Authentication
2. Authorization

I also learned about IAM users, groups, policies, roles, and how to create an IAM user practically.

---

## 2. What is AWS IAM?

IAM stands for **Identity and Access Management**.

IAM is an AWS service that helps me control who can access AWS resources and what actions they are allowed to perform.

I can understand IAM with two main concepts:

```text
                 IAM
                  |
          -------------------
          |                 |
          v                 v
   Authentication     Authorization
          |                 |
     Who are you?     What can you do?
```

For example, if I have a company with 100 employees, I should not give everyone unrestricted access to my AWS account.

Instead, I should provide access according to their job responsibilities.

That's exactly why IAM is important.

---

## 3. What is Authentication?

Authentication means **verifying who someone is**.

For example, when I log in to AWS using my username and password, AWS verifies my identity.

```text
Username
    +
Password
    |
    v
Authentication
    |
    v
AWS verifies my identity
```

### Real-Life Example

Imagine I enter a bank.

The bank first asks me to prove my identity.

I provide my identification details, and the bank verifies whether I am a valid person.

This process is called authentication.

**My Understanding: Authentication = Who are you?**

---

## 4. What is Authorization?

Authorization means **checking what actions a person is allowed to perform**.

Suppose I successfully enter a bank.

That doesn't mean I can access every area inside the bank.

For example:

```text
Customer
   |
   +---- Customer Service Area
   |
   +---- Bank Vault (No Access)
   |
   +---- Employee Area (No Access)
```

I can access only the areas for which I have permission.

This is called authorization.

**My Understanding: Authorization = What can you do?**

---

## 5. Authentication vs Authorization

This is one of the most important differences I learned today.

| Authentication | Authorization |
|---|---|
| Verifies identity. | Verifies permissions. |
| Answers "Who are you?" | Answers "What can you do?" |
| Happens during login. | Determines access to resources and actions. |
| Uses credentials and identity verification. | Uses permissions and policies. |

### Easy Way to Remember

```text
Authentication = Who are you?

Authorization = What can you do?
```

---

## 6. Why Do We Need IAM in AWS?

Now, let's understand this with a company example.

Suppose my company has an AWS account.

Inside AWS, I have different services:

```text
              AWS Account
                   |
          -------------------
          |        |        |
         EC2       S3     Database
```

Imagine my company has 1,000 employees.

If I share the AWS root account credentials with everyone, it becomes extremely dangerous.

Anyone with unrestricted root access could accidentally or intentionally delete important resources.

For example:

```text
AWS Account
     |
     v
  Database
     |
     v
  DELETE
```

Similarly, someone could delete EC2 instances, S3 resources, or other important infrastructure.

Therefore, I should never share root credentials with everyone.

I need a proper access management system.

That's where IAM helps.

---

## 7. What is an IAM User?

An IAM user represents an identity that can be given AWS credentials and permissions.

For example, suppose employee 501 joins my company and needs AWS access.

Instead of sharing root credentials, I can create a separate IAM user.

```text
Employee 501
      |
      v
   IAM User
      |
      v
test-user-501
```

The employee can use their own credentials to access AWS.

However, simply creating a user does not automatically give that user access to every AWS service.

I need to provide the required permissions separately.

---

## 8. What are IAM Policies?

Now, suppose an employee asks me:

"I need access to S3, but I don't need access to EC2."

How do I control that?

This is where IAM policies come in.

**An IAM policy is a document that defines what actions are allowed or denied on specific AWS resources.**

For example:

```text
       IAM User
           |
           v
       IAM Policy
           |
           v
       S3 Read Access
```

If I attach an appropriate read-only policy, the user can perform the permitted read operations on S3.

But the user cannot perform actions that the policy does not allow.

### Example

```text
Read S3 Objects     → Allowed
Delete S3 Objects   → Not Allowed
```

This is how I can control user permissions.

---

## 9. What are IAM Groups?

Now imagine my company has four developers.

```text
User 501
User 502
User 503
User 504
```

All four developers need similar AWS permissions.

I could attach the same policies to each user individually.

But that would take more time.

Instead, I can create an IAM group.

For example:

```text
          Development Group
                  |
          -------------------
          |        |        |
         501      502      503      504
```

I can attach policies to the group, and its users receive the permissions assigned through that group.

### Why Are Groups Useful?

Suppose tomorrow all developers need EC2 access.

Without groups:

```text
User 501 → EC2 Policy
User 502 → EC2 Policy
User 503 → EC2 Policy
User 504 → EC2 Policy
```

With groups:

```text
Development Group
        |
        v
    Attach EC2 Policy
        |
        v
All group members receive
the group's permissions
```

This makes permission management easier.

**My Understanding: IAM groups help me manage permissions for multiple users collectively.**

---

## 10. What is an IAM Role?

Now, I learned another important IAM concept called IAM Role.

Suppose I have an application running on an EC2 instance.

The application needs permission to access an S3 bucket.

Instead of storing permanent AWS credentials inside the application, I can assign an IAM role to the EC2 instance.

The application can then obtain temporary credentials through that role.

```text
Application
     |
     v
 IAM Role
     |
     v
Temporary Credentials
     |
     v
 AWS Resources
```

Roles are not limited to applications running on EC2.

They can also be used by AWS services, external identities, and other AWS accounts when properly configured.

### My Understanding

**An IAM role provides permissions that a trusted entity can assume, commonly using temporary credentials.**

This is important in DevOps because tools and applications often need secure access to AWS.

For example:

```text
Jenkins  → AWS
Terraform → AWS
EC2      → AWS
CI/CD    → AWS
```

---

## 11. Main Components of IAM

Today, I learned about four important IAM components.

| Component | My Understanding |
|---|---|
| User | An identity that can access AWS. |
| Group | A collection of IAM users. |
| Policy | Defines permissions. |
| Role | Provides assumable permissions, commonly through temporary credentials. |

### Easy Way to Remember

```text
USER
  |
  v
Who is accessing AWS?

GROUP
  |
  v
Collection of users

POLICY
  |
  v
What actions are allowed?

ROLE
  |
  v
Assumable permissions
```

---

## 12. Understanding IAM Policy Structure

I also learned the basic structure of an IAM policy.

An IAM policy is generally written in JSON format.

Some important elements are:

- Version
- Statement
- Effect
- Action
- Resource

### 1. Effect

Defines whether an action is allowed or denied.

```text
Allow
Deny
```

### 2. Action

Defines which AWS operation is being controlled.

For example:

```text
s3:ListBucket
s3:GetObject
ec2:DescribeInstances
```

### 3. Resource

Defines which AWS resource the policy applies to.

For example, a particular S3 bucket.

### Simple Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-example-bucket"
    }
  ]
}
```

Here:

```text
Effect   → Allow
Action   → List S3 Bucket
Resource → Specific S3 Bucket
```

This is a simple example of an IAM policy.

---

## 13. AWS Managed Policy vs Custom Policy

I also learned that AWS provides predefined policies.

These are called AWS Managed Policies.

### AWS Managed Policy

AWS creates and maintains the policy.

For example:

```text
AmazonS3FullAccess
```

I can attach this policy to an IAM user or group.

### Customer Managed Policy

I can create my own policy according to my organization's requirements.

For example:

"I want this user to read objects from only one particular S3 bucket."

I can write a custom JSON policy to define those permissions.

| AWS Managed Policy | Customer Managed Policy |
|---|---|
| Created and maintained by AWS. | Created and managed by me. |
| Ready to use. | I define the permissions. |
| Example: AmazonS3FullAccess. | Example: Read access to a specific bucket. |

---

## 14. Practical – Creating an IAM User

After understanding the concepts, I learned how to create an IAM user using the AWS Management Console.

### Step 1: Login to AWS

I logged in to the AWS Management Console using my AWS account.

For the initial demonstration, I used the root account.

### Step 2: Search for IAM

Inside the AWS Console, I searched for:

```text
IAM
```

Then I opened Identity and Access Management.

### Step 3: Go to Users

I navigated to:

```text
IAM
 |
 v
Users
 |
 v
Create User
```

### Step 4: Enter User Details

For the practical, the username used was:

```text
test-user-501
```

I entered the username and selected the option to provide AWS Management Console access.

### Step 5: Set Password

AWS provides password options.

For the demonstration, I selected an auto-generated password and enabled the option requiring the user to create a new password at the next sign-in.

### Step 6: Create User Without Service Permissions

Initially, I created the IAM user without attaching any meaningful AWS service permissions.

The purpose was to understand authentication and authorization separately.

### Step 7: Login as IAM User

After creating the user, I logged out of the root account and logged in using the IAM user's credentials.

The user could successfully log in.

This means:

```text
Username + Password
        |
        v
Authentication Successful
```

However, when I tried accessing S3, I received an Access Denied message because the user did not have the required permissions.

This means:

```text
Authentication → Successful

Authorization → Not Granted
```

This practical helped me understand the difference between authentication and authorization.

---

## 15. Practical – Giving S3 Permissions

Now, I wanted to give the IAM user access to S3.

I logged back in using an administrative account and followed these steps:

```text
IAM
 |
 v
Users
 |
 v
test-user-501
 |
 v
Add Permissions
 |
 v
Attach Policy
```

For the demonstration, I attached:

```text
AmazonS3FullAccess
```

This is an AWS managed policy that provides broad S3 permissions.

After attaching the policy, I logged in again as the IAM user and checked S3 access.

Previously:

```text
S3 Access → Access Denied
```

After attaching the policy:

```text
S3 Access → Allowed
```

This happened because the user now had the required permissions.

**Important:** AmazonS3FullAccess provides broad permissions. In real projects, I should follow the principle of least privilege and grant only the permissions actually required.

---

## 16. What is an S3 Bucket?

During the practical, I also learned about S3 buckets.

Amazon S3 is an AWS storage service.

A bucket is a container used to store objects in Amazon S3.

For this practical, the bucket was mainly used to test whether the IAM user could access S3.

I will learn more about S3 in upcoming lessons.

---

## 17. Practical – Creating an IAM Group

Now, I understood how to manage permissions for multiple users.

Suppose I have four developers:

```text
test-user-501
test-user-502
test-user-503
test-user-504
```

I created a group called:

```text
Development
```

Then I added the users to that group.

```text
       Development Group
               |
       -------------------
       |    |    |    |
      501  502  503  504
```

After that, I attached the required policies to the group.

For example:

```text
Development Group
        |
        v
     S3 Policy
        |
        v
Users receive the
group's permissions
```

Now, instead of attaching the same policy individually to every developer, I can manage their permissions through the group.

---

## 18. What I Understood from the Practical

The practical demonstrated three important things.

### Before Attaching a Policy

```text
IAM User
    |
    v
Login Successful
    |
    v
Authentication Successful
    |
    v
Try Accessing S3
    |
    v
Access Denied
```

### After Attaching an S3 Policy

```text
IAM User
    |
    v
Login Successful
    |
    v
Authentication Successful
    |
    v
S3 Policy Attached
    |
    v
Required Authorization Granted
    |
    v
S3 Access Allowed
```

The main thing I understood is:

**Successfully logging in to AWS does not mean I automatically have permission to access every AWS service.**

---

## 19. Why is IAM Important for DevOps and Cloud Engineers?

As a DevOps or Cloud Engineer, I may need to manage access for developers, applications, and automation tools.

Some common responsibilities include:

- Creating and managing IAM users.
- Creating IAM groups.
- Attaching policies.
- Creating custom policies.
- Managing IAM roles.
- Providing secure access to AWS services.
- Following the principle of least privilege.

One important security practice I learned is:

**Never give users more permissions than they actually need.**

For example, if a developer only needs to read objects from S3, I should provide appropriate read permissions instead of giving full S3 access.

This helps reduce security risks.

---

## 20. Important AWS Security Practices

While learning IAM, I understood some important security habits:

1. Never share root account credentials.
2. Avoid using the root user for everyday activities.
3. Enable MFA for the root user.
4. Give users only the permissions they require.
5. Prefer IAM roles and temporary credentials for applications and workloads.
6. Review IAM permissions regularly.
7. Avoid hardcoding AWS access keys inside applications.

These practices help me manage AWS access more securely.

---

## 21. Day 2 – Quick Revision

| Concept | What I Remember |
|---|---|
| IAM | Identity and Access Management. |
| Authentication | Verifies who I am. |
| Authorization | Determines what I can do. |
| IAM User | Represents an identity in AWS. |
| IAM Group | Collection of IAM users. |
| IAM Policy | Defines permissions. |
| IAM Role | Provides assumable permissions. |
| AWS Managed Policy | Predefined policy maintained by AWS. |
| Custom Policy | Policy created according to specific requirements. |
| S3 Bucket | Container used to store S3 objects. |

---

## 22. Cloud Support / DevOps Interview Questions

### Q1. What is AWS IAM?

IAM stands for Identity and Access Management. It is an AWS service used to manage identities and control access to AWS resources.

### Q2. What is authentication?

Authentication is the process of verifying the identity of a user.

### Q3. What is authorization?

Authorization determines what actions an authenticated identity is allowed to perform.

### Q4. What is an IAM user?

An IAM user represents an identity that can be provided with AWS credentials and permissions.

### Q5. What is an IAM group?

An IAM group is a collection of IAM users. It helps me manage permissions for multiple users collectively.

### Q6. What is an IAM policy?

An IAM policy is a JSON document that defines which actions are allowed or denied on specific AWS resources.

### Q7. What is an IAM role?

An IAM role is an identity with permissions that can be assumed by trusted entities. It commonly provides temporary security credentials.

### Q8. Why do we use IAM groups?

We use IAM groups to manage permissions for multiple users without attaching the same policies individually.

### Q9. Why should we not share root credentials?

The root user has full access to the AWS account. Sharing its credentials increases the risk of accidental or unauthorized changes to important resources.

### Q10. What is the principle of least privilege?

The principle of least privilege means giving users, applications, and services only the minimum permissions required to perform their tasks.

### Q11. What is the difference between an IAM user and an IAM role?

An IAM user is an identity that can have long-term credentials, whereas an IAM role is assumed by a trusted entity and commonly provides temporary credentials.

### Q12. What happens if an IAM user can log in but cannot access S3?

It means authentication was successful, but the user does not have the required authorization to access S3.

---

## 23. My Final Understanding of IAM

I want to remember IAM with this simple example.

Suppose I create an IAM user.

```text
IAM User
    |
    v
Username + Password
    |
    v
Login Successful
    |
    v
Authentication
```

Now AWS knows who I am.

But AWS still needs to determine what I am allowed to do.

```text
IAM User
    |
    v
IAM Policy
    |
    v
Permissions
    |
    v
AWS Resources
```

For multiple users, I can use groups.

For applications and AWS services, I can use roles.

### My Final Mental Model

```text
                  AWS IAM
                     |
          -----------------------
          |                     |
          v                     v
   Authentication         Authorization
          |                     |
     Who are you?         What can you do?
          |                     |
       Identity               Policies
          |                     |
          v                     v
        Users               Permissions
          |
          v
        Groups

Applications / Services
          |
          v
       IAM Roles
          |
          v
 Temporary Credentials
          |
          v
      AWS Resources
```

## Final Takeaway

The biggest thing I learned today is that **IAM helps me control who can access AWS and what they are allowed to do.**

Authentication verifies my identity, while authorization determines my permissions.

I also learned how to create IAM users, manage groups, attach policies, and use roles for applications and services.

The practical made one thing very clear:

**Authentication = Who are you?**

**Authorization = What can you do?**

*Documented as part of my AWS and DevOps learning journey.*
