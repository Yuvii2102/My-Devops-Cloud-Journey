# AWS Free Tier – Understanding Free Allowances and Limits

## 1. What I Learned

Today, I learned about AWS Free Tier and how its free usage allowances work.

One important thing I understood is that **AWS Free Tier does not mean everything in AWS is completely free.**

AWS provides certain services and resources for free within specific limits and eligibility conditions.

I can think of AWS Free Tier like a toy-rental shop.

## 2. Understanding AWS with a Toy-Rental Example

Imagine there is a toy-rental shop.

The shop owner tells me:

"You can use this toy for free, but only for a specific amount of time."

AWS works in a similar way.

For example:

```text
AWS
 |
 v
Toy-Rental Shop
 |
 v
EC2 Instance
 |
 v
Computer in the Cloud
```

Just like renting a toy, I can use certain AWS resources within the available free usage allowance.

## 3. EC2 – My Computer in the Cloud

I learned that Amazon EC2 (Elastic Compute Cloud) provides virtual computers in the cloud.

Under applicable Free Tier terms, an eligible EC2 usage allowance may provide up to **750 instance-hours per month**.

Let's understand this with simple mathematics.

```text
1 Day = 24 Hours

30 Days = 30 × 24

         = 720 Hours

Free Allowance = 750 Hours
```

So, I can run one eligible EC2 instance almost 24/7 for a month within the applicable 750-hour allowance.

## 4. AWS Free Tier Does Not Mean Everything Is Free

This is the most important concept I learned.

AWS Free Tier does not mean:

- Everything is free.
- Unlimited usage is available.
- Every EC2 instance is free.
- Every AWS service is covered.

Instead, I should understand it like this:

```text
AWS Free Tier
      |
      v
Eligible Resources
      |
      v
Specific Usage Limits
      |
      v
Free Usage Allowance
```

If I create a resource that is not covered by the Free Tier or exceed the applicable usage limit, additional charges may apply.

Also, different AWS services have their own Free Tier limits and conditions.

## 5. What Happens If I Create Two EC2 Instances?

Now, let's understand how EC2 usage hours are calculated.

Assume I have a total allowance of 750 instance-hours.

### Example 1: Two EC2 Instances

Suppose I create two eligible EC2 instances.

```text
EC2 Instance 1 = 375 Hours

EC2 Instance 2 = 375 Hours

Total = 750 Hours
```

Here, I have used a total of 750 instance-hours.

### Example 2: Both Instances Running for 750 Hours

Now, suppose both instances run for 750 hours.

```text
EC2 Instance 1 = 750 Hours

EC2 Instance 2 = 750 Hours

Total = 1,500 Hours
```

Calculation:

```text
750 + 750 = 1,500 Hours
```

If my applicable allowance is 750 instance-hours, I have exceeded the allowance.

Therefore, additional charges may apply.

**What I understood:** AWS calculates usage across eligible instances according to the applicable Free Tier terms. Creating multiple instances can increase my total usage.

## 6. What Happens When I Stop an EC2 Instance?

I also learned that stopping an EC2 instance does not necessarily stop all AWS charges.

When I stop an EC2 instance:

- Compute usage stops.
- Attached EBS volumes may still generate storage charges.
- Elastic IP addresses may incur charges depending on their usage and configuration.
- Other associated AWS resources may continue generating charges.

I can understand this with a simple flow:

```text
EC2 Instance
      |
      v
Stop Instance
      |
      v
Compute Charges Stop
      |
      v
Check Other Resources
      |
      +---- EBS Volumes
      |
      +---- Elastic IP
      |
      +---- Other Resources
      |
      v
Additional Charges May Apply
```

So, I should not assume that stopping an EC2 instance means everything is free.

I need to check the other resources associated with it.

## 7. Important AWS Habit I Should Follow

Whenever I create an AWS resource for practice, I should ask myself these questions:

**1. Is this resource Free Tier eligible?**

I should check whether the resource is covered by the applicable Free Tier terms.

**2. What is the usage limit?**

I should understand how much free usage is available.

**3. What happens if I exceed the limit?**

I should know when additional charges may apply.

**4. Do I still need this resource?**

If I have completed my practical, I should delete resources that I no longer need.

**5. Are there any additional resources?**

I should also check EBS volumes, Elastic IP addresses, snapshots, and other resources that may generate charges.

## 8. My AWS Practice Routine

Whenever I practise AWS, I should follow this process:

```text
Create AWS Resource
        |
        v
Perform Practical
        |
        v
Complete the Task
        |
        v
Check Whether I Need It
        |
        v
Delete Unnecessary Resources
        |
        v
Verify Remaining Resources
```

This will help me avoid unnecessary AWS expenses while learning.

## 9. Cloud Support Interview Question

**Q: Is AWS Free Tier completely free?**

**My Answer:**

No, AWS Free Tier is not completely free for unlimited usage. AWS provides free usage allowances for certain services and resources within specific limits and eligibility conditions. If I exceed those limits or use resources that are not covered, additional charges may apply.

Therefore, I should always monitor resource usage, understand AWS pricing, and delete unnecessary resources to avoid unexpected bills.

## 10. What I Remember from This Topic

| Concept | What I Understood |
|---|---|
| AWS Free Tier | Free usage within specific limits |
| EC2 | A virtual computer in the cloud |
| Instance-hours | Total running hours of EC2 instances |
| Usage Allowance | Amount of free usage available |
| Exceeding Limits | Additional charges may apply |
| Stopping EC2 | Stops compute usage, but not necessarily all charges |
| Cost Optimization | Monitoring and removing unnecessary resources |

## Final Takeaway

The main thing I learned today is:

**AWS Free Tier = Free within specific limits, not unlimited free AWS.**

Before creating any AWS resource, I should always check its eligibility, usage limits, and pricing.

This is an important habit that I need to follow not only while learning AWS but also when working as a Cloud or DevOps Engineer.

---

*Documented as part of my AWS and DevOps learning journey.*
