# AWS Zero to Hero – Day 16 : Amazon Elastic Container Service (ECS)

## 1. Introduction to Amazon ECS

Amazon ECS stands for **Amazon Elastic Container Service**.

It is an AWS container orchestration service used to deploy, manage and scale containerized applications.

Before understanding ECS, let's understand one important thing.

We already know that Docker allows us to:
- Build container images.
- Pull container images.
- Run containers.
- Manage container lifecycles.

But Docker alone has some limitations when we want to run containers in production environments.

This is where container orchestration platforms such as Kubernetes and ECS come into the picture.

In this lesson, I will learn:
- What is ECS?
- Why do we need container orchestration?
- Difference between ECS and Kubernetes.
- ECS advantages and disadvantages.
- ECS architecture and components.
- Difference between Fargate and EC2 launch types.
- How to deploy a Flask application on ECS.

---

## 2. Why Do We Need Container Orchestration?

Let's assume I have a virtual machine.

On top of this virtual machine, I install Docker.

Using Docker, I pull an image and run a container.

```text
        Virtual Machine
               |
               v
             Docker
               |
               v
           Container
               |
               v
          Application
```

At this point, my application is running.

But what happens when the application grows and starts receiving more traffic?

There are some problems with managing containers directly through Docker.

### Problem 1: No Automatic Healing

Imagine my application is running inside a Docker container.

Suddenly, the container stops because of some issue.

Docker does not automatically provide the complete orchestration capabilities needed to maintain the desired number of application containers.

If the container goes down, users may experience application downtime.

I could manually monitor the container and start it again, but this is not a reliable production solution.

This is where **Auto Healing** becomes important.

Auto healing means automatically detecting failed containers and replacing or restarting them to maintain the desired application state.

### Problem 2: No Automatic Scaling

Let's assume my application normally receives 100 API requests per day.

Suddenly, during a festival or special occasion, the application receives 10,000 API requests.

My existing containers might not have enough resources to handle the increased traffic.

I need a solution that can automatically increase or decrease the number of application instances depending on demand.

This is called **Auto Scaling**.

Docker alone does not provide the complete container orchestration functionality needed for this.

### Problem 3: Container IP Address Changes

Suppose my container has the following IP address:

```text
172.16.3.4
```

Now imagine the container goes down and I create another container.

The new container may receive a different IP address.

If users or other services are directly accessing the old container IP, they may experience connectivity problems.

We need a stable way to access containers even when they are replaced.

### Why Do We Need Container Orchestration?

These problems led to the development of container orchestration platforms.

Some examples include:

- Kubernetes.
- Amazon ECS.
- Docker Swarm.
- Apache Mesos.

These platforms help manage container workloads in production environments.

---

## 3. How Does Kubernetes Solve These Problems?

Kubernetes is an open-source container orchestration platform.

It provides features such as:

### A. Auto Healing

Kubernetes uses controllers to maintain the desired state.

For example, suppose I want three application replicas.

If one container fails, Kubernetes detects the difference between the desired and actual state and creates a replacement.

### B. Auto Scaling

Kubernetes provides different scaling mechanisms.

Examples:

- Horizontal Pod Autoscaler (HPA).
- Vertical Pod Autoscaler (VPA).
- Cluster Autoscaler.

HPA can increase or decrease the number of application replicas based on configured metrics.

### C. Stable Networking

Kubernetes provides Services and service discovery.

Even if individual Pods are replaced and their IP addresses change, applications can communicate through stable Service endpoints.

### Why Did Kubernetes Become Popular?

Kubernetes made it possible to run containerized applications reliably in production.

It also became popular because it is open source and has a large community.

Different organizations built their own Kubernetes-based solutions.

Examples include:

| Platform | Description |
|---|---|
| Kubernetes | Open-source container orchestration |
| Amazon EKS | AWS managed Kubernetes |
| Azure AKS | Azure managed Kubernetes |
| Google GKE | Google Cloud managed Kubernetes |
| Red Hat OpenShift | Enterprise Kubernetes platform |
| VMware Tanzu | Kubernetes-based enterprise platform |

---

## 4. What Is Amazon ECS?

AWS introduced its own container orchestration service called **Amazon ECS**.

Unlike Kubernetes, ECS is not based on Kubernetes.

AWS created its own container orchestration architecture with its own components.

For example, ECS uses:

- Clusters.
- Task Definitions.
- Tasks.
- Services.

It does not use Kubernetes concepts such as Pods and Deployments.

ECS is an AWS-managed container orchestration service.

It is designed to make deploying and managing containers simpler within AWS.

---

## 5. ECS vs Kubernetes

This is one of the most important scenario-based interview topics.

### A. ECS Is AWS-Specific

ECS is a proprietary AWS service.

Its components, such as Task Definitions, Tasks and Services, are specific to ECS.

Suppose my organization uses ECS today and decides to move from AWS to Azure.

I cannot directly take my ECS Task Definitions and run them as Azure Kubernetes resources.

I need to adapt the deployment configuration to the new platform.

Kubernetes is different because it is an open-source platform.

If I run Kubernetes on AWS today and move to Azure tomorrow, I can reuse many Kubernetes concepts and deployment manifests.

For example:

- Pods.
- Services.
- Deployments.
- Ingress resources.

These concepts are supported across Kubernetes environments.

This makes Kubernetes more portable across cloud providers.

### B. Kubernetes Has a Larger Community

Kubernetes is open source.

Developers and organizations around the world contribute to its development.

It continuously evolves with new features, integrations and improvements.

ECS is managed and developed by AWS.

It does not have the same open-source extension ecosystem as Kubernetes.

### C. Kubernetes Supports Custom Resource Definitions

One important Kubernetes feature is called **Custom Resource Definitions (CRDs)**.

CRDs allow users to extend the Kubernetes API with their own resource types.

Developers can also build controllers to manage these custom resources.

For example, many tools integrate deeply with Kubernetes using custom resources and controllers.

Some examples include:

- Istio.
- Argo CD.
- Flux CD.

These tools use Kubernetes APIs and ecosystem capabilities.

ECS does not provide the same Kubernetes CRD and controller extension model.

### D. Kubernetes Has a Larger Integration Ecosystem

Kubernetes supports many integrations, including:

- Ingress controllers.
- Service meshes.
- Advanced networking solutions.
- Secret management tools.
- Security integrations.
- GitOps tools.

For example, Kubernetes supports different Ingress controllers and service mesh solutions.

ECS also supports load balancing and other AWS integrations, but it does not have the same breadth of Kubernetes-native integrations.

### Comparison Table

| Feature | Amazon ECS | Kubernetes |
|---|---|---|
| Type | AWS container orchestration service | Open-source container orchestration platform |
| Ownership | AWS | Open-source community |
| Portability | AWS-specific | Portable across supported environments |
| Main components | Clusters, Tasks, Task Definitions, Services | Clusters, Pods, Deployments, Services |
| Custom Resource Definitions | Not supported as Kubernetes CRDs | Supported |
| Community ecosystem | AWS-focused | Large global ecosystem |
| Complexity | Generally simpler | More complex |
| Managed options | AWS manages ECS control plane | EKS and other managed Kubernetes services |
| Compute options | EC2 and Fargate | Depends on the Kubernetes environment |

---

## 6. Advantages of Amazon ECS

Although ECS does not have all the Kubernetes capabilities, it has some important advantages.

### A. Simple Architecture

ECS is generally easier to understand and operate than a self-managed Kubernetes environment.

For example, I can create:
1. An ECS cluster.
2. A Task Definition.
3. A Task.
4. An ECS Service.

This is enough to get a basic containerized application running.

### B. Managed Service

AWS manages the ECS control plane.

I don't need to install and maintain the ECS control plane myself.

### C. Fargate Support

One of the major advantages of ECS is that it supports AWS Fargate.

Fargate is a serverless compute engine for containers.

With Fargate, I don't need to manage the underlying EC2 instances.

### D. AWS Integration

ECS integrates with other AWS services, such as:

- IAM.
- CloudWatch.
- ECR.
- Elastic Load Balancing.
- VPC.

### E. Cost Considerations

ECS can be cost-effective for workloads that do not require the additional infrastructure and operational complexity of a full Kubernetes environment.

However, actual cost depends on compute, networking, storage, monitoring and workload requirements.

---

## 7. Difference Between ECS and EKS

AWS provides two important container orchestration services:

- ECS – Elastic Container Service.
- EKS – Elastic Kubernetes Service.

### Amazon ECS

ECS is AWS's own container orchestration platform.

It uses its own architecture and components.

### Amazon EKS

EKS is AWS's managed Kubernetes service.

It allows us to run Kubernetes on AWS without managing the entire Kubernetes control plane ourselves.

### Comparison

| Feature | ECS | EKS |
|---|---|---|
| Technology | AWS-native orchestration | Kubernetes |
| Architecture | AWS-specific | Kubernetes architecture |
| Main components | Tasks and Task Definitions | Pods and Deployments |
| Portability | AWS-specific | More portable |
| Complexity | Generally simpler | More complex |
| Kubernetes compatibility | No | Yes |
| CRDs | No Kubernetes CRD support | Supported |
| Compute | EC2 and Fargate | EC2 and supported Fargate configurations |

### Which One Should I Choose?

If an organization needs a simple AWS-native container orchestration solution, ECS can be a good choice.

If an organization needs Kubernetes compatibility, its ecosystem, portability and advanced integrations, EKS may be a better choice.

**Interview tip:** If the job description specifically mentions ECS, explain your ECS knowledge. If the interviewer asks about Kubernetes or EKS, discuss your Kubernetes experience instead.

---

## 8. ECS Architecture

Now let's understand the main components of ECS.

ECS has a simple architecture.

### 1. Cluster

A cluster is a logical grouping of tasks or services.

Before running containers using ECS, I can create a cluster.

### 2. Task Definition

A Task Definition is a blueprint that describes how my containerized application should run.

It includes information such as:

- Container image.
- CPU requirements.
- Memory requirements.
- Container ports.
- Environment variables.
- Logging configuration.
- IAM roles.

It is similar in purpose to a Kubernetes Pod specification, although the two are not exactly the same.

### 3. Task

A Task is a running instance of a Task Definition.

When I run a Task Definition, ECS launches a Task that runs the specified container or containers.

### 4. Service

An ECS Service helps maintain the desired number of running tasks.

For example, if I want three copies of my application running, I can configure the ECS Service with a desired count of three.

If a task fails, the service can replace it to maintain the desired count.

Services can also integrate with load balancers.

### ECS Architecture Diagram

```text
                ECS Cluster
                     |
          -----------------------
          |                     |
          v                     v
     Task Definition        ECS Service
          |                     |
          v                     v
         Task              Desired Count
          |                     |
          v                     v
      Container             Load Balancer
          |
          v
      Application
```

---

## 9. ECS Compute Options: EC2 and Fargate

ECS supports two major ways to run containers:

1. EC2 launch type.
2. Fargate launch type.

### A. EC2 Launch Type

With the EC2 launch type, I use EC2 instances as the compute infrastructure for my containers.

I am responsible for managing the underlying EC2 instances.

For example:
- Choosing instance types.
- Managing instance capacity.
- Monitoring instance health.
- Configuring Auto Scaling.

This provides more control over the infrastructure.

### B. Fargate Launch Type

Fargate is a serverless compute engine for containers.

With Fargate, I don't need to create or manage EC2 instances.

I specify the CPU and memory requirements for my tasks, and AWS manages the underlying compute infrastructure.

This reduces infrastructure management.

### EC2 vs Fargate

| Feature | EC2 | Fargate |
|---|---|---|
| Infrastructure | EC2 instances | AWS-managed compute |
| Server management | Customer manages instances | AWS manages underlying servers |
| Scaling | Manage instance capacity and task scaling | Manage task scaling without managing instances |
| Control | More control | Less infrastructure control |
| Maintenance | EC2 maintenance required | No EC2 instance maintenance |
| Billing | EC2 resource usage | Task CPU and memory usage, among other applicable charges |
| Best suited for | Workloads requiring infrastructure control | Workloads where server management should be minimized |

**My understanding:** If I use ECS with EC2, I manage the EC2 infrastructure. If I use ECS with Fargate, AWS manages the underlying compute infrastructure.

---

# 10. Important ECS Concepts

### Task Role

A Task Role provides permissions to the application containers running inside an ECS Task.

For example, suppose my application needs to access an S3 bucket.

I can attach the required S3 permissions to the Task Role.

The application can then use those permissions to access S3.

### Task Execution Role

A Task Execution Role provides permissions used by the ECS infrastructure and agent to perform actions needed to run the task.

For example:

- Pulling container images from ECR.
- Sending container logs to CloudWatch.

The Task Execution Role is separate from the Task Role.

| Role | Purpose |
|---|---|
| Task Role | Permissions used by application code inside the container |
| Task Execution Role | Permissions used by ECS to set up and run the task |

This distinction is important in interviews.

---

# 11. Practical: Deploy a Flask Application on ECS

Now I will deploy my first application using ECS.

The application is a simple Python Flask application.

The complete workflow is:

1. Create an ECS cluster.
2. Build a Docker image.
3. Push the image to ECR.
4. Create an ECS Task Definition.
5. Run the Task.
6. Verify the container.
7. Check application logs in CloudWatch.

## Step 1: Open Amazon ECS

1. Log in to the AWS Management Console.
2. Search for `ECS`.
3. Open Amazon Elastic Container Service.
4. Select **Clusters**.
5. Click **Create cluster**.

Provide a cluster name:

```text
demo-ecs-cluster
```

Keep the basic configuration.

For this demonstration, we will use the default VPC and its available subnets.

### Choose Compute Configuration

ECS provides two main compute options:

- AWS Fargate.
- Amazon EC2 instances.

For this practical, select **Fargate**.

Fargate is serverless, so I don't need to manage EC2 instances.

Click **Create**.

The ECS cluster will be created.

---

## Step 2: Understand the Cluster

After creating the cluster, open it.

Initially, there are no running tasks or services.

The cluster is ready, but I haven't deployed an application yet.

The cluster provides an environment where I can run my ECS workloads.

---

## Step 3: Prepare the Flask Application

For this practical, we will use a simple Flask application.

The project structure is:

```text
ecs-demo/
│
├── Dockerfile
└── app.py
```

### Dockerfile

```dockerfile
FROM python:3.9

WORKDIR /app

COPY . .

RUN pip install flask

EXPOSE 3000

CMD ["python", "app.py"]
```

### app.py

```python
from flask import Flask

app = Flask(__name__)

@app.route('/api')
def api():
    return {"message": "ECS application is running"}

@app.route('/greeting')
def greeting():
    return {"message": "Hello from AWS ECS"}

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=3000)
```

This application provides two API endpoints:

| Endpoint | Purpose |
|---|---|
| `/api` | Returns an API response |
| `/greeting` | Returns a greeting message |

The application listens on port `3000`.

---

## Step 4: Create an ECR Repository

Before deploying the application, I need to store its Docker image in ECR.

1. Open Amazon ECR.
2. Select Private Registry.
3. Click **Create repository**.
4. Provide a repository name.

Example:

```text
ecs-demo-repo
```

5. Keep the repository private.
6. Click **Create repository**.

Now my ECR repository is ready.

---

## Step 5: Authenticate Docker with ECR

I need to authenticate Docker with the ECR registry.

Use the command:

```bash
aws ecr get-login-password --region REGION \
| docker login \
--username AWS \
--password-stdin ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com
```

Replace the account ID and Region with the values from my AWS account.

Once authentication succeeds, I can build and push the image.

---

## Step 6: Build and Tag the Docker Image

I can build and tag the image using:

```bash
docker build -t ecs-demo-repo .
```

Now tag it with the ECR repository address:

```bash
docker tag ecs-demo-repo:latest \
ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/ecs-demo-repo:latest
```

This connects my local Docker image to the ECR repository.

---

## Step 7: Push the Image to ECR

Run:

```bash
docker push \
ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/ecs-demo-repo:latest
```

After the push completes, open the ECR repository.

Refresh the page.

The Docker image should now be available in ECR.

This completes the image preparation step.

---

# 12. Create an ECS Task Definition

Now I need to create a Task Definition.

1. Open Amazon ECS.
2. Select **Task Definitions**.
3. Click **Create new task definition**.

Provide a name:

```text
demo-ecs-example
```

### Choose Launch Type

Select Fargate.

### Operating System

Select Linux.

### CPU and Memory

Choose a suitable CPU and memory configuration supported by Fargate.

For this small Flask demonstration, select a minimal suitable configuration.

### Configure Task Role

The Task Role is used when application code needs permission to access other AWS services.

For example, if my Flask application needs to access S3, I can configure the required permissions here.

For this basic application, an additional Task Role is not necessary.

### Configure Task Execution Role

The Task Execution Role is used by ECS for tasks such as:

- Pulling images from ECR.
- Sending logs to CloudWatch.

Select or create an execution role with the required permissions.

---

## 13. Configure the Container

Now provide the container details.

### Container Name

```text
example
```

### Image URI

Copy the image URI from ECR.

Example:

```text
ACCOUNT_ID.dkr.ecr.REGION.amazonaws.com/ecs-demo-repo:latest
```

### Port Mapping

My Flask application listens on port 3000.

Therefore, configure:

| Setting | Value |
|---|---|
| Container port | 3000 |
| Protocol | TCP |
| Port mapping | 3000 |

Port mapping tells ECS which container port the application uses.

### Logging Configuration

Enable CloudWatch logging.

Provide a log group and the required configuration.

This allows me to view application logs from CloudWatch.

Once the configuration is complete, click **Create**.

My Task Definition is now created.

---

## 14. Run the Task

Creating a Task Definition does not automatically mean that my application is running.

I need to run the Task Definition.

Follow these steps:

1. Open the Task Definition.
2. Select the active revision.
3. Click **Actions**.
4. Select **Run task**.
5. Choose the ECS cluster.
6. Select Fargate as the launch type.
7. Configure any required networking settings.
8. Click **Create** or **Run**.

ECS starts provisioning the task.

### Understanding Task Status

Initially, the task may show:

```text
PROVISIONING
```

After the required infrastructure is ready, it moves to:

```text
RUNNING
```

When the task reaches RUNNING status, the container is running.

Now I have successfully deployed my first Flask application on ECS.

---

## 15. Verify the Application and Logs

After the task starts:

1. Open the ECS cluster.
2. Go to the Tasks section.
3. Select the running task.
4. Check the container details.
5. Open the CloudWatch logs.

The logs help me understand whether the application started successfully.

For example, I should see output indicating that the Flask application is listening on port 3000.

### Important: Accessing the Application

The demonstration focuses on deploying the task and checking its logs.

To access the Flask application from outside, I also need to configure network access.

This can include:

- A public IP address or load balancer.
- Appropriate subnet and routing configuration.
- A security group allowing the required traffic.
- The correct application port.

For a production deployment, an Application Load Balancer and an ECS Service are commonly used.

---

# 16. ECS Task vs ECS Service

These are two important concepts.

### Task

A Task is a running instance of a Task Definition.

It runs the containerized application.

### Service

An ECS Service manages the desired number of running tasks.

For example, suppose I want three copies of my Flask application.

I can create an ECS Service with:

```text
Desired count = 3
```

ECS will try to maintain three running tasks.

If one task fails, the service can start a replacement.

A service can also integrate with an Application Load Balancer to distribute traffic across the running tasks.

| Task | Service |
|---|---|
| Runs containers | Maintains desired task count |
| Created from Task Definition | Uses a Task Definition |
| Can be run independently | Manages tasks continuously |
| Suitable for one-time or standalone execution | Suitable for long-running applications |

---

# 17. Complete ECS Deployment Workflow

```text
       Python Flask Application
                  |
                  v
             Dockerfile
                  |
                  v
          Build Docker Image
                  |
                  v
             Amazon ECR
                  |
                  v
           Push Image to ECR
                  |
                  v
           ECS Task Definition
                  |
                  v
              ECS Task
                  |
                  v
           Fargate Compute
                  |
                  v
          Running Container
                  |
                  v
          Flask Application
                  |
                  v
          CloudWatch Logs
```

---

# 18. Important ECS Interview Questions and Answers

### Q1. What is Amazon ECS?

Amazon ECS is a managed AWS container orchestration service used to deploy, manage and scale containerized applications.

### Q2. Why do we need ECS when Docker is available?

Docker allows us to build and run containers, but production environments also need orchestration capabilities such as maintaining desired container counts, replacing failed tasks and scaling workloads. ECS provides these capabilities.

### Q3. What is the difference between ECS and Kubernetes?

ECS is an AWS-native container orchestration service, whereas Kubernetes is an open-source container orchestration platform. ECS uses Task Definitions and Tasks, while Kubernetes uses Pods and Deployments.

### Q4. What is the difference between ECS and EKS?

ECS is AWS's own container orchestration platform. EKS is AWS's managed Kubernetes service.

### Q5. What is a Cluster in ECS?

A cluster is a logical grouping of ECS tasks and services.

### Q6. What is a Task Definition?

A Task Definition is a blueprint that specifies how containers should run, including their image, CPU, memory, ports and other configurations.

### Q7. What is a Task in ECS?

A Task is a running instance of a Task Definition.

### Q8. What is an ECS Service?

An ECS Service maintains the desired number of running tasks and can integrate with load balancers.

### Q9. What is Fargate?

AWS Fargate is a serverless compute engine for containers. It allows me to run containers without managing EC2 instances.

### Q10. What is the difference between EC2 and Fargate in ECS?

With EC2, I manage the underlying EC2 instances. With Fargate, AWS manages the underlying compute infrastructure.

### Q11. What is a Task Role?

A Task Role provides IAM permissions to the application containers running inside an ECS task.

### Q12. What is a Task Execution Role?

A Task Execution Role provides permissions required by ECS to perform operations such as pulling images from ECR and sending logs to CloudWatch.

### Q13. How does ECS integrate with ECR?

ECR stores container images, and ECS uses those images to run containers through Task Definitions.

### Q14. How can I monitor ECS applications?

I can integrate ECS with CloudWatch to collect container logs and monitoring information.

### Q15. Can ECS automatically replace failed tasks?

Yes. When tasks are managed by an ECS Service, ECS can replace failed tasks to maintain the desired task count.

### Q16. Why would an organization choose ECS over EKS?

An organization may choose ECS when it wants a simpler AWS-native container orchestration solution without needing the broader Kubernetes ecosystem.

---

# 19. Scenario-Based Interview Questions

### Scenario 1: Your container stops unexpectedly. How will you maintain application availability?

I can use an ECS Service to maintain the desired number of running tasks.

If a task fails, ECS can replace it and maintain the required task count.

### Scenario 2: Your application receives sudden traffic.

I can configure ECS Service Auto Scaling to increase the desired task count based on metrics or scaling policies.

I can also integrate an Application Load Balancer to distribute traffic.

### Scenario 3: Your application needs access to an S3 bucket.

I can attach an IAM Task Role with the required S3 permissions.

The application can use the role to access S3 securely.

### Scenario 4: Your ECS container logs are not visible.

I would check:

1. Task Definition logging configuration.
2. Task Execution Role permissions.
3. CloudWatch log group.
4. Container startup logs.
5. ECS task status and failure reasons.

### Scenario 5: Your organization wants to avoid managing EC2 instances.

I can use ECS with Fargate.

Fargate manages the underlying compute infrastructure, so I don't need to maintain EC2 instances.

### Scenario 6: Your organization wants to move workloads from AWS to Azure.

If the application is heavily dependent on ECS-specific resources, migration may require additional work.

If portability across cloud providers is important, Kubernetes can be a better option because it has a common open-source API and ecosystem.

### Scenario 7: Your application needs to pull a private Docker image from ECR.

I need to configure the ECS Task Execution Role with the required ECR permissions.

ECS can then authenticate and pull the image.

---

# 20. Quick Revision

| Topic | Quick Explanation |
|---|---|
| ECS | AWS container orchestration service |
| EKS | AWS managed Kubernetes service |
| Docker | Container platform |
| Auto Healing | Replacing failed workloads |
| Auto Scaling | Increasing or decreasing workload capacity |
| Cluster | Logical grouping of ECS workloads |
| Task Definition | Blueprint for running containers |
| Task | Running instance of a Task Definition |
| Service | Maintains desired task count |
| Fargate | Serverless compute for containers |
| EC2 Launch Type | Runs containers on EC2 infrastructure |
| Task Role | Permissions for application containers |
| Task Execution Role | Permissions for ECS task setup and execution |
| ECR | Stores container images |
| CloudWatch | Monitoring and logging |

---

# 21. My Final Understanding

Today, I learned about Amazon ECS and why container orchestration is important.

I understood that Docker helps us build and run containers, but production environments also require capabilities such as auto healing, auto scaling and service management.

I learned how ECS provides container orchestration using its own architecture.

The most important ECS components are:

- Cluster.
- Task Definition.
- Task.
- Service.

I also understood the difference between ECS and Kubernetes, ECS and EKS, and EC2 and Fargate.

In the practical, I created an ECS cluster, prepared a Python Flask application, built a Docker image, pushed it to ECR, created a Task Definition and successfully ran the application using Fargate.

Finally, I learned how ECS integrates with IAM, ECR and CloudWatch.

**Day 21 completed: Amazon Elastic Container Service (ECS).**
