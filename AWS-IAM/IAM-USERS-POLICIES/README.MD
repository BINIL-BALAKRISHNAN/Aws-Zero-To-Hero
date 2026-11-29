# AWS IAM Users and Policies – Complete Notes with Detailed Practical Labs

## Table of Contents

1. [Introduction to AWS IAM](#1-introduction-to-aws-iam)
2. [What is an IAM User?](#2-what-is-an-iam-user)
3. [IAM User Components](#3-iam-user-components)
4. [Practical Lab 1 – Create an IAM User](#4-practical-lab-1--create-an-iam-user)
5. [What is an IAM Policy?](#5-what-is-an-iam-policy)
6. [IAM Policy Structure in Detail](#6-iam-policy-structure-in-detail)
7. [Types of IAM Policies](#7-types-of-iam-policies)
8. [Practical Lab 2 – AWS Managed Policy](#8-practical-lab-2--aws-managed-policy)
9. [Practical Lab 3 – Customer Managed Policy](#9-practical-lab-3--customer-managed-policy)
10. [Practical Lab 4 – Inline Policy](#10-practical-lab-4--inline-policy)
11. [How Multiple Policies Work](#11-how-multiple-policies-work)
12. [Important S3 Permissions](#12-important-s3-permissions)
13. [Security Best Practices](#13-security-best-practices)
14. [Interview Questions](#14-interview-questions)
15. [Lab Completion Checklist](#15-lab-completion-checklist)

---

# 1. Introduction to AWS IAM

**AWS Identity and Access Management (IAM)** is a service that helps us securely control access to AWS resources.

Using IAM, we can:

- Create users.
- Manage permissions.
- Create and attach policies.
- Control access to AWS services.
- Manage authentication and authorization.

### Real-World Example

Imagine a company has three employees:

| Employee | Job Role | Required Access |
|---|---|---|
| Binil | Developer | S3 access |
| Rahul | Tester | EC2 read-only access |
| Arun | Administrator | Administrative access |

Instead of sharing the root account credentials, we create separate IAM users and provide permissions according to their job responsibilities.

### IAM Architecture

```text
                  AWS Account
                       |
              Identity and Access
                 Management
                       |
          +------------+------------+
          |            |            |
        Users        Groups       Roles
          |            |            |
          +------------+------------+
                       |
                    Policies
                       |
                AWS Permissions
                       |
          +------------+------------+
          |            |            |
          S3           EC2          RDS
```

# 2. What is an IAM User?

An **IAM User** represents an individual identity within an AWS account.

Each IAM user can have its own credentials and permissions.

For example:

```text
AWS Account
    |
    +---- IAM User: binil
    |
    +---- IAM User: rahul
    |
    +---- IAM User: arun
```

### Why Do We Create IAM Users?

Imagine a company has 10 employees.

If everyone uses the root account:

- Everyone shares the same credentials.
- It becomes difficult to identify who performed an action.
- There is no proper separation of permissions.
- It increases security risks.

Instead, we create separate IAM users.

For example:

- Developer gets S3 permissions.
- Tester gets EC2 read-only permissions.
- Administrator gets administrative permissions.

This helps implement the principle of least privilege.

# 3. IAM User Components

| Component | Description |
|---|---|
| Username | Identifies the IAM user |
| Console Password | Used for AWS Management Console login |
| Access Keys | Used for programmatic access |
| Permissions | Define which AWS actions are allowed or denied |
| MFA | Adds an additional authentication factor |

## 3.1 Console Access

Console access allows an IAM user to log in to AWS through a web browser.

Example sign-in URL:

```text
https://ACCOUNT-ID.signin.aws.amazon.com/console
```

The user needs:

- IAM username.
- Console password.
- MFA code, if MFA is enabled.

## 3.2 Programmatic Access

Programmatic access is used by applications, scripts and AWS CLI to communicate with AWS.

Example:

```bash
aws s3 ls
```

Programmatic access can use access keys or temporary credentials.

An access key consists of:

- Access Key ID
- Secret Access Key

**Important:** Access keys are long-term credentials. Prefer temporary credentials through IAM roles or other supported identity mechanisms wherever possible.

## 3.3 Console Access vs Programmatic Access

| Feature | Console Access | Programmatic Access |
|---|---|---|
| Used for | Browser login | CLI, SDK and applications |
| Credentials | Username and password | Access keys or temporary credentials |
| Example | AWS Management Console | AWS CLI |
| MFA | Can be enabled | Depends on the authentication method |

**Remember:** Console access and programmatic access are independent. An IAM user can have either or both.

---

# 4. Practical Lab 1 – Create an IAM User

## Lab Scenario

Imagine you are an AWS administrator in a company.

A new developer named Binil joins the company.

Your task is to:

1. Create an IAM user called `binil`.
2. Enable console access.
3. Set a password.
4. Attach permissions.
5. Enable MFA.
6. Test the login.

## Step 1: Open IAM

1. Log in to the AWS Management Console using an authorized administrator identity.
2. Search for **IAM**.
3. Open the IAM service.
4. Select **Users** from the left navigation.

## Step 2: Create a New User

1. Click **Create user**.
2. Enter the username:

```text
binil
```

3. Select the option to provide console access if you want the user to log in through the browser.
4. Choose the appropriate password setup:
   - Autogenerated password, or
   - Custom password.
5. Select whether the user must create a new password at the next sign-in.

For a training lab, you can use a custom password and require a password reset at first login.

6. Click Next.

## Step 3: Configure Permissions

AWS provides different ways to assign permissions.

You may see options such as:

### Option 1: Add User to Group

Select an existing IAM group.

Example:

```text
Developers
```

The user receives the permissions assigned to that group.

### Option 2: Attach Policies Directly

Attach an existing policy directly to the user.

Example:

```text
AmazonS3ReadOnlyAccess
```

### Option 3: Copy Permissions

Copy permissions from an existing IAM user.

For this first lab, choose **Attach policies directly**.

Search for:

```text
AmazonS3ReadOnlyAccess
```

Select the policy.

Click Next.

## Step 4: Review and Create User

Review the details:

| Field | Value |
|---|---|
| Username | binil |
| Console Access | Enabled |
| Policy | AmazonS3ReadOnlyAccess |

Click **Create user**.

Your IAM user is now created.

## Step 5: Save the Console Sign-In Details

After creating the user, obtain the account sign-in URL and provide the username and initial password securely.

Example:

```text
https://ACCOUNT-ID.signin.aws.amazon.com/console
```

Do not share passwords through public messages or commit them to GitHub.

## Step 6: Log In as the IAM User

1. Open a private or incognito browser window.
2. Open the IAM sign-in URL.
3. Enter the username:

```text
binil
```

4. Enter the password.
5. If required, change the password.
6. Complete MFA if configured.

You should now be logged in as the IAM user.

## Step 7: Test Permissions

Open Amazon S3.

Try the following operations:

| Action | Expected Result |
|---|---|
| View permitted S3 resources | Allowed |
| Download permitted objects | Allowed |
| Upload an object | Denied |
| Delete an object | Denied |

The exact access depends on the attached policy and other applicable authorization controls.

## Step 8: Enable MFA

MFA adds another authentication factor to protect the IAM user.

1. Log in with an authorized identity.
2. Open IAM.
3. Select Users.
4. Open `binil`.
5. Select the Security credentials tab.
6. Find Multi-factor authentication (MFA).
7. Choose Assign MFA device.
8. Follow the instructions to configure an authenticator application or another supported MFA device.

The user will need the additional authentication factor during sign-in when required.

### Lab Result

You have successfully:

- Created an IAM user.
- Enabled console access.
- Configured a password.
- Attached an AWS managed policy.
- Logged in as the IAM user.
- Tested permissions.
- Configured MFA.

---

# 5. What is an IAM Policy?

An **IAM Policy** is a JSON document that defines permissions.

It determines:

- Which actions are allowed.
- Which actions are denied.
- Which AWS resources can be accessed.
- Under which conditions access is permitted.

### Real-World Example

Imagine a company has an S3 bucket called:

```text
my-company-data
```

The company wants a developer to:

- View files.
- Download files.
- Not upload files.
- Not delete files.

We can create an IAM policy to control these permissions.

### How Does an IAM Policy Work?

```text
             IAM User: binil
                    |
               IAM Policy
                    |
          +---------+---------+
          |         |         |
        Effect    Action   Resource
          |         |         |
        Allow    GetObject  S3 Bucket
                    |
              Read Objects
```

The policy determines what the user is authorized to do, subject to other AWS authorization controls.

# 6. IAM Policy Structure in Detail

An IAM policy is written in JSON format.

### Basic Policy Example

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-company-data/*"
    }
  ]
}
```

Let's understand every element.

## 6.1 Version

```json
"Version": "2012-10-17"
```

Specifies the IAM policy language version.

`2012-10-17` is the current policy language version commonly used in IAM policies.

It is not the date when the policy was created.

## 6.2 Statement

```json
"Statement": [
  {
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-company-data/*"
  }
]
```

The Statement element contains one or more permission rules.

We can define multiple statements in one policy.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-company-data/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-company-data/*"
    }
  ]
}
```

Here, two different permissions are defined.

## 6.3 Effect

Effect specifies whether an action is allowed or denied.

### Allow

```json
"Effect": "Allow"
```

Grants the specified permission, subject to other applicable restrictions.

### Deny

```json
"Effect": "Deny"
```

Explicitly blocks the specified permission.

**Important rule:**

```text
Explicit Deny overrides Allow.
```

## 6.4 Action

Action defines which AWS API operations the policy permits or denies.

Examples:

| Action | Meaning |
|---|---|
| s3:GetObject | Read or download an object |
| s3:PutObject | Upload an object |
| s3:DeleteObject | Delete an object |
| s3:ListBucket | List objects in a bucket |
| ec2:DescribeInstances | View EC2 instance information |
| ec2:StartInstances | Start EC2 instances |
| ec2:StopInstances | Stop EC2 instances |

Example:

```json
"Action": [
  "s3:GetObject",
  "s3:PutObject"
]
```

This allows both reading and uploading objects, subject to the policy's other elements and applicable controls.

We can also use wildcards.

Example:

```json
"Action": "s3:*"
```

This matches all S3 actions. Use it carefully because it can grant broad access.

## 6.5 Resource

Resource defines which AWS resources the policy applies to.

Example:

```json
"Resource": "arn:aws:s3:::my-company-data/*"
```

This identifies objects inside the `my-company-data` bucket.

### What is an ARN?

ARN stands for **Amazon Resource Name**.

It uniquely identifies an AWS resource.

General format:

```text
arn:partition:service:region:account-id:resource
```

Example S3 bucket ARN:

```text
arn:aws:s3:::my-company-data
```

Example S3 object ARN:

```text
arn:aws:s3:::my-company-data/*
```

### Bucket ARN vs Object ARN

| ARN | Purpose |
|---|---|
| arn:aws:s3:::my-company-data | Identifies the bucket |
| arn:aws:s3:::my-company-data/* | Identifies objects inside the bucket |

Why do we use different ARNs?

Because bucket-level operations and object-level operations apply to different resource types.

For example:

- `s3:ListBucket` uses the bucket ARN.
- `s3:GetObject` uses the object ARN.

## 6.6 Condition

Condition is optional.

It adds extra requirements that must be satisfied for a policy statement to apply.

For example, we can restrict access to a specific IP address.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-company-data/*",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "203.0.113.10/32"
        }
      }
    }
  ]
}
```

This statement allows object reads only when the request originates from the specified IP address.

Replace the example IP with an appropriate trusted public IP before using it in a real environment.

### Summary of Policy Elements

| Element | Purpose |
|---|---|
| Version | Policy language version |
| Statement | Contains permission rules |
| Effect | Allow or Deny |
| Action | AWS operations |
| Resource | AWS resources |
| Condition | Additional access requirements |

### Important Additional Element: Principal

`Principal` identifies who can access a resource in policies that support it, such as resource-based policies and role trust policies.

For example, an S3 bucket policy can specify an IAM user, role or AWS account as a principal.

A normal identity-based IAM policy attached to a user does not use the `Principal` element.

---

# 7. Types of IAM Policies

There are three commonly used policy types:

1. AWS Managed Policy
2. Customer Managed Policy
3. Inline Policy

## 7.1 AWS Managed Policy

An **AWS Managed Policy** is a policy created and maintained by AWS.

We can directly attach it to IAM users, groups or roles.

We do not need to write the JSON policy ourselves.

### Examples

| AWS Managed Policy | Purpose |
|---|---|
| AmazonS3ReadOnlyAccess | Read-only access to S3 |
| AmazonS3FullAccess | Broad S3 access |
| AmazonEC2ReadOnlyAccess | Read-only EC2 access |
| AmazonEC2FullAccess | Broad EC2 access |
| AdministratorAccess | Broad administrative access |

AWS manages and may update these policies over time.

### Advantages

- Ready-made policies.
- Easy to attach.
- No need to write JSON.
- Useful for common access requirements.

### Disadvantages

- Cannot directly modify the policy document.
- Policy permissions may be broader than the specific requirement.
- AWS can update the policy.

## 7.2 Customer Managed Policy

A **Customer Managed Policy** is a standalone policy created and maintained by the customer.

We write our own JSON policy based on our requirements.

### Advantages

- Complete control over the policy document.
- Can be reused across users, groups and roles.
- Supports least-privilege permissions.
- Can be modified independently of the IAM identity.

### Disadvantages

- Requires knowledge of IAM policy JSON.
- Requires regular review and maintenance.

## 7.3 Inline Policy

An **Inline Policy** is a policy embedded directly into a particular IAM user, group or role.

### Advantages

- Useful for permissions specific to one identity.
- Policy is managed together with its associated identity.

### Disadvantages

- Not a standalone reusable policy.
- Cannot be attached to multiple identities as a shared policy.
- Deleted when its associated identity is deleted.

---

# 8. Practical Lab 2 – AWS Managed Policy

## Lab Scenario

Create an IAM user called `binil` and provide read-only access to Amazon S3.

### Step 1: Open IAM

1. Open AWS Management Console.
2. Search for IAM.
3. Select Users.
4. Open the user `binil`.

### Step 2: Add Permissions

1. Open the Permissions tab.
2. Click Add permissions.
3. Select Attach policies directly.
4. Search for:

```text
AmazonS3ReadOnlyAccess
```

5. Select the policy.
6. Click Add permissions.

### Step 3: Verify the Policy

Open:

**IAM → Users → binil → Permissions**

You should see:

```text
AmazonS3ReadOnlyAccess
```

### Step 4: Test Permissions

Log in as `binil`.

Open Amazon S3 and test:

| Action | Expected Result |
|---|---|
| View permitted S3 resources | Allowed |
| Download permitted objects | Allowed |
| Upload an object | Denied |
| Delete an object | Denied |

**Important:** This AWS-managed policy is not automatically restricted to one particular bucket. Its exact permissions are determined by the policy document maintained by AWS.

---

# 9. Practical Lab 3 – Customer Managed Policy

## Lab Scenario

The company has an S3 bucket:

```text
my-company-data
```

Developers should be able to list and download objects from this bucket, but they should not upload or delete anything.

### Step 1: Open IAM Policies

1. Open IAM.
2. Select Policies.
3. Click Create policy.
4. Select the JSON tab.

### Step 2: Write the JSON Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::my-company-data"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::my-company-data/*"
    }
  ]
}
```

### Step 3: Understand the Policy

| Permission | Purpose |
|---|---|
| s3:ListBucket | List objects in the specified bucket |
| s3:GetObject | Read or download objects |
| Bucket ARN | Identifies the bucket |
| Object ARN | Identifies objects inside the bucket |

### Step 4: Name the Policy

Click Next.

Enter the policy name:

```text
BinilS3ReadOnlyCustom
```

Click Create policy.

### Step 5: Attach the Policy to the IAM User

1. Open IAM.
2. Select Users.
3. Open `binil`.
4. Select Permissions.
5. Click Add permissions.
6. Select Attach policies directly.
7. Search for:

```text
BinilS3ReadOnlyCustom
```

8. Select and attach the policy.

### Step 6: Test the Permissions

| Action | Expected Result |
|---|---|
| List objects in my-company-data | Allowed |
| Download an object | Allowed |
| Upload an object | Denied |
| Delete an object | Denied |
| Access another bucket | Not allowed by this policy |

**Important:** If `binil` still has `AmazonS3ReadOnlyAccess`, detach it before testing the bucket-specific restrictions. Otherwise, the broader policy may still grant access to other S3 resources.

The custom policy does not include `s3:ListAllMyBuckets`. The user might not see all buckets in the S3 console. Test the target bucket directly or grant the listing permission separately if needed.

---

# 10. Practical Lab 4 – Inline Policy

## Lab Scenario

The company wants to give the user `binil` permission to read objects from one S3 bucket.

Instead of creating a standalone policy, we will embed the policy directly into the IAM user.

### Step 1: Open the IAM User

1. Open IAM.
2. Select Users.
3. Open `binil`.
4. Select Permissions.

### Step 2: Create an Inline Policy

1. Click Add permissions.
2. Select Create inline policy.
3. Select the JSON tab.

### Step 3: Paste the JSON Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::my-company-data"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::my-company-data/*"
    }
  ]
}
```

### Step 4: Name the Inline Policy

Enter:

```text
BinilInlineS3Policy
```

Click Create policy.

### Step 5: Verify the Policy

Open:

**IAM → Users → binil → Permissions**

You should see the inline policy under the inline policies section.

### Step 6: Test the Permissions

| Action | Expected Result |
|---|---|
| List objects in my-company-data | Allowed |
| Download an object | Allowed |
| Upload an object | Denied |
| Delete an object | Denied |

---

# 11. Difference Between AWS Managed, Customer Managed and Inline Policies

| Feature | AWS Managed | Customer Managed | Inline |
|---|---|---|---|
| Created by | AWS | Customer | Customer |
| Maintained by | AWS | Customer | Customer |
| Standalone policy | Yes | Yes | No |
| Reusable | Yes | Yes | No |
| JSON customization | No direct modification | Yes | Yes |
| Attached to | Users, groups, roles | Users, groups, roles | One user, group or role |
| Deleted with identity | No | No | Yes |

### Simple Real-World Comparison

**AWS Managed Policy**

AWS provides a ready-made permission document. We select and attach it.

**Customer Managed Policy**

We create our own reusable permission document and attach it wherever required.

**Inline Policy**

We create a permission document directly inside one particular IAM user, group or role.

---

# 12. How Multiple Policies Work

Suppose an IAM user has two policies.

**Policy 1:**

Allows S3 read access.

**Policy 2:**

Allows S3 upload access.

The user can receive both permissions.

```text
             IAM User: binil
                    |
             +------+------+
             |             |
          Policy 1      Policy 2
             |             |
         S3 Read        S3 Upload
             |             |
             +------+------+
                    |
             Applicable Allows
```

### Important Rule: Explicit Deny Overrides Allow

Suppose:

- Policy 1 allows `s3:GetObject`.
- Policy 2 explicitly denies `s3:GetObject`.

The final result is:

```text
Explicit Deny > Allow
```

The user cannot perform that action.

**Note:** Effective permissions can also be affected by permissions boundaries, SCPs, resource policies, session policies and other applicable authorization controls.

---

# 13. Important S3 Permissions

| Permission | Purpose |
|---|---|
| s3:ListAllMyBuckets | List bucket names in the account |
| s3:ListBucket | List objects in a specific bucket |
| s3:GetObject | Read or download objects |
| s3:PutObject | Upload objects |
| s3:DeleteObject | Delete objects |
| s3:GetBucketLocation | Get bucket region |

### Difference Between ListBucket and ListAllMyBuckets

**s3:ListAllMyBuckets**

Allows listing bucket names in the account.

**s3:ListBucket**

Allows listing objects inside a particular bucket.

These permissions are different and use different resource scopes.

---

# 14. IAM User vs IAM Policy

| Feature | IAM User | IAM Policy |
|---|---|---|
| Purpose | Represents an identity | Defines permissions |
| Contains credentials | Can have credentials | No credentials |
| Can log in | Can have console access | Cannot log in |
| Format | IAM identity | JSON document |
| Controls | Who is accessing AWS | What actions are allowed or denied |

---

# 15. Security Best Practices

1. Follow the principle of least privilege.
2. Avoid giving AdministratorAccess to regular users.
3. Enable MFA for users with console access.
4. Avoid sharing IAM user credentials.
5. Prefer IAM roles and temporary credentials over long-term access keys.
6. Review IAM permissions regularly.
7. Use customer managed policies when reusable custom permissions are required.
8. Use inline policies only when permissions should be embedded into one identity.
9. Never store AWS access keys in GitHub repositories.
10. Do not use root account credentials for daily activities.

---

# 16. Interview Questions

### 1. What is an IAM User?

An IAM User is an identity in AWS that can have credentials and permissions to access AWS resources.

### 2. What is an IAM Policy?

An IAM Policy is a JSON document that defines which actions are allowed or denied on AWS resources.

### 3. What is an AWS Managed Policy?

An AWS Managed Policy is created and maintained by AWS. Customers can attach it but cannot directly modify its policy document.

### 4. What is a Customer Managed Policy?

A Customer Managed Policy is created and maintained by the customer. It is a standalone reusable policy.

### 5. What is an Inline Policy?

An Inline Policy is embedded directly into a particular IAM user, group or role.

### 6. What is the difference between Customer Managed and Inline Policy?

A Customer Managed Policy is standalone and reusable, whereas an Inline Policy is embedded into one IAM identity.

### 7. Can we attach one Customer Managed Policy to multiple users?

Yes. A Customer Managed Policy can be attached to multiple users, groups and roles.

### 8. What happens if we delete an IAM user that has an inline policy?

The inline policy is deleted along with the associated user.

### 9. What happens if one policy allows an action and another explicitly denies it?

The explicit Deny overrides the Allow.

### 10. What is the purpose of the Resource element?

It specifies which AWS resources a policy statement applies to.

### 11. What is the purpose of the Condition element?

It adds extra requirements that must be satisfied for a policy statement to apply.

### 12. What is the difference between Authentication and Authorization?

**Authentication:** Verifies who you are.

**Authorization:** Determines what you are allowed to do.

### 13. What is the difference between s3:ListBucket and s3:ListAllMyBuckets?

`ListBucket` lists objects inside a specific bucket. `ListAllMyBuckets` lists bucket names in the account.

### 14. Why do we use least privilege?

To give users only the permissions required to perform their jobs and reduce unnecessary access.

---

# 17. Lab Completion Checklist

## IAM User Creation

- [ ] Opened the IAM service.
- [ ] Created IAM user `binil`.
- [ ] Configured console access.
- [ ] Configured the initial password.
- [ ] Reviewed user permissions.
- [ ] Logged in as the IAM user.
- [ ] Enabled MFA.

## AWS Managed Policy

- [ ] Attached `AmazonS3ReadOnlyAccess`.
- [ ] Tested read-only S3 access.
- [ ] Verified upload and delete restrictions.

## Customer Managed Policy

- [ ] Created `BinilS3ReadOnlyCustom`.
- [ ] Wrote a custom JSON policy.
- [ ] Attached it to `binil`.
- [ ] Tested bucket-specific permissions.

## Inline Policy

- [ ] Created an inline policy.
- [ ] Attached it directly to `binil`.
- [ ] Verified the inline policy under Permissions.
- [ ] Tested the permissions.

## Policy Understanding

- [ ] Understood Version and Statement.
- [ ] Understood Effect, Action and Resource.
- [ ] Understood Condition.
- [ ] Understood bucket ARN vs object ARN.
- [ ] Understood Allow and Deny.
- [ ] Understood how multiple policies affect permissions.

---

# 18. Quick Revision

| Topic | Key Point |
|---|---|
| IAM | AWS access management service |
| IAM User | Individual AWS identity |
| IAM Policy | JSON permission document |
| AWS Managed Policy | Created and maintained by AWS |
| Customer Managed Policy | Created and maintained by customer |
| Inline Policy | Embedded into one IAM identity |
| Allow | Grants permission, subject to other controls |
| Deny | Explicitly blocks permission |
| Resource | AWS resource targeted by a policy |
| Condition | Additional access requirements |
| Least Privilege | Give only required permissions |
| Authentication | Verifies identity |
| Authorization | Determines access |

---

## Next Topic: IAM Groups

Learn how to create groups such as Developers and Testers, attach policies to groups, and manage permissions for multiple IAM users centrally.
