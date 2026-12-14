# AWS Zero to Hero – Day 14 : Amazon CloudFront and CDN with S3

## 1. Introduction to Amazon CloudFront

Amazon CloudFront is a managed AWS service that provides a **Content Delivery Network (CDN)**.

CDN stands for Content Delivery Network.

We interact with CDNs every day when using platforms such as:

- YouTube
- Instagram
- Snapchat
- Amazon
- Flipkart

These platforms use CDN technology to deliver images, videos and other content quickly to users around the world.

Before understanding CloudFront, let's understand what problem a CDN solves.

---

## 2. What Is a CDN?

A CDN is a network of geographically distributed servers that helps deliver content to users from locations closer to them.

Let's understand this with an Instagram example.

### Without CDN

Imagine a person in Australia uploads an image to Instagram.

For simplicity, let's assume Instagram stores this image in a central storage system located in the US (North Virginia).

Now, a person in India wants to access that image.

The request travels through multiple routers and network hops to reach the central storage location.

The image then travels back through the network to the user in India.

This can increase latency.

**What is latency?**

Latency is the time taken for data to travel from one point to another.

The more distance and network delays involved, the longer users may wait for content.

For people located near the central storage system, the content might load quickly.

However, users in other countries may experience:

- Slow loading.
- Video buffering.
- Delayed image delivery.
- Poor user experience.

For platforms such as Instagram, this is not acceptable.

### With CDN

To solve this problem, platforms use a CDN.

Instead of making every user access the central storage location, the CDN keeps copies of content in multiple geographically distributed locations.

These locations are called **Edge Locations**.

For example:

- A copy can be available in India.
- Another copy can be available in the US.
- Another copy can be available in Europe.

When a user in India requests an image, the CDN can serve it from a nearby Edge Location instead of fetching it from the central storage location every time.

Similarly, a user in the US can receive the content from a nearby Edge Location.

This reduces latency and improves the user experience.

### CDN Workflow

```text
          User Uploads Image
                  |
                  v
          Central Storage
                  |
                  v
                 CDN
                  |
        ---------------------
        |         |         |
        v         v         v
      India       US      Europe
    Edge        Edge      Edge
    Location    Location  Location
        |         |         |
        v         v         v
     Users     Users     Users
```

**Important:** The CDN caches content at Edge Locations. The original content remains in its origin storage.

---

## 3. What Is Amazon CloudFront?

Amazon CloudFront is AWS's Content Delivery Network service.

It helps deliver content such as:

- Images.
- Videos.
- Audio files.
- Static website content.
- Other web content.

CloudFront uses Edge Locations distributed around the world.

When a user requests content through CloudFront, it can serve cached content from a nearby Edge Location.

If the requested content is not already cached, CloudFront can retrieve it from the origin.

After that, the content can be cached according to the configured caching behavior.

### Advantages of CloudFront

**1. Reduced Latency**

Content can be delivered from an Edge Location closer to the user.

**2. Better User Experience**

Websites and applications can load content faster.

**3. Improved Security**

Users can access content through CloudFront without requiring direct public access to the S3 bucket.

**4. Cost Optimization**

CloudFront caching can reduce repeated requests to the origin and optimize data delivery costs.

**5. Global Content Delivery**

Users from different geographical locations can access content through CloudFront's global network.

---

## 4. Understanding S3 and CloudFront Together

In this practical, we will host a static website using an S3 bucket and integrate it with CloudFront.

First, let's understand S3.

Amazon S3 is an object-based storage service.

We can store different types of objects in S3, such as:

- HTML files.
- CSS files.
- Images.
- Audio files.
- Video files.
- Other static content.

We can host a static website directly using S3 static website hosting.

However, allowing users to access the S3 bucket directly is not always the best approach.

Some challenges include:

- Direct public access to the bucket.
- Higher latency for geographically distant users.
- Repeated requests reaching the origin.
- Security concerns.

To address these challenges, we can use CloudFront in front of S3.

### Architecture

```text
             Users
               |
               v
          CloudFront
          Distribution
               |
               v
          Edge Locations
               |
               v
          Amazon S3
          Origin Bucket
               |
               v
       Static Website Files
       HTML, CSS, Images
```

The S3 bucket acts as the **Origin**, which is the source from where CloudFront retrieves content.

CloudFront delivers the content to users through its Edge Locations.

### Two Common Use Cases

**Use Case 1: Static Website**

If the entire website is static, we can upload the website files to S3 and serve them through CloudFront.

**Use Case 2: Static Content for an Application**

Suppose an e-commerce application runs on EC2 or Kubernetes.

The application can be hosted separately, while static files such as images, CSS and other content are stored in S3 and delivered through CloudFront.

---

# 5. Practical: Host a Static Website on S3 and Integrate CloudFront

In this practical, we will:

1. Create an S3 bucket.
2. Enable static website hosting.
3. Upload website files.
4. Create a CloudFront distribution.
5. Configure the S3 bucket as the origin.
6. Configure Origin Access Identity.
7. Update the bucket policy.
8. Access the website using CloudFront.
9. Verify that direct S3 access is denied.
10. Clean up the resources.

## Step 1: Create an S3 Bucket

1. Log in to the AWS Management Console.
2. Search for Amazon S3.
3. Open the S3 service.
4. Click **Create bucket**.
5. Enter a bucket name.

In the demonstration, the bucket name is:

```text
tutorialswithpush.com
```

The tutor explains that when using a custom domain, the bucket name should match the domain name.

For the demonstration, we can use an example name because we are not configuring an actual custom domain.

6. Select the AWS Region.
7. Keep the remaining settings as required.
8. Make sure **Block all public access** remains enabled.
9. Bucket versioning can also be enabled.
10. Click **Create bucket**.

### Why Keep Block Public Access Enabled?

We don't want users to access the S3 bucket directly.

Instead, we want CloudFront to access the bucket and deliver the content to users.

This helps avoid exposing the bucket publicly.

---

## Step 2: Enable Static Website Hosting

After creating the bucket:

1. Open the bucket.
2. Go to the **Properties** tab.
3. Scroll down to **Static website hosting**.
4. Click **Edit**.
5. Enable static website hosting.
6. Select **Host a static website**.

Now provide the website documents.

Example:

| Setting | Value |
|---|---|
| Index document | `index.html` |
| Error document | `error.html` |

The index document is the default page that should be displayed when someone opens the website.

The error document can be used when a requested page is not found.

7. Click **Save changes**.

Static website hosting is now enabled.

---

## Step 3: Upload Website Files

Now we need to upload the website content.

1. Open the S3 bucket.
2. Click **Upload**.
3. Click **Add files**.
4. Select the website files.

In the demonstration, the files include:

```text
index.html
style.css
```

5. Click **Upload**.

The files are now stored inside the S3 bucket.

We can also upload an `error.html` file if we want to configure a custom error page.

---

## Step 4: Verify Direct S3 Access

Go to the bucket's Properties tab and find the static website hosting section.

Copy the website endpoint.

Now open that URL in a browser.

Because public access is blocked, the website cannot be accessed directly.

We receive an error:

```text
403 Forbidden
```

This is expected in the demonstration.

We want CloudFront to access the bucket instead of allowing everyone to access it directly.

---

# 6. Create a CloudFront Distribution

Now we will configure CloudFront.

## Step 1: Open CloudFront

1. Search for Amazon CloudFront in the AWS Console.
2. Open CloudFront.
3. Click **Create distribution**.

## Step 2: Configure the Origin

An origin is the source from which CloudFront retrieves content.

For this practical, our origin is the S3 bucket.

1. Open the Origin domain selection.
2. Select the S3 bucket we created earlier.
3. CloudFront automatically populates the origin name.

CloudFront also supports other origin types, including:

- Amazon S3.
- API Gateway.
- Elastic Load Balancing.

For this practical, we are using S3.

## Step 3: Configure Origin Access

We don't want the S3 bucket to be publicly accessible.

CloudFront needs permission to retrieve objects from the bucket.

The demonstration uses **Origin Access Identity (OAI)**.

OAI is a legacy CloudFront mechanism that allows CloudFront to access an S3 origin privately.

Think of it as an identity that receives permission to access the bucket.

Select the option to create a new Origin Access Identity.

CloudFront creates the identity.

Next, select the option to update the bucket policy.

This automatically adds a policy allowing the CloudFront identity to access objects in the S3 bucket.

**Note:** Origin Access Control (OAC) is the newer recommended approach for most new S3 origins. This practical follows the OAI method demonstrated in the source video.

---

## Step 4: Configure Other Distribution Settings

CloudFront provides several additional configuration options.

For this demonstration, we keep most settings at their default values.

### A. Viewer Protocol Policy

We can configure how viewers access the distribution.

For example, we can redirect HTTP requests to HTTPS.

### B. Allowed HTTP Methods

We can choose which HTTP methods the distribution accepts.

For a simple static website, the default read-oriented methods are generally sufficient.

### C. Web Application Firewall (WAF)

CloudFront can integrate with AWS WAF for additional security.

However, WAF can introduce additional costs.

For this basic demonstration, it is not enabled.

### D. Price Class

CloudFront allows us to select which Edge Locations are included in the distribution.

The demonstration selects a geographical coverage option for North America and Europe.

If users are expected from all over the world, we can choose broader global coverage.

### E. Alternate Domain Name (CNAME)

If we have a custom domain, we can configure an alternate domain name.

For example:

```text
www.xyz.com
xyz.com
```

A custom domain also requires appropriate DNS configuration and an SSL/TLS certificate.

We are not configuring a custom domain in this practical.

### F. SSL Certificate

If we use a custom domain, we need to configure an appropriate SSL/TLS certificate.

The demonstration does not use a custom domain, so we leave this option unconfigured.

### G. Default Root Object

The default root object specifies the file CloudFront should return when a user visits the distribution's root URL.

For example:

```text
index.html
```

If a user opens the CloudFront domain without specifying a file, CloudFront can return the configured default root object.

Finally, click **Create distribution**.

---

## 7. Wait for CloudFront Deployment

After creating the distribution, CloudFront starts deploying the configuration across its Edge Locations.

The status initially shows that the distribution is deploying.

The demonstration mentions that deployment can take several minutes.

Once deployment is complete, CloudFront provides a distribution domain name.

Example format:

```text
dxxxxxxxxxxxxx.cloudfront.net
```

This is the URL we can use to access the website through CloudFront.

Copy the distribution domain name and open it in a browser.

Once deployment is ready, the website should be displayed.

---

## 8. Understanding the S3 Bucket Policy

Now let's understand how CloudFront receives permission to access the S3 bucket.

Open the S3 bucket.

1. Go to the **Permissions** tab.
2. Scroll down to **Bucket policy**.

The policy added by CloudFront allows the configured Origin Access Identity to retrieve objects.

The demonstration shows a policy with these important properties:

| Policy Element | Meaning |
|---|---|
| Effect | Allow |
| Principal | CloudFront Origin Access Identity |
| Action | `s3:GetObject` |
| Resource | Objects inside the S3 bucket |

A simplified example of the policy structure is:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::cloudfront:user/CloudFront Origin Access Identity EXAMPLE"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
```

This is an illustrative policy structure. The actual identity and bucket ARN must match the resources in my AWS account.

### What Does This Policy Do?

- `Effect: Allow` means access is permitted.
- `Principal` identifies the CloudFront identity.
- `Action: s3:GetObject` allows objects to be retrieved.
- `Resource` identifies the objects inside the bucket.

This means CloudFront can retrieve the objects, while users do not need direct public access to the bucket.

---

## 9. Verify CloudFront and S3 Access

Now let's test both URLs.

### Test 1: Access Through CloudFront

Open the CloudFront distribution domain name.

The website should load successfully.

CloudFront can deliver the content through its Edge Locations.

### Test 2: Access Through S3

Now open the S3 website endpoint again.

It should still show:

```text
403 Forbidden
```

This confirms that users cannot directly access the bucket through that endpoint.

### Final Result

| Access Method | Result |
|---|---|
| CloudFront distribution URL | Website accessible |
| Direct S3 website endpoint | Access denied |

This is the main objective of the practical.

Users access the website through CloudFront, while the S3 bucket remains private.

---

## 10. Clean Up AWS Resources

After completing the practical, we should delete the resources to avoid unnecessary charges.

The demonstration highlights the importance of deleting the CloudFront distribution.

The cleanup process includes:

1. Disable the CloudFront distribution.
2. Wait until the distribution is disabled.
3. Delete the distribution.
4. Delete the S3 bucket after removing its objects.

If the bucket has versioning enabled, we also need to remove stored object versions and delete markers before deleting the bucket.

**Important:** CloudFront can generate charges, so always clean up resources after completing the demonstration.

---

# 11. Important CloudFront Concepts

| Concept | Explanation |
|---|---|
| CDN | Content Delivery Network |
| CloudFront | AWS CDN service |
| Edge Location | Geographical location used to deliver cached content |
| Origin | Original source of the content |
| Distribution | CloudFront configuration used to deliver content |
| Cache | Stored copy of content for faster delivery |
| OAI | Legacy Origin Access Identity |
| OAC | Newer Origin Access Control |
| Default Root Object | Default file returned for the root URL |
| Alternate Domain Name | Custom domain associated with a distribution |
| Price Class | Controls geographical coverage of Edge Locations |

---

# 12. Interview Questions and Answers

### Q1. What is Amazon CloudFront?

Amazon CloudFront is an AWS Content Delivery Network service that delivers content to users through geographically distributed Edge Locations.

### Q2. What is CDN?

CDN stands for Content Delivery Network. It is a network of distributed servers that delivers content from locations closer to users, reducing latency.

### Q3. What is an Edge Location?

An Edge Location is a geographical location in the CloudFront network where content can be cached and delivered to users.

### Q4. Why do we use CloudFront with S3?

We use CloudFront with S3 to deliver static content faster, reduce repeated requests to the origin and avoid exposing the S3 bucket directly to users.

### Q5. What is an Origin in CloudFront?

An origin is the source from which CloudFront retrieves content.

For example, an S3 bucket can act as an origin.

### Q6. What is a CloudFront Distribution?

A distribution is the CloudFront configuration that defines how content is delivered to users.

It includes settings such as the origin, caching behavior and viewer access.

### Q7. What is OAI?

OAI stands for Origin Access Identity.

It is a legacy CloudFront mechanism used to allow CloudFront to access a private S3 bucket.

### Q8. What is OAC?

OAC stands for Origin Access Control.

It is the newer recommended mechanism for controlling access from CloudFront to supported origins such as private S3 buckets.

### Q9. Why should we keep S3 Block Public Access enabled?

Keeping public access blocked helps prevent users from accessing the bucket directly. We can allow CloudFront to retrieve objects using the appropriate origin access configuration.

### Q10. What happens when a user requests content through CloudFront?

CloudFront checks whether the requested content is available in its cache.

If it is available, CloudFront can serve the cached content.

If it is not available, CloudFront retrieves the content from the configured origin and can cache it according to the caching configuration.

### Q11. What is the purpose of the Default Root Object?

It specifies the default file that CloudFront returns when a user accesses the root of the distribution.

For example, `index.html`.

### Q12. Can CloudFront work with services other than S3?

Yes. CloudFront supports different origin types, including S3, API Gateway and Elastic Load Balancing.

### Q13. How does CloudFront help reduce latency?

It caches content at geographically distributed Edge Locations, allowing users to receive content from a location closer to them.

### Q14. What is the difference between S3 and CloudFront?

S3 is an object storage service used to store data.

CloudFront is a CDN service used to deliver content efficiently to users.

### Q15. Why should we delete CloudFront distributions after testing?

CloudFront can incur charges. Deleting unused distributions helps avoid unnecessary costs.

---

# 13. Quick Revision

- CloudFront is AWS's CDN service.
- CDN stands for Content Delivery Network.
- CDN helps reduce latency.
- CloudFront uses Edge Locations.
- Edge Locations cache content closer to users.
- S3 can be used as a CloudFront origin.
- We can host static websites using S3.
- CloudFront can deliver S3 content without making the bucket publicly accessible.
- OAI is a legacy origin access mechanism.
- OAC is the newer recommended option.
- CloudFront distributions can have custom domain names.
- A default root object can be configured as `index.html`.
- CloudFront can integrate with AWS WAF.
- Always clean up resources after practical demonstrations.

---

# 14. My Final Understanding

Today, I learned about Amazon CloudFront and Content Delivery Networks.

The most important concept I understood is how a CDN reduces latency by caching content at geographically distributed Edge Locations.

I also learned how CloudFront works with Amazon S3.

In the practical, we created an S3 bucket, enabled static website hosting, uploaded HTML and CSS files, created a CloudFront distribution and configured the S3 bucket as the origin.

We also configured Origin Access Identity and updated the bucket policy so that CloudFront could access the objects without making the bucket publicly accessible.

Finally, we verified that the website was accessible through CloudFront while direct S3 website access returned a 403 Forbidden error.

**Day 19 completed: Amazon CloudFront and CDN with S3.**
