# AWS Zero to Hero – Day 15 : Amazon Elastic Container Registry (ECR)

## 1. Introduction to Amazon ECR

Amazon ECR stands for **Amazon Elastic Container Registry**.

It is an AWS service used to store and manage container images.

As a DevOps Engineer, I work with Docker images regularly. After building a Docker image, I need a place to store it so that other developers, servers or deployment services can access it.

This is where a container registry comes into the picture.

Some commonly used container registries are:

- Docker Hub
- Amazon ECR
- Google Container Registry (GCR)
- GitHub Container Registry (GHCR)
- Quay.io

In this lesson, I will learn how to create an ECR repository and push my first Docker image into it.

---

## 2. Understanding the Name ECR

Let's break down ECR into three parts:

- E – Elastic
- C – Container
- R – Registry

### A. Elastic

Elastic represents scalability and availability.

ECR is a managed AWS service that allows us to store and manage container images without managing the registry infrastructure ourselves.

### B. Container

A container is a package containing:

- Application code.
- Dependencies.
- Required software.
- Configuration needed to run the application.

I have already learned about containers and Docker in my previous lessons.

### C. Registry

A container registry is a place where we store and manage container images.

For example, suppose I have created a Docker image on my personal laptop.

I can push that image to a container registry.

Another developer, even if they are located in another part of the world, can pull the image from the registry if they have the required permissions.

### Simple Example

```text
       Developer Laptop
              |
              |
       Docker Image
              |
              v
       Container Registry
              |
       ------------------
       |                |
       v                v
   Developer A      Developer B
       |                |
       v                v
    Pull Image       Pull Image
```

This is the primary purpose of a container registry.

---

## 3. What Is a Container Registry?

A container registry stores container images so that they can be shared and used by different systems.

For example, when I build an application using Docker, I can push the image to a registry.

Later, I can pull that image onto an EC2 instance, Kubernetes cluster or another machine.

Some popular container registries include:

| Container Registry | Provider |
|---|---|
| Docker Hub | Docker |
| Amazon ECR | AWS |
| Google Container Registry | Google Cloud |
| GitHub Container Registry | GitHub |
| Quay.io | Red Hat |

ECR provides a container registry that integrates with other AWS services.

---

## 4. Difference Between Amazon ECR and Docker Hub

One important interview question is:

**What is the difference between ECR and Docker Hub?**

Both are container registries, but they have some differences.

### Docker Hub

Docker Hub is a popular container registry.

It allows developers to:

- Create public repositories.
- Create private repositories.
- Push Docker images.
- Pull Docker images.
- Share images with other users.

A public repository allows anyone to access and download its images.

A private repository restricts access to authorized users.

### Amazon ECR

Amazon ECR is AWS's managed container registry.

Its repositories are private by default.

ECR also supports public repositories.

One of its major advantages is integration with AWS IAM.

If an organization already uses AWS, it can use IAM users, roles and policies to control access to ECR.

### Comparison Table

| Feature | Docker Hub | Amazon ECR |
|---|---|---|
| Provider | Docker | AWS |
| Main purpose | Store container images | Store container images |
| Public repositories | Supported | Supported |
| Private repositories | Supported | Supported |
| Default repository visibility | Depends on repository creation settings | Private |
| Access management | Docker authentication and repository permissions | AWS IAM and repository policies |
| AWS integration | Requires appropriate configuration | Native AWS integration |
| ECS/EKS integration | Possible | Direct AWS integration |
| Image storage | Docker Hub infrastructure | AWS-managed infrastructure |

### Why Do Organizations Prefer ECR?

Suppose an organization is already using AWS.

It may have:

- Thousands of IAM users.
- Multiple IAM roles.
- Different permission policies.
- EC2 instances.
- ECS services.
- EKS clusters.

Instead of separately managing Docker Hub accounts for everyone, the organization can integrate ECR with its existing IAM setup.

This makes access management easier.

ECR also integrates well with AWS services such as:

- Amazon ECS.
- Amazon EKS.
- AWS Fargate.

### When Should I Use Docker Hub?

Docker Hub is useful for:

- Personal projects.
- Public Docker images.
- Sharing images with the community.
- Learning Docker.

### When Should I Use ECR?

ECR is useful when:

- My organization is already using AWS.
- I need private container repositories.
- I want IAM-based access control.
- I am deploying containers using ECS or EKS.
- I want to integrate image storage into an AWS-based CI/CD pipeline.

**My understanding:** Docker Hub and ECR both store container images. ECR becomes especially useful when my organization's infrastructure is already on AWS.

---

# 5. Practical: Push a Docker Image to Amazon ECR

Now I will practically create an ECR repository and push a Docker image from my local machine.

## Step 1: Open Amazon ECR

1. Log in to the AWS Management Console.
2. Search for `ECR`.
3. Open Amazon Elastic Container Registry.
4. Click **Get started** or **Create repository**.

ECR allows me to create repositories where I can store my container images.

---

## Step 2: Create an ECR Repository

Click **Create repository**.

There are two important repository types:

- Private repository.
- Public repository.

For this practical, I will create a private repository.

### Why Private?

A private repository means only authorized users and services can access the images.

By default, ECR creates private repositories.

Public repositories allow anyone to access images according to the repository's permissions.

For this demonstration, the repository name is:

```text
demo-app-repo
```

### Additional Repository Settings

While creating the repository, I can configure the following options.

**1. Image Tag Mutability**

Tag mutability controls whether an image tag can be overwritten.

For example, suppose an image has the tag:

```text
latest
```

If tag immutability is enabled, I cannot overwrite an existing image tag with another image using the same tag.

This helps prevent accidental replacement of images.

**2. Image Scanning**

ECR supports image scanning to identify known vulnerabilities in container images.

When scanning is enabled and configured, image findings can be viewed in ECR.

This is useful because I can check the security status of an image before using it.

After configuring the required settings, click **Create repository**.

My private ECR repository is now ready.

---

## Step 3: View Push Commands

After creating the repository:

1. Open the repository.
2. Click **View push commands**.

AWS provides the commands required to push an image into ECR.

The console provides commands for different operating systems, such as:

- macOS/Linux.
- Windows PowerShell.

I can copy the commands and execute them on my local machine.

---

## 6. Install and Configure AWS CLI

Before pushing an image to ECR, I need AWS CLI installed and configured.

### What Is AWS CLI?

AWS CLI stands for AWS Command Line Interface.

It is a command-line utility that allows me to interact with AWS services through AWS APIs.

I have already covered AWS CLI in Day 10.

If AWS CLI is not installed, I can follow the official installation documentation:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

### Verify AWS CLI Installation

Run:

```bash
aws --version
```

This displays the installed AWS CLI version.

### Configure AWS CLI

Run:

```bash
aws configure
```

AWS CLI asks for the following information:

```text
AWS Access Key ID
AWS Secret Access Key
Default region name
Default output format
```

Example:

```text
AWS Access Key ID: YOUR_ACCESS_KEY
AWS Secret Access Key: YOUR_SECRET_KEY
Default region name: ap-south-1
Default output format: json
```

The values above are illustrative.

**Important:** Never share AWS access keys or secret access keys publicly or commit them to GitHub.

For real-world workloads, prefer IAM roles or other temporary credential methods where possible.

---

## 7. Authenticate Docker with Amazon ECR

Now I need to authenticate Docker with my ECR registry.

In Docker Hub, I commonly use:

```bash
docker login
```

But ECR is a different registry.

So I need to provide the ECR registry address.

AWS provides a command that retrieves an authentication token and passes it to Docker.

The general command is:

```bash
aws ecr get-login-password --region REGION \
| docker login \
--username AWS \
--password-stdin ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com
```

Replace:

- `REGION` with my AWS Region.
- `ACCOUNT_ID` with my AWS account ID.

### Understanding the Command

**First part:**

```bash
aws ecr get-login-password --region REGION
```

This retrieves an authentication password for ECR.

**Second part:**

```bash
docker login --username AWS --password-stdin ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com
```

This uses the retrieved password to authenticate Docker with the ECR registry.

### What Does the Pipe Symbol Do?

The pipe symbol `|` passes the output of one command as the input to another command.

In this example:

1. AWS CLI retrieves the ECR authentication password.
2. The pipe passes the password to Docker.
3. Docker uses it to authenticate with ECR.

After running the command successfully, Docker is authenticated with the ECR registry.

---

## 8. IAM Permissions Required for ECR

If I am using the AWS root account for a demonstration, I have broad access to the AWS account.

However, in an organization, I should use an IAM user or role with the required permissions.

For pushing images, the identity needs permissions such as:

- `ecr:GetAuthorizationToken`
- `ecr:BatchCheckLayerAvailability`
- `ecr:InitiateLayerUpload`
- `ecr:UploadLayerPart`
- `ecr:CompleteLayerUpload`
- `ecr:PutImage`

For pulling images, permissions include:

- `ecr:GetAuthorizationToken`
- `ecr:BatchCheckLayerAvailability`
- `ecr:GetDownloadUrlForLayer`
- `ecr:BatchGetImage`

These permissions can be granted through suitable IAM policies.

**Important:** Do not grant unnecessary permissions. Use the minimum permissions required for the task.

---

# 9. Build a Docker Image Locally

Now I need a Docker image that I can push to ECR.

For this demonstration, I will use a simple Docker image.

First, create a Dockerfile.

Example:

```dockerfile
FROM nginx:latest
```

This uses the NGINX base image.

Now build the image:

```bash
docker build -t test-image .
```

### Understanding the Command

| Command | Meaning |
|---|---|
| `docker build` | Builds a Docker image |
| `-t` | Assigns a name/tag |
| `test-image` | Name of the image |
| `.` | Uses the current directory as the build context |

Now verify the image:

```bash
docker images
```

I should see my newly created image in the list.

---

## 10. Tag the Docker Image for ECR

Before pushing the image, I need to tag it with the ECR repository address.

General command:

```bash
docker tag test-image:latest \
ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/demo-app-repo:latest
```

Replace the account ID and Region with my actual values.

### Why Do We Need to Tag the Image?

When I build an image locally, it has a local name.

For example:

```text
test-image:latest
```

But Docker needs to know which registry and repository should receive the image.

The ECR registry address in the tag tells Docker where the image belongs.

The general format is:

```text
REGISTRY_URI/REPOSITORY_NAME:TAG
```

Example:

```text
123456789012.dkr.ecr.ap-south-1.amazonaws.com/demo-app-repo:latest
```

Now the local image has a tag pointing to my ECR repository.

---

## 11. Push the Docker Image to ECR

Now I can push the image.

Run:

```bash
docker push \
ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/demo-app-repo:latest
```

Docker uploads the image layers to Amazon ECR.

After the push is successful:

1. Open the AWS Console.
2. Go to Amazon ECR.
3. Open the `demo-app-repo` repository.
4. Refresh the page.

I should now see the uploaded image.

The image is stored in ECR and can be pulled by authorized users and services.

---

## 12. Pull an Image from ECR

Pushing an image is only one part of the workflow.

I can also pull an image from ECR onto another machine.

First, authenticate Docker with the ECR registry using the AWS CLI command explained earlier.

Then run:

```bash
docker pull \
ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/demo-app-repo:latest
```

Docker downloads the image from ECR.

Now I can use that image to create a container.

For example:

```bash
docker run -d -p 8080:80 \
ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/demo-app-repo:latest
```

This starts an NGINX container using the image stored in ECR.

---

# 13. Complete ECR Workflow

Here is the complete workflow I learned today.

```text
        Developer Laptop
               |
               v
         Write Dockerfile
               |
               v
         Build Docker Image
               |
               v
         Configure AWS CLI
               |
               v
       Authenticate with ECR
               |
               v
         Tag Docker Image
               |
               v
          Push Image
               |
               v
        Amazon ECR Repository
               |
               v
       Authorized User / Service
               |
               v
          Pull Image
               |
               v
        Run Container
```

This workflow is commonly used in container-based CI/CD pipelines.

For example, a CI/CD pipeline can build a Docker image, authenticate with ECR and push the image automatically.

---

# 14. Why Is ECR Important for DevOps Engineers?

As a DevOps Engineer, I work with Docker, Kubernetes and CI/CD pipelines.

ECR is useful because it provides a central place to store container images.

For example:

1. A developer writes application code.
2. A Docker image is created.
3. The CI/CD pipeline builds the image.
4. The image is pushed to ECR.
5. An ECS service or EKS cluster pulls the image.
6. The application is deployed.

ECR integrates with AWS container services such as ECS, EKS and Fargate.

This makes it an important service in AWS-based DevOps environments.

---

# 15. Important Points to Remember

1. ECR stands for Elastic Container Registry.
2. ECR is a managed AWS container registry.
3. It stores and manages container images.
4. Docker Hub and ECR are both container registries.
5. ECR repositories are private by default.
6. ECR also supports public repositories.
7. ECR integrates with AWS IAM.
8. AWS CLI is used to authenticate with ECR.
9. Docker images must be tagged with the ECR registry address before pushing.
10. `docker push` uploads images to ECR.
11. `docker pull` downloads images from ECR.
12. ECR integrates with ECS, EKS and Fargate.
13. ECR can scan images for known vulnerabilities.
14. ECR is a paid service, so I should monitor usage and clean up unnecessary resources.

---

# 16. Interview Questions and Answers

### Q1. What is Amazon ECR?

Amazon Elastic Container Registry is a managed AWS service used to store, manage and distribute container images.

### Q2. What is a container registry?

A container registry is a service used to store and distribute container images.

Examples include Docker Hub, Amazon ECR and GitHub Container Registry.

### Q3. What is the difference between ECR and Docker Hub?

Both are container registries. Docker Hub is a general-purpose container registry, while ECR is AWS's managed container registry with integration into AWS IAM and other AWS services.

### Q4. Are ECR repositories public or private?

ECR supports both public and private repositories. Private is the default repository visibility.

### Q5. How do you authenticate Docker with ECR?

I use the AWS CLI command `aws ecr get-login-password` and pass its output to `docker login`.

### Q6. What is the purpose of `docker tag`?

`docker tag` assigns another name to an existing image. For ECR, I use it to associate the local image with the ECR registry and repository address.

### Q7. What is the purpose of `docker push`?

`docker push` uploads a Docker image to a container registry.

### Q8. What is the purpose of `docker pull`?

`docker pull` downloads an image from a container registry.

### Q9. How does ECR integrate with IAM?

IAM controls which users and roles can authenticate, push images, pull images and manage ECR resources.

### Q10. Can ECR integrate with Kubernetes?

Yes. Amazon ECR can store images used by Amazon EKS workloads. Kubernetes nodes need the appropriate permissions to pull private images.

### Q11. What is ECR image scanning?

Image scanning checks container images for known software vulnerabilities.

### Q12. Why do organizations use ECR?

Organizations using AWS can use ECR for private image storage, centralized access control and integration with AWS container services and CI/CD pipelines.

---

# 17. Quick Revision

| Topic | Quick Explanation |
|---|---|
| ECR | Elastic Container Registry |
| Container Registry | Stores and distributes container images |
| Docker Hub | Popular container registry |
| Private Repository | Restricted image access |
| Public Repository | Publicly accessible images |
| AWS CLI | Command-line interface for AWS |
| `aws ecr get-login-password` | Retrieves ECR authentication password |
| `docker login` | Authenticates Docker with a registry |
| `docker build` | Builds a Docker image |
| `docker tag` | Tags an image with a registry address |
| `docker push` | Uploads an image |
| `docker pull` | Downloads an image |
| IAM | Controls access to ECR |
| Image Scanning | Checks for known vulnerabilities |

---

# 18. My Final Understanding

Today, I learned about Amazon Elastic Container Registry.

I understood that ECR is a managed AWS service used to store and manage container images.

I also learned the difference between Docker Hub and ECR. Both serve the same basic purpose, but ECR provides strong integration with AWS IAM and services such as ECS and EKS.

In the practical, I created a private ECR repository, configured AWS CLI, authenticated Docker with ECR, built a Docker image, tagged it with the ECR repository address and pushed it successfully.

Finally, I understood how another authorized machine or service can pull the image from ECR.

**Day 20 completed: Amazon Elastic Container Registry (ECR).**
