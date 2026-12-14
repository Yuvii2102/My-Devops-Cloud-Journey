# AWS Zero to Hero – Day 13 : AWS Lambda and Serverless Architecture

## 1. Introduction to AWS Lambda

AWS Lambda is a compute service that allows us to run code without managing servers.

As a DevOps Engineer, I can use Lambda for different automation activities, such as:

- Cloud cost optimization.
- Monitoring AWS resources.
- Security and compliance checks.
- Sending notifications.
- Automating regular tasks.
- Performing event-driven actions.

Lambda can work with other AWS services, such as:

- Amazon S3
- Amazon CloudWatch
- Amazon SNS
- Other AWS services that support event integration.

For example, whenever an object is uploaded to an S3 bucket, we can trigger a Lambda function to perform an action.

This is called **event-driven automation**.

In this lesson, I focus on the fundamentals of Lambda and its practical usage from a DevOps Engineer's point of view.

---

## 2. What Problem Does AWS Lambda Solve?

Whenever I learn an AWS service, I first try to understand what problem it solves.

For example:

| AWS Service | Main Purpose |
|---|---|
| Amazon S3 | Storage |
| Amazon EC2 | Compute |
| AWS Lambda | Serverless Compute |

AWS Lambda belongs to the compute family, just like EC2.

However, the main difference is that Lambda follows a **serverless architecture**.

### Understanding EC2

Before Lambda, let's quickly understand EC2.

When I create an EC2 instance, I need to provide details such as:

- Operating system or Amazon Machine Image (AMI).
- Instance type.
- CPU requirements.
- Memory requirements.
- Security configurations.

AWS then provides me with a virtual server.

I am responsible for managing the instance, including starting, stopping, scaling and terminating it when required.

### Understanding Lambda

Lambda also provides compute, but I don't need to create or manage a server.

For example, suppose I have a Python application.

Instead of creating an EC2 instance and configuring the server, I can upload my Python code to Lambda.

AWS manages the underlying compute environment and runs my code when it is invoked.

When the function is not being invoked, I don't need to keep a dedicated EC2 instance running for it.

This is the main advantage of Lambda.

---

## 3. What Is Serverless Architecture?

Serverless architecture is an approach where developers don't have to manage the underlying servers.

The servers still exist, but AWS manages the infrastructure for us.

Let's understand it with a simple example.

Suppose I have a calculator application that performs addition.

A user enters:

`2 + 3`

When the user sends the request:

1. AWS Lambda receives the request.
2. AWS provides the required compute environment.
3. The Lambda function executes the code.
4. The function returns the result.
5. The execution finishes.

I don't need to create an EC2 instance, configure its operating system or manually terminate a server after the calculation.

AWS manages the underlying infrastructure.

### Real-Life Example: Food Delivery Application

Imagine a food delivery application.

A user:

1. Opens the application.
2. Selects food.
3. Goes to checkout.
4. Completes the payment.
5. Places the order.

Suppose the payment functionality is implemented using Lambda.

When the user makes a payment, the Lambda function gets invoked and processes the request.

Once the payment task is completed, the function execution finishes.

I don't need to maintain a dedicated server only for that payment operation.

This is one way serverless architecture can be used in real-world applications.

---

## 4. Difference Between EC2 and AWS Lambda

Both EC2 and Lambda provide compute, but they work differently.

| Feature | Amazon EC2 | AWS Lambda |
|---|---|---|
| Architecture | Server-based | Serverless |
| Server management | I manage the EC2 instance | AWS manages the underlying servers |
| Infrastructure setup | I configure instance requirements | AWS manages the compute environment |
| Scaling | I configure scaling when required | AWS manages scaling for function execution |
| Execution | Can run continuously | Runs when invoked |
| IP address | EC2 has public/private IP options | Function URL is available when configured |
| Maintenance | Instance maintenance is required | No underlying server maintenance |
| Billing | Based on provisioned resources and usage | Based mainly on requests and execution duration |
| Best suited for | Long-running applications and workloads needing server control | Event-driven tasks and short-running functions |

### When Should I Use EC2?

I can use EC2 when:

- I need complete control over the server.
- I need to configure the operating system.
- I need a continuously running application.
- I need control over networking and server configurations.
- My application requires a traditional server-based architecture.

### When Should I Use Lambda?

I can use Lambda when:

- I need to execute code in response to events.
- I want to automate regular tasks.
- I don't want to manage servers.
- I need automatic scaling for function execution.
- I want to run short-lived automation scripts.

### Who Decides Whether to Use EC2 or Lambda?

The decision usually comes from the development, architecture and design teams.

They understand how the application is designed and whether it is suitable for server-based or serverless architecture.

As a DevOps Engineer, my responsibility is to implement and manage the infrastructure based on the architecture requirements.

I can also independently use Lambda for DevOps automation activities such as cost optimization and security monitoring.

---

## 5. Why Do DevOps Engineers Use AWS Lambda?

One of the important responsibilities of a DevOps Engineer is cloud cost optimization.

Organizations want to understand:

- How much money are they spending on AWS?
- Are there unused resources?
- Are resources running unnecessarily?
- Can the infrastructure cost be reduced?

Lambda helps automate these activities.

### Use Case 1: Cloud Cost Optimization

Imagine a developer created an EBS volume 30 days ago.

Nobody is using that volume, but it is still present in the AWS account and may continue to generate charges.

As a DevOps Engineer, I can write a Lambda function to:

1. Check the AWS resources.
2. Identify unused or stale resources.
3. Report the resources.
4. Send a notification to the responsible developer.
5. Recommend deleting resources that are no longer required.

Another example:

Suppose someone created an EC2 instance one year ago.

The instance is still running, and an Elastic IP is also associated with it.

The organization may continue paying for these resources.

I can automate checks to identify such resources and notify the responsible person.

### Why Use Lambda Instead of EC2?

Suppose I have written 10 Python scripts for checking AWS resources.

I want to execute these scripts every day at 10 AM.

**Using EC2:**

- I need an EC2 instance to run the scripts.
- I need to manage the instance.
- After the scripts finish, I need to stop or terminate the instance if it is no longer required.
- I must make sure that the instance is not accidentally left running.

**Using Lambda:**

- I can configure CloudWatch to trigger the Lambda function every day at 10 AM.
- Lambda executes the required code.
- The execution finishes.
- I don't need to maintain a dedicated EC2 instance for this task.

This makes Lambda a useful option for scheduled automation.

### Use Case 2: Security and Compliance

Organizations often have rules that developers must follow.

For example, suppose an organization has decided that nobody should create EBS volumes using the `gp2` volume type.

The organization wants to use `gp3` instead.

What happens if a developer accidentally creates a `gp2` volume?

I can create a Lambda function that checks the AWS account every day at 10 AM.

The function can:

1. Check the available EBS volumes.
2. Identify volumes using the `gp2` type.
3. Find the resources that violate the organization's policy.
4. Trigger a notification using Amazon SNS.
5. Notify the management team or responsible developer.

Another example is identifying S3 buckets with public access when the organization's policy does not allow them.

Lambda can help automate these security and compliance checks.

### Other DevOps Automation Use Cases

I can also use Lambda to:

- Monitor IAM users.
- Check IAM role permissions.
- Identify unused AWS resources.
- Monitor resource configurations.
- Send automated notifications.
- Perform regular AWS account checks.

The possibilities depend on the organization's requirements.

**Important:** Cost optimization and security are two major areas where Lambda can be useful for DevOps Engineers.

---

## 6. How Does CloudWatch Trigger Lambda?

Lambda functions are commonly used with event sources.

A Lambda function can be invoked by an event from another AWS service.

For example:

| Event Source | Example |
|---|---|
| Amazon CloudWatch | Trigger a function on a schedule |
| Amazon S3 | Trigger a function when an object is uploaded |
| Amazon SNS | Invoke a function through a notification |
| API Gateway | Invoke a function through an API request |

### Example: Run Lambda Every Day at 10 AM

Suppose I want to run a resource-checking script every day at 10 AM.

I can use Amazon CloudWatch to schedule the Lambda function.

The workflow looks like this:

1. CloudWatch has a scheduled rule.
2. The scheduled event occurs at 10 AM.
3. CloudWatch invokes the Lambda function.
4. Lambda executes the Python code.
5. The function checks the AWS resources.
6. The function can send notifications if it finds something that needs attention.

This is an example of event-driven automation.

**Note:** The lesson uses CloudWatch as the scheduling service. In current AWS terminology, scheduled rules and EventBridge Scheduler are related scheduling options; the exact implementation depends on the setup.

---

## 7. Creating an AWS Lambda Function – Practical

Now I will understand how to create a basic Lambda function using the AWS Console.

### Step 1: Open AWS Lambda

1. Log in to the AWS Management Console.
2. Search for `Lambda`.
3. Open the Lambda service.
4. Click **Create function**.

### Step 2: Choose How to Create the Function

AWS provides different ways to create a Lambda function.

Some options include:

- Author from scratch.
- Use a blueprint.
- Use a container image.

**Author from scratch** allows me to write my own code.

AWS also provides example blueprints for different use cases.

For example, one sample can trigger a Lambda function when an object is created in an S3 bucket.

### Step 3: Choose the Runtime

I can select a supported programming language for my Lambda function.

Examples include:

- Python
- Java
- Node.js
- Go
- Ruby

For this practical, I will use Python.

As a DevOps Engineer, Python is useful because I can write automation scripts using it.

### Step 4: Configure the Function URL

Under advanced settings, AWS provides an option called **Enable function URL**.

A Function URL provides an HTTPS endpoint through which I can invoke my Lambda function.

For this demo, I can enable it and configure access.

The lesson selects public access for the demonstration.

**Security note:** Public access should only be enabled when it is genuinely required. For production workloads, access should be properly restricted and authenticated.

### Step 5: Create the Function

After providing the required details, I click **Create function**.

AWS creates the Lambda function.

I can now see the function's configuration and code editor.

---

## 8. Understanding the Lambda Function Structure

After creating the function, I can see different sections in the Lambda console.

Two important concepts are:

- Triggers
- Destinations

### What Is a Trigger?

A trigger is an event source that invokes a Lambda function.

For example:

- CloudWatch can invoke Lambda on a schedule.
- S3 can invoke Lambda when an object is created.
- Another supported AWS service can invoke Lambda when a particular event occurs.

Without an event trigger, I can still invoke the function manually or through another supported method.

However, for automation, configuring the correct event source is very useful.

### What Is a Destination?

A destination can be configured to receive information about the result of an asynchronous Lambda invocation.

For example, I can configure an AWS service such as SNS as a destination.

This helps route invocation results to another service.

---

## 9. Writing a Simple Python Lambda Function

When I create a Python Lambda function, AWS provides sample code.

For example:

```python
def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': 'Hello from Lambda'
    }
```

In this example:

- `lambda_handler` is the handler function.
- `event` contains information about the event that invoked the function.
- `context` provides information about the function execution.
- `return` sends the response.

I can change the response message:

```python
def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': 'Hello from AWS Zero to Hero Series'
    }
```

When I invoke this function, it returns the message.

### What Is Lambda Handler?

The handler is the entry point of the Lambda function.

When AWS invokes my function, it calls the configured handler.

For example, if I have multiple Python functions in the same file, AWS needs to know which function should be executed first.

The handler identifies that entry point.

I can also create additional functions and call them from the handler.

Example:

```python
def addition():
    return 2 + 3


def lambda_handler(event, context):
    result = addition()

    return {
        'statusCode': 200,
        'body': str(result)
    }
```

Here, AWS invokes `lambda_handler`, and the handler calls the `addition()` function.

The handler name can be changed through the Lambda runtime settings, but the configured handler must match the function and file name.

---

## 10. Adding Files and Folders to Lambda

I can manage my code directly in the AWS Console editor.

The editor allows me to:

- Create new files.
- Create new folders.
- Add more Python functions.
- Organize the application code.

For example, if my application has multiple files or dependencies, I can organize them accordingly.

If I am not comfortable writing code in the AWS Console, I can write it locally using Visual Studio Code.

After that, I can package the code and upload it as a ZIP file.

### Using a Container Image

Another option is to package the Lambda application as a Docker container image.

The general workflow is:

1. Write the application code.
2. Create a Docker image.
3. Push the image to Amazon ECR.
4. Use that image to create the Lambda function.

This is another way to deploy Lambda code.

---

## 11. Environment Variables in AWS Lambda

Lambda also supports environment variables.

Environment variables allow me to pass configuration values to my application without hardcoding them into the code.

For example:

```python
import os

environment = os.environ.get('ENVIRONMENT')

def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': f'Running in {environment}'
    }
```

I can configure the `ENVIRONMENT` variable in the Lambda console.

For example:

| Key | Value |
|---|---|
| ENVIRONMENT | Production |

When the function executes, it reads the environment variable.

### Why Are Environment Variables Useful?

Suppose I want to change an application configuration.

Without environment variables, I might need to modify the code.

With environment variables, I can change the configuration separately.

This makes the application easier to manage.

---

## 12. Lambda Configuration

The Lambda console provides several configuration options.

### A. Triggers

Triggers define which events invoke the Lambda function.

Examples:

- CloudWatch events.
- S3 object creation events.
- Other supported AWS service events.

### B. Permissions

Permissions determine what the Lambda function is allowed to do.

When I create a Lambda function, AWS can create an execution role for it.

This role determines which AWS resources the function can access.

For example, suppose my Lambda function needs to:

- Read information from an S3 bucket.
- Send a notification using SNS.

The Lambda execution role must have the required permissions for these operations.

I can also select an existing IAM role while creating the function.

If I need to update permissions later, I can open the associated role in the IAM console and attach the required policies.

**Important:** I should follow the principle of least privilege and grant only the permissions required by the function.

### C. Destinations

Destinations allow me to send information about asynchronous invocation results to another AWS service.

For example, I can configure SNS as a destination.

### D. Function URL

A Function URL provides an HTTPS endpoint for invoking the Lambda function.

When I enabled this option during the practical, AWS generated a URL.

I can open that URL in a browser and see the response from my function.

For example:

```text
Hello from Lambda
```

If I don't enable a Function URL, the function can still be invoked by other AWS services or through supported invocation methods.

A Function URL is not mandatory for every Lambda function.

### E. VPC Configuration

I can also configure a Lambda function to connect to a specific VPC.

This is useful when the function needs to access resources inside a VPC, such as private databases or internal services.

The function's network access depends on the VPC, subnet and security group configuration.

### F. Other Configuration Options

The Lambda console also provides additional settings, including:

- Asynchronous invocation.
- Concurrency.
- Database proxies.

These are more advanced topics and are not covered in detail in this lesson.

---

## 13. Understanding the Lambda Workflow

Here is a simple workflow for a scheduled DevOps automation task.

```text
       CloudWatch
           |
           | Scheduled Event
           | Every day at 10 AM
           v
      AWS Lambda
           |
           | Execute Python Code
           v
    Check AWS Resources
           |
           v
    Identify Unused Resources
           |
           v
      Send Notification
           |
           v
          SNS
```

For example, I can use this workflow to identify unused EBS volumes and notify the responsible developers.

---

## 14. Important Points to Remember

1. AWS Lambda is a serverless compute service.
2. Lambda belongs to the compute family, just like EC2.
3. AWS manages the underlying infrastructure for Lambda.
4. Lambda is commonly used for event-driven automation.
5. EC2 provides more direct control over the server and operating system.
6. Lambda is useful for scheduled tasks and automation scripts.
7. CloudWatch can trigger Lambda functions on a schedule.
8. S3 can trigger Lambda when an object is created.
9. Lambda supports environment variables.
10. Lambda uses an execution role to access other AWS services.
11. Function URLs provide HTTPS access to Lambda functions.
12. Lambda can be deployed using ZIP packages or container images.

---

## 15. Interview Questions and Answers

### Q1. What is AWS Lambda?

AWS Lambda is a serverless compute service that allows us to run code without managing the underlying servers. It executes code in response to events.

### Q2. What is serverless architecture?

Serverless architecture is an approach where the cloud provider manages the underlying servers and infrastructure. Developers focus on writing and deploying code instead of managing servers.

### Q3. What is the difference between EC2 and Lambda?

EC2 provides virtual servers that I manage, while Lambda allows me to execute code without managing the underlying servers. EC2 is suitable for long-running workloads, whereas Lambda is useful for event-driven tasks.

### Q4. Why do DevOps Engineers use Lambda?

DevOps Engineers use Lambda for automation, cloud cost optimization, security monitoring, compliance checks and sending notifications.

### Q5. What is event-driven architecture?

Event-driven architecture is a design where an action is triggered when a particular event occurs.

For example, when an object is uploaded to an S3 bucket, it can trigger a Lambda function.

### Q6. How can CloudWatch trigger Lambda?

I can configure a CloudWatch scheduled event to invoke a Lambda function at a specific time.

For example, I can configure it to execute a resource-checking script every day at 10 AM.

### Q7. What is a Lambda handler?

A Lambda handler is the entry point of the function. AWS invokes this configured function when the Lambda function is triggered.

### Q8. What is an execution role in Lambda?

An execution role is an IAM role that defines the permissions available to a Lambda function.

For example, if my function needs to access an S3 bucket, the execution role must have the required S3 permissions.

### Q9. What are environment variables in Lambda?

Environment variables are configuration values that can be passed to the Lambda function without hardcoding them into the application code.

### Q10. What is a Lambda Function URL?

A Function URL is an HTTPS endpoint that allows a Lambda function to be invoked through an HTTP request.

### Q11. Can Lambda access S3?

Yes. Lambda can access S3 when it has the required IAM permissions. S3 can also be configured as an event source to invoke Lambda.

### Q12. Can we deploy Lambda using Docker?

Yes. We can package a Lambda function as a container image and store that image in Amazon ECR.

### Q13. Give an example of Lambda for cloud cost optimization.

I can create a Lambda function that checks for unused AWS resources, such as unattached EBS volumes, and sends notifications to the responsible developers.

### Q14. How can Lambda help with security and compliance?

I can create Lambda functions to check AWS resources against organizational policies. For example, I can identify EBS volumes using a disallowed volume type and send notifications through SNS.

---

## 16. Quick Revision

| Topic | Quick Explanation |
|---|---|
| AWS Lambda | Serverless compute service |
| Serverless | AWS manages the underlying servers |
| EC2 | Virtual server with direct management and control |
| Event-driven | Code executes when an event invokes it |
| Lambda Handler | Entry point of the function |
| Trigger | Event source that invokes Lambda |
| Destination | Receives asynchronous invocation results |
| Environment Variables | Store application configuration |
| Execution Role | IAM permissions for the Lambda function |
| Function URL | HTTPS endpoint for invoking Lambda |
| CloudWatch | Can schedule Lambda execution |
| Amazon SNS | Can send notifications |

---

## 17. My Final Understanding

Today, I learned the fundamentals of AWS Lambda and serverless architecture.

The most important thing I understood is the difference between EC2 and Lambda.

With EC2, I manage the virtual server and its lifecycle. With Lambda, AWS manages the underlying infrastructure, and I focus on writing the code that needs to execute.

As a DevOps Engineer, Lambda is especially useful for automating repetitive activities.

I can use it to identify unused resources, perform security checks, monitor AWS configurations and send notifications.

I also learned how to create a basic Lambda function using the AWS Console, write a Python handler, configure environment variables, understand execution roles and enable a Function URL.

**What is next?**

In Day 18, the focus will be on a practical cloud cost optimization project using AWS Lambda and CloudWatch. I will learn how to use these services together to identify and manage unnecessary AWS resource costs.

**Day 17 completed: AWS Lambda and Serverless Architecture.**
