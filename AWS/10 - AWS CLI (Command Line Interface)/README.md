# AWS Zero to Hero – Day 10: AWS CLI (Command Line Interface)

## 1. Introduction to AWS CLI

Today, I learned about **AWS CLI**, which stands for **Amazon Web Services Command Line Interface**.

Until Day 9, I created AWS resources using the AWS Management Console (UI).

For example, I used the AWS Console to:
- Create EC2 instances.
- Create VPCs and their components.
- Create S3 buckets.
- Upload files to S3.
- Configure IAM users and permissions.

But there is one major problem with using the UI: **it is not automation-friendly.**

Let's understand this with an example.

Suppose my manager asks me to create:
- 10 VPCs.
- 20 S3 buckets.
- 15 EC2 instances.

If I create everything manually through the AWS Console, it will take a lot of time.

As a DevOps Engineer, I need to automate repetitive tasks and manage infrastructure efficiently.

This is where AWS CLI becomes useful.

## 2. Why Do We Need AWS CLI?

AWS provides APIs that allow us to interact with its services programmatically.

API stands for **Application Programming Interface**.

Using APIs, we can automate the creation, deletion, and management of AWS resources.

For example, instead of manually creating 10 EC2 instances through the console, I can write a script that sends requests to AWS.

This script can use AWS CLI commands to create the instances automatically.

### Two Ways to Interact with AWS

| AWS Console (UI) | AWS API |
|---|---|
| Interact manually | Interact programmatically |
| Click buttons and select options | Send requests using programs or tools |
| Less suitable for repetitive automation | Suitable for automation |
| Useful for learning and visual management | Useful for scripting and infrastructure management |

### What Is AWS CLI?

AWS CLI is a command-line tool provided by AWS.

It allows me to interact with AWS services directly from my terminal.

Instead of opening the AWS Console and clicking different options, I can execute commands to manage AWS resources.

For example:

```bash
aws s3 ls
```

This command lists the S3 buckets available in my configured AWS account.

## 3. Understanding How AWS CLI Works

AWS CLI acts as an abstraction layer between the user and AWS APIs.

Let's understand the workflow.

1. I enter an AWS CLI command in my terminal.
2. AWS CLI understands the command and its parameters.
3. It converts the request into an AWS API request.
4. AWS receives and processes the request.
5. AWS sends the response back.
6. AWS CLI displays the output in my terminal.

### Simple Architecture

```text
User
  |
  v
Terminal
  |
  v
AWS CLI Command
  |
  v
AWS CLI
  |
  v
AWS API
  |
  v
AWS Services
  |
  v
Response
  |
  v
Terminal Output
```

For example, when I execute:

```bash
aws s3 ls
```

AWS CLI understands that I want to list my S3 buckets.

It sends the request through the AWS API and displays the bucket information.

### Do I Need to Write API Code?

No.

Without AWS CLI, I could interact with AWS APIs directly using programming languages such as Python.

I would need to understand API requests, authentication, parameters, and response formats.

AWS CLI makes this easier.

I only need to:
- Install AWS CLI.
- Configure AWS credentials.
- Understand the required commands.
- Refer to AWS documentation.

## 4. Popular Tools Used for AWS Automation

There are different tools available to automate AWS infrastructure.

| Tool | Purpose |
|---|---|
| AWS CLI | Manage AWS resources using commands |
| Terraform | Provision infrastructure using configuration files |
| AWS CloudFormation | Create and manage AWS infrastructure using templates |
| AWS CDK | Define infrastructure using programming languages |

Terraform, CloudFormation, and AWS CDK are commonly used for Infrastructure as Code (IaC).

AWS CLI is especially useful for quick operations, troubleshooting, and scripting.

### AWS CLI vs Terraform vs CloudFormation

AWS CLI is useful when I need to perform a quick operation.

For example:

```bash
aws s3 ls
```

Terraform and CloudFormation are more suitable when I need to create and manage a complete infrastructure stack.

For example, if I need to create:
- VPC.
- Public and private subnets.
- EC2 instances.
- Load balancer.
- Security groups.

I can define the infrastructure in Terraform or CloudFormation instead of manually executing many individual commands.

**My understanding:** AWS CLI is useful for quick operations, while Terraform and CloudFormation are useful for managing infrastructure as code.

## 5. Installing AWS CLI

Now, I will understand how to install AWS CLI on my machine.

Before installing, I should use the official AWS documentation.

Official documentation:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

AWS provides installation options for:
- Linux.
- macOS.
- Windows.

### For macOS

1. Open the official AWS CLI installation documentation.
2. Select macOS.
3. Choose the appropriate installer.
4. Follow the installation instructions.

### For Linux

I can download and install AWS CLI using the official Linux installation instructions.

The commonly used installation method is the AWS-provided ZIP installer.

### For Windows

I can install AWS CLI using the official Windows MSI installer.

### Practising on Windows

If I am using Windows, I can practise AWS CLI using:

**Option 1: Oracle VirtualBox**

- Install Oracle VirtualBox.
- Create an Ubuntu virtual machine.
- Install AWS CLI inside Ubuntu.
- Practise the commands.

**Option 2: Git Bash**

I can install Git Bash on Windows.

It provides a terminal where I can execute many common Linux-style commands and AWS CLI commands.

However, Git Bash is not a complete Linux environment.

## 6. Verify AWS CLI Installation

After installing AWS CLI, I can verify whether it is installed successfully.

Execute:

```bash
aws --version
```

Example output:

```text
aws-cli/2.x.x Python/3.x.x
```

The exact version and Python version may differ.

If I receive the version information, AWS CLI is installed successfully.

**Important:** I should use AWS CLI version 2 for new setups.

## 7. Configuring AWS CLI

Installing AWS CLI is not enough.

I also need to connect it to my AWS account.

For this, AWS provides a command called:

```bash
aws configure
```

When I execute this command, AWS CLI asks for four details.

1. AWS Access Key ID.
2. AWS Secret Access Key.
3. Default Region Name.
4. Default Output Format.

### Understanding These Four Details

| Configuration | Purpose |
|---|---|
| Access Key ID | Identifies the access key |
| Secret Access Key | Authenticates requests using that access key |
| Default Region | Specifies the default AWS Region |
| Output Format | Defines how command output is displayed |

### What Are Access Keys?

Access keys are used to authenticate programmatic requests to AWS.

They contain two important values:

- Access Key ID.
- Secret Access Key.

They are different from the username and password I use to log in to the AWS Console.

I can create access keys for an IAM user through the IAM console.

For the practical demonstration, the lesson shows how to create an access key and configure it using AWS CLI.

**Security best practice:**

I should avoid using root user access keys.

For regular work, I should use an IAM identity with only the required permissions or, preferably, temporary credentials through IAM roles or IAM Identity Center.

I should never share access keys or commit them to GitHub.

### Step-by-Step Configuration

Execute:

```bash
aws configure
```

AWS CLI will ask:

```text
AWS Access Key ID:
AWS Secret Access Key:
Default region name:
Default output format:
```

I need to enter the values provided by my AWS account.

For example:

```text
AWS Access Key ID: YOUR_ACCESS_KEY
AWS Secret Access Key: YOUR_SECRET_KEY
Default region name: us-east-1
Default output format: json
```

Here:
- `us-east-1` is an example Region.
- `json` specifies the output format.

After completing these steps, AWS CLI is configured with my credentials.

## 8. Practical 1: Listing S3 Buckets Using AWS CLI

Now, I will verify whether AWS CLI is communicating with my AWS account.

First, I will use a simple command.

```bash
aws s3 ls
```

### What Does This Command Do?

- `aws` = AWS CLI.
- `s3` = S3 service.
- `ls` = List operation.

It lists the S3 buckets available in my configured AWS account.

Example output:

```text
2026-12-14  demo-bucket
```

The output contains the bucket creation date and bucket name.

If I receive the expected bucket information, it confirms that my AWS CLI configuration is working and that my identity has permission to list buckets.

## 9. Practical 2: Creating an EC2 Instance Using AWS CLI

Now, I will understand how to create an EC2 instance using AWS CLI.

Before creating an EC2 instance through the console, I normally provide several details:

- AMI ID.
- Instance type.
- Key pair.
- Subnet ID.
- Security group ID.

I need to provide the required parameters through AWS CLI as well.

The command used to create an EC2 instance is:

```bash
aws ec2 run-instances
```

### Important Parameters

| Parameter | Purpose |
|---|---|
| `--image-id` | Specifies the AMI ID |
| `--instance-type` | Specifies the EC2 instance type |
| `--key-name` | Specifies the key pair |
| `--subnet-id` | Specifies the subnet |
| `--security-group-ids` | Specifies the security group |

### Example Command

```bash
aws ec2 run-instances \
  --image-id ami-xxxxxxxx \
  --instance-type t2.micro \
  --key-name my-key \
  --subnet-id subnet-xxxxxxxx \
  --security-group-ids sg-xxxxxxxx \
  --count 1
```

**Note:** The AMI ID, key pair, subnet ID, and security group ID must be valid for my AWS account and selected Region. The instance type must also be available in that Region.

### Understanding the Output

When I execute this command successfully, AWS CLI returns information about the newly created instance.

The JSON response can contain:
- Instance ID.
- Instance type.
- Private IP address.
- Subnet ID.
- Security group information.
- Instance state.

For example:

```json
{
  "Instances": [
    {
      "InstanceId": "i-xxxxxxxx",
      "InstanceType": "t2.micro",
      "PrivateIpAddress": "172.31.10.10"
    }
  ]
}
```

This is an illustrative output. The actual values will be different.

I can also open the AWS Console and verify whether the instance was created successfully.

### Important Point

The AWS CLI command can return the instance information in JSON format.

This makes it easy to read and process the response using scripts and other tools.

## 10. Understanding AWS CLI Documentation

One of the most important things I learned is that I do not need to memorize every AWS CLI command.

AWS provides official documentation for all its CLI services and operations.

Official reference:

https://docs.aws.amazon.com/cli/latest/reference/

For example, suppose I want to list S3 buckets.

I can search for:

`AWS CLI S3 reference`

Then I can open the S3 documentation.

I will find different commands such as:

| Command | Purpose |
|---|---|
| `aws s3 ls` | List buckets or objects |
| `aws s3 mb` | Create a bucket |
| `aws s3 cp` | Copy files and objects |
| `aws s3 mv` | Move files and objects |
| `aws s3 rm` | Remove files and objects |
| `aws s3 sync` | Synchronize directories and S3 locations |

### Example: Create an S3 Bucket

The command is:

```bash
aws s3 mb s3://my-unique-bucket-name
```

Here:
- `mb` means Make Bucket.
- `s3://` identifies the S3 location.
- `my-unique-bucket-name` is the bucket name.

The bucket name must be globally unique.

### Example: Copy a File to S3

```bash
aws s3 cp index.html s3://my-unique-bucket-name/
```

This uploads the local `index.html` file to the specified bucket.

### Example: Download a File from S3

```bash
aws s3 cp s3://my-unique-bucket-name/index.html .
```

This downloads the object into the current directory.

### Example: Delete an S3 Object

```bash
aws s3 rm s3://my-unique-bucket-name/index.html
```

This removes the specified object.

### Example: List EC2 Instances

```bash
aws ec2 describe-instances
```

This command retrieves information about EC2 instances in the configured Region, subject to my permissions.

## 11. How to Understand Any AWS CLI Command

Whenever I need to perform an operation using AWS CLI, I can follow these steps:

1. Open the official AWS CLI reference documentation.
2. Search for the AWS service.
3. Find the operation I want to perform.
4. Read the command syntax.
5. Understand the required parameters.
6. Replace example values with my own AWS resource details.
7. Execute the command.
8. Verify the output.

For example, if I want to create an EC2 instance, I can search for:

`AWS CLI EC2 run-instances`

The documentation explains:
- Command syntax.
- Required parameters.
- Optional parameters.
- Parameter descriptions.
- Examples.
- Possible errors.

This helps me understand and construct commands without memorizing everything.

## 12. Understanding AWS CLI Errors

Sometimes I may enter an incorrect command or forget a required parameter.

AWS CLI returns an error explaining the problem.

For example, if I forget the required AMI ID while running an EC2 instance creation command, AWS CLI can return a missing-parameter error.

If I enter an invalid option, it may return an unknown-option error.

### How I Troubleshoot

1. Read the complete error message.
2. Identify the missing or incorrect parameter.
3. Open the official AWS CLI documentation.
4. Verify the command syntax.
5. Correct the command.
6. Execute it again.

I should also check whether my IAM identity has the required permissions and whether I selected the correct Region.

## 13. When Should I Use AWS CLI?

AWS CLI is very useful for quick operations and day-to-day DevOps activities.

For example, my manager may ask me to:
- List all S3 buckets.
- Check EC2 instance information.
- Start or stop an EC2 instance.
- Upload a file to S3.
- Delete an object.
- Check information about a VPC.

Instead of opening the AWS Console every time, I can execute commands directly from my terminal.

However, when I need to create and manage a large infrastructure stack, Terraform or CloudFormation may be a better choice.

### My Understanding

| Requirement | Suitable Tool |
|---|---|
| Quickly list S3 buckets | AWS CLI |
| Quickly inspect EC2 instances | AWS CLI |
| Upload files to S3 | AWS CLI |
| Create a complete infrastructure stack | Terraform or CloudFormation |
| Manage infrastructure as code | Terraform or CloudFormation |
| Automate repetitive terminal operations | AWS CLI with shell scripts |

## 14. Important AWS CLI Commands for Revision

| Command | Purpose |
|---|---|
| `aws --version` | Check AWS CLI version |
| `aws configure` | Configure AWS CLI credentials and defaults |
| `aws s3 ls` | List S3 buckets |
| `aws s3 mb` | Create an S3 bucket |
| `aws s3 cp` | Copy files to or from S3 |
| `aws s3 mv` | Move files and objects |
| `aws s3 rm` | Delete S3 objects |
| `aws s3 sync` | Synchronize files and directories |
| `aws ec2 describe-instances` | List EC2 instance information |
| `aws ec2 run-instances` | Launch an EC2 instance |
| `aws ec2 stop-instances` | Stop an EC2 instance |
| `aws ec2 start-instances` | Start an EC2 instance |
| `aws ec2 terminate-instances` | Terminate an EC2 instance |

## 15. Interview Questions and Answers

### Q1. What is AWS CLI?

AWS CLI stands for Amazon Web Services Command Line Interface. It is a command-line tool that allows us to interact with AWS services and manage resources using commands.

### Q2. Why do we need AWS CLI?

AWS CLI helps automate AWS operations. Instead of manually creating or managing resources through the AWS Console, we can execute commands from a terminal.

### Q3. What is an API?

API stands for Application Programming Interface. It allows different applications or software components to communicate with each other.

### Q4. How does AWS CLI work?

AWS CLI accepts commands from the user, translates them into AWS API requests, sends them to AWS, and displays the response in the terminal.

### Q5. How do you check whether AWS CLI is installed?

I can execute:

```bash
aws --version
```

### Q6. How do you configure AWS CLI?

I can execute:

```bash
aws configure
```

It asks for the Access Key ID, Secret Access Key, default Region, and output format.

### Q7. How do you list all S3 buckets using AWS CLI?

```bash
aws s3 ls
```

### Q8. How do you create an S3 bucket using AWS CLI?

```bash
aws s3 mb s3://my-unique-bucket-name
```

### Q9. How do you list EC2 instances?

```bash
aws ec2 describe-instances
```

### Q10. How do you launch an EC2 instance using AWS CLI?

I can use:

```bash
aws ec2 run-instances
```

I need to provide the required parameters, such as the AMI ID, instance type, and other configuration details.

### Q11. What is the difference between AWS CLI and Terraform?

AWS CLI is mainly used to execute commands and perform quick operations on AWS resources.

Terraform is an Infrastructure as Code tool used to define, provision, and manage infrastructure through configuration files.

### Q12. Is AWS CLI useful for DevOps Engineers?

Yes. AWS CLI is useful for scripting, automation, troubleshooting, resource management, and performing repetitive AWS operations.

### Q13. Where can we find AWS CLI commands?

AWS provides official AWS CLI command reference documentation:

https://docs.aws.amazon.com/cli/latest/reference/

## 16. My Final Understanding

Today, I learned how AWS CLI helps us interact with AWS services through a terminal instead of manually using the AWS Management Console.

I understood what APIs are, how AWS CLI works as an abstraction layer, and why it is useful for infrastructure automation.

I also learned how to:
- Install AWS CLI.
- Verify the installation.
- Configure AWS credentials.
- List S3 buckets.
- Create EC2 instances.
- Understand AWS CLI documentation.
- Troubleshoot command errors.

My main takeaway is that I do not need to memorize every AWS CLI command. I need to understand the command structure and know how to use the official AWS documentation.

As a DevOps Engineer, AWS CLI is an important tool because it helps me perform daily AWS operations quickly and automate repetitive tasks.

**Day 10 completed: AWS CLI – Command Line Interface.**
