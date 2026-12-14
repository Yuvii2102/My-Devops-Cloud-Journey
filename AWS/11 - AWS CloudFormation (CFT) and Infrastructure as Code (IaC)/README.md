# AWS Zero to Hero – Day 11: AWS CloudFormation (CFT) and Infrastructure as Code (IaC)

## 1. Introduction to AWS CloudFormation

Today, I learned about **AWS CloudFormation**, which is an AWS service used to create, manage, and update infrastructure using templates.

Until now, I have created AWS resources manually using the AWS Management Console and AWS CLI.

But when I need to create multiple resources, managing everything manually becomes difficult.

For example, suppose I need to create:
- VPC.
- Public and private subnets.
- Route tables.
- Internet Gateway.
- EC2 instances.
- S3 buckets.
- Load balancers.

Instead of creating every resource manually, I can write a CloudFormation template and let AWS create the infrastructure for me.

CloudFormation uses the principles of **Infrastructure as Code (IaC)**.

## 2. What Is Infrastructure as Code (IaC)?

IaC stands for **Infrastructure as Code**.

Normally, developers write code to create applications.

For example:
- Java code creates Java applications.
- Python code creates Python applications.

But Infrastructure as Code follows a different approach.

Instead of manually creating infrastructure, I write code or configuration files that define the infrastructure I need.

For example, I can write a YAML file that describes:
- An EC2 instance.
- An S3 bucket.
- A VPC.
- Security groups.

An IaC tool reads this template and communicates with the cloud provider to create the required resources.

### Important Principles of IaC

Two important principles I learned are:

**1. Declarative**

Declarative means defining what I want instead of writing every individual step to achieve it.

For example, if I write a CloudFormation template that defines an EC2 instance and an S3 bucket, the template describes the infrastructure that should exist.

I do not need to manually specify every API call required to create those resources.

**2. Versioned**

The infrastructure templates should be stored in a version control system such as Git.

This allows me to:
- Track changes.
- View previous versions.
- Collaborate with team members.
- Perform code reviews.
- Roll back to earlier versions when needed.

### How IaC Works

```text
User
  |
  v
IaC Template
(YAML / JSON)
  |
  v
IaC Tool
  |
  v
Cloud Provider API
  |
  v
Cloud Infrastructure
```

For example, CloudFormation accepts a YAML or JSON template and uses AWS APIs to create the required infrastructure.

## 3. What Is AWS CloudFormation?

AWS CloudFormation is an Infrastructure as Code service provided by AWS.

It allows me to define AWS resources using YAML or JSON templates.

Instead of creating resources manually, I can write a template and submit it to CloudFormation.

CloudFormation reads the template and creates the required AWS resources.

### Important Points

- CloudFormation is an AWS-native IaC service.
- It supports YAML and JSON templates.
- It uses AWS APIs to create and manage resources.
- It supports infrastructure updates.
- It provides drift detection.
- It manages resources using stacks.

**Important:** CloudFormation is designed specifically for AWS infrastructure, unlike Terraform, which supports multiple cloud providers.

## 4. AWS CLI vs AWS CloudFormation

Both AWS CLI and CloudFormation can create and manage AWS resources, but their approaches are different.

| AWS CLI | AWS CloudFormation |
|---|---|
| Command-line tool | Infrastructure as Code service |
| Uses individual commands | Uses YAML or JSON templates |
| Useful for quick operations | Useful for managing infrastructure stacks |
| Good for scripting | Good for declarative infrastructure management |
| Commands are executed directly | CloudFormation processes templates |
| Does not provide template-based desired-state management by itself | Maintains infrastructure through stacks |

### When Should I Use AWS CLI?

Suppose my manager asks me to list all S3 buckets.

I can simply execute:

```bash
aws s3 ls
```

This is quick and easy.

### When Should I Use CloudFormation?

Suppose I need to create:
- VPC.
- Subnets.
- Route tables.
- EC2 instances.
- Security groups.
- Load balancer.

In this situation, I can write a CloudFormation template and create the complete infrastructure.

**My understanding:** I use AWS CLI for quick operations and CloudFormation when I want to define and manage infrastructure using IaC templates.

## 5. YAML vs JSON in CloudFormation

CloudFormation supports two template formats:

1. YAML.
2. JSON.

Both can define the same AWS infrastructure.

However, YAML is generally preferred for writing CloudFormation templates because it is easier to read and supports comments.

### YAML Example

```yaml
Resources:
  MyS3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-unique-bucket-name
```

### JSON Example

```json
{
  "Resources": {
    "MyS3Bucket": {
      "Type": "AWS::S3::Bucket",
      "Properties": {
        "BucketName": "my-unique-bucket-name"
      }
    }
  }
}
```

### Difference Between YAML and JSON

| YAML | JSON |
|---|---|
| Uses indentation | Uses curly braces and brackets |
| Easy to read | Can become lengthy |
| Supports comments | Does not support comments |
| Commonly used in DevOps tools | Commonly used in APIs and data exchange |
| Less punctuation | More punctuation |

### My Recommendation

I prefer YAML when writing CloudFormation templates because:
- It is readable.
- It supports comments.
- It is easier to maintain.
- It is widely used in DevOps tools such as Kubernetes and Ansible.

## 6. Features of AWS CloudFormation

CloudFormation provides several useful features.

### 6.1 Infrastructure Creation

The primary purpose of CloudFormation is to create AWS infrastructure using templates.

For example, I can define an EC2 instance and S3 bucket in one template.

CloudFormation will create both resources.

### 6.2 Drift Detection

Drift detection is one of the most important features of CloudFormation.

Let's understand this with an example.

Suppose I created an S3 bucket using CloudFormation and enabled bucket versioning.

After some days, another DevOps Engineer manually opens the AWS Console and disables versioning.

Now the actual AWS resource configuration is different from the configuration defined in my CloudFormation template.

This is called **configuration drift**.

CloudFormation provides a feature called Drift Detection to identify such differences.

It compares the expected configuration defined by the template with the actual configuration of supported resources.

For example:

| CloudFormation Template | Actual AWS Resource |
|---|---|
| Versioning: Enabled | Versioning: Suspended |

CloudFormation can identify this difference and report the resource as drifted.

This helps DevOps Engineers identify unexpected manual changes.

### Why Is Drift Detection Important?

- Identifies manual infrastructure changes.
- Helps maintain consistency.
- Improves infrastructure management.
- Helps detect unwanted configuration changes.
- Makes troubleshooting easier.

**Important:** Drift detection identifies differences. It does not automatically fix every drifted resource.

### 6.3 Stack Management

CloudFormation uses a concept called **Stacks**.

A stack is a collection of AWS resources that are managed together through a CloudFormation template.

For example, I can create one template containing:
- EC2 instance.
- S3 bucket.
- Security group.

When I submit this template to CloudFormation, it creates a stack containing these resources.

I can manage the resources through that stack.

### 6.4 Infrastructure Updates

If I need to modify my infrastructure, I can update the CloudFormation template and submit the changes.

CloudFormation evaluates the changes and updates the stack accordingly.

### 6.5 Reusability

I can reuse the same template for different environments or projects.

For example, I can create a template for an EC2 instance and use it for:
- Development.
- Testing.
- Staging.
- Production.

I can use parameters to provide different values for each environment.

## 7. Understanding CloudFormation Stack

A stack is the resource management unit in CloudFormation.

Let's understand the workflow:

1. I write a CloudFormation template.
2. I submit the template to CloudFormation.
3. CloudFormation creates a stack.
4. CloudFormation processes the template.
5. AWS resources are created.
6. I can manage and update the resources through the stack.

### Simple Architecture

```text
CloudFormation Template
       (YAML / JSON)
            |
            v
     CloudFormation
            |
            v
          Stack
            |
            v
    AWS Resources
    /     |      \
   EC2   S3     VPC
```

A stack can contain one or multiple AWS resources.

## 8. Components of a CloudFormation Template

CloudFormation templates follow a specific structure.

The main components are:

1. AWSTemplateFormatVersion.
2. Description.
3. Metadata.
4. Parameters.
5. Rules.
6. Mappings.
7. Conditions.
8. Transform.
9. Resources.
10. Outputs.

Not every section is mandatory.

**The Resources section is the only mandatory top-level section.**

Let's understand each component.

### 8.1 AWSTemplateFormatVersion

This specifies the CloudFormation template format version.

Example:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
```

It is the standard template format version used in CloudFormation.

### 8.2 Description

This explains what the template does.

Example:

```yaml
Description: This template creates an EC2 instance.
```

It helps other team members understand the purpose of the template.

### 8.3 Metadata

Metadata allows me to add additional information about the template.

For example:
- Project information.
- Team information.
- Template-related details.

Example:

```yaml
Metadata:
  Project: DevOps
  Owner: DevOps-Team
```

### 8.4 Parameters

Parameters allow users to provide values when creating or updating a stack.

For example, instead of hardcoding an EC2 instance type, I can define it as a parameter.

```yaml
Parameters:
  InstanceType:
    Type: String
    Default: t2.micro
```

Now I can provide a different instance type when creating the stack, subject to the template's allowed values and resource requirements.

Parameters make templates reusable.

### 8.5 Rules

Rules help validate parameter combinations before CloudFormation creates or updates a stack.

For example, I can define rules to ensure that certain parameter values are provided together or that the selected values satisfy specific requirements.

This helps prevent invalid configurations.

### 8.6 Mappings

Mappings allow me to define fixed key-value mappings inside the template.

They are useful when I want to select values based on a particular condition, such as an AWS Region.

For example:

```yaml
Mappings:
  RegionMap:
    us-east-1:
      AMI: ami-example123
    ap-south-1:
      AMI: ami-example456
```

I can use these mappings to select a value based on the Region.

The AMI values above are placeholders, not real AMI IDs.

### 8.7 Conditions

Conditions allow me to control whether certain resources or properties are created based on specified conditions.

For example, I can create an EC2 instance only when the environment is Production.

### 8.8 Transform

Transform allows CloudFormation to process templates using macros or other supported transformations.

It is also used with AWS SAM to define serverless applications.

I will understand this better when learning AWS serverless services.

### 8.9 Resources

Resources is the most important section of a CloudFormation template.

It defines the AWS resources that I want CloudFormation to create.

Examples:
- EC2 instance.
- S3 bucket.
- VPC.
- Security group.
- Load balancer.

Example:

```yaml
Resources:
  MyS3Bucket:
    Type: AWS::S3::Bucket
```

Here:
- `MyS3Bucket` is the logical resource name.
- `AWS::S3::Bucket` specifies the actual AWS resource type.

I can give the logical resource any valid name.

The resource type determines what CloudFormation creates.

I can define multiple resources inside the Resources section.

### 8.10 Outputs

Outputs allow me to return useful information after CloudFormation creates the stack.

For example, if I create an EC2 instance, I may want to display its instance ID or public IP address.

Example:

```yaml
Outputs:
  BucketName:
    Description: Name of the created S3 bucket
    Value: !Ref MyS3Bucket
```

This displays the bucket name as a stack output.

## 9. Understanding CloudFormation Documentation

I learned that I do not need to memorize every CloudFormation property.

AWS provides detailed official documentation.

Documentation:

https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html

Two important sections are:

**1. Working with Templates**

This section explains:
- Template formats.
- Template structure.
- Template anatomy.
- Template examples.

**2. Resource and Property Reference**

This section explains the properties supported by individual AWS resources.

For example, if I want to create an EC2 instance, I can search for:

`AWS::EC2::Instance`

If I want to create an S3 bucket, I can search for:

`AWS::S3::Bucket`

I can find:
- Resource type.
- Supported properties.
- Required properties.
- Optional properties.
- Example templates.

My approach is to use the official documentation whenever I write a new CloudFormation template.

## 10. Practical 1: Creating an S3 Bucket Using CloudFormation Designer

Now, I will create an S3 bucket using CloudFormation.

For this practical, I will use the AWS CloudFormation Designer.

### Step 1: Open CloudFormation

1. Log in to the AWS Management Console.
2. Search for CloudFormation.
3. Open the CloudFormation service.
4. Click on **Create stack**.

### Step 2: Open CloudFormation Designer

CloudFormation provides an option called **Create template in Designer**.

Designer provides a visual interface where I can add AWS resources and generate a CloudFormation template.

### Step 3: Select S3 Bucket

1. Open the resource section.
2. Search for S3.
3. Select the S3 bucket resource.
4. Drag it into the designer workspace.

The designer generates the corresponding template.

I can switch between JSON and YAML formats.

### Step 4: Understand the Generated Template

The generated YAML template looks similar to this:

```yaml
Resources:
  MyS3Bucket:
    Type: AWS::S3::Bucket
```

Now I can add the bucket name.

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: My first CloudFormation template

Resources:
  MyS3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-unique-bucket-name
```

The bucket name must be globally unique.

### Step 5: Save the Template

I can save this YAML file on my local machine.

For example:

`template.yaml`

### Step 6: Create a Stack

1. Return to CloudFormation.
2. Click **Create stack**.
3. Select the option to use an existing template.
4. Upload the local YAML file.
5. Click Next.

### Step 7: Provide Stack Details

Enter a stack name.

For example:

`MyS3BucketStack`

If the template does not contain parameters, I do not need to provide any parameter values.

Click Next.

### Step 8: Configure Stack Options

I can configure additional stack options such as tags, permissions, and other settings.

For this basic practical, I can use the default settings.

Click Next and review the configuration.

### Step 9: Submit the Stack

Click **Submit**.

CloudFormation starts creating the stack.

I can monitor the Events tab to see the progress.

When the status becomes:

`CREATE_COMPLETE`

The stack has been created successfully.

### Step 10: Verify the S3 Bucket

1. Open the S3 service.
2. Go to Buckets.
3. Search for the bucket name.
4. Verify that the bucket was created.

This is how I created an S3 bucket using CloudFormation without manually creating it through the S3 console.

## 11. Practical 2: Understanding Drift Detection

Now, I will demonstrate how CloudFormation identifies changes made outside the template.

### Step 1: Create an S3 Bucket Using CloudFormation

I will use the following template:

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: S3 bucket with versioning enabled

Resources:
  MyS3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-unique-versioned-bucket
      VersioningConfiguration:
        Status: Enabled
```

This template creates an S3 bucket with versioning enabled.

### Step 2: Create a CloudFormation Stack

1. Open CloudFormation.
2. Click Create stack.
3. Upload the YAML template.
4. Enter a stack name.
5. Submit the stack.

Wait until the status becomes `CREATE_COMPLETE`.

### Step 3: Verify Bucket Versioning

1. Open S3.
2. Select the bucket.
3. Go to Properties.
4. Find Bucket Versioning.

It should show that versioning is enabled.

### Step 4: Manually Change the Configuration

Now, I will manually modify the bucket configuration through the S3 console.

I will suspend versioning.

This creates a difference between the CloudFormation template and the actual AWS resource.

### Step 5: Run Drift Detection

1. Open CloudFormation.
2. Select the stack.
3. Choose the drift detection option under stack actions.
4. Start drift detection.
5. Wait for the detection process to complete.

### Step 6: View Drift Results

CloudFormation should identify that the resource has drifted.

I can open the drift details to compare the expected and actual configurations.

| Expected Configuration | Actual Configuration |
|---|---|
| Versioning: Enabled | Versioning: Suspended |

This confirms that the S3 bucket configuration was changed outside CloudFormation.

### My Understanding

Drift detection is useful because it helps me identify unexpected changes made manually through the AWS Console or other methods.

As a DevOps Engineer, I can investigate the change and decide whether to update the template or restore the expected configuration.

## 12. Writing CloudFormation Templates Using VS Code

Now, I will understand how to write CloudFormation templates more easily using Visual Studio Code.

Instead of depending entirely on the AWS Console Designer, I can write YAML templates directly in VS Code.

Two useful extensions are:

### 12.1 YAML by Red Hat

This extension helps me write YAML files.

Features include:
- YAML validation.
- Syntax highlighting.
- Auto-completion.
- Error detection.
- Indentation support.

This is very useful because YAML depends heavily on correct indentation.

### 12.2 AWS Toolkit

AWS Toolkit is an extension for Visual Studio Code.

It helps developers and DevOps Engineers work with AWS services directly from VS Code.

It also provides CloudFormation-related assistance and integration with AWS.

### Installing the Extensions

1. Open Visual Studio Code.
2. Go to Extensions.
3. Search for `YAML`.
4. Install the YAML extension by Red Hat.
5. Search for `AWS Toolkit`.
6. Install AWS Toolkit.

Now I can create and edit YAML templates more comfortably.

## 13. Writing an EC2 CloudFormation Template

Now, I will understand how to write an EC2 instance template.

First, I need to understand the resource type.

For EC2, the CloudFormation resource type is:

`AWS::EC2::Instance`

### Example Template

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: Create an EC2 instance using CloudFormation

Resources:
  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-xxxxxxxx
      InstanceType: t2.micro
      KeyName: my-key-pair
      SecurityGroupIds:
        - sg-xxxxxxxx
      SubnetId: subnet-xxxxxxxx
```

### Understanding the Template

| Property | Purpose |
|---|---|
| `AWSTemplateFormatVersion` | Specifies the template format version |
| `Description` | Explains the template |
| `Resources` | Defines the AWS resources |
| `MyEC2Instance` | Logical name of the resource |
| `Type` | Specifies the EC2 resource type |
| `ImageId` | Specifies the AMI |
| `InstanceType` | Specifies the EC2 instance type |
| `KeyName` | Specifies the key pair |
| `SecurityGroupIds` | Specifies security groups |
| `SubnetId` | Specifies the subnet |

**Important:** The AMI ID, key pair, security group ID, and subnet ID are placeholders. I must replace them with valid values from my AWS account and selected Region.

The instance type must also be supported in the selected Availability Zone.

### How Do I Find These Properties?

I can open the official CloudFormation resource reference and search for:

`AWS::EC2::Instance`

It provides the supported properties and examples.

I do not need to memorize all the properties.

I can refer to the documentation whenever required.

## 14. Tips I Learned for Writing CloudFormation Templates

These are some useful practices I can follow:

1. Prefer YAML when starting with CloudFormation.
2. Use meaningful logical resource names.
3. Add a description to explain the template.
4. Use parameters instead of hardcoding values when templates need to be reused.
5. Use the official AWS documentation.
6. Check YAML indentation carefully.
7. Use VS Code extensions for auto-completion and validation.
8. Store templates in GitHub or another version control system.
9. Review templates before deploying them.
10. Clean up unused resources to avoid unnecessary AWS charges.

## 15. Terraform vs AWS CloudFormation

This is an important interview question.

Both Terraform and CloudFormation are Infrastructure as Code tools.

However, they have some differences.

| Feature | AWS CloudFormation | Terraform |
|---|---|---|
| Developed by | AWS | HashiCorp |
| Type | IaC tool | IaC tool |
| Cloud support | AWS-focused | Multiple cloud providers |
| Template language | YAML and JSON | HCL |
| Infrastructure management | AWS CloudFormation stacks | Terraform state and configuration |
| AWS integration | Native AWS service | Uses AWS provider |
| Multi-cloud support | No general multi-cloud provisioning | Yes |
| Drift detection | Built-in drift detection for supported resources | Plan can identify differences between configuration, state, and remote infrastructure |
| Resource management | CloudFormation stacks | Terraform configuration and state |

### When Should I Use CloudFormation?

I can use CloudFormation when:
- My organization mainly uses AWS.
- I want native AWS integration.
- My team already uses CloudFormation.
- I want to manage AWS resources using AWS-native IaC.

### When Should I Use Terraform?

I can use Terraform when:
- My organization works with multiple cloud providers.
- I need to manage AWS and Azure infrastructure.
- I want to manage hybrid or multi-cloud infrastructure.
- My team already uses Terraform.

### My Understanding

Terraform is useful for multi-cloud environments because it supports multiple providers.

CloudFormation is useful when an organization primarily works with AWS and wants to use AWS-native infrastructure management.

Both are important tools for DevOps Engineers.

**My learning priority:** I will focus on understanding CloudFormation fundamentals and also learn Terraform because it is widely used for infrastructure automation.

## 16. Interview Questions and Answers

### Q1. What is AWS CloudFormation?

AWS CloudFormation is an Infrastructure as Code service that allows us to create, manage, and update AWS resources using YAML or JSON templates.

### Q2. What is Infrastructure as Code?

Infrastructure as Code is an approach where we define and manage infrastructure using code or configuration files instead of creating resources manually.

### Q3. What is a CloudFormation stack?

A stack is a collection of AWS resources managed together using a CloudFormation template.

### Q4. Which template formats does CloudFormation support?

CloudFormation supports YAML and JSON.

### Q5. Which section is mandatory in a CloudFormation template?

The Resources section is mandatory. It defines the AWS resources that CloudFormation should create.

### Q6. What is drift detection?

Drift detection identifies differences between the configuration defined in a CloudFormation template and the actual configuration of supported AWS resources.

### Q7. What is the purpose of parameters?

Parameters allow users to provide values when creating or updating a stack. They make templates reusable.

### Q8. What is the purpose of outputs?

Outputs allow CloudFormation to display useful information after stack creation, such as an EC2 instance ID or S3 bucket name.

### Q9. What is the difference between YAML and JSON?

YAML uses indentation and supports comments, while JSON uses curly braces and brackets and does not support comments.

### Q10. What is the difference between AWS CLI and CloudFormation?

AWS CLI is used for executing commands and performing quick operations on AWS.

CloudFormation uses declarative templates to create and manage infrastructure.

### Q11. What is the difference between Terraform and CloudFormation?

CloudFormation is an AWS-native IaC service, while Terraform supports multiple cloud providers through its provider ecosystem.

### Q12. Can CloudFormation create multiple AWS resources using one template?

Yes. I can define multiple resources inside the Resources section of a single CloudFormation template.

## 17. Quick Revision

| Concept | What I Learned |
|---|---|
| IaC | Managing infrastructure using code |
| CloudFormation | AWS-native IaC service |
| YAML | Readable template format using indentation |
| JSON | Template format using key-value pairs |
| Stack | Collection of resources managed together |
| Parameters | Accept input values |
| Rules | Validate parameter combinations |
| Mappings | Store fixed key-value mappings |
| Conditions | Control resource creation |
| Resources | Define AWS resources |
| Outputs | Display useful resource information |
| Drift Detection | Identify configuration differences |
| AWS Toolkit | VS Code extension for AWS development |
| YAML Extension | Helps write and validate YAML |
| Terraform | Multi-cloud IaC tool |

## 18. My Final Understanding

Today, I learned about AWS CloudFormation and understood how Infrastructure as Code works.

I learned how CloudFormation uses YAML and JSON templates to create and manage AWS resources.

I also understood the importance of stacks, parameters, mappings, conditions, resources, outputs, and drift detection.

Practically, I created an S3 bucket using CloudFormation and tested drift detection by manually changing the bucket versioning configuration.

I also learned how to use VS Code extensions to write CloudFormation templates more easily.

Finally, I understood the difference between Terraform and CloudFormation and when to use each tool.

My main takeaway is that instead of creating infrastructure manually, I can define my required infrastructure in a template, store it in Git, review the changes, and deploy it using CloudFormation.

**Day 11 completed: AWS CloudFormation – Infrastructure as Code.**
