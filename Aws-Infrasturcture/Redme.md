# ☁️ AWS Global Infrastructure – Regions, Availability Zones & Partitions

## 1. Introduction to AWS Global Infrastructure

AWS (Amazon Web Services) provides cloud computing services through a worldwide infrastructure.

When we launch an EC2 instance, create an S3 bucket, or deploy an application, AWS needs to know **where the resources should be created and maintained**.

To organize its global infrastructure, AWS uses three important concepts:

1. **AWS Region**
2. **Availability Zone (AZ)**
3. **AWS Partition**

These concepts help AWS provide:
- High availability
- Fault tolerance
- Disaster recovery
- Low latency
- Data residency
- Geographic isolation

### AWS Global Infrastructure Hierarchy

```text
                 AWS Global Infrastructure
                           |
             +-------------+-------------+
             |             |             |
           Region        Region        Region
             |             |             |
          +--+--+       +--+--+       +--+--+
          |     |       |     |       |     |
         AZ-1  AZ-2    AZ-1  AZ-2    AZ-1  AZ-2
          |     |       |     |       |     |
        Data  Data    Data  Data    Data  Data
       Centers Centers Centers Centers Centers Centers

```

A partition is a higher-level boundary that contains one or more AWS Regions.

---

# 2. AWS Region

## What is an AWS Region?

An AWS Region is a separate geographical area around the world where AWS has established its cloud infrastructure.

In simple words:

**A Region is a geographical location where AWS provides its cloud services.**

For example:
- Mumbai, India
- Hyderabad, India
- Northern Virginia, USA
- Frankfurt, Germany
- Singapore

Each Region is designed to operate independently from other Regions.

### Examples of AWS Regions

| Region Name | Region Code |
|---|---|
| US East (N. Virginia) | `us-east-1` |
| US West (Oregon) | `us-west-2` |
| Asia Pacific (Mumbai) | `ap-south-1` |
| Asia Pacific (Hyderabad) | `ap-south-2` |
| Asia Pacific (Singapore) | `ap-southeast-1` |
| Asia Pacific (Tokyo) | `ap-northeast-1` |
| Europe (Frankfurt) | `eu-central-1` |

### How does a Region work?

Suppose you are developing an e-commerce application in India.

You want to deploy:
- EC2 instances for application hosting
- RDS for database storage
- S3 for images and documents

You can select the Mumbai Region (`ap-south-1`) when creating these resources.

AWS will create the supported resources in that Region.

<image_group_placeholder/>

### Why does AWS have multiple Regions?

**1. Low Latency**

Suppose your customers are mainly located in India.

If you host your application in Mumbai instead of the USA, Indian customers can generally access it with lower network latency.

**2. Data Residency**

Some organizations must store their data in a particular country or geographical area because of legal or regulatory requirements.

Choosing an appropriate Region helps meet those requirements, subject to the service and applicable laws.

**3. Disaster Recovery**

Suppose your application is running in the Mumbai Region.

If a major regional disaster affects Mumbai, you can maintain a backup deployment in another Region, such as Singapore.

This helps you recover your application.

**4. Service Availability**

Not every AWS service is available in every Region.

For example, a particular AWS service or feature might be available in Mumbai but not yet available in another Region.

Always check regional service availability before deployment.

### Important Characteristics of AWS Regions

- Each Region is geographically separate from other Regions.
- Each Region contains multiple Availability Zones.
- Regions are designed to be isolated from failures in other Regions.
- AWS services and features may differ between Regions.
- Resources created in one Region do not automatically become available in another Region.
- Some services are regional, while others are global or have a different scope.

### Regional vs Global Services

AWS services do not all operate at the same geographical scope.

**Regional services:**

These services are created or managed within a selected Region.

Examples:
- Amazon EC2
- Amazon RDS
- Amazon VPC
- Amazon EBS
- Amazon Lambda (regional functions)

**Global services:**

These services provide functionality across multiple Regions or have a global management scope.

Examples:
- AWS IAM
- Amazon Route 53
- Amazon CloudFront

Note: Global does not always mean that the service stores all data globally. Each service has its own architecture and scope.

### Important Example: EC2 Region Selection

Suppose you launch an EC2 instance in:

`ap-south-1` (Mumbai)

You cannot directly see that instance in the EC2 console when you switch to:

`us-east-1` (Northern Virginia).

Why?

Because EC2 instances are regional resources.

You must switch back to `ap-south-1` to view that instance.

---

# 3. Availability Zone (AZ)

## What is an Availability Zone?

An Availability Zone is an isolated location within an AWS Region.

An AZ consists of one or more discrete data centers with independent power, networking, and connectivity infrastructure.

In simple words:

**A Region is a geographical area, and an Availability Zone is an isolated infrastructure location inside that Region.**

Each Region contains multiple Availability Zones.

### Example

Consider the Mumbai Region:

`ap-south-1`

It contains multiple Availability Zones, such as:

- `ap-south-1a`
- `ap-south-1b`
- `ap-south-1c`

These Availability Zones are physically separated from each other.

### Architecture

```text
              AWS Mumbai Region
                  ap-south-1
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       AZ-1a        AZ-1b       AZ-1c
          |           |           |
      +-------+   +-------+   +-------+
      | Data  |   | Data  |   | Data  |
      |Center |   |Center |   |Center |
      +-------+   +-------+   +-------+
          |           |           |
       EC2-1        EC2-2       EC2-3
```

This is a simplified architecture. An AZ may contain multiple data centers.

## Why does AWS use Availability Zones?

The main purpose of Availability Zones is **High Availability and Fault Tolerance**.

### 1. High Availability

High availability means keeping an application accessible even if one infrastructure component fails.

Suppose your application is running on one EC2 instance in AZ-1a.

If that Availability Zone experiences an outage, your application may become unavailable.

To improve availability, you can deploy another EC2 instance in AZ-1b.

Now, if AZ-1a fails, the application in AZ-1b can continue serving requests, provided the load balancer, networking, and other dependencies are configured appropriately.

### 2. Fault Tolerance

Fault tolerance means designing a system to continue operating even when certain components fail.

Example:

```text
                Application Users
                       |
                       v
                Application Load
                    Balancer
                       |
              +--------+--------+
              |                 |
              v                 v
          EC2 Instance       EC2 Instance
             AZ-1a              AZ-1b
              |                 |
              +--------+--------+
                       |
                    Database
```

If one EC2 instance fails, the load balancer can route requests to the healthy instance.

For stronger database availability, you can also use Amazon RDS Multi-AZ.

### 3. Disaster Recovery Within a Region

Suppose AZ-1a becomes unavailable.

If your application is deployed across AZ-1a and AZ-1b, the remaining healthy AZ can continue operating.

This reduces the impact of an individual AZ failure.

For larger geographical disasters, consider deploying across multiple Regions.

## Important Characteristics of Availability Zones

1. Every AZ belongs to a particular Region.
2. An AZ is physically separated from other AZs in the same Region.
3. AZs have independent power, networking, and connectivity infrastructure.
4. AZs within a Region are connected through high-bandwidth, low-latency networking.
5. Resources can communicate across AZs through supported AWS networking services.
6. AZs are designed to reduce the impact of failures.
7. Not every AWS service supports deployment across multiple AZs.

## AZ Names vs AZ IDs

This is an important AWS concept.

AWS provides two ways to identify Availability Zones:

**1. AZ Name**

Examples:
- `ap-south-1a`
- `ap-south-1b`
- `ap-south-1c`

**2. AZ ID**

Examples:
- `aps1-az1`
- `aps1-az2`
- `aps1-az3`

### What is the difference?

AZ names can map to different physical Availability Zones in different AWS accounts.

For example:

| AWS Account | AZ Name | AZ ID |
|---|---|---|
| Account A | ap-south-1a | aps1-az1 |
| Account B | ap-south-1a | aps1-az2 |

This means `ap-south-1a` in Account A may not refer to the same physical AZ as `ap-south-1a` in Account B.

However, an AZ ID identifies the same physical Availability Zone across accounts.

**Interview Point:** When coordinating infrastructure across multiple AWS accounts, AZ IDs are useful because AZ names can have different mappings.

---

# 4. Difference Between AWS Region and Availability Zone

| Feature | Region | Availability Zone |
|---|---|---|
| Meaning | Geographical area | Isolated infrastructure location |
| Structure | Contains multiple AZs | Contains one or more data centers |
| Scope | Geographical | Within a Region |
| Example | Mumbai (`ap-south-1`) | `ap-south-1a` |
| Purpose | Geographic deployment and isolation | High availability and fault isolation |
| Failure impact | Can affect an entire Region | Can affect an individual AZ |
| Connectivity | Connected to other Regions through AWS networking | Connected to other AZs with low-latency networking |

### Real-World Example

Imagine you are running an e-commerce application.

You choose the Mumbai Region.

Inside that Region:

- AZ-1a: EC2 instance 1
- AZ-1b: EC2 instance 2
- AZ-1c: RDS standby deployment (if configured appropriately)

If AZ-1a fails, your application can continue operating using the healthy infrastructure in other AZs.

This is why deploying applications across multiple AZs is a common AWS best practice.

---

# 5. AWS Partition

## What is an AWS Partition?

An AWS Partition is a group of AWS Regions that share a common partition boundary.

A partition provides a boundary for AWS infrastructure, identity, and service operations.

In simple words:

**A partition is a larger logical and infrastructure boundary that groups AWS Regions.**

AWS uses partitions to separate different AWS environments.

### Main AWS Partitions

| Partition | Partition Identifier | Purpose |
|---|---|---|
| AWS Standard | `aws` | Standard commercial AWS Regions |
| AWS China | `aws-cn` | AWS Regions in China |
| AWS GovCloud (US) | `aws-us-gov` | US government cloud Regions |

There are also isolated AWS partitions for specialized environments, such as:

- `aws-iso`
- `aws-iso-b`
- `aws-iso-e`
- `aws-iso-f`

These are designed for specific isolated government or classified workloads.

### 1. AWS Standard Partition (`aws`)

This is the standard AWS partition used by most commercial customers.

Examples of Regions:

- Mumbai – `ap-south-1`
- Singapore – `ap-southeast-1`
- Northern Virginia – `us-east-1`
- Frankfurt – `eu-central-1`

If you create a normal AWS account and launch an EC2 instance in Mumbai, you are using the `aws` partition.

### 2. AWS China Partition (`aws-cn`)

AWS China operates in a separate partition.

Its infrastructure is designed to meet China's regulatory and operational requirements.

Examples:

- China (Beijing) – `cn-north-1`
- China (Ningxia) – `cn-northwest-1`

Important points:

- China Regions belong to a separate AWS partition.
- AWS China accounts are separate from standard AWS accounts.
- Credentials and resources are not interchangeable with standard AWS accounts.
- Services and features can differ between the partitions.

### 3. AWS GovCloud (US) Partition (`aws-us-gov`)

AWS GovCloud (US) is designed for US government customers and organizations with specific regulatory and compliance requirements.

Examples:

- AWS GovCloud (US-East) – `us-gov-east-1`
- AWS GovCloud (US-West) – `us-gov-west-1`

Important points:

- It is a separate AWS partition.
- It has additional isolation and compliance requirements.
- It is intended for eligible government and regulated workloads.
- It operates separately from standard commercial AWS accounts.

---

# 6. Understanding the Relationship Between Region, AZ, and Partition

Let's understand all three concepts together.

```text
                    AWS Infrastructure
                           |
                    AWS Partition
                           |
                 Standard: aws
                           |
              +------------+------------+
              |                         |
          Mumbai Region            Singapore Region
          ap-south-1               ap-southeast-1
              |                         |
        +-----+-----+             +-----+-----+
        |     |     |             |     |     |
       AZ-1  AZ-2  AZ-3          AZ-1  AZ-2  AZ-3
```

Another example:

```text
AWS Global Infrastructure
          |
    +-----+-------------------+
    |                         |
    v                         v
AWS Standard              AWS China
Partition                 Partition
(aws)                     (aws-cn)
    |                         |
    v                         v
Mumbai Region             Beijing Region
(ap-south-1)              (cn-north-1)
    |                         |
    v                         v
Multiple AZs              Multiple AZs
```

Remember this hierarchy:

- **Partition:** Groups AWS Regions.
- **Region:** Contains multiple Availability Zones.
- **Availability Zone:** Contains one or more data centers.

---

# 7. What is an ARN and How Does Partition Relate to It?

ARN stands for **Amazon Resource Name**.

An ARN uniquely identifies an AWS resource.

ARNs are used in:
- IAM policies
- Resource-based policies
- S3 bucket policies
- EC2-related permissions
- Lambda permissions
- Cross-account access

### ARN Format

```text
arn:partition:service:region:account-id:resource
```

Let's understand each component.

| Component | Meaning |
|---|---|
| `arn` | Identifies the string as an ARN |
| `partition` | AWS partition |
| `service` | AWS service name |
| `region` | AWS Region |
| `account-id` | AWS account ID |
| `resource` | Resource identifier |

### Example 1: EC2 ARN

```text
arn:aws:ec2:ap-south-1:123456789012:instance/i-1234567890abcdef0
```

Explanation:

- `arn` – ARN identifier
- `aws` – Standard AWS partition
- `ec2` – EC2 service
- `ap-south-1` – Mumbai Region
- `123456789012` – AWS account ID
- `instance/i-1234567890abcdef0` – EC2 instance resource

### Example 2: AWS China ARN

```text
arn:aws-cn:ec2:cn-north-1:123456789012:instance/i-1234567890abcdef0
```

Here, the partition is:

`aws-cn`

### Example 3: AWS GovCloud ARN

```text
arn:aws-us-gov:ec2:us-gov-west-1:123456789012:instance/i-1234567890abcdef0
```

Here, the partition is:

`aws-us-gov`

**Important:** The partition field in an ARN identifies which AWS partition the resource belongs to.

---

# 8. How to Select a Region While Launching EC2

When you launch an EC2 instance, you first select the AWS Region.

### Steps

1. Log in to the AWS Management Console.
2. Navigate to EC2.
3. Select the Region from the top-right corner.
4. Click Launch Instance.
5. Select the required AMI and instance type.
6. Select a VPC and subnet.
7. Select the Availability Zone through the subnet selection or placement options.
8. Configure the remaining settings.
9. Launch the instance.

### Example

You select:

Region: Mumbai (`ap-south-1`)

Availability Zone: `ap-south-1a`

Your EC2 instance will be launched in the selected AZ within the Mumbai Region.

Remember: You select the Region first, and then choose an Availability Zone within that Region.

---

# 9. Practical AWS Examples

## Example 1: Deploying an Application Across Multiple AZs

Suppose you have an online shopping application.

You want to make it highly available.

Architecture:

```text
                  Internet Users
                        |
                        v
                 Internet Gateway
                        |
                        v
                Application Load Balancer
                        |
              +---------+---------+
              |                   |
              v                   v
          Public/Private       Public/Private
             Subnet                Subnet
              AZ-1a                AZ-1b
                |                    |
                v                    v
             EC2-1                 EC2-2
              |                    |
              +---------+----------+
                        |
                        v
                    Amazon RDS
                      Multi-AZ
```

Benefits:

- If one EC2 instance fails, traffic can be routed to the healthy instance.
- If one AZ fails, the other AZ can continue serving the application.
- RDS Multi-AZ can provide database failover.
- This architecture improves availability.

## Example 2: Disaster Recovery Across Regions

Suppose your main application runs in Mumbai.

You maintain a disaster recovery environment in Singapore.

```text
              Main Environment
                 Mumbai
               ap-south-1
                    |
             EC2 + RDS + S3
                    |
             Backup / Replication
                    |
                    v
              DR Environment
                Singapore
              ap-southeast-1
                    |
             EC2 + RDS + S3
```

Benefits:

- Protection against regional failures.
- Data replication between Regions.
- Ability to recover the application in another Region.

Note: Cross-Region disaster recovery requires you to configure the necessary replication, backups, networking, and failover procedures.

---

# 10. Important Points to Remember

1. AWS Region is a geographical area.
2. Availability Zone is an isolated infrastructure location inside a Region.
3. A Region contains multiple Availability Zones.
4. An Availability Zone consists of one or more data centers.
5. AZs are connected through high-bandwidth, low-latency networking.
6. Multiple AZs help achieve high availability.
7. Multiple Regions help achieve geographical disaster recovery.
8. AWS partitions group Regions.
9. `aws` represents the standard AWS partition.
10. `aws-cn` represents the AWS China partition.
11. `aws-us-gov` represents the AWS GovCloud partition.
12. AZ names can map differently across AWS accounts.
13. AZ IDs identify the same physical AZ across accounts.
14. Not all AWS services are available in every Region.
15. Resources in one Region are not automatically replicated to another Region.

---

# 11. Interview Questions and Answers

### Q1. What is an AWS Region?

An AWS Region is a separate geographical area where AWS operates its cloud infrastructure. Each Region contains multiple Availability Zones.

### Q2. What is an Availability Zone?

An Availability Zone is an isolated location within an AWS Region consisting of one or more discrete data centers.

### Q3. What is the difference between Region and AZ?

A Region is a geographical area, whereas an AZ is an isolated infrastructure location inside that Region.

### Q4. Why does AWS use multiple Availability Zones?

AWS uses multiple AZs to improve application availability, fault tolerance, and resilience against infrastructure failures.

### Q5. What happens if one Availability Zone fails?

Applications deployed across multiple AZs can continue operating using healthy resources in the remaining AZs, provided their dependencies and failover mechanisms are configured correctly.

### Q6. What happens if an entire Region fails?

Applications running only in that Region may become unavailable. A properly configured disaster recovery environment in another Region can help recover the application.

### Q7. What is an AWS Partition?

An AWS Partition is a group of AWS Regions that share a common infrastructure and operational boundary.

### Q8. What are the main AWS partitions?

- `aws`
- `aws-cn`
- `aws-us-gov`

AWS also has specialized isolated partitions.

### Q9. Can we create an EC2 instance in two Regions using the same EC2 instance?

No. An EC2 instance belongs to a specific Region. To run the application in another Region, you need to launch another instance there.

### Q10. What is the difference between AZ Name and AZ ID?

AZ names, such as `ap-south-1a`, can map differently between AWS accounts. AZ IDs, such as `aps1-az1`, identify the same physical Availability Zone across accounts.

### Q11. Is S3 a regional service?

Amazon S3 is primarily a regional service. An S3 bucket is created in a selected Region, although some S3 features and control-plane operations have different scopes.

### Q12. Is IAM a regional service?

No. IAM is a global service within an AWS partition.

### Q13. Can we communicate between two Availability Zones?

Yes. AWS provides high-bandwidth, low-latency networking between AZs in the same Region. For example, EC2 instances in different AZs can communicate using private IP addresses when network configuration permits.

### Q14. Does every AWS Region have the same number of Availability Zones?

No. The number of AZs differs between Regions.

### Q15. What is the difference between Multi-AZ and Multi-Region?

- Multi-AZ: Deploying resources across multiple AZs within the same Region.
- Multi-Region: Deploying resources across multiple geographical AWS Regions.

---

# 12. Quick Revision

| Term | Remember |
|---|---|
| AWS Region | Geographical location |
| Availability Zone | Isolated infrastructure location |
| Data Center | Physical infrastructure facility |
| Partition | Group of AWS Regions |
| Multi-AZ | High availability within a Region |
| Multi-Region | Geographical disaster recovery |
| AZ Name | Account-specific mapping |
| AZ ID | Consistent physical AZ identifier |
| ARN | Unique AWS resource identifier |

## Final Summary

Think of AWS infrastructure like this:

- **Partition:** A large boundary containing AWS Regions.
- **Region:** A geographical area, such as Mumbai or Singapore.
- **Availability Zone:** An isolated infrastructure location inside a Region.
- **Data Center:** The physical facility containing servers and networking equipment.

These three concepts form the foundation of AWS global infrastructure and are important when designing highly available, fault-tolerant, and disaster-recovery architectures.

---

**Official AWS Documentation:**

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html)
- [AWS Partitions](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html)
- [AWS ARN Format](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html)
