# Lab 02 – Static Website Hosting with Amazon S3

## Overview

In this lab, I designed and configured a static website hosted on Amazon S3 while implementing several storage management, security, and resiliency features. Beyond hosting the website, I explored how Amazon S3 Versioning, Lifecycle Rules, and Cross-Region Replication work together to improve data durability, automate storage optimization, and protect against accidental data loss.

This lab provided hands-on experience configuring Amazon S3 using AWS best practices while reinforcing concepts commonly used in real-world cloud environments.

---

# Business Scenario

A local café wanted to host a simple static website on AWS that customers could access over the internet. At the same time, the business wanted to protect its website files from accidental deletion, optimize storage costs as objects aged, and maintain a copy of important website data in another AWS Region for improved resilience.

---

# Objectives

- Host a static website using Amazon S3
- Configure public access for website content
- Enable object versioning
- Automate storage optimization using Lifecycle Rules
- Configure Cross-Region Replication (CRR)
- Explore how object versioning and replication interact when objects are modified or deleted

---

# AWS Services Used

| Service | Purpose |
|----------|---------|
| Amazon S3 | Hosted the static website and stored website assets |
| AWS Identity and Access Management (IAM) | Granted Amazon S3 permission to perform Cross-Region Replication |
| S3 Versioning | Protected objects from accidental overwrites and deletions |
| S3 Lifecycle Rules | Automated storage optimization for previous object versions |
| S3 Cross-Region Replication | Replicated new object versions to a secondary bucket in another AWS Region |

---

# Architecture

```text
                 Internet
                     │
                     ▼
        Amazon S3 Static Website
          (us-east-1 Source Bucket)
                     │
     ┌───────────────┼────────────────┐
     │               │                │
     ▼               ▼                ▼
Static Website   Versioning     Lifecycle Rules
                                  │
                                  ▼
                   Previous versions → Standard-IA (30 Days)
                                  │
                                  ▼
                     Permanently Delete (365 Days)

                     │
                     ▼
      Cross-Region Replication (CRR)
                     │
                     ▼
      Destination Bucket (us-east-2)
```

---

# Implementation

## 1. Static Website Hosting

Created an Amazon S3 bucket in the **US East (N. Virginia)** Region and configured it to host a static website.

To make the website accessible over the internet, I:

- Disabled **Block Public Access**
- Enabled **ACLs**
- Enabled **Static Website Hosting**
- Uploaded the HTML, CSS, and image assets
- Configured a bucket policy to allow public read access

### Uploading Website Files

![Upload](screenshots/Upload.png)

### Bucket Policy

![Bucket Policy](screenshots/Bucket%20Policy.png)

---

## 2. Versioning

Enabled **Amazon S3 Versioning** to preserve previous versions of objects.

After making changes to the `index.html` file and uploading it again, Amazon S3 automatically created a new version while preserving previous versions instead of overwriting them.

This demonstrated how Versioning protects against accidental overwrites and allows previous object versions to be recovered if needed.

![Versioning](screenshots/Version.png)

---

## 3. Lifecycle Rules

Configured two independent Lifecycle Rules to automate storage management for previous object versions.

### Rule 1

- Transition noncurrent object versions
- Storage Class: **S3 Standard-IA**
- Transition after **30 days**

### Rule 2

- Permanently delete noncurrent object versions
- Delete after **365 days**

These rules demonstrate how Amazon S3 automatically reduces storage costs by transitioning older object versions to a lower-cost storage class before permanently removing them.

![Lifecycle Policy](screenshots/Lifecycle%20Policy.png)

---

## 4. Cross-Region Replication

Configured Cross-Region Replication (CRR) from the source bucket in **US East (N. Virginia)** to a destination bucket in **US East (Ohio)**.

An IAM role (**CafeRole**) was used to grant Amazon S3 permission to replicate objects between buckets.

Existing objects were intentionally excluded from replication. After updating the `index.html` file, only the new version created after enabling replication was copied to the destination bucket.

Deleting the newest object version from the source bucket demonstrated that the replicated version remained available in the destination bucket.

![Cross-Region Replication](screenshots/Replication.png)

---

# Key Concepts Demonstrated

- Static website hosting using Amazon S3
- Bucket policies for public website access
- Amazon S3 Versioning
- Current vs. noncurrent object versions
- Lifecycle Rules
- Storage class transitions
- Storage cost optimization
- Cross-Region Replication (CRR)
- IAM roles for AWS service permissions

---

# Challenges & Observations
One challenge during this lab was understanding the purpose of each Amazon S3 feature rather than simply following the configuration steps. While creating the static website was straightforward, understanding how Versioning, Lifecycle Rules, and Cross-Region Replication worked together required testing different scenarios and observing their behavior. This helped reinforce not only how each feature functions, but also when and why it should be used.

A key observation was how these Amazon S3 features complement one another to address different business needs. Versioning protects against accidental changes, Lifecycle Rules automate storage optimization, and Cross-Region Replication improves resiliency by maintaining a copy of data in another AWS Region. Seeing these features work together gave me a better understanding of how Amazon S3 can be used to build secure, cost-effective, and highly durable storage solutions.


---

# Key Takeaways

This lab strengthened my understanding of Amazon S3 beyond basic object storage. I gained practical experience configuring a static website while implementing Versioning, Lifecycle Rules, and Cross-Region Replication to improve durability, automate storage management, and optimize long-term storage costs.

Completing this lab also reinforced several concepts commonly tested on the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam, particularly around designing resilient storage solutions, protecting data with versioning, automating storage transitions, and replicating data across AWS Regions.

---

# Skills Demonstrated

- Amazon S3 Static Website Hosting
- Amazon S3 Bucket Policies
- Amazon S3 Versioning
- Amazon S3 Lifecycle Rules
- Amazon S3 Storage Classes
- Amazon S3 Cross-Region Replication
- AWS Identity and Access Management (IAM)
- Cloud Storage Management
- Data Durability
- Storage Cost Optimization
- AWS Console Administration
