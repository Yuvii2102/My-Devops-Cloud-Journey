# AWS Zero to Hero – Day 17 : Secrets Management

## Introduction

In Day 23 of the AWS Zero to Hero series, I learned about **Secrets Management** and how to securely store and manage sensitive information.

As a DevOps Engineer, I work with different tools and services that require sensitive information, such as:

- Docker username and password
- Container registry credentials
- Database username and password
- AWS access credentials
- API tokens
- Certificates

If these secrets are exposed, attackers could access databases, upload malicious container images, delete resources, or compromise an organization's infrastructure.

That is why secrets management is an important responsibility for every DevOps Engineer.

In this lesson, I learned about three commonly used solutions:

1. AWS Systems Manager Parameter Store
2. AWS Secrets Manager
3. HashiCorp Vault

## 1. Why Is Secrets Management Important?

During CI/CD implementation, we often connect different services and tools.

For example:

**Docker integration**

A CI/CD pipeline needs Docker credentials to push container images to a registry.

**Database integration**

An application needs database credentials to connect to a database.

**Ansible**

Ansible may require access to AWS or other infrastructure.

**Terraform**

Terraform needs appropriate AWS permissions to create and manage infrastructure.

All these credentials must be protected.

If sensitive information is exposed:

- Someone could access a database.
- Someone could delete or upload incorrect container images.
- AWS resources could be compromised.
- An organization's confidential data could be exposed.

Therefore, we should never expose passwords, tokens, or credentials directly in our source code or CI/CD pipeline configuration.

## 2. Three Secrets Management Solutions

The lesson introduces three important solutions.

| Solution | Provider | Main Purpose |
|---|---|---|
| AWS Systems Manager Parameter Store | AWS | Store and retrieve configuration values and secrets |
| AWS Secrets Manager | AWS | Securely manage sensitive secrets, including automatic rotation |
| HashiCorp Vault | HashiCorp | Centralized secrets management across different environments |

The first two are AWS-managed services. HashiCorp Vault is a separate offering that an organization can deploy and manage.

Let's understand when to use each one.

## 3. AWS Systems Manager Parameter Store

AWS Systems Manager is an AWS service that provides different infrastructure management capabilities.

One of its features is **Parameter Store**.

Parameter Store allows us to store configuration data and sensitive information as parameters.

For example, we can store:

- Docker username
- Docker password
- Container registry URL
- Application configuration values
- Database connection details

### Types of Parameters

Parameter Store supports different parameter types.

| Parameter Type | Purpose |
|---|---|
| String | Stores normal text values |
| StringList | Stores a comma-separated list of values |
| SecureString | Stores sensitive information using encryption |

For sensitive values, we should use `SecureString`.

### Example

Suppose I am implementing a CI/CD pipeline using AWS CodePipeline and CodeBuild.

My pipeline needs Docker credentials to push images to a container registry.

I can store the following values in Parameter Store:

| Parameter | Example Value | Type |
|---|---|---|
| Docker Username | my-docker-user | String |
| Docker Password | MySensitivePassword | SecureString |
| Registry URL | docker.io | String |

The password should be encrypted rather than stored as a normal string.

### How Does CI/CD Access Parameter Store?

Suppose AWS CodeBuild needs to retrieve the Docker username.

Instead of hardcoding the username inside the pipeline, I can:

1. Store the username in Parameter Store.
2. Create or use an IAM role for CodeBuild.
3. Grant that role permission to retrieve the required parameter.
4. Configure the build process to retrieve the value.
5. Use the value during the CI/CD execution.

The same approach applies to other AWS services that need access to parameters.

**Important:** We should follow the principle of least privilege and grant access only to the required parameters.

### Advantages of Parameter Store

- Easy to integrate with AWS services.
- Supports IAM-based access control.
- Supports encrypted parameters through SecureString.
- Useful for storing application configuration.
- Helps avoid hardcoding credentials.
- Can be used in CI/CD pipelines.

## 4. AWS Secrets Manager

Now, let's understand why AWS introduced Secrets Manager.

Parameter Store can securely store sensitive information. However, some secrets require additional capabilities, especially **automatic rotation**.

This is where AWS Secrets Manager becomes useful.

### What Is Secret Rotation?

Secret rotation means periodically changing a secret, such as a database password or API credential.

For example:

Suppose an application uses a database password.

If that password remains unchanged for several months, the risk of exposure increases.

Instead, we can configure a rotation policy that changes the password periodically.

For example:

- Every 30 days
- Every 60 days
- Every 90 days

The exact rotation schedule depends on the organization's security requirements.

If an old password is exposed, rotating it helps reduce the time during which that compromised credential can be used.

### Example: Database Password Rotation

Suppose an application connects to an AWS database using a username and password.

We can use Secrets Manager to:

1. Store the database credentials securely.
2. Configure a rotation schedule.
3. Use a Lambda function to perform the rotation.
4. Update the database credentials.
5. Allow applications to retrieve the current secret.

Secrets Manager supports rotation integrations for supported AWS database services and custom rotation workflows using Lambda.

### What Can We Store in Secrets Manager?

- Database passwords
- API tokens
- Application credentials
- Other highly sensitive information

### Advantages of Secrets Manager

- Secure storage of secrets.
- Automatic secret rotation.
- Integration with supported AWS services.
- IAM-based access control.
- Support for custom rotation logic using Lambda.
- Helps reduce the risk of long-lived credentials.

### Why Is Secrets Manager More Expensive?

Secrets Manager generally costs more than the standard Parameter Store options because it provides additional secret-management capabilities.

Therefore, we should select the service according to the sensitivity of the information and the organization's requirements.

## 5. Parameter Store vs Secrets Manager

This is one of the most important comparisons from this lesson.

| Feature | Systems Manager Parameter Store | AWS Secrets Manager |
|---|---|---|
| Provider | AWS | AWS |
| Main purpose | Store configuration values and parameters | Manage sensitive secrets |
| Normal configuration values | Yes | Possible, but not its main purpose |
| Encrypted secrets | Yes, using SecureString | Yes |
| Automatic rotation | Not a built-in equivalent to Secrets Manager rotation | Supported |
| Lambda-based custom rotation | Can be implemented separately | Supported |
| IAM integration | Yes | Yes |
| Cost | Standard Parameter Store is generally more economical | Generally more expensive |

### When Should I Use Parameter Store?

Use Parameter Store when storing configuration values and secrets that do not require the advanced rotation capabilities of Secrets Manager.

Examples:

- Docker username
- Container registry URL
- Application configuration
- Other configuration parameters

### When Should I Use Secrets Manager?

Use Secrets Manager when handling highly sensitive information that requires additional security capabilities.

Examples:

- Database passwords
- API credentials
- Secrets that need automatic rotation

**My understanding:** Parameter Store and Secrets Manager are not necessarily competing solutions. We can use both together depending on the requirements.

## 6. Practical Scenario: Managing Container Registry Credentials in CI/CD

Let's understand the example from the lesson.

Suppose I am implementing a CI/CD solution using AWS CodePipeline.

My pipeline builds a Docker image and pushes it to a container registry.

The registry could be:

- Docker Hub
- Amazon ECR
- Another container registry

To push an image, the pipeline needs three values:

1. Container registry username
2. Container registry password
3. Container registry URL

Instead of hardcoding these values in the pipeline, I will store them securely.

### Step 1: Categorize the Information

First, I need to understand the sensitivity of each value.

| Information | Sensitivity | Where to Store |
|---|---|---|
| Container registry username | Lower sensitivity | Parameter Store |
| Container registry password | High sensitivity | Secrets Manager |
| Container registry URL | Lower sensitivity | Parameter Store |

The username and registry URL are still important and should be protected according to the organization's requirements.

The password needs stronger protection.

### Step 2: Store the Username in Parameter Store

I can create a parameter for the Docker username.

Example parameter:

`/cicd/docker/username`

I can retrieve it from Parameter Store during the pipeline execution.

### Step 3: Store the Password in Secrets Manager

I can create a secret for the Docker password.

Example secret:

`/cicd/docker/password`

The CI/CD service can retrieve this secret when required.

### Step 4: Configure IAM Permissions

The CodeBuild or other relevant CI/CD execution role needs permission to access the required parameters and secrets.

For example:

- Permission to retrieve the Docker username from Parameter Store.
- Permission to retrieve the Docker password from Secrets Manager.

We should grant only the required permissions.

### Step 5: Use the Credentials in the Pipeline

During the pipeline execution:

1. Retrieve the username from Parameter Store.
2. Retrieve the password from Secrets Manager.
3. Authenticate with the container registry.
4. Push the Docker image.

This approach keeps credentials outside the source code and helps improve security.

### Why Use Both Services?

If I store everything in Secrets Manager, the overall cost may increase.

Instead, I can use Parameter Store for less-sensitive configuration values and Secrets Manager for highly sensitive credentials.

This gives me a balance between security and cost optimization.

## 7. HashiCorp Vault

Now, let's understand the third solution: HashiCorp Vault.

HashiCorp Vault is a secrets management solution developed by HashiCorp.

Unlike Parameter Store and Secrets Manager, Vault is not an AWS service.

An organization can deploy and manage Vault in its own infrastructure or use a supported managed offering.

### Why Do Organizations Use Vault?

Suppose an organization is using multiple cloud platforms.

For example:

- AWS
- Microsoft Azure
- Google Cloud Platform

If the organization uses only AWS-managed secrets services, it may need to manage secrets separately when working across different cloud platforms.

This can create additional complexity.

HashiCorp Vault provides a centralized secrets management approach that can work across different environments.

### Advantages of HashiCorp Vault

**1. Multi-Cloud Support**

Vault can be used across AWS, Azure, GCP, and other environments.

**2. Hybrid Cloud Support**

Organizations can use Vault across on-premises infrastructure and cloud environments.

**3. Centralized Secrets Management**

Secrets can be managed through a centralized platform instead of maintaining separate solutions for every environment.

**4. Open-Source Community**

Vault has an open-source history and a large ecosystem of users and integrations.

**5. Advanced Security Capabilities**

Vault provides capabilities such as:

- Dynamic secrets
- Encryption as a service
- Access control policies
- Secret leasing and revocation
- Multiple authentication methods

### Why Choose Vault Over AWS Secrets Manager?

Suppose an organization is using AWS today but plans to migrate some workloads to Azure in the future.

If its secrets are tightly integrated with AWS-specific services, moving them to another platform may require additional migration work.

Vault can provide a more centralized, multi-platform approach.

However, Vault also requires planning, deployment, configuration, maintenance, and operational ownership unless the organization uses a managed offering.

### When Should I Use HashiCorp Vault?

Vault is useful when:

- An organization uses multiple cloud providers.
- An organization has hybrid cloud infrastructure.
- Centralized secrets management is required.
- Advanced secrets-management capabilities are needed.
- The organization wants a solution that works across different environments.

## 8. AWS Secrets Manager vs HashiCorp Vault

| Feature | AWS Secrets Manager | HashiCorp Vault |
|---|---|---|
| Provider | AWS | HashiCorp |
| Cloud dependency | AWS-focused | Multi-platform |
| Multi-cloud support | AWS integrations are its main focus | Yes |
| Hybrid cloud | Possible through integrations | Yes |
| Automatic rotation | Supported | Supported through configured engines and workflows |
| Dynamic secrets | Limited to supported integrations and workflows | Major capability |
| Management | AWS manages the service infrastructure | Self-managed or managed deployment options |
| Best suited for | AWS-centric environments | Multi-cloud and hybrid environments |

## 9. How to Explain Secrets Management in an Interview

If an interviewer asks:

**Question: How do you manage secrets in a DevOps environment?**

I can answer:

"In a DevOps environment, we work with sensitive information such as Docker credentials, database passwords, API tokens, and cloud credentials. I never hardcode these values in application code or CI/CD pipelines.

On AWS, I can use Systems Manager Parameter Store and AWS Secrets Manager.

I use Parameter Store for configuration values and secrets that do not require advanced rotation capabilities. For highly sensitive information, such as database passwords, I prefer Secrets Manager because it supports automatic rotation and integration with Lambda.

If an organization works with multiple cloud platforms such as AWS, Azure, and GCP, HashiCorp Vault can be a good centralized secrets management solution.

I also use IAM roles and least-privilege permissions so that only authorized services can access the required secrets."

## 10. Interview Questions and Answers

### Q1. What is Secrets Management?

Secrets Management is the process of securely storing, accessing, controlling, and rotating sensitive information such as passwords, API tokens, and credentials.

### Q2. Why should we not hardcode secrets?

Hardcoding secrets can expose sensitive information through source code, Git repositories, logs, or CI/CD configurations. This can allow unauthorized users to access infrastructure or application data.

### Q3. What is AWS Systems Manager Parameter Store?

It is a capability of AWS Systems Manager that allows us to store and retrieve configuration data and secrets as parameters.

### Q4. What is AWS Secrets Manager?

AWS Secrets Manager is a service used to securely store, retrieve, and manage secrets. It supports automatic rotation for supported secrets.

### Q5. What is secret rotation?

Secret rotation is the process of periodically changing sensitive credentials, such as database passwords, to reduce the risk associated with exposed or long-lived credentials.

### Q6. What is the difference between Parameter Store and Secrets Manager?

Parameter Store is useful for storing configuration values and encrypted parameters. Secrets Manager provides dedicated secret-management capabilities, including automatic rotation.

### Q7. Can Parameter Store store passwords?

Yes. We can store sensitive values using the SecureString parameter type.

### Q8. Why is Secrets Manager generally more expensive?

It provides additional capabilities such as managed secret rotation and dedicated secret-management features.

### Q9. What is HashiCorp Vault?

HashiCorp Vault is a secrets management solution that helps organizations securely store and control access to sensitive information across different environments.

### Q10. Why would an organization choose Vault over AWS Secrets Manager?

An organization may choose Vault when it needs centralized secrets management across multiple cloud providers or hybrid infrastructure.

### Q11. How can CodeBuild access secrets?

We can assign an IAM execution role to CodeBuild and grant it the required permissions to retrieve parameters from Parameter Store or secrets from Secrets Manager.

### Q12. What is the role of Lambda in secret rotation?

Lambda can execute custom rotation logic, such as changing a database password and updating the corresponding secret.

## 11. Scenario-Based Interview Questions

### Scenario 1: Your CI/CD pipeline needs Docker credentials. Where will you store them?

**Answer:**

I can store the Docker username in Systems Manager Parameter Store and the Docker password in Secrets Manager. The CI/CD execution role will receive permission to retrieve both values.

### Scenario 2: Your application uses a database password that must change every 90 days. Which service will you use?

**Answer:**

I will use AWS Secrets Manager because it supports automatic secret rotation and can integrate with Lambda for custom rotation workflows.

### Scenario 3: Your organization uses AWS, Azure, and GCP. Which secrets management solution would you consider?

**Answer:**

I would consider HashiCorp Vault because it provides centralized secrets management across multiple cloud and hybrid environments.

### Scenario 4: Your CodeBuild project cannot retrieve a secret from Secrets Manager. What will you check?

**Answer:**

I will check:

1. Whether the correct secret exists.
2. Whether the CodeBuild execution role has the required IAM permissions.
3. Whether the secret ARN and Region are correct.
4. Whether the KMS permissions are sufficient if a customer-managed key is used.
5. Whether the build environment can reach the required AWS service endpoint.

### Scenario 5: Your organization wants to reduce secrets-management costs. What would you suggest?

**Answer:**

I would categorize the stored information based on sensitivity and requirements. I would use Parameter Store for suitable configuration values and Secrets Manager for secrets that require advanced capabilities such as automatic rotation.

## 12. Important Security Practices

While implementing secrets management, I should follow these practices:

1. Never hardcode passwords or API tokens in source code.
2. Never commit secrets to GitHub.
3. Use IAM roles instead of long-lived AWS access keys wherever possible.
4. Follow the principle of least privilege.
5. Use SecureString for sensitive Parameter Store values.
6. Use Secrets Manager when automatic rotation is required.
7. Avoid printing secrets in CI/CD logs.
8. Rotate credentials according to security requirements.
9. Monitor access to sensitive information.
10. Avoid giving unnecessary access to secrets.

## 13. Quick Revision

| Topic | Important Point |
|---|---|
| Secrets Management | Securely storing and managing sensitive information |
| Parameter Store | Stores configuration values and parameters |
| SecureString | Encrypted Parameter Store parameter type |
| Secrets Manager | Dedicated secrets management service |
| Secret Rotation | Periodically changing credentials |
| Lambda | Can perform custom secret rotation |
| IAM Role | Controls which AWS services can access secrets |
| HashiCorp Vault | Centralized secrets management across environments |
| Multi-Cloud | Using multiple cloud providers |
| Hybrid Cloud | Combination of on-premises and cloud infrastructure |

## 14. Final Understanding

In this lesson, I learned that secrets management is an important responsibility for a DevOps Engineer.

I understood three solutions:

- **AWS Systems Manager Parameter Store:** Useful for storing configuration values and encrypted parameters.
- **AWS Secrets Manager:** Useful for managing highly sensitive secrets and automatic rotation.
- **HashiCorp Vault:** Useful for centralized secrets management across multi-cloud and hybrid environments.

The most important thing I learned is that I don't need to store every secret in the same service.

I should understand the sensitivity of the information, choose the appropriate solution, configure IAM permissions, and keep cost optimization in mind.

**My key takeaway:** Never hardcode secrets. Store them securely, control access through appropriate permissions, and rotate them when required.
