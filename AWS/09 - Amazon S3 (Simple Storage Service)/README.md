# AWS Zero to Hero – Day 9: Amazon S3 (Simple Storage Service)

## 1. Introduction to Amazon S3

Today, I learned about **Amazon S3**, which stands for **Simple Storage Service**.

S3 is an AWS storage service that allows us to store and retrieve data over the internet.

To understand why S3 is important, let's consider a simple example.

When our laptop or mobile phone runs out of storage, we usually buy an external hard disk or pen drive to store our files.

But what happens when an organization has to store huge amounts of data?

Organizations work with:
- Database backups and database dumps.
- Application log files.
- CSV and Excel files.
- Reports and dashboards.
- Application files and configuration files.
- Images, videos, and documents.

Storing all this information on local machines is difficult. This is where Amazon S3 helps.

Instead of managing physical storage devices, organizations can use S3 to store their data in the AWS Cloud.

**S3 = Simple Storage Service**

## 2. Why Is Amazon S3 So Popular?

One of the important reasons behind S3's popularity is its durability.

Amazon S3 is designed for **99.999999999% durability**, commonly called **11 nines of durability**.

This means AWS is designed to provide extremely high protection against data loss.

For example, if I store important application files or database backups in S3, AWS maintains multiple copies of the data across multiple facilities within the Region.

This helps protect the data even if an individual facility or Availability Zone experiences a failure.

## 3. Five Important Characteristics of S3

The five important characteristics I learned are:

1. High availability and durability.
2. High scalability.
3. Security.
4. Cost efficiency.
5. Performance.

### 3.1 High Availability and Durability

- **Availability** means how easily I can access my stored data when I need it.
- **Durability** means how safely my data is stored over time without getting lost.

S3 is designed for 99.999999999% durability.

AWS automatically stores redundant copies of data across multiple facilities in a Region.

### 3.2 High Scalability

Scalability means I can increase the amount of data I store without managing additional physical storage infrastructure.

For example, I can start by uploading one HTML file and later upload several terabytes of application logs and database backups.

S3 automatically handles the underlying storage requirements.

Important points:
- S3 can store a very large amount of data.
- There is no fixed total bucket storage capacity.
- Each individual object can be up to 5 TB in size.
- Larger files must be divided into smaller parts if they exceed the single-object limit.

### 3.3 Security

Security is important because organizations may store sensitive information in S3.

AWS provides different security features:

- **Encryption at rest:** Protects data while it is stored.
- **Encryption in transit:** Protects data while it travels over a network.
- **IAM policies:** Control which users and roles can access S3.
- **Bucket policies:** Control access to specific buckets and their objects.
- **Access logging:** Helps record access activity.
- **Object Lock:** Helps prevent objects from being deleted or overwritten according to configured retention settings.

### 3.4 Cost Efficiency

S3 is cost-effective because AWS provides different storage classes.

Organizations can choose a storage class based on:
- How frequently they access the data.
- How quickly they need to retrieve it.
- How long they want to retain it.
- Their storage budget.

For example, frequently accessed files can use S3 Standard, while old backups that are rarely accessed can use an archival storage class.

### 3.5 Performance

S3 provides features that help improve upload and retrieval performance.

One important feature is **Multipart Upload**.

Suppose I need to upload a very large file. Instead of uploading it as one single part, Multipart Upload divides it into smaller parts.

These parts can be uploaded independently. If one part fails, I can retry that part instead of starting the entire upload again.

This is especially useful when uploading large files over unreliable network connections.

## 4. What Kind of Data Can We Store in S3?

S3 can store different types of files.

For example:
- Images and videos.
- HTML, CSS, and JavaScript files.
- Database backups.
- Application logs.
- Excel sheets and CSV files.
- Reports and documents.
- Application configuration files.

As a DevOps Engineer, I may mainly work with:
- Application logs.
- Database backups.
- Application files.
- Configuration files.
- Reports and other project-related files.

## 5. Understanding S3 Buckets and Objects

Before working with S3, I need to understand two important terms.

### Bucket

A bucket is a container used to store objects in Amazon S3.

It is similar to creating a folder-like storage location where I can organize my files.

### Object

An object is the actual data stored inside an S3 bucket.

For example, if I upload an `index.html` file into an S3 bucket, that file is called an object.

An object contains:
- Object data.
- Object key (its name and path within the bucket).
- Metadata.
- Other optional information.

**Simple example:**

- S3 = Storage service.
- Bucket = Container.
- Object = File stored inside the bucket.

## 6. Is Amazon S3 a Global Service?

S3 is often described as a global service because its objects can be accessed over the internet from different locations around the world, depending on the configured permissions.

However, there is an important distinction:

**S3 buckets are created in a specific AWS Region.**

For example, I can create an S3 bucket in the Mumbai Region.

The bucket belongs to that Region, but its objects can be accessed from other parts of the world if the required permissions and network access are configured.

Choosing a Region close to the users can help reduce latency.

### Important points

- Bucket names must be globally unique across AWS accounts and Regions within the AWS partition.
- A bucket belongs to one Region.
- Objects can be accessed from different geographical locations.
- Public access is not automatically enabled.

## 7. Practical 1: Creating an S3 Bucket and Uploading a File

Now, I will understand how to create an S3 bucket and upload an object.

### Step 1: Open Amazon S3

1. Log in to the AWS Management Console.
2. Search for **S3**.
3. Open Amazon S3.
4. Click on **Buckets**.
5. Click on **Create bucket**.

### Step 2: Provide a Bucket Name

Every S3 bucket name must be globally unique.

For example, an organization can follow a naming convention like:

`app1-payments-prod-example`

A naming convention helps identify:
- Application name.
- Project or feature.
- Environment.
- Organization.

For example:

`app1-payments-prod-example`

Here:
- `app1` = Application name.
- `payments` = Feature.
- `prod` = Production environment.
- `example` = Organization identifier.

### Step 3: Select an AWS Region

Select the Region where the bucket should be created.

For example, if most of the application users are in India, I can consider the Mumbai Region.

### Step 4: Configure Bucket Settings

While creating the bucket, I noticed several options.

**1. Object Ownership**

This controls ownership of objects uploaded to the bucket.

**2. Block Public Access**

By default, S3 blocks public access.

This is important because sensitive files such as database backups and application logs should not be publicly accessible.

**3. Bucket Versioning**

This allows me to maintain multiple versions of an object.

I can enable it now or configure it later.

**4. Default Encryption**

S3 automatically applies server-side encryption to new objects by default.

### Step 5: Create the Bucket

After configuring the required settings:

1. Click on **Create bucket**.
2. The bucket will be created successfully.
3. Open the bucket to manage its objects.

### Step 6: Upload an Object

1. Open the bucket.
2. Click on **Upload**.
3. Click on **Add files**.
4. Select a file from my computer.
5. Click on **Upload**.

For example, I uploaded:

`index.html`

The file is now stored inside my S3 bucket as an object.

### Step 7: Delete an Object

If I want to delete the uploaded file:

1. Open the bucket.
2. Select the object.
3. Click on **Delete**.
4. Confirm the deletion.

This is how I can create buckets, upload objects, and delete objects using the AWS Console.

## 8. Understanding S3 Durability

One of the most important concepts in S3 is durability.

AWS provides 99.999999999% durability for S3 Standard.

This is commonly called 11 nines of durability.

For example, imagine storing one billion objects over a period of 100 years.

The durability figure represents an extremely small expected risk of losing an object over that period.

AWS achieves this through redundant storage across multiple facilities within a Region.

**Important interview point:**

Durability and availability are not the same.

- Durability means protecting data against loss.
- Availability means making data accessible when required.

## 9. S3 Storage Classes

S3 provides different storage classes to help organizations balance storage cost and retrieval requirements.

Some data is accessed every day, while other data may be accessed only once in several months or years.

Storing everything in the same storage class may not be cost-effective.

This is why AWS provides different storage classes.

### Important S3 Storage Classes

| Storage Class | Best Use Case |
|---|---|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Data with changing or unpredictable access patterns |
| S3 Standard-IA | Infrequently accessed data that needs rapid retrieval |
| S3 One Zone-IA | Infrequently accessed data stored in a single Availability Zone |
| S3 Glacier Instant Retrieval | Archive data that still needs millisecond retrieval |
| S3 Glacier Flexible Retrieval | Archive data that can tolerate retrieval delays |
| S3 Glacier Deep Archive | Long-term archival data that is rarely accessed |
| S3 Express One Zone | Applications requiring very low latency and high request rates in one Availability Zone |
| S3 on Outposts | S3 storage on AWS Outposts for local data requirements |

### How Do I Choose a Storage Class?

It mainly depends on two things:

1. Storage cost.
2. Data retrieval requirements.

For example:

**S3 Standard**

If my application frequently reads and writes files, I can use S3 Standard.

**S3 Standard-IA**

If I store files that are rarely accessed but need to be retrieved quickly when required, I can use Standard-IA.

**S3 Glacier Deep Archive**

If I store old database backups that I rarely need to retrieve, I can use Glacier Deep Archive.

However, retrieving archived data can take significantly longer.

The main lesson is that I should select a storage class based on my organization's actual requirements instead of choosing the cheapest option blindly.

## 10. Understanding Bucket Properties

After creating an S3 bucket, I can open its **Properties** tab.

Some important properties are:

### 10.1 Bucket Versioning

Versioning helps maintain multiple versions of the same object.

I will explain this in detail in the next section.

### 10.2 Tags

Tags are key-value pairs used to identify and organize AWS resources.

For example:

| Key | Value |
|---|---|
| Project | App1 |
| Environment | Production |
| Team | Payments |

As a DevOps Engineer, I can use tags to identify which resources belong to a particular application or team.

Tags are useful for resource management, cost allocation, and reporting.

### 10.3 Default Encryption

S3 supports encryption to protect stored objects.

New objects are automatically encrypted at rest by default.

### 10.4 Intelligent-Tiering and Archive Options

S3 provides options to automatically move eligible objects between access tiers or to archive data based on configured policies.

This can help reduce storage costs.

### 10.5 Server Access Logging

Server access logging can record requests made to a bucket.

It helps organizations understand:
- Who accessed the bucket.
- Which requests were made.
- When access occurred.
- Whether suspicious activity needs investigation.

### 10.6 Event Notifications

S3 can generate event notifications when certain actions happen.

For example, when a new file is uploaded, an event can trigger an AWS Lambda function.

This is useful for automation.

### 10.7 Object Lock

Object Lock helps protect objects from deletion or modification for a configured retention period.

It is useful when organizations need to retain important data for compliance or security requirements.

### 10.8 Static Website Hosting

S3 can host static websites containing files such as:
- HTML.
- CSS.
- JavaScript.
- Images.

I will demonstrate this in Practical 3 below.

## 11. Understanding S3 Versioning

Versioning is one of the most useful features in S3.

It allows me to maintain multiple versions of the same object.

Let's understand this with an example.

Suppose I upload a file called:

`index.html`

Tomorrow, I modify the file and upload it again.

If versioning is disabled, uploading the file with the same key replaces the existing object.

But if versioning is enabled, S3 maintains multiple versions of that object.

For example:

| Version | Description |
|---|---|
| Version 1 | Original index.html |
| Version 2 | Updated index.html |
| Version 3 | Latest index.html |

Now, if someone asks me to retrieve the older version, I can access and download that particular version.

### How to Enable Versioning

1. Open the S3 bucket.
2. Go to the **Properties** tab.
3. Find **Bucket Versioning**.
4. Click **Edit**.
5. Select **Enable**.
6. Save the changes.

### How to Test Versioning

1. Upload an `index.html` file.
2. Enable bucket versioning.
3. Modify the same file on my local machine.
4. Upload the updated file using the same object key.
5. Open the bucket.
6. Enable **Show versions** in the Objects section.

Now I can see multiple versions of the same object.

I can also download a particular version when required.

### Why Is Versioning Useful?

- Helps recover previous versions of files.
- Protects against accidental overwrites.
- Helps recover from accidental deletions.
- Maintains a history of object changes.

### Versioning and Cost Optimization

Versioning can increase storage costs because older versions are also stored.

To manage this, I can configure **S3 Lifecycle Rules**.

For example:
- Move older versions to a cheaper storage class.
- Transition old versions to an archive storage class.
- Delete noncurrent versions after a specified retention period.

This helps reduce unnecessary storage costs.

## 12. Practical 2: Restricting Access Using S3 Bucket Policies

Now, I will understand an important security scenario.

Suppose I am working as a DevOps Engineer in an organization.

I have an S3 bucket containing sensitive project information.

Another IAM user in my organization has the `AmazonS3FullAccess` policy.

This user can access S3 resources.

But I want to prevent that user from accessing my particular bucket.

How can I do that?

I can use an **S3 Bucket Policy**.

### Step 1: Create an IAM User

1. Open the IAM service.
2. Go to Users.
3. Click **Create user**.
4. Enter a username, such as `demo-s3-user`.
5. Enable AWS Management Console access.
6. Configure the password.
7. Create the user without attaching any permissions initially.

### Step 2: Test Without Permissions

1. Open a private or incognito browser window.
2. Log in using the newly created IAM user.
3. Search for S3.
4. Open the Buckets section.

The user will not be able to list the buckets because they do not have permission to access S3.

This is expected.

### Step 3: Attach S3 Permissions

Now, I will give this user S3 permissions.

1. Return to the IAM console.
2. Open the user.
3. Go to the Permissions section.
4. Click **Add permissions**.
5. Select **Attach policies directly**.
6. Search for `AmazonS3FullAccess`.
7. Select the policy.
8. Add permissions.

Now the IAM user has permissions to access S3.

### Step 4: Test Bucket Access Again

Refresh the S3 page in the IAM user's browser.

Now the user can see the available buckets.

They can open the bucket and download the uploaded object.

This is a security problem because I want to protect a particular bucket containing sensitive information.

### Step 5: Configure a Bucket Policy

Now I will return to my original AWS account.

1. Open the S3 bucket.
2. Go to the **Permissions** tab.
3. Find **Bucket policy**.
4. Click **Edit**.

A bucket policy is a JSON-based resource policy that controls access to an S3 bucket and its objects.

The video demonstrates using the AWS policy generator to create the policy instead of writing the entire JSON manually.

### Important Bucket Policy Elements

| Element | Meaning |
|---|---|
| Version | Policy language version |
| Statement | Contains permission rules |
| Effect | Allows or denies an action |
| Principal | Identifies who the policy applies to |
| Action | Specifies the operation |
| Resource | Identifies the bucket or object |
| Condition | Applies additional conditions |

### Example: Deny Access to Other Principals

The lesson demonstrates a policy that denies S3 actions to other principals while excluding the bucket owner's principal ARN through a condition.

The following is a simplified example of the policy structure. Replace the account ID, bucket name, and owner ARN with the correct values.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAccessExceptOwner",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::YOUR-BUCKET-NAME",
        "arn:aws:s3:::YOUR-BUCKET-NAME/*"
      ],
      "Condition": {
        "StringNotEquals": {
          "aws:PrincipalArn": "YOUR-OWNER-ROLE-OR-USER-ARN"
        }
      }
    }
  ]
}
```

**Important:** This is a restrictive policy. Before applying it, verify the principal ARN and test it carefully. An incorrect exception can block your own access. Also, an explicit Deny overrides an Allow from an IAM policy.

### Step 6: Test the Bucket Policy

After saving the bucket policy:

1. Return to the IAM user's browser.
2. Refresh the S3 bucket.
3. Try opening the bucket.
4. Try listing or downloading objects.

The user will now receive an access-denied or insufficient-permissions response, even though they have `AmazonS3FullAccess`.

This happens because the bucket policy explicitly denies access to that user.

### My Understanding

IAM policies and bucket policies work together to control access.

- IAM policies define what an IAM identity is allowed to do.
- Bucket policies define what access is allowed or denied for a particular bucket.
- An explicit Deny takes precedence over an Allow.

This is an important security concept for DevOps Engineers.

## 13. Practical 3: Hosting a Static Website Using Amazon S3

Now, I will understand how to host a static website using S3.

S3 is useful for static website hosting because I can upload website files directly into a bucket without managing an EC2 instance.

A static website can contain:
- HTML.
- CSS.
- JavaScript.
- Images.

For this practical, I will use a simple `index.html` file.

### Step 1: Create an S3 Bucket

1. Open Amazon S3.
2. Click **Create bucket**.
3. Provide a globally unique bucket name.
4. Select an AWS Region.
5. Complete the required settings.
6. Create the bucket.

### Step 2: Upload the Website File

1. Open the newly created bucket.
2. Click **Upload**.
3. Add the `index.html` file.
4. Click **Upload**.

Now my website file is stored inside the bucket.

### Step 3: Enable Static Website Hosting

1. Open the bucket.
2. Go to the **Properties** tab.
3. Scroll down to **Static website hosting**.
4. Click **Edit**.
5. Enable static website hosting.
6. Select the option to host a static website.
7. Enter the index document:

`index.html`

8. Save the changes.

S3 will provide a website endpoint.

### Step 4: Configure Public Access

By default, S3 blocks public access.

For this particular public website demonstration, I need to allow public access to the website objects.

1. Open the bucket.
2. Go to the **Permissions** tab.
3. Find **Block public access**.
4. Click **Edit**.
5. Adjust the settings to allow the intended public access.
6. Confirm the changes.

**Important:** If an organization-level S3 Block Public Access setting is enabled, it can prevent bucket-level public access even when I change the bucket settings.

I should only disable public access controls when there is a clear requirement and approval. For sensitive data, public access should remain blocked.

### Step 5: Add a Bucket Policy

Allowing public access at the bucket level is not enough by itself.

I also need a bucket policy that allows visitors to read website objects.

The following policy gives everyone permission to retrieve objects from the specified bucket.

Replace `YOUR-BUCKET-NAME` with the actual bucket name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

This policy allows public read access to objects. It does not allow visitors to upload, modify, or delete files.

### Step 6: Access the Website

1. Return to the **Properties** tab.
2. Find the Static website hosting section.
3. Copy the website endpoint.
4. Open it in a browser.

Now my static website should be accessible.

### Why Might I Get a 403 Forbidden Error?

If I enable static website hosting but receive a Forbidden error, I should check:

1. Is the correct index document configured?
2. Is the object uploaded successfully?
3. Is public access blocked?
4. Is the bucket policy allowing `s3:GetObject`?
5. Is there an organization-level Block Public Access setting?
6. Are the bucket and object permissions configured correctly?

### Important: CORS

If my website uses JavaScript to make requests to another domain or API, the browser may block those requests because of Cross-Origin Resource Sharing (CORS) rules.

In such cases, I may need to configure an appropriate CORS policy on the S3 bucket and ensure the external service also permits the request.

CORS is not required for every static website. It depends on how the website communicates with other origins.

## 14. Important S3 Features for DevOps Engineers

Here is a quick summary of the important features I learned:

| Feature | Purpose |
|---|---|
| Buckets | Store and organize objects |
| Objects | Actual files stored in S3 |
| Versioning | Maintain multiple versions of objects |
| Bucket Policies | Control access to buckets |
| IAM Policies | Manage identity-based permissions |
| Encryption | Protect stored data |
| Storage Classes | Optimize storage costs |
| Lifecycle Rules | Automatically transition or expire objects |
| Tags | Identify and organize resources |
| Access Logging | Record bucket access requests |
| Event Notifications | Trigger actions when events occur |
| Object Lock | Protect objects from deletion or modification |
| Static Website Hosting | Host static websites |
| Multipart Upload | Upload large files in multiple parts |

## 15. Interview Questions and Answers

### Q1. What is Amazon S3?

Amazon S3 stands for Simple Storage Service. It is an AWS object storage service used to store and retrieve large amounts of data.

### Q2. What is an S3 bucket?

An S3 bucket is a container used to store objects in Amazon S3.

### Q3. What is an S3 object?

An object is the actual data stored inside an S3 bucket. It includes the object data, key, and metadata.

### Q4. Is S3 a global service or a regional service?

S3 bucket names are globally unique, but each bucket is created in a specific AWS Region. Objects can be accessed globally when the required permissions and network access are configured.

### Q5. What is S3 durability?

Durability refers to how reliably data is protected against loss. S3 Standard is designed for 99.999999999% durability, also called 11 nines.

### Q6. What is the difference between availability and durability?

- Availability means how easily data can be accessed.
- Durability means how safely data is stored without being lost.

### Q7. What is S3 Versioning?

S3 Versioning allows me to maintain multiple versions of the same object. It helps recover previous versions and protects against accidental overwrites.

### Q8. What is a bucket policy?

A bucket policy is a JSON-based resource policy used to control access to an S3 bucket and its objects.

### Q9. What is the difference between IAM policy and bucket policy?

- IAM policy is attached to an IAM identity, such as a user or role.
- Bucket policy is attached to an S3 bucket.

Both help control access to AWS resources.

### Q10. What are S3 Storage Classes?

S3 Storage Classes are different storage options designed for different access patterns and cost requirements.

Examples include:
- S3 Standard.
- S3 Standard-IA.
- S3 Intelligent-Tiering.
- S3 Glacier Flexible Retrieval.
- S3 Glacier Deep Archive.

### Q11. What is Multipart Upload?

Multipart Upload allows me to upload a large file in smaller parts. If an individual part fails, I can retry that part instead of uploading the entire file again.

### Q12. Can I host a static website using S3?

Yes. I can upload static website files such as HTML, CSS, and JavaScript into an S3 bucket and enable static website hosting.

### Q13. What is S3 Lifecycle Management?

Lifecycle rules automatically transition objects between storage classes or expire objects based on configured rules.

### Q14. What is Object Lock?

S3 Object Lock helps prevent objects from being deleted or overwritten for a configured retention period.

### Q15. What is the maximum size of an S3 object?

An individual S3 object can be up to 5 TB in size. Multipart Upload is required for large objects above the single PUT upload limit.

## 16. Quick Revision

| Concept | What I Learned |
|---|---|
| S3 | Simple Storage Service |
| Bucket | Container for storing objects |
| Object | Actual data stored in a bucket |
| Durability | 99.999999999% for S3 Standard |
| Bucket Region | Every bucket belongs to a specific Region |
| Bucket Naming | Globally unique bucket names |
| Versioning | Maintains multiple object versions |
| Bucket Policy | Controls bucket-level access |
| Storage Classes | Help optimize storage costs |
| Encryption | Protects data at rest and in transit |
| Multipart Upload | Uploads large files in smaller parts |
| Lifecycle Rules | Automate object transitions and expiration |
| Static Website Hosting | Hosts static website files |
| Object Lock | Protects objects from deletion or modification |

## 17. My Final Understanding

Today, I learned Amazon S3 and understood why it is one of the most important AWS services.

I learned how to create an S3 bucket, upload objects, delete objects, enable versioning, configure bucket policies, and host a static website.

I also understood the importance of storage classes, encryption, access control, durability, and cost optimization.

As a DevOps Engineer, I can use S3 for storing application logs, database backups, deployment files, and other important project data.

My main takeaway is that S3 is not just a storage service. It also provides security, versioning, lifecycle management, event notifications, and static website hosting.

**Day 9 completed: Amazon S3 – Simple Storage Service.**
