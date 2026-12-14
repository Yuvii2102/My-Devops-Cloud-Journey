# AWS Zero to Hero – Day 12: Amazon CloudWatch (Monitoring, Metrics and Alarms)

## 1. Introduction to Amazon CloudWatch

Today, I learned about **Amazon CloudWatch**, an AWS monitoring and observability service.

As a DevOps Engineer, monitoring is one of my important responsibilities.

For example, when I deploy an application on an EC2 instance, I need to monitor:
- CPU utilization.
- Memory consumption.
- Network traffic.
- Application performance.
- Resource utilization.
- Application logs.
- Errors and failures.

Without monitoring, I may not know when something goes wrong with my infrastructure or application.

This is where Amazon CloudWatch helps.

### What Is Amazon CloudWatch?

I can understand CloudWatch as a **gatekeeper or watchman for my AWS infrastructure**.

Just like a security guard monitors activities inside a building, CloudWatch monitors AWS resources and applications.

It helps me understand what is happening inside my AWS environment.

For example:
- How much CPU is my EC2 instance consuming?
- How many requests is my application receiving?
- Are there any application errors?
- Is an AWS resource experiencing problems?
- When did a particular activity happen?

CloudWatch helps me monitor these activities and take action when required.

### Interview Definition

Amazon CloudWatch is an AWS monitoring and observability service that helps monitor AWS resources and applications using metrics, logs, alarms, and dashboards.

## 2. Why Do We Need CloudWatch?

Suppose I have deployed an application on an EC2 instance.

The application is working properly today.

But tomorrow:
- CPU utilization may reach 100%.
- Application requests may increase.
- The application may start generating errors.
- The server may become unresponsive.

If I am not monitoring the EC2 instance, I may not know about these problems until users report them.

CloudWatch helps me identify these problems through monitoring and notifications.

### Important Features of CloudWatch

1. Monitoring.
2. Metrics.
3. Alarms.
4. Logging.
5. Log Insights.
6. Dashboards.
7. Custom Metrics.
8. Integration with other AWS services for automation and scaling.

## 3. Important Features of Amazon CloudWatch

### 3.1 Monitoring

Monitoring is one of the most important features of CloudWatch.

It helps me continuously observe AWS resources and applications.

For example, I can monitor:
- EC2 instance CPU utilization.
- Network input and output.
- Disk activity.
- Application performance.
- AWS service activity.

As a DevOps Engineer, monitoring helps me identify problems before they affect users.

### 3.2 Metrics

A metric is a measurable value that provides information about the performance or utilization of a resource.

For example, when I use an EC2 instance, I may want to know:
- What is the CPU utilization?
- How much network traffic is being received?
- How much network traffic is being sent?
- How many requests is my application receiving?

These measurable values are called metrics.

**Example:**

Suppose my EC2 instance has the following CPU utilization:

| Time | CPU Utilization |
|---|---:|
| 10:00 AM | 20% |
| 10:05 AM | 40% |
| 10:10 AM | 60% |
| 10:15 AM | 80% |
| 10:20 AM | 95% |

By looking at these metrics, I can understand how my EC2 instance is performing.

CloudWatch collects metrics from supported AWS services automatically.

### 3.3 Alarms

Collecting metrics is not always enough.

Sometimes, I need to take action when a metric reaches a particular value.

For example, suppose my EC2 instance CPU utilization reaches 80%.

I want CloudWatch to send me an email notification.

This is where CloudWatch Alarms help.

I can configure an alarm with a threshold.

For example:

- If CPU utilization is below 50%, the alarm remains in the OK state.
- If CPU utilization reaches or exceeds 50% for the configured evaluation period, the alarm enters the ALARM state.
- CloudWatch can then send a notification.

Metrics help me understand what is happening, while alarms help me respond to important metric conditions.

### 3.4 Logging

CloudWatch Logs helps me collect and store logs from AWS services and applications.

For example, when I create a project using AWS CodeBuild, its build activity can be sent to CloudWatch Logs.

I can check:
- Whether the build was successful.
- Whether the build failed.
- What errors occurred.
- What commands were executed.
- When the activity happened.

This is useful when troubleshooting application and infrastructure problems.

### 3.5 Log Insights

CloudWatch Logs Insights allows me to query and analyze log data.

Instead of manually reading thousands of log lines, I can write queries to find useful information.

For example, I can search for:
- Error messages.
- Failed requests.
- Specific application events.
- Requests generated during a particular period.

This makes log analysis easier.

### 3.6 Custom Metrics

CloudWatch provides many default metrics.

However, sometimes I need to monitor information that is not collected by default.

For example, EC2 provides default CPU utilization metrics, but memory utilization is not available as a standard EC2 metric by default.

If I want to monitor memory utilization, I need to send that information to CloudWatch using custom metrics.

Custom metrics allow me to publish my own application or system measurements.

### 3.7 Cost Optimization

CloudWatch can help identify resource utilization patterns.

For example, if an EC2 instance is consistently underutilized, I can investigate whether it is oversized.

CloudWatch can also integrate with other AWS services, such as Lambda, to automate actions based on monitoring events.

This can help organizations optimize cloud costs.

### 3.8 Scaling

CloudWatch can integrate with EC2 Auto Scaling.

For example:

1. CloudWatch monitors CPU utilization.
2. CPU utilization reaches a configured threshold.
3. A CloudWatch alarm enters the ALARM state.
4. An Auto Scaling policy responds.
5. Additional EC2 capacity can be launched.

**Important:** CloudWatch monitors and triggers actions through integrations. It does not independently create or terminate EC2 instances just because CPU utilization changes.

## 4. Important CloudWatch Concepts

| Concept | Purpose |
|---|---|
| Metrics | Collect measurable information |
| Alarms | Trigger actions based on metric conditions |
| Logs | Store application and service logs |
| Log Groups | Organize log streams |
| Log Streams | Store sequences of log events |
| Log Insights | Query and analyze logs |
| Dashboards | Display metrics and monitoring information |
| Custom Metrics | Publish measurements that are not available by default |

## 5. Understanding CloudWatch Logs

CloudWatch Logs is useful for understanding what happened inside my AWS environment.

Let's consider an example from AWS CodeBuild.

Suppose I created a CodeBuild project to build a Python application.

During the build:
- AWS downloads the source code.
- Dependencies are installed.
- Docker images may be built.
- Tests are executed.
- The build either succeeds or fails.

CloudWatch Logs can store the build output.

### Log Groups

A Log Group is a collection of log streams that share the same retention, access, and monitoring settings.

For example, CloudWatch may create a log group for a CodeBuild project.

I can open that log group to find the logs generated by the project.

### Log Streams

A Log Stream is a sequence of log events from a particular source.

For example, different build executions can generate separate log streams.

This makes it easier to identify the logs belonging to a particular execution.

### Practical Example

Suppose my CodeBuild project fails because it cannot find `requirements.txt`.

I can open CloudWatch Logs and search for the corresponding build log stream.

I may find an error similar to:

```text
Could not open requirements.txt
```

This helps me identify the reason for the build failure.

Even after a CodeBuild project is deleted, its CloudWatch logs may remain available according to the configured retention policy.

This is useful for investigating previous failures.

## 6. Understanding CloudWatch Metrics

Metrics help me understand the performance of AWS resources.

For example, CloudWatch provides default metrics for EC2 instances.

Some important EC2 metrics include:

| Metric | Purpose |
|---|---|
| CPUUtilization | Measures CPU utilization |
| NetworkIn | Measures incoming network bytes |
| NetworkOut | Measures outgoing network bytes |
| DiskReadBytes | Measures disk read activity |
| DiskWriteBytes | Measures disk write activity |
| NetworkPacketsIn | Measures incoming network packets |
| NetworkPacketsOut | Measures outgoing network packets |
| StatusCheckFailed | Indicates failed instance or system status checks |

The exact available metrics depend on the AWS service and configuration.

### Default Metrics

AWS automatically publishes many metrics for supported services.

For example, EC2 provides CPU utilization metrics without requiring me to install an additional agent.

However, not every metric is collected automatically.

### EC2 Basic Monitoring and Detailed Monitoring

By default, EC2 sends many instance metrics to CloudWatch at five-minute intervals.

I can enable detailed monitoring to receive supported EC2 metrics at one-minute intervals.

| Basic Monitoring | Detailed Monitoring |
|---|---|
| Generally 5-minute intervals | 1-minute intervals |
| Default EC2 monitoring | Requires enabling |
| Lower monitoring frequency | Higher monitoring frequency |

Detailed monitoring may incur additional charges.

### Where Can I Find EC2 Metrics?

1. Open the AWS Management Console.
2. Search for CloudWatch.
3. Open Metrics.
4. Select EC2.
5. Choose the metric category.
6. Select the metric I want to monitor.

I can select CPU utilization for a particular EC2 instance and view its performance over time.

## 7. Practical 1: Monitoring EC2 CPU Utilization Using CloudWatch

Now, I will perform a practical demonstration.

My goal is to:
1. Launch an EC2 instance.
2. Generate CPU utilization.
3. Monitor CPU utilization through CloudWatch.
4. Understand how metrics are collected.

### Step 1: Launch an EC2 Instance

1. Open the EC2 service.
2. Click Launch Instance.
3. Enter the name:

`CloudWatch-Demo`

4. Select Ubuntu as the operating system.
5. Select a suitable instance type, such as `t2.micro`, if available.
6. Select an existing key pair.
7. Configure the required security group.
8. Launch the instance.

Wait until the instance is running.

### Step 2: Open CloudWatch

1. Open the CloudWatch service.
2. Select Metrics.
3. Open EC2 metrics.
4. Select Per-Instance Metrics.
5. Find the newly created EC2 instance.

### Step 3: Select CPU Utilization

Select the metric:

`CPUUtilization`

Now CloudWatch displays the CPU utilization of the selected EC2 instance.

Initially, CPU utilization may be low because there are no heavy processes running.

### Step 4: Enable Detailed Monitoring

For this practical, I want to observe CPU changes more frequently.

1. Open the EC2 console.
2. Select the instance.
3. Find the monitoring section.
4. Enable detailed monitoring.

With detailed monitoring enabled, supported EC2 metrics are published at one-minute intervals.

This helps me observe the changes more frequently.

### Step 5: Connect to the EC2 Instance

I can connect to the Ubuntu instance using SSH.

Example:

```bash
ssh -i my-key.pem ubuntu@<EC2-PUBLIC-IP>
```

Replace the key file and public IP with my actual values.

### Step 6: Check Python Installation

Execute:

```bash
python3 --version
```

If Python is available, I can run the CPU simulation script.

### Step 7: Create a CPU Spike Script

For the demonstration, I can use a Python script that generates CPU load.

Create a file:

```bash
nano cpu_spike.py
```

Example script:

```python
import multiprocessing
import time

def consume_cpu():
    end_time = time.time() + 60

    while time.time() < end_time:
        pass

if __name__ == "__main__":
    workers = []

    for _ in range(multiprocessing.cpu_count()):
        process = multiprocessing.Process(target=consume_cpu)
        process.start()
        workers.append(process)

    for process in workers:
        process.join()
```

This script starts CPU-intensive processes for approximately 60 seconds.

**Important:** Run CPU load tests only on a dedicated test instance. This can make the instance unresponsive and may affect other workloads. Stop the test if the instance becomes unstable.

### Step 8: Execute the Script

Run:

```bash
python3 cpu_spike.py
```

The script starts consuming CPU resources.

Now I can return to CloudWatch and observe the CPU utilization metric.

### Step 9: Observe the Metric

1. Open CloudWatch.
2. Select EC2 Per-Instance Metrics.
3. Select the correct instance.
4. Select CPUUtilization.
5. Choose an appropriate time range.
6. Refresh the graph after the metric is published.

I should now see an increase in CPU utilization.

CloudWatch may take some time to receive and display the latest metric data.

### Understanding the Metric Statistic

CloudWatch allows me to view different statistics.

For example:
- Average.
- Maximum.
- Minimum.
- Sum.
- Sample count.

Suppose CPU utilization reaches 100% for a very short period and then returns to normal.

The maximum statistic may show 100%, while the average statistic may be much lower.

In production environments, I should choose a statistic and evaluation period that match the actual monitoring requirement.

For example, average CPU utilization over five minutes can help identify sustained high CPU usage rather than a very short spike.

**My understanding:** CloudWatch continuously collects supported metrics, allowing me to understand the performance of my EC2 instances.

## 8. Understanding CloudWatch Alarms

Now, I have collected CPU utilization metrics.

But what should I do if CPU utilization becomes too high?

I cannot sit in front of the CloudWatch dashboard 24 hours a day.

This is where CloudWatch Alarms become useful.

An alarm monitors a metric and changes its state when the configured threshold and evaluation conditions are met.

For example:

Suppose I configure an alarm with:
- Metric: CPUUtilization.
- Threshold: 50%.
- Condition: Greater than or equal to 50%.
- Evaluation period: 1 minute.

When the configured condition is met, the alarm can enter the ALARM state.

I can configure a notification to alert the concerned team.

### Three Alarm States

| State | Meaning |
|---|---|
| OK | Metric is within the configured threshold |
| ALARM | Metric has breached the configured condition |
| INSUFFICIENT_DATA | CloudWatch does not have enough information to determine the state |

## 9. Practical 2: Creating a CloudWatch Alarm for EC2 CPU Utilization

Now, I will configure an alarm that sends an email when EC2 CPU utilization reaches the configured threshold.

### Step 1: Open CloudWatch Alarms

1. Open CloudWatch.
2. Select Alarms.
3. Click Create Alarm.

### Step 2: Select the Metric

1. Choose Select Metric.
2. Open EC2 metrics.
3. Select Per-Instance Metrics.
4. Find my EC2 instance.
5. Select CPUUtilization.
6. Click Select Metric.

### Step 3: Configure the Metric

Now I need to configure the alarm conditions.

For this demonstration, I will use:

| Configuration | Value |
|---|---|
| Metric | CPUUtilization |
| Statistic | Maximum |
| Period | 1 minute |
| Threshold | 50% |
| Condition | Greater than or equal to 50% |

This is a demonstration configuration.

In production, I should select a suitable statistic, period, and evaluation configuration based on the application and its performance requirements.

### Step 4: Configure Notifications

Now I need to decide what should happen when the alarm enters the ALARM state.

For email notifications, I can use **Amazon SNS (Simple Notification Service)**.

SNS allows me to send notifications to subscribed endpoints such as email addresses.

### What Is Amazon SNS?

SNS stands for Simple Notification Service.

It is an AWS messaging and notification service.

For this practical, I will use SNS to send email notifications when the CloudWatch alarm is triggered.

### Step 5: Create an SNS Topic

1. Select Create new topic.
2. Enter a topic name:

`CloudWatch-Topic`

3. Add the email address that should receive notifications.
4. Create the topic.

The email address becomes a subscriber to the SNS topic.

### Step 6: Configure the Alarm Message

I can provide a name for the alarm.

For example:

`EC2-CPU-Above-50-Percent`

I can also provide a description:

```text
Team,

This is an automated notification from CloudWatch.

The EC2 instance CPU utilization has reached or exceeded 50%.

Please investigate and take the necessary action.
```

### Step 7: Create the Alarm

Review the configuration and click Create Alarm.

CloudWatch creates the alarm.

However, I still need to confirm my email subscription.

### Step 8: Confirm the Email Subscription

1. Open the email inbox.
2. Find the subscription confirmation email from AWS.
3. Open the email.
4. Click Confirm Subscription.

If the email is not visible in the inbox, I should also check the Spam and Promotions folders.

After confirmation, the SNS subscription status should show as Confirmed.

### Step 9: Verify the Alarm

Return to CloudWatch.

Refresh the Alarms page.

The alarm should now be able to evaluate the configured metric.

If sufficient metric data is available and the CPU utilization is below the threshold, the alarm should show OK.

### Step 10: Trigger the Alarm

Now, I will execute the CPU spike script again.

```bash
python3 cpu_spike.py
```

The script generates CPU load.

CloudWatch collects the CPU utilization metric.

When the configured threshold and evaluation conditions are met, the alarm changes to the ALARM state.

SNS sends an email notification to the confirmed subscriber.

### Step 11: Verify the Email

Open the email inbox.

I should receive a notification from AWS CloudWatch.

The email contains information about the alarm and the metric condition that triggered it.

This completes the practical demonstration.

### My Understanding

This practical helped me understand how metrics and alarms work together.

- Metrics collect information.
- Alarms monitor metric conditions.
- SNS sends notifications.
- Engineers receive alerts and investigate the issue.

This is an important real-world monitoring workflow.

## 10. Understanding CloudWatch Dashboards

CloudWatch Dashboards provide a visual representation of metrics and monitoring information.

Instead of opening different metrics individually, I can create a dashboard and display important metrics together.

For example, I can create a dashboard containing:
- EC2 CPU utilization.
- Network input.
- Network output.
- Application metrics.
- Alarm status.

I can display metrics using different visual formats, depending on the available widget types.

### Why Are Dashboards Useful?

- Centralized monitoring.
- Easier performance analysis.
- Better visibility.
- Faster troubleshooting.
- Monitoring multiple resources in one place.

As a DevOps Engineer, I can create dashboards for production environments to monitor important infrastructure metrics.

## 11. Understanding Custom Metrics

CloudWatch provides many default metrics, but sometimes I need to monitor additional information.

For example, EC2 provides CPU utilization by default.

However, memory utilization is not available as a standard EC2 metric by default.

Suppose I want to monitor:
- Memory utilization.
- Disk utilization.
- Application-specific performance.
- Number of active users.
- Custom application requests.

I can publish this information to CloudWatch using custom metrics.

### Default Metrics vs Custom Metrics

| Default Metrics | Custom Metrics |
|---|---|
| Provided automatically by supported AWS services | Published by users or applications |
| Example: EC2 CPU utilization | Example: Application memory usage |
| No custom publishing required for supported metrics | Requires publishing metric data |
| Availability depends on the AWS service | Can represent custom application measurements |

### Example

Suppose I have an application running on an EC2 instance.

I want CloudWatch to monitor its memory utilization.

My approach would be:

1. Collect memory utilization from the EC2 instance.
2. Use an appropriate agent or application script to obtain the measurement.
3. Publish the metric to CloudWatch.
4. Create a dashboard to visualize it.
5. Create an alarm if memory utilization becomes too high.

**Important:** CloudWatch Agent is commonly used to collect system-level metrics such as memory and disk utilization from EC2 instances.

The source lesson introduces custom metrics but postpones the full practical demonstration to a later lesson.

## 12. CloudWatch and Cost Optimization

CloudWatch can help organizations understand how efficiently their AWS resources are being used.

For example, suppose an organization has several EC2 instances.

Some instances may consistently use very little CPU.

By analyzing monitoring data, the team can investigate whether those instances are oversized.

CloudWatch can also integrate with other AWS services to automate actions.

For example:

```text
CloudWatch Metrics
       |
       v
CloudWatch Alarm
       |
       v
AWS Lambda / Auto Scaling
       |
       v
Automated Action
```

CloudWatch itself is not a complete cost optimization service.

It provides monitoring information and can trigger integrations that help automate cost-related actions.

The source lesson postpones the detailed cost optimization practical until the Lambda topic is covered.

## 13. Real-World DevOps Use Cases

As a DevOps Engineer, I can use CloudWatch in several situations.

### Scenario 1: High CPU Utilization

An EC2 instance is experiencing high CPU utilization.

**My approach:**
1. Open CloudWatch Metrics.
2. Check CPU utilization.
3. Identify when the spike started.
4. Review application and system logs.
5. Investigate the processes consuming CPU.
6. Take corrective action.

### Scenario 2: Application Build Failure

A CodeBuild project fails during the build process.

**My approach:**
1. Open CloudWatch Logs.
2. Find the corresponding log group.
3. Open the relevant log stream.
4. Identify the error message.
5. Troubleshoot the build failure.

### Scenario 3: Memory Utilization Monitoring

I want to monitor memory utilization on an EC2 instance.

**My approach:**
1. Install and configure CloudWatch Agent.
2. Collect memory utilization.
3. Publish the metric to CloudWatch.
4. Create a dashboard.
5. Configure an alarm.

### Scenario 4: Automatic Scaling

An application is experiencing increased traffic.

**My approach:**
1. Monitor CPU utilization through CloudWatch.
2. Configure a suitable alarm.
3. Integrate it with an Auto Scaling policy.
4. Increase EC2 capacity when the configured conditions are met.

## 14. Important CloudWatch Commands and Concepts for Revision

| Concept | Meaning |
|---|---|
| CloudWatch | AWS monitoring and observability service |
| Metrics | Measurable performance information |
| Alarms | Monitor metrics and trigger actions |
| Logs | Store application and service logs |
| Log Groups | Organize log streams |
| Log Streams | Store sequences of log events |
| Log Insights | Query and analyze logs |
| Dashboards | Visualize monitoring information |
| Custom Metrics | Publish additional measurements |
| SNS | Sends notifications to subscribers |
| CPUUtilization | EC2 CPU utilization metric |
| Detailed Monitoring | Publishes supported EC2 metrics at one-minute intervals |
| Drift Detection | Not a CloudWatch feature; belongs to CloudFormation |

## 15. Interview Questions and Answers

### Q1. What is Amazon CloudWatch?

Amazon CloudWatch is an AWS monitoring and observability service used to monitor AWS resources and applications through metrics, logs, alarms, and dashboards.

### Q2. What are CloudWatch Metrics?

Metrics are measurable values that provide information about the performance and utilization of AWS resources.

For example, CPU utilization and network traffic are EC2 metrics.

### Q3. What is a CloudWatch Alarm?

A CloudWatch Alarm monitors a metric and changes its state when the configured threshold and evaluation conditions are met.

It can also trigger actions such as sending notifications through SNS.

### Q4. What are the three states of a CloudWatch Alarm?

- OK.
- ALARM.
- INSUFFICIENT_DATA.

### Q5. What is CloudWatch Logs?

CloudWatch Logs is a service feature used to collect, store, and monitor application and AWS service logs.

### Q6. What is a Log Group?

A Log Group is a collection of log streams that share common configuration settings.

### Q7. What is a Log Stream?

A Log Stream is a sequence of log events from a particular source.

### Q8. What is CloudWatch Logs Insights?

CloudWatch Logs Insights allows me to query and analyze log data to find errors, events, and other useful information.

### Q9. What are Custom Metrics?

Custom Metrics are user-defined measurements published to CloudWatch when the required information is not available through default metrics.

### Q10. Does EC2 provide memory utilization metrics by default?

No. EC2 does not provide memory utilization as a standard metric by default. I can use CloudWatch Agent to collect memory metrics.

### Q11. What is the difference between Basic and Detailed Monitoring?

Basic EC2 monitoring generally publishes supported metrics at five-minute intervals, while Detailed Monitoring publishes them at one-minute intervals.

### Q12. What is Amazon SNS?

Amazon SNS stands for Simple Notification Service. It is used to send notifications to subscribers through supported endpoints such as email.

### Q13. How can CloudWatch help with Auto Scaling?

CloudWatch monitors metrics such as CPU utilization. Alarms can trigger Auto Scaling policies to increase or decrease EC2 capacity based on configured conditions.

### Q14. How can CloudWatch help with troubleshooting?

I can use CloudWatch Metrics to identify performance issues and CloudWatch Logs to investigate errors and application activities.

### Q15. What is the difference between Metrics and Alarms?

Metrics collect measurable information, while alarms monitor metric conditions and trigger actions when configured thresholds are met.

## 16. Quick Revision

| Topic | What I Learned |
|---|---|
| CloudWatch | Monitors AWS resources and applications |
| Monitoring | Observing resource and application performance |
| Metrics | Collecting measurable information |
| Alarms | Triggering actions based on metric conditions |
| Logs | Recording application and service activities |
| Log Groups | Organizing logs |
| Log Streams | Storing log events |
| Log Insights | Querying and analyzing logs |
| Dashboards | Displaying metrics visually |
| Custom Metrics | Publishing user-defined measurements |
| SNS | Sending notifications |
| CPUUtilization | Monitoring EC2 CPU usage |
| Basic Monitoring | Generally 5-minute metric intervals |
| Detailed Monitoring | 1-minute metric intervals for supported EC2 metrics |

## 17. My Final Understanding

Today, I learned about Amazon CloudWatch and understood why monitoring is important in AWS and DevOps.

I learned how CloudWatch helps monitor AWS resources and applications using metrics, logs, alarms, and dashboards.

Practically, I launched an EC2 instance, generated CPU utilization, monitored the metric, and configured a CloudWatch alarm.

I also integrated the alarm with Amazon SNS to receive email notifications when CPU utilization reached the configured threshold.

Finally, I understood custom metrics and how CloudWatch can integrate with other AWS services for automation and scaling.

My main takeaway is that monitoring is not just about collecting information. It is also about identifying problems early, notifying the responsible team, and taking corrective action before users are affected.

**Day 16 completed: Amazon CloudWatch – Monitoring, Metrics, Logs and Alarms.**
