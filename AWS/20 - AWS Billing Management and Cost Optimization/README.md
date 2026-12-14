# AWS Zero to Hero – Day 20 : AWS Billing Management and Cost Optimization

## Introduction

In Day 20 of the AWS Zero to Hero series, I learned about **AWS Billing Management, Resource Tracking and Cost Optimization**.

When working with AWS, one thing I must always be careful about is cloud cost.

Whether I am learning AWS, practising tutorials, building projects or working in an organization, AWS resources can generate charges.

For example:

- EC2 instances
- NAT Gateways
- EKS clusters
- Load Balancers
- EBS volumes
- Storage services

Even after completing a practical, I might forget to delete some resources. AWS will continue charging for resources that are still running or provisioned.

In this lesson, I learned:

1. How to identify AWS resources across different regions.
2. How to use AWS Tag Editor.
3. How to find resources using AWS CLI.
4. How to create AWS Budgets.
5. Best practices for managing AWS costs.
6. How Infrastructure as Code helps prevent forgotten resources.
7. How to identify and remove stale resources.

## 1. Why Is AWS Billing Management Important?

Suppose I am learning AWS and creating resources for different projects.

I create:
- An EC2 instance.
- An EKS cluster.
- A NAT Gateway.
- An Elastic IP.
- An Application Load Balancer.

After completing the practical, I delete the EC2 instance but forget to delete the NAT Gateway and other resources.

Even though I am no longer using the project, AWS can continue charging me for those remaining resources.

After some time, I receive a billing notification.

This is why checking AWS resources and monitoring billing is important.

### Important Point

Deleting an EC2 instance does not automatically mean that every related resource has been deleted.

For example, some EBS volumes, snapshots, Elastic IPs, NAT Gateways and load balancers may remain.

I should always verify the resources that are still present in my AWS account.

## 2. AWS Tag Editor – Finding Resources Across Regions

AWS provides a service called **Tag Editor** under Resource Groups.

Tag Editor helps me search for supported AWS resources across multiple regions.

This is useful when I create resources through the AWS Management Console and forget to delete some of them.

### Practical: Finding AWS Resources Using Tag Editor

Follow these steps:

**Step 1: Open Tag Editor**

1. Log in to the AWS Management Console.
2. Search for Tag Editor.
3. Open it from Resource Groups.

**Step 2: Select Regions**

Choose:

`All regions`

This helps search for resources across the regions included in the search.

**Step 3: Select Resource Types**

Choose:

`All supported resource types`

Why not select all resources?

Because Tag Editor does not support every AWS resource type. It supports many commonly used AWS resource types, but not every service.

**Step 4: Search Resources**

Click Search Resources.

AWS will display the matching resources across the selected regions.

### Example Output

Suppose I have created the following resources:

| Resource | Example |
|---|---|
| EKS Cluster | My Kubernetes Cluster |
| VPC | My Custom VPC |
| Security Group | Web Server SG |
| NAT Gateway | My NAT Gateway |
| IAM User | Developer User |
| EC2 Instance | Application Server |

I can review these resources and identify which ones are still required.

### Important: Not Every AWS Resource Is Chargeable

For example, creating a basic VPC does not normally generate a separate VPC usage charge.

However, resources associated with the VPC may generate charges.

Examples:

- NAT Gateway
- Certain public IPv4 addresses
- EC2 instances
- Load Balancers

Therefore, I should identify the actual billable resources instead of assuming every resource generates a charge.

### Deleting Unused Resources

If I find an unused NAT Gateway, I can open its resource page and delete it.

However, deletion may fail if dependent resources still exist.

For example, a NAT Gateway may be associated with route tables.

I need to understand these dependencies before deleting resources.

**My understanding:** Tag Editor is useful for discovering supported AWS resources that I might have forgotten across different regions.

## 3. Why Should Beginners Use Only One AWS Region?

When learning AWS, I should avoid creating resources in multiple regions unnecessarily.

For example, I can choose:

`ap-south-1` – Mumbai

If I create resources in multiple regions, it becomes harder to track everything.

I might forget that I created an EC2 instance or NAT Gateway in another region.

This can lead to unexpected billing.

### My Recommendation

While learning AWS:

1. Choose one region.
2. Create practice resources in that region.
3. Track the resources you create.
4. Delete unused resources.
5. Check billing regularly.

This makes resource management easier.

## 4. Finding AWS Resources Using AWS CLI

Apart from the AWS Management Console, I can also use AWS CLI to identify resources.

This is useful when I prefer working from the terminal or want to automate resource discovery.

### Step 1: Create AWS Access Credentials

To configure AWS CLI, I need appropriate credentials.

The lesson demonstrates creating an access key from the AWS security credentials section.

For an IAM user:

1. Open IAM.
2. Select the required IAM user.
3. Open Security Credentials.
4. Create an access key if required.
5. Securely store the Access Key ID and Secret Access Key.

**Security Note:** Prefer temporary credentials through IAM roles or IAM Identity Center where possible. Avoid using root account access keys or creating long-lived access keys unnecessarily.

### Step 2: Configure AWS CLI

Run:

```bash
aws configure
```

It asks for four values:

```text
AWS Access Key ID:
AWS Secret Access Key:
Default region name:
Default output format:
```

Example:

```text
AWS Access Key ID: YOUR_ACCESS_KEY
AWS Secret Access Key: YOUR_SECRET_KEY
Default region name: ap-south-1
Default output format: json
```

Never share your actual access keys or commit them to GitHub.

### Step 3: Find Resources Using Resource Groups Tagging API

Run:

```bash
aws resourcegroupstaggingapi get-resources --region ap-south-1
```

This command returns information about resources supported by the Resource Groups Tagging API in the selected region.

The output includes resource information and associated tags.

### Step 4: Save the Output as JSON

I can save the command output into a JSON file.

```bash
aws resourcegroupstaggingapi get-resources \
  --region ap-south-1 > test.json
```

Now I can inspect the JSON output and work with the resource information.

### Step 5: Find Resources Across Multiple Regions

Suppose I want to check resources in:

- ap-south-1
- us-east-1

I can use a shell loop:

```bash
for i in ap-south-1 us-east-1
do
    aws resourcegroupstaggingapi get-resources --region "$i"
done
```

This executes the command for both regions.

### Important Limitation

The Resource Groups Tagging API does not discover every AWS resource.

Some resource types may not be supported or may not appear unless they have been tagged.

Therefore, this command should be treated as a useful resource-discovery method, not a complete inventory of every resource in an AWS account.

## 5. AWS Budgets – Controlling Monthly Cloud Spending

Now suppose I am a student learning AWS.

I want to make sure my monthly AWS spending does not exceed $10.

How can I monitor this?

AWS provides a service called **AWS Budgets**.

AWS Budgets allows me to create spending limits and receive notifications when actual or forecasted costs reach configured thresholds.

### What Is AWS Budget?

An AWS Budget helps me monitor cloud spending against a defined amount.

For example:

I can create a monthly budget of $10.

AWS can notify me when my spending reaches certain thresholds.

### Practical: Creating a Monthly Budget

**Step 1: Open AWS Billing**

1. Log in to AWS.
2. Open Billing and Cost Management.
3. Select Budgets.

**Step 2: Create a Budget**

Choose the option to create a budget.

Select a monthly cost budget.

**Step 3: Set the Budget Amount**

For example:

```text
Budget Type: Monthly Cost Budget
Budget Amount: $10
```

**Step 4: Configure Email Notifications**

Enter the email address that should receive budget notifications.

**Step 5: Configure Thresholds**

The lesson demonstrates three notification thresholds.

| Threshold | Spending Amount |
|---|---:|
| 85% | $8.50 |
| 100% | $10 |
| Above 100% | More than $10 |

For a $10 budget:

- At 85%, AWS sends the first notification.
- At 100%, AWS sends another notification.
- Above 100%, AWS sends another notification.

**Step 6: Create the Budget**

Review the configuration and create the budget.

Now AWS can notify me when spending reaches the configured thresholds.

### What Is a Zero-Spend Budget?

AWS also provides a zero-spend budget option.

It is useful when I want to monitor whether my account incurs any spending.

However, while practising AWS, I will generally create resources that can generate charges.

Therefore, a small monthly budget may be more practical than expecting zero spending.

### Can AWS Budgets Stop Resources Automatically?

An important point to remember:

AWS Budgets primarily monitors spending and sends notifications.

Creating a budget does not automatically stop all resources when the spending limit is reached.

For automated actions, additional configurations are required.

## 6. AWS Budget Reports

AWS Budgets also supports budget reports.

These reports help teams understand spending over time.

In an organization, DevOps engineers can use budget reports to share cost information with management.

For example, a monthly report can help answer:

- How much did the organization spend?
- Which teams are consuming more resources?
- Is spending within the planned budget?
- Are there unexpected cost increases?

This is useful for organizations that need regular cloud cost reporting.

## 7. Best Practices for AWS Billing Management

Now let's understand the important practices that I should follow, especially when working in an organization.

### Best Practice 1: Prefer Infrastructure as Code

One of the biggest problems with creating resources manually through the AWS Management Console is that I might forget to delete something.

For example:

I create an EC2 instance, NAT Gateway, route tables and other resources through the UI.

After completing the practical, I delete some resources but forget the NAT Gateway.

AWS may continue charging for it.

Instead, organizations should use **Infrastructure as Code (IaC)**.

Examples:

- Terraform
- AWS CloudFormation
- AWS CDK

### Why Is IaC Better?

Suppose I create AWS infrastructure using Terraform.

After completing the project, I can run:

```bash
terraform destroy
```

Terraform uses its state and configuration to plan the destruction of the resources it manages.

It also considers resource dependencies.

This makes cleanup more manageable than manually deleting resources one by one.

However, I should still review the destroy plan and check for resources that were created outside Terraform or are not managed by the configuration.

**My understanding:** IaC helps reduce the chances of forgetting resources and makes infrastructure management more consistent.

### Best Practice 2: Follow the Principle of Least Privilege

Least privilege means giving users and services only the permissions they need to perform their tasks.

Suppose a new developer joins an organization.

Should I give that developer permission to:

- Create an EKS cluster?
- Create IAM users?
- Create S3 buckets?
- Delete EC2 instances?

Not necessarily.

The developer may only need permission to read certain resources or deploy an application.

Instead of providing unnecessary administrative permissions, I should follow least privilege.

### Example: Developer Access

| User | Required Permission |
|---|---|
| Developer | Read access to required resources |
| DevOps Engineer | Infrastructure management permissions |
| Senior Engineer | Permissions based on operational responsibilities |

The exact permissions should depend on job responsibilities.

### Using Jenkins Pipelines

The lesson also gives an example of using Jenkins pipelines to control resource creation.

For example:

- Jenkins pipeline for EC2 instance creation.
- Jenkins pipeline for IAM user creation.

Developers can be allowed to trigger only the pipelines they need.

This provides a controlled way of requesting infrastructure without giving everyone direct access to create resources.

**My understanding:** Least privilege improves security and helps prevent unnecessary or unauthorized resource creation.

## 8. Cost Optimization – Identifying Stale Resources

Another important responsibility of a DevOps Engineer is cost optimization.

Organizations sometimes create resources and forget to remove them.

These unused resources are commonly called stale or orphaned resources.

Examples:

- Unused EC2 instances.
- Unattached EBS volumes.
- Unused FSx storage.
- Unnecessary snapshots.
- Unused load balancers.

These resources can generate unnecessary charges.

### How Can I Automate Stale Resource Detection?

The lesson explains that I can use AWS Lambda with a Python script to identify unused resources.

### Example Architecture

```text
        CloudWatch Schedule
                |
                v
          AWS Lambda
                |
                v
        Python Script
                |
                v
       Identify Stale Resources
                |
         ----------------
         |              |
         v              v
      Amazon SNS     AWS API
         |              |
         v              v
     Send Email     Delete Resource
```

### Step 1: Create a Python Script

I can write a Python script that checks for unused AWS resources.

For example, the script can identify:

- Unused EC2 instances.
- Unattached EBS volumes.
- Unused storage resources.

### Step 2: Execute the Script Using Lambda

I can deploy the Python script as an AWS Lambda function.

Lambda can execute the script without requiring me to maintain a dedicated server.

### Step 3: Send Notifications Using SNS

After identifying stale resources, I can integrate the Lambda function with Amazon SNS.

SNS can send notifications to the responsible team.

For example:

```text
Subject: Unused AWS Resources Found

The following resources require attention:

1. Unattached EBS Volume
2. Unused EC2 Instance
3. Unused Storage Resource
```

### Step 4: Automatically Delete Resources

Instead of only sending notifications, I can also automate deletion.

The Lambda function can call the relevant AWS APIs to delete resources after checking the required conditions.

However, automatic deletion should be implemented carefully.

Before deleting anything, I should verify:

- Whether the resource is actually unused.
- Whether it is required by another application.
- Whether a backup is needed.
- Whether deletion is approved.
- Whether the resource is protected by organizational policies.

For production environments, notifying the responsible team before deletion is often safer.

### Step 5: Schedule the Lambda Function

I can use Amazon EventBridge to schedule Lambda execution.

For example, I can configure it to run every day or once a week.

This removes the need to trigger the function manually.

**My understanding:** Lambda, Python, SNS and EventBridge can work together to automate cost optimization.

## 9. What If I Accidentally Receive a Large AWS Bill?

The lesson also discusses what beginners can do if they accidentally incur a large bill.

Suppose I am learning AWS and accidentally forget to delete a resource.

After some time, I receive a bill that I cannot afford.

The suggested approach is to contact AWS Support and explain the situation honestly.

I can explain:

- I am a beginner learning AWS.
- I accidentally left some resources running.
- I did not understand the billing implications.
- I have now identified and removed the resources.

AWS Support may review the situation, but a billing waiver is not guaranteed.

I should not assume that AWS will automatically cancel charges.

**My understanding:** It is always better to prevent unexpected billing than to depend on a possible billing adjustment.

## 10. Azure Comparison

The lesson briefly compares AWS with Microsoft Azure.

Azure provides a feature called **Resource Groups**.

Resources can be organized into resource groups.

For example, I can create a resource group for a project and place related resources inside it.

When the project is completed, I can delete the resource group to delete its contained resources.

This can make cleanup easier.

However, I should verify dependencies and understand that some resources or related costs may exist outside the resource group.

## 11. Interview Questions and Answers

### Q1. Why is AWS billing management important?

AWS charges for resources according to their pricing models. If unused resources are not deleted, they can continue generating charges. Billing management helps monitor spending and avoid unexpected costs.

### Q2. What is AWS Tag Editor?

Tag Editor is a feature under AWS Resource Groups that helps search for supported resources across selected AWS regions and resource types.

### Q3. Can Tag Editor find every AWS resource?

No. Tag Editor supports many AWS resource types, but it does not cover every AWS service or resource.

### Q4. How can you find AWS resources using CLI?

I can use the AWS Resource Groups Tagging API:

```bash
aws resourcegroupstaggingapi get-resources --region ap-south-1
```

### Q5. What is AWS Budgets?

AWS Budgets is a service that helps monitor spending against configured budgets and sends notifications when spending reaches specified thresholds.

### Q6. What is a zero-spend budget?

It is a budget configuration used to monitor whether an account incurs spending.

### Q7. Does AWS Budgets automatically stop EC2 instances?

No. AWS Budgets primarily monitors spending and sends notifications. Additional configurations are required for automated actions.

### Q8. What is Infrastructure as Code?

Infrastructure as Code means defining and managing infrastructure using code instead of creating everything manually.

Examples include Terraform, CloudFormation and AWS CDK.

### Q9. How does Terraform help reduce unexpected cloud costs?

Terraform helps manage infrastructure through configuration files. When resources are no longer needed, `terraform destroy` can remove resources managed by the configuration after reviewing the execution plan.

### Q10. What is the principle of least privilege?

Least privilege means granting users and services only the permissions required to perform their tasks.

### Q11. How can AWS Lambda help with cost optimization?

Lambda can run scripts to identify unused resources, send notifications through SNS or perform approved cleanup actions.

### Q12. What is the role of EventBridge in cost optimization?

EventBridge can schedule Lambda functions to run periodically, allowing automated resource checks.

### Q13. What are stale resources?

Stale resources are resources that are no longer needed or actively used but still exist in the cloud environment.

### Q14. Give examples of AWS resources that can generate unexpected costs.

Examples include:

- NAT Gateways.
- EC2 instances.
- EBS volumes.
- Load Balancers.
- Elastic IP addresses and public IPv4 addresses.
- EKS clusters and related infrastructure.

## 12. Scenario-Based Interview Questions

### Scenario 1: You completed an AWS project but still received a bill. What would you do?

**Answer:**

I would open AWS Billing and Cost Management to understand the charges.

Then I would use Tag Editor and other service-specific consoles or APIs to identify remaining resources across regions.

I would check which resources are generating charges and delete the unused resources after verifying dependencies.

### Scenario 2: Your organization wants to restrict monthly AWS spending to $500. What would you do?

**Answer:**

I would create an AWS monthly cost budget of $500.

I would configure notifications at appropriate thresholds, such as 80%, 90% and 100%, so the responsible team receives alerts before and when the budget is reached.

### Scenario 3: Developers are creating unnecessary AWS resources. How would you control this?

**Answer:**

I would implement IAM least-privilege permissions and use Infrastructure as Code.

I could also provide controlled Jenkins pipelines for approved infrastructure creation so developers do not require unnecessary direct permissions.

### Scenario 4: Your organization has many unattached EBS volumes. How would you identify them?

**Answer:**

I would use AWS APIs or automation scripts to identify unattached EBS volumes.

I could run the checks through Lambda and schedule them using EventBridge.

I would notify the responsible team through SNS and remove confirmed unused volumes after approval.

### Scenario 5: Your organization wants to automate AWS cost optimization. What architecture would you suggest?

**Answer:**

I would use:

1. EventBridge to schedule checks.
2. Lambda to execute Python scripts.
3. AWS APIs to identify stale resources.
4. SNS to notify responsible teams.
5. Approved cleanup automation to remove confirmed unused resources.

This can reduce manual work and help control unnecessary cloud spending.

## 13. Quick Revision

| Topic | Important Point |
|---|---|
| AWS Billing | Tracks cloud spending |
| Tag Editor | Finds supported resources across regions |
| Resource Groups Tagging API | Retrieves information about supported tagged resources |
| AWS CLI | Manages AWS resources through commands |
| `aws configure` | Configures AWS CLI credentials and defaults |
| AWS Budgets | Monitors spending against budgets |
| Zero-Spend Budget | Monitors whether spending occurs |
| Infrastructure as Code | Manages infrastructure through code |
| Terraform Destroy | Removes resources managed by Terraform |
| Least Privilege | Gives only required permissions |
| Stale Resources | Unused resources that may still generate charges |
| AWS Lambda | Runs automated resource-checking scripts |
| Amazon SNS | Sends notifications |
| Amazon EventBridge | Schedules automated tasks |

## 14. Final Understanding

In this lesson, I learned that AWS billing management is an important responsibility for every Cloud and DevOps Engineer.

I understood how to:

- Find AWS resources using Tag Editor.
- Identify resources using AWS CLI.
- Monitor monthly spending using AWS Budgets.
- Use Infrastructure as Code to manage resources.
- Apply IAM least-privilege permissions.
- Identify stale resources using automation.
- Use Lambda, SNS and EventBridge for cost optimization.

The most important thing I learned is that deleting resources after completing a practical is not enough. I must verify that all the related resources have also been removed.

**My key takeaway:** Always monitor AWS billing, track resources across regions, use Infrastructure as Code, configure budgets and automate stale resource detection to avoid unnecessary cloud costs.
