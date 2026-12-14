# AWS Zero to Hero – Day 19 : Cloud Migration Strategies on AWS

## Introduction

In Day 19 of the AWS Zero to Hero series, I learned about **Cloud Migration Strategies** and how organizations move their applications from on-premises infrastructure to cloud platforms such as AWS, Azure and GCP.

Many organizations still run their applications in on-premises data centers. Some are planning to migrate to the cloud, while others are already working on migration projects.

As a DevOps Engineer, understanding cloud migration is important because I may be involved in planning, migrating, monitoring and optimizing applications during this process.

One important thing I learned is that cloud migration is not just about moving an application from one server to another. It involves multiple stages and requires coordination between development, operations and infrastructure teams.

## 1. What Is Cloud Migration?

Cloud migration is the process of moving applications, databases, infrastructure and other workloads from an existing environment to a cloud platform.

For example:

An organization currently runs its applications in an on-premises data center.

It decides to move those applications to AWS.

The organization needs to evaluate its existing infrastructure, plan the migration, choose the right migration strategy, move the applications and monitor their performance.

This complete process is called cloud migration.

## 2. Five Stages of a Cloud Migration Project

One of the most important concepts from this lesson is that a real cloud migration project follows five major stages.

1. Preparation
2. Planning
3. Migrate
4. Monitor
5. Optimize

These stages help organizations complete migration in a structured way.

### Stage 1: Preparation

Preparation is the first stage of a cloud migration project.

During this stage, we understand the existing application architecture.

For example, suppose an organization has 200 microservices or one large monolithic application.

The development and DevOps teams need to understand:

- What applications are currently running?
- Are they monolithic or microservices-based?
- What infrastructure do they depend on?
- Which applications need architectural changes?
- Are they ready to run in a cloud environment?

#### Monolithic Application vs Microservices

A monolithic application is an application where multiple functionalities are developed and deployed together as one unit.

A microservices architecture divides an application into smaller, independent services.

For example, an e-commerce application can have:

- Login service
- Payment service
- Order service
- Product service
- Notification service

Each microservice can be developed, deployed and managed independently.

#### Why Do Organizations Move Towards Microservices?

Microservices work well with containerization because individual services can be packaged and deployed as containers.

For example:

- Docker can be used to package applications.
- Kubernetes can be used to orchestrate containers.
- AWS EKS can be used to run Kubernetes workloads.

If an organization has a large monolithic application, it may decide to split it into microservices before migrating to the cloud.

However, this depends on the application and business requirements. Not every monolithic application must be converted into microservices before migration.

**My understanding:** Preparation is about understanding the existing architecture and identifying what needs to change before migration begins.

### Stage 2: Planning

After preparation, we move to the planning stage.

During planning, we decide two important things:

1. Which applications should be migrated first?
2. Which cloud migration strategy should we follow?

#### A. Divide Applications into Phases

Suppose an organization has 200 microservices.

Migrating all 200 applications at once can be risky.

Instead, the organization can divide them into multiple phases.

For example:

| Phase | Applications | Priority |
|---|---:|---|
| Phase 1 | 50 | Less critical |
| Phase 2 | 40 | Moderately critical |
| Phase 3 | 40 | Important |
| Phase 4 | 40 | Highly critical |
| Phase 5 | 30 | Most critical |

These numbers are only an example.

The organization can decide the number of phases based on application complexity, dependencies and business requirements.

Less critical applications can be migrated first.

More critical applications can be migrated later after the team gains confidence from earlier migration phases.

This also allows the organization to perform proof of concepts using less critical applications.

#### B. Choose a Cloud Migration Strategy

The next important decision is choosing the right migration strategy.

AWS migration discussions commonly refer to the seven migration strategies, often called the **7 Rs**.

They are:

1. Rehost
2. Replatform
3. Refactor / Re-architect
4. Relocate
5. Retain
6. Retire
7. Repurchase

I will explain each strategy in detail later in this document.

**My understanding:** Planning decides the migration phases and the approach that should be followed for each application.

### Stage 3: Migrate

After preparation and planning, we start migrating applications to the cloud.

For example, suppose Phase 1 contains 50 applications.

The DevOps team starts moving these applications from the on-premises environment to AWS.

As a DevOps Engineer, I may perform activities such as:

- Writing Terraform scripts to provision AWS infrastructure.
- Writing shell scripts to automate tasks.
- Creating EC2 instances.
- Deploying applications.
- Configuring networking and security.
- Configuring CloudWatch monitoring.
- Creating scheduled jobs using cron.
- Automating deployment and testing using Jenkins.

The exact tasks depend on the migration strategy and application architecture.

Migration is not necessarily a one-time activity.

If an organization divides its migration into five phases, the migration stage will be performed across all five phases.

Some large migration projects may continue for one, two or even three years.

### Stage 4: Monitor

After migrating applications, we should not immediately assume that the migration is successful.

We need to monitor the applications and verify that they are working correctly.

For example, after migrating 50 applications in Phase 1, the team may monitor them for one or two months, depending on their criticality.

During this period, the team can:

- Monitor application performance.
- Check CPU and memory utilization.
- Monitor application logs.
- Check error rates.
- Verify application availability.
- Collect customer feedback.
- Compare the previous performance with the new cloud environment.

We can use AWS CloudWatch to create metrics, alarms and dashboards.

We can also use automated testing scripts to verify application functionality.

For example, the testing team may provide automation scripts that need to run every day.

As a DevOps Engineer, I can:

1. Configure a Jenkins instance.
2. Create a scheduled pipeline or cron job.
3. Execute automated tests.
4. Monitor the test results.
5. Report failures to the team.

Once the team confirms that Phase 1 is stable, it can proceed with the next phase.

### Stage 5: Optimize

Optimization is the final stage of the overall migration process.

After migrating applications, the organization evaluates whether the migration achieved its objectives.

For example:

- Did infrastructure costs decrease?
- Did application availability improve?
- Did maintenance overhead reduce?
- Did scalability improve?
- Did deployment become easier?

Suppose the organization achieved 40% cost optimization after migration.

The team may now identify additional opportunities to improve that result to 50%.

Possible optimization activities include:

- Right-sizing EC2 instances.
- Using Auto Scaling.
- Optimizing storage.
- Reviewing unnecessary resources.
- Improving application architecture.
- Using managed AWS services where appropriate.

The organization can create tasks or Jira tickets to track these improvements.

**My understanding:** Optimization helps the organization get more value from its cloud infrastructure after migration.

## 3. Understanding the Seven Cloud Migration Strategies (7 Rs)

The seven migration strategies help organizations decide what to do with each application during migration.

Different applications may require different strategies.

### 1. Rehost – Lift and Shift

Rehost is also called **Lift and Shift**.

In this strategy, we move applications from the existing infrastructure to the cloud with minimal changes.

#### Example

Suppose an organization has an on-premises Kubernetes cluster.

It contains:

- Three worker nodes.
- Three namespaces.
- Ten microservices deployed as pods.

The organization decides to migrate these workloads to AWS.

Using the rehost strategy, it can create a similar Kubernetes environment on AWS and deploy the same applications.

The application architecture remains mostly unchanged.

```text
On-Premises Environment
        |
        v
Kubernetes Cluster
        |
        v
   10 Microservices
        |
        | Lift and Shift
        v
      AWS Cloud
        |
        v
Kubernetes Environment
        |
        v
   10 Microservices
```

#### Advantages

- Requires fewer application changes.
- Faster migration compared to major re-architecture.
- Useful when applications are already platform-independent.
- Helps move workloads away from on-premises infrastructure.

#### Disadvantages

- Does not automatically take full advantage of cloud-native services.
- Existing architectural limitations may remain.
- Cost and performance improvements may be limited initially.

#### When Should I Use Rehost?

Use rehost when the organization wants to move applications quickly without making major changes.

### 2. Replatform

Replatform is similar to rehost, but we make some changes to take advantage of cloud capabilities.

We do not completely redesign the application.

Instead, we make selected improvements to infrastructure or the platform.

#### Example

Suppose an organization is migrating its Kubernetes applications to AWS.

It can migrate the applications while also making improvements to the architecture.

For example:

- Improving availability.
- Using AWS-managed services.
- Improving scalability.
- Applying AWS infrastructure best practices.
- Improving cost efficiency.

The application remains mostly the same, but the underlying platform is improved.

#### Advantages

- Takes advantage of cloud features.
- Improves availability and scalability.
- Requires fewer changes than a complete re-architecture.
- Can improve operational efficiency.

#### When Should I Use Replatform?

Use replatform when the organization wants to migrate applications while making selected cloud-related improvements.

### 3. Refactor / Re-architect

Refactoring or re-architecting involves making significant changes to an application's architecture.

This strategy is useful when the existing application architecture does not meet the organization's future requirements.

#### Example

Suppose an organization has a large monolithic application.

The organization wants to move to AWS and adopt a modern microservices architecture.

The development and DevOps teams can:

1. Analyze the existing monolithic application.
2. Identify independent functionalities.
3. Divide the application into microservices.
4. Containerize individual services.
5. Deploy them using a container orchestration platform.
6. Use AWS services to improve scalability and availability.

```text
Existing Architecture

       Monolithic Application
                 |
                 v
          Single Deployment


New Architecture

       Microservices Architecture
                 |
       ---------------------
       |         |         |
       v         v         v
     Login    Payment    Orders
    Service   Service   Service
       |         |         |
       v         v         v
     Containerized Applications
                 |
                 v
             AWS Cloud
```

#### Advantages

- Allows organizations to modernize applications.
- Helps improve scalability.
- Supports independent deployments.
- Makes better use of cloud-native services.
- Can improve application maintainability.

#### Disadvantages

- Requires significant development effort.
- Can take more time.
- Requires architectural planning and testing.
- May increase migration complexity.

#### When Should I Use Refactor?

Use refactoring when the organization wants to modernize an application or make significant architectural improvements.

### 4. Relocate

Relocate means moving an existing infrastructure environment to another cloud environment without significantly changing the applications.

The lesson gives an example involving Kubernetes platforms.

Suppose an organization is running a Kubernetes environment on-premises.

It may decide to move to a platform such as:

- Amazon EKS.
- Red Hat OpenShift on AWS (ROSA).

This involves moving to a different platform while keeping the application workloads largely unchanged.

#### When Should I Use Relocate?

Use relocate when the organization wants to move an existing platform or infrastructure environment to another environment with minimal application changes.

### 5. Retain

Retain means keeping certain applications in their existing environment instead of migrating them to the cloud.

Not every application needs to be migrated.

#### Example

Suppose a banking organization has 200 applications.

Some applications contain highly sensitive customer information or support critical payment and transaction operations.

The organization may decide to keep these applications on-premises.

The remaining applications can be migrated to AWS.

The cloud-hosted applications can communicate with the retained on-premises applications through secure network connectivity.

```text
                AWS Cloud
                   |
          -------------------
          |                 |
       App 1              App 2
          |                 |
          -------------------
                   |
            Secure Connection
                   |
                   v
           On-Premises
                   |
             Critical App
```

#### When Should I Use Retain?

Use retain when:

- Applications are too sensitive to migrate.
- There are technical or business restrictions.
- Migration is not currently necessary.
- The organization plans to migrate them later.

### 6. Retire

Retire means removing applications that are no longer needed.

#### Example

Suppose an organization has 200 applications.

After analyzing them, the team discovers that 10 applications are no longer being used.

Migrating these applications would waste time and money.

Instead, the organization can retire them.

#### When Should I Use Retire?

Use retire when:

- Applications are no longer used.
- Applications have no active business requirement.
- Maintaining them creates unnecessary cost.
- Their functionality is no longer required.

### 7. Repurchase

Repurchase means replacing an existing application or software solution with a different product, often a cloud-based or SaaS solution.

#### Example

Suppose an organization uses a particular software platform on-premises.

Instead of migrating and maintaining the same software, it decides to purchase or subscribe to an alternative service.

The organization replaces the existing solution with the new product.

#### When Should I Use Repurchase?

Use repurchase when the organization wants to replace an existing application or software product with an alternative solution.

## 4. Comparison of the Seven Migration Strategies

| Strategy | Meaning | Example |
|---|---|---|
| Rehost | Move with minimal changes | Move existing VMs or workloads to AWS |
| Replatform | Move with selected improvements | Adopt managed cloud services |
| Refactor / Re-architect | Make significant architectural changes | Convert a monolith into microservices |
| Relocate | Move an existing platform or infrastructure environment | Move a platform environment to AWS |
| Retain | Keep the application where it is | Keep sensitive banking applications on-premises |
| Retire | Remove applications that are no longer needed | Shut down unused applications |
| Repurchase | Replace existing software with another product | Replace an on-premises solution with SaaS |

**Important:** Organizations do not necessarily use all seven strategies for every application. The choice depends on application architecture, business requirements, cost, security and migration goals.

## 5. How Migration Strategies Fit into the Five Project Stages

The seven Rs are not the complete cloud migration project.

They help the organization decide what to do with individual applications, mainly during preparation and planning.

The overall migration project still follows five stages.

| Project Stage | What Happens |
|---|---|
| Preparation | Understand the existing architecture and applications |
| Planning | Divide applications into phases and choose migration strategies |
| Migrate | Move applications to AWS |
| Monitor | Verify application performance and stability |
| Optimize | Improve cost, availability and efficiency |

### Important Difference

**Five migration project stages:** Explain how the overall project is carried out.

**Seven migration strategies:** Explain what approach is selected for each application.

This distinction is especially important during interviews.

## 6. What Does a DevOps Engineer Do During Cloud Migration?

A DevOps Engineer plays an important role during migration.

The exact responsibilities depend on the organization and the selected migration strategy.

Some common activities include:

| Activity | Tools / Services |
|---|---|
| Infrastructure provisioning | Terraform, CloudFormation |
| Server creation | AWS EC2 |
| Application deployment | Docker, Kubernetes, EKS |
| Automation | Bash, Shell Scripts, Python |
| CI/CD | Jenkins, GitHub Actions |
| Monitoring | Amazon CloudWatch |
| Logging | CloudWatch Logs |
| Scheduled automation | Cron jobs |
| Testing | Automated testing scripts |
| Infrastructure optimization | AWS cost and monitoring tools |

### Example Workflow

Suppose I am migrating an application from an on-premises environment to AWS.

My responsibilities may include:

1. Understanding the existing infrastructure.
2. Creating AWS resources using Terraform.
3. Configuring networking and security.
4. Deploying the application.
5. Configuring CI/CD automation.
6. Setting up CloudWatch monitoring.
7. Running automated tests.
8. Monitoring application performance.
9. Identifying issues and fixing them.
10. Optimizing infrastructure after migration.

## 7. Database Migration During Cloud Migration

One important part of cloud migration is database migration.

Many applications depend on databases to store information.

For example:

- MySQL
- PostgreSQL
- Oracle
- Microsoft SQL Server

When migrating applications, we also need to consider how their databases will be migrated.

The lesson highlights two important considerations.

### Step 1: Choose the Right AWS Database Service

Suppose an organization is using MySQL on-premises.

AWS provides managed database services such as Amazon RDS.

Instead of managing the entire database infrastructure manually, the organization can consider migrating to Amazon RDS.

RDS is a managed relational database service.

AWS manages many infrastructure-level database administration tasks, allowing teams to focus more on their applications and data.

### Step 2: Take Database Backups

Database migration must be handled carefully because data loss can have serious consequences.

Before migration, we should:

- Take database backups.
- Verify that backups are usable.
- Plan the migration process.
- Validate the migrated data.
- Prepare a rollback strategy.

The lesson also highlights keeping the existing production or staging database available during migration.

If something goes wrong, the application may need to be redirected to the original database.

For example:

```text
Before Migration

Application
    |
    v
On-Premises Database


During Migration

Application
    |
    v
AWS Database
    |
    v
Validate Data and Application


If Migration Fails

Application
    |
    v
Original On-Premises Database
```

The exact cutover and rollback approach depends on the database and migration architecture.

**My understanding:** Database migration requires extra care because we must protect data integrity, availability and application connectivity.

## 8. Interview Questions and Answers

### Q1. What is cloud migration?

Cloud migration is the process of moving applications, databases and workloads from an existing infrastructure environment to a cloud platform such as AWS.

### Q2. What are the five stages of a cloud migration project?

The five stages are:

1. Preparation.
2. Planning.
3. Migrate.
4. Monitor.
5. Optimize.

### Q3. What happens during the preparation stage?

We understand the existing application architecture, infrastructure, dependencies and requirements. We also identify whether applications need architectural changes before migration.

### Q4. What happens during the planning stage?

We divide applications into migration phases and select the appropriate migration strategy for each application.

### Q5. What is Lift and Shift?

Lift and Shift is another name for the rehost strategy. It means moving applications from an existing environment to the cloud with minimal changes.

### Q6. What is the difference between Rehost and Replatform?

Rehost moves applications with minimal changes.

Replatform moves applications while making selected improvements to take advantage of cloud capabilities.

### Q7. What is Refactoring?

Refactoring or re-architecting involves making significant changes to an application's architecture.

For example, converting a monolithic application into microservices.

### Q8. What is Retain?

Retain means keeping selected applications in their existing environment instead of migrating them immediately.

### Q9. What is Retire?

Retire means removing applications that are no longer required.

### Q10. What is Repurchase?

Repurchase means replacing an existing software solution with another product or service.

### Q11. What is Relocate?

Relocate involves moving an existing infrastructure or platform environment to another environment without significantly changing the application workloads.

### Q12. Why do organizations divide migration into phases?

Migrating everything at once can increase risk.

Dividing applications into phases helps organizations migrate gradually, test applications and monitor stability before moving to the next phase.

### Q13. Why is monitoring important after migration?

Monitoring helps identify performance problems, errors, availability issues and unexpected behavior after applications are moved to the cloud.

### Q14. What does optimization mean after migration?

Optimization means evaluating the migrated environment and improving cost, scalability, performance, availability and resource utilization.

### Q15. What should we consider when migrating databases?

We should select the right database service, take backups, validate migrated data, maintain availability and prepare a rollback plan.

## 9. Scenario-Based Interview Questions

### Scenario 1: Your organization has 200 applications. Would you migrate all of them at once?

**Answer:**

No. I would first analyze the applications and divide them into multiple migration phases based on criticality, dependencies and complexity.

I would begin with less critical applications, monitor their performance and proceed with more critical applications after validating the earlier phases.

### Scenario 2: Your organization has a monolithic application and wants to modernize it on AWS. Which strategy would you choose?

**Answer:**

I would consider the refactor or re-architecture strategy.

The development and DevOps teams could divide the monolithic application into microservices, containerize individual services and deploy them using an appropriate AWS container platform.

### Scenario 3: Your organization wants to move applications quickly with minimal changes. Which strategy would you choose?

**Answer:**

I would choose Rehost, also called Lift and Shift.

This approach allows us to move applications to AWS without making significant changes to the existing architecture.

### Scenario 4: Your organization has highly sensitive banking applications that cannot be moved to AWS. What would you do?

**Answer:**

I would consider the Retain strategy.

We can keep those applications on-premises and establish secure connectivity between the cloud-hosted applications and the retained applications.

### Scenario 5: Your organization has 20 applications that nobody uses. Should you migrate them?

**Answer:**

Not necessarily. I would evaluate whether those applications are still required.

If they are no longer needed, I would recommend the Retire strategy instead of spending resources migrating them.

### Scenario 6: After migrating applications to AWS, users report slow performance. What would you do?

**Answer:**

I would investigate the issue using monitoring and logging tools such as CloudWatch.

I would check CPU and memory utilization, application logs, network performance and database response times.

After identifying the bottleneck, I would take appropriate optimization actions.

### Scenario 7: Your database migration fails and the application cannot connect to the new database. What would you do?

**Answer:**

I would follow the prepared rollback plan.

If the original database is still available and consistent, I would redirect the application to the original database while investigating the migration failure.

I would also validate the backup and migrated data before attempting the migration again.

## 10. How to Explain Cloud Migration in an Interview

If an interviewer asks:

**"How would you approach migrating an organization's applications from on-premises infrastructure to AWS?"**

I can structure my answer like this:

"I would divide the cloud migration project into five stages: Preparation, Planning, Migration, Monitoring and Optimization.

First, during preparation, I would analyze the existing application architecture, infrastructure and dependencies. I would identify whether the applications are monolithic or already using microservices.

Second, during planning, I would divide the applications into multiple migration phases based on their criticality and complexity. I would also select the appropriate migration strategy, such as Rehost, Replatform or Refactor.

Third, during migration, I would provision the required AWS infrastructure using tools such as Terraform or CloudFormation and automate application deployment using CI/CD pipelines.

Fourth, after migration, I would monitor the applications using CloudWatch, check logs, verify performance and run automated tests.

Finally, during optimization, I would evaluate the migration results and identify opportunities to improve cost, scalability, availability and performance.

For database migration, I would also plan backups, data validation and rollback procedures.

This structured approach helps reduce migration risks and makes the overall process easier to manage."

## 11. Quick Revision

### Five Stages

| Stage | Remember |
|---|---|
| Preparation | Understand existing applications and architecture |
| Planning | Decide migration phases and strategies |
| Migrate | Move applications to AWS |
| Monitor | Check performance and stability |
| Optimize | Improve cost and efficiency |

### Seven Rs

| Strategy | One-Line Meaning |
|---|---|
| Rehost | Lift and Shift |
| Replatform | Move with selected improvements |
| Refactor | Redesign application architecture |
| Relocate | Move an existing platform or infrastructure |
| Retain | Keep applications in the existing environment |
| Retire | Remove unused applications |
| Repurchase | Replace existing software with another product |

### Important AWS Services and Tools

| Service / Tool | Purpose |
|---|---|
| EC2 | Virtual servers |
| RDS | Managed relational databases |
| EKS | Managed Kubernetes service |
| CloudWatch | Monitoring and logging |
| Terraform | Infrastructure as Code |
| CloudFormation | AWS Infrastructure as Code |
| Jenkins | CI/CD automation |
| Docker | Application containerization |
| Kubernetes | Container orchestration |

## 12. Final Understanding

In this lesson, I learned that cloud migration is not just about moving applications from on-premises servers to AWS.

It is a complete project that requires preparation, planning, migration, monitoring and optimization.

I also learned the seven migration strategies and when organizations can use them.

The most important distinction is:

- The **five stages** explain how the overall cloud migration project works.
- The **seven Rs** explain what migration approach can be selected for an individual application.

I also understood that database migration requires careful planning, backups, data validation and rollback procedures.

**My key takeaway:** A successful cloud migration is not just about moving applications to AWS. It is about planning the migration, reducing risk, monitoring applications and continuously optimizing the cloud environment.
