# AWS IAM Roles – Complete Notes with Real-World Examples and Practical Labs

## Table of Contents

1. [Introduction to IAM Roles](#1-introduction-to-iam-roles)
2. [What Is an IAM Role?](#2-what-is-an-iam-role)
3. [Why Do We Use IAM Roles?](#3-why-do-we-use-iam-roles)
4. [Components of an IAM Role](#4-components-of-an-iam-role)
5. [How IAM Roles Work](#5-how-iam-roles-work)
6. [Types of IAM Roles](#6-types-of-iam-roles)
7. [Same-Account IAM Role](#7-same-account-iam-role)
8. [Same-Account Role Practical Lab](#8-same-account-role-practical-lab)
9. [Cross-Account IAM Role](#9-cross-account-iam-role)
10. [Cross-Account Role Practical Lab](#10-cross-account-role-practical-lab)
11. [EC2 IAM Role](#11-ec2-iam-role)
12. [IAM User vs IAM Role](#12-iam-user-vs-iam-role)
13. [AWS STS](#13-aws-sts)
14. [External ID](#14-external-id)
15. [Security Best Practices](#15-security-best-practices)
16. [Interview Questions](#16-interview-questions)
17. [Quick Revision](#17-quick-revision)

---

# 1. Introduction to IAM Roles

AWS Identity and Access Management (IAM) helps us control access to AWS resources.

IAM provides:

- IAM Users
- IAM Groups
- IAM Roles
- IAM Policies

We have already learned that:

- IAM Users represent individual identities.
- IAM Groups organize IAM users.
- IAM Policies define permissions.
- IAM Roles provide temporary permissions to trusted identities.

# 2. What Is an IAM Role?

An **IAM Role** is an IAM identity that provides temporary permissions to a trusted user, AWS service, or external identity.

Unlike an IAM user, an IAM role does not have its own permanent console password or long-term access keys.

When an identity assumes a role, AWS STS provides temporary security credentials.

## Simple Real-World Example

Imagine you work as a developer in a company.

Your company has an AWS account containing EC2 and S3 services.

You need to download files from an S3 bucket.

Instead of permanently attaching S3 permissions to your IAM user, the administrator creates an IAM Role.

You temporarily assume that role and receive the required permissions.

```text
             Binil
               |
               | Assumes Role
               |
               v
        DeveloperS3Role
               |
               | S3 Read Permissions
               |
               v
          Amazon S3
```

**Important:** Binil does not become a new IAM user. He temporarily uses the permissions of the assumed role.

# 3. Why Do We Use IAM Roles?

## Example: EC2 Needs to Access S3

Imagine you launch an EC2 instance.

Your Python application is running on the instance and needs to download files from an S3 bucket.

```text
       EC2 Instance
             |
             v
      Python Application
             |
             v
        Needs S3 Access
             |
             v
          S3 Bucket
```

How can EC2 access S3?

### Method 1: Without an IAM Role

1. Create an IAM user.
2. Generate access keys.
3. Store the keys on the EC2 instance.
4. Configure the application to use those keys.
5. Rotate the keys when necessary.

Problems:

- Access keys may be exposed.
- Credentials need to be protected.
- Key rotation requires additional work.
- Long-term credentials on servers increase security risks.

### Method 2: With an IAM Role

1. Create an IAM Role.
2. Give the role S3 permissions.
3. Allow EC2 to assume the role.
4. Attach the role to the EC2 instance.
5. EC2 obtains temporary credentials automatically.

```text
          EC2 Instance
                |
                v
             IAM Role
                |
                v
           AWS STS
                |
                v
       Temporary Credentials
                |
                v
            Amazon S3
```

**Main advantage:** We do not need to store permanent AWS access keys on the EC2 instance.

# 4. Components of an IAM Role

An IAM Role has two important policy concepts:

1. Trust Policy
2. Permission Policy

## 4.1 Trust Policy

A trust policy defines:

**Who is allowed to assume the role?**

For example, suppose you create an IAM Role for EC2.

You want EC2 to assume the role.

An example trust policy is:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

This means:

"Allow the EC2 service to assume this IAM Role."

## 4.2 Permission Policy

A permission policy defines:

**What can the role do after it is assumed?**

Example: Allow reading objects from an S3 bucket named `company-data`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::company-data"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-data/*"
    }
  ]
}
```

This allows the role to list the bucket and read its objects.

## Difference Between Trust Policy and Permission Policy

| Trust Policy | Permission Policy |
|---|---|
| Defines who can assume the role | Defines what the role can access |
| Controls role assumption | Controls actions after assumption |
| Uses Principal | Uses Action and Resource |
| Example: Trust EC2 | Example: Allow S3 read |

### Easy Way to Remember

Imagine a company office:

- Trust Policy = Who is allowed to enter the office?
- Permission Policy = What is that person allowed to do inside the office?

A security guard allows Binil to enter the office, but Binil can access only the development department.

This is similar to IAM Role trust and permissions.

# 5. How IAM Roles Work

```text
1. Create IAM Role
        |
        v
2. Configure Trust Policy
        |
        v
3. Attach Permission Policy
        |
        v
4. Trusted Identity Assumes Role
        |
        v
5. AWS STS Validates the Request
        |
        v
6. Temporary Credentials Are Issued
        |
        v
7. Identity Uses Role Permissions
```

Example:

1. Binil requests to assume `DeveloperS3Role`.
2. AWS checks whether the role trusts Binil.
3. AWS checks whether Binil has permission to call `sts:AssumeRole`.
4. AWS STS issues temporary credentials if the request is authorized.
5. Binil uses those credentials to access the permitted S3 resources.

# 6. Types of IAM Roles

In this tutorial, we focus on:

1. Same-Account IAM Role
2. Cross-Account IAM Role
3. AWS Service Role (EC2 example)

| Type | Meaning |
|---|---|
| Same-Account Role | User and role belong to the same AWS account |
| Cross-Account Role | User and role belong to different AWS accounts |
| Service Role | An AWS service assumes a role to perform permitted operations |

# 7. Same-Account IAM Role

## What Is a Same-Account Role?

A same-account role is an IAM Role assumed by an identity belonging to the same AWS account.

## Real-World Example

Imagine a company has one AWS account.

```text
AWS Account ID: 111111111111
```

Inside this account:

- IAM User: `binil`
- IAM Role: `DeveloperS3Role`
- S3 Bucket: `company-data`

Binil needs to download files from the S3 bucket.

Instead of attaching S3 permissions directly to Binil, the administrator creates a role.

Binil assumes the role and receives temporary S3 read permissions.

### Architecture

```text
                AWS ACCOUNT A
               111111111111
                      |
              +-------+-------+
              |               |
           IAM User        IAM Role
            binil       DeveloperS3Role
              |               |
              |               |
              +-- AssumeRole -+
                              |
                        Trust Policy
                              |
                       Permission Policy
                              |
                         S3 Read Access
                              |
                              v
                         company-data
```

## Why Do We Use a Same-Account Role?

Imagine Binil is a developer.

Normally, his IAM user has basic permissions.

When he needs to access a particular S3 bucket, he assumes a role that grants read-only access.

This is useful when different tasks require different permissions.

# 8. Same-Account Role Practical Lab

## Lab Scenario

We are going to create:

| Resource | Name |
|---|---|
| AWS Account | Account A |
| IAM User | binil |
| IAM Role | DeveloperS3Role |
| S3 Bucket | company-data |

Goal:

Allow Binil to assume `DeveloperS3Role` and read files from the S3 bucket.

## Step 1: Create the IAM Role

Open:

```text
AWS Console
    |
    v
IAM
    |
    v
Roles
    |
    v
Create role
```

Choose:

```text
Trusted entity type: AWS account
```

Select the option to trust your own AWS account, usually shown as **This account**.

AWS automatically generates the trust policy for your account.

You do not need to manually write the trust policy JSON when using this console option.

### What Trust Policy Does AWS Generate?

For example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

Replace the example account ID with your actual account ID.

### Understand This JSON

```json
"Principal": {
  "AWS": "arn:aws:iam::111111111111:root"
}
```

This trusts the AWS account.

The `root` in this ARN represents the account principal. It does not mean that only the root user can assume the role.

The account can delegate role assumption to its IAM identities through their identity policies.

**Important:** AWS generates the trust policy, but this does not automatically allow every IAM user to assume the role.

## Step 2: Name the Role

Enter:

```text
Role name: DeveloperS3Role
```

Continue through the creation process.

## Step 3: Attach the Permission Policy

During role creation, you can attach a permission policy.

Alternatively:

```text
IAM
  |
  v
Roles
  |
  v
DeveloperS3Role
  |
  v
Add permissions
  |
  v
Create inline policy
```

Select JSON and enter:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::company-data"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::company-data/*"
    }
  ]
}
```

Policy name:

```text
DeveloperS3ReadOnly
```

This policy allows the role to read files from the specified bucket.

## Step 4: Allow Binil to Assume the Role

Now open:

```text
IAM
  |
  v
Users
  |
  v
binil
  |
  v
Permissions
  |
  v
Add permissions
  |
  v
Create inline policy
```

Select JSON and enter:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::111111111111:role/DeveloperS3Role"
    }
  ]
}
```

Replace the account ID with your actual account ID.

Policy name:

```text
AllowAssumeDeveloperS3Role
```

This allows Binil to request the role.

### Important: Two Things Are Required

1. The role's trust policy must trust the account or identity.
2. Binil must have permission to call `sts:AssumeRole` on that role.

Other applicable restrictions, such as explicit Deny policies, permission boundaries and SCPs, can still prevent access.

## Step 5: Assume the Role Using AWS CLI

Authenticate your AWS CLI as Binil.

Run:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::111111111111:role/DeveloperS3Role \
  --role-session-name BinilSession
```

AWS STS returns temporary credentials if the request succeeds.

Example response structure:

```json
{
  "Credentials": {
    "AccessKeyId": "ASIAEXAMPLE",
    "SecretAccessKey": "TEMPORARY_SECRET",
    "SessionToken": "TEMPORARY_SESSION_TOKEN",
    "Expiration": "2026-11-29T18:30:00Z"
  },
  "AssumedRoleUser": {
    "AssumedRoleId": "EXAMPLE:BinilSession",
    "Arn": "arn:aws:sts::111111111111:assumed-role/DeveloperS3Role/BinilSession"
  }
}
```

These values are examples, not usable credentials.

## Step 6: Configure Temporary Credentials

The `assume-role` command returns credentials. It does not automatically switch the existing AWS CLI session.

You must configure the returned temporary credentials before testing as the role.

For example, set environment variables in Linux:

```bash
export AWS_ACCESS_KEY_ID="TEMPORARY_ACCESS_KEY"
export AWS_SECRET_ACCESS_KEY="TEMPORARY_SECRET_KEY"
export AWS_SESSION_TOKEN="TEMPORARY_SESSION_TOKEN"
```

Windows PowerShell:

```powershell
$env:AWS_ACCESS_KEY_ID="TEMPORARY_ACCESS_KEY"
$env:AWS_SECRET_ACCESS_KEY="TEMPORARY_SECRET_KEY"
$env:AWS_SESSION_TOKEN="TEMPORARY_SESSION_TOKEN"
```

Use the actual values returned by STS. Do not commit them to GitHub or store them in a public file.

## Step 7: Verify the Assumed Role

Run:

```bash
aws sts get-caller-identity
```

Expected ARN format:

```text
arn:aws:sts::111111111111:assumed-role/DeveloperS3Role/BinilSession
```

This confirms that the CLI is operating with the assumed role credentials.

## Step 8: Test S3 Access

Run:

```bash
aws s3 ls s3://company-data/
```

Expected: permitted bucket contents are listed.

Try uploading:

```bash
echo "Testing IAM Role" > test.txt

aws s3 cp test.txt s3://company-data/
```

Expected: Access Denied because the role does not have `s3:PutObject`.

### Same-Account Lab Result

Binil successfully assumed a role in the same AWS account and received temporary S3 read-only permissions.

# 9. Cross-Account IAM Role

## What Is a Cross-Account Role?

A cross-account role allows an identity from one AWS account to assume a role in another AWS account.

## Real-World Example

Imagine a company has two AWS accounts.

### Account A – Development Account

```text
Account ID: 111111111111

IAM User: binil
```

### Account B – Production Account

```text
Account ID: 222222222222

IAM Role: CrossAccountS3Role

S3 Bucket: account-b-company-data
```

Binil works in Account A but needs to read files from Account B.

Instead of creating another IAM user in Account B, the administrator creates a role in Account B.

Binil assumes that role from Account A and accesses the S3 bucket using temporary credentials.

### Architecture

```text
              ACCOUNT A
            111111111111
                   |
               IAM User
                 binil
                   |
                   | AssumeRole
                   |
                   v
                AWS STS
                   |
                   v
              ACCOUNT B
            222222222222
                   |
           CrossAccountS3Role
                   |
            Permission Policy
                   |
              S3 Read Access
                   |
                   v
        account-b-company-data
```

## Why Do We Use Cross-Account Roles?

Imagine an organization has:

| Account | Purpose |
|---|---|
| Account A | Development |
| Account B | Production |

The developer works in Account A.

Sometimes, the developer needs to read logs or files from Account B.

We do not want to create permanent IAM users in every AWS account.

Instead, Account B creates a role and trusts Account A.

This allows approved identities from Account A to access selected resources.

# 10. Cross-Account Role Practical Lab

## Lab Scenario

| Detail | Account A | Account B |
|---|---|---|
| Account ID | `111111111111` | `222222222222` |
| Identity | IAM user `binil` | IAM role |
| Role name | — | CrossAccountS3Role |
| Purpose | Request access | Provide access |

Goal:

Allow Binil in Account A to read files from an S3 bucket in Account B.

## Step 1: Log in to Account B

Open:

```text
IAM
  |
  v
Roles
  |
  v
Create role
```

Choose:

```text
Trusted entity type: AWS account
```

Select the option to trust **Another AWS account**.

Enter Account A's account ID:

```text
111111111111
```

AWS automatically generates the trust policy using the account ID you entered.

You do not need to manually write the trust policy JSON when using this console option.

### What Trust Policy Does AWS Generate?

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111111111111:root"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

This means:

"Trust Account A to delegate access to identities that are allowed to assume this role."

**Important:** The role is being created in Account B, but the trusted account is Account A.

## Step 2: Name the Role

Enter:

```text
CrossAccountS3Role
```

Continue through the creation process.

## Step 3: Attach Permission Policy in Account B

Attach the following policy to `CrossAccountS3Role`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::account-b-company-data"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::account-b-company-data/*"
    }
  ]
}
```

This allows the role to list and read objects from the specified S3 bucket.

## Step 4: Log in to Account A

Now open:

```text
IAM
  |
  v
Users
  |
  v
binil
  |
  v
Permissions
  |
  v
Add permissions
  |
  v
Create inline policy
```

Select JSON and enter:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::222222222222:role/CrossAccountS3Role"
    }
  ]
}
```

Policy name:

```text
AllowCrossAccountAssumeRole
```

This allows Binil to request the role in Account B.

## Step 5: Assume the Role

Authenticate the AWS CLI as Binil in Account A.

Run:

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::222222222222:role/CrossAccountS3Role \
  --role-session-name BinilCrossAccountSession
```

If the configuration is correct, AWS STS returns temporary credentials for the role in Account B.

## Step 6: Configure Temporary Credentials

Use the returned credentials through a secure AWS CLI profile or temporary environment variables.

Linux:

```bash
export AWS_ACCESS_KEY_ID="TEMPORARY_ACCESS_KEY"
export AWS_SECRET_ACCESS_KEY="TEMPORARY_SECRET_KEY"
export AWS_SESSION_TOKEN="TEMPORARY_SESSION_TOKEN"
```

Windows PowerShell:

```powershell
$env:AWS_ACCESS_KEY_ID="TEMPORARY_ACCESS_KEY"
$env:AWS_SECRET_ACCESS_KEY="TEMPORARY_SECRET_KEY"
$env:AWS_SESSION_TOKEN="TEMPORARY_SESSION_TOKEN"
```

## Step 7: Verify Account B Identity

Run:

```bash
aws sts get-caller-identity
```

Expected ARN format:

```text
arn:aws:sts::222222222222:assumed-role/CrossAccountS3Role/BinilCrossAccountSession
```

Notice the account ID is now `222222222222`.

This means the CLI is operating with the role assumed in Account B.

## Step 8: Test S3 Access

Run:

```bash
aws s3 ls s3://account-b-company-data/
```

Expected: permitted bucket contents are listed.

Try uploading:

```bash
echo "Cross Account Test" > test.txt

aws s3 cp test.txt s3://account-b-company-data/
```

Expected: Access Denied because the role does not have `s3:PutObject`.

### Cross-Account Lab Result

Binil successfully accessed an S3 bucket in Account B without creating a permanent IAM user in Account B.

# 11. EC2 IAM Role

This is one of the most common uses of IAM Roles in real-world AWS projects.

## Scenario

You deploy a Python application on an EC2 instance.

Your application needs to upload files to an S3 bucket.

You do not want to store AWS access keys inside your Python application.

Instead, attach an IAM Role to the EC2 instance.

### Architecture

```text
          EC2 Instance
                |
                v
        Python Application
                |
                v
          Needs S3 Access
                |
                v
             IAM Role
                |
                v
       Temporary Credentials
                |
                v
             Amazon S3
```

## Step 1: Create an IAM Role for EC2

Open:

```text
IAM
  |
  v
Roles
  |
  v
Create role
```

Choose:

```text
Trusted entity type: AWS service
Use case: EC2
```

AWS automatically generates the EC2 trust policy.

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Step 2: Attach S3 Permission Policy

For uploading objects to a specific bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-company-data/*"
    }
  ]
}
```

Role name:

```text
EC2S3UploadRole
```

Create the role.

## Step 3: Attach the Role to EC2

1. Open EC2.
2. Select Instances.
3. Select your EC2 instance.
4. Choose Actions.
5. Select Security.
6. Choose Modify IAM role.
7. Select `EC2S3UploadRole`.
8. Click Update IAM role.

EC2 makes the role available through an instance profile.

## Step 4: Verify the Role on EC2

Connect to EC2 and run:

```bash
aws sts get-caller-identity
```

You should see an assumed-role identity.

## Step 5: Test S3 Upload

Create a file:

```bash
echo "Hello from EC2" > test.txt
```

Upload it:

```bash
aws s3 cp test.txt s3://my-company-data/
```

The upload should succeed if the role and bucket configuration permit it.

**Important:** Do not configure long-term IAM user access keys on EC2 for this lab.

# 12. IAM User vs IAM Role

| Feature | IAM User | IAM Role |
|---|---|---|
| Identity | Individual IAM identity | Assumable IAM identity |
| Password | Can have console password | No normal IAM user password |
| Credentials | Can have long-term credentials | Uses temporary credentials when assumed |
| Access Keys | Can have long-term access keys | Temporary credentials issued through STS |
| Permissions | Directly attached or inherited | Attached to role |
| Used by | People and applications | Users, AWS services and external identities |
| Main Purpose | Represent an IAM identity | Provide temporary permissions |

# 13. AWS STS – Security Token Service

**STS stands for Security Token Service.**

AWS STS provides temporary security credentials.

When a user assumes a role, STS can return:

| Credential | Description |
|---|---|
| Access Key ID | Identifies the temporary access key |
| Secret Access Key | Used to sign requests |
| Session Token | Required with temporary credentials |
| Expiration | Time when credentials expire |

### Easy Example

Imagine Binil receives a temporary office entry card.

The card works only for a limited time.

After it expires, he needs a new card.

Similarly, STS credentials expire after their configured session duration.

### Common STS Operations

| Operation | Purpose |
|---|---|
| AssumeRole | Assume an IAM Role |
| GetCallerIdentity | Identify the current caller |
| AssumeRoleWithSAML | Assume a role using SAML federation |
| AssumeRoleWithWebIdentity | Assume a role using a web identity provider |

# 14. What Is an External ID?

External ID is an additional value used in certain cross-account role scenarios, especially when a third-party service assumes roles in customer accounts.

### Example

Imagine a company called ABC provides monitoring services to multiple customers.

ABC needs access to AWS resources in different customer accounts.

A customer creates an IAM Role that trusts ABC's AWS account.

The customer also configures an External ID condition.

Example trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::333333333333:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "abc-customer-12345"
        }
      }
    }
  ]
}
```

The third-party service must provide the matching External ID when assuming the role.

This helps protect against the confused deputy problem.

**Remember:** External ID is not a password. It is an additional trust-policy condition.

# 15. Same-Account vs Cross-Account Roles

| Feature | Same-Account Role | Cross-Account Role |
|---|---|---|
| AWS Accounts | One | Two or more |
| User Location | Same account as role | Different account from role |
| Trust Policy | Trusts the same account or identity | Trusts another account or identity |
| AssumeRole Permission | Required | Required |
| Permission Policy | Attached to role | Attached to role |
| Credentials | Temporary | Temporary |
| Main Use | Different permissions within one account | Sharing access across AWS accounts |

### Easy Way to Remember

Same Account:

```text
Account A
    |
    +---- IAM User
    |
    +---- IAM Role
```

Cross Account:

```text
Account A                 Account B
    |                         |
 IAM User  ------------->  IAM Role
                |
            AssumeRole
```

# 16. Security Best Practices

1. Follow the principle of least privilege.
2. Use specific principals in trust policies where possible.
3. Avoid trusting entire AWS accounts unnecessarily.
4. Use External IDs for appropriate third-party cross-account integrations.
5. Review trust policies regularly.
6. Avoid granting unnecessary `sts:AssumeRole` permissions.
7. Set suitable role session durations.
8. Use temporary credentials instead of hardcoded access keys.
9. Monitor role assumption activity using AWS CloudTrail.
10. Use MFA requirements where appropriate for human role assumption.

# 17. Interview Questions

### 1. What is an IAM Role?

An IAM Role is an IAM identity that provides temporary permissions to a trusted user, AWS service or external identity.

### 2. What is the difference between an IAM User and an IAM Role?

An IAM user can have long-term credentials, whereas an IAM role provides temporary credentials when assumed.

### 3. What is a Trust Policy?

A Trust Policy defines which identities are allowed to assume an IAM Role.

### 4. What is a Permission Policy?

A Permission Policy defines which AWS actions and resources an assumed role can access.

### 5. Does AWS automatically create Trust Policies?

Yes. When using supported AWS Console role creation workflows, AWS generates the trust policy based on the trusted entity and account details you select.

For example:

- Select AWS service and EC2 to generate an EC2 trust relationship.
- Select AWS account and This account for a same-account trust relationship.
- Select AWS account and Another AWS account for a cross-account trust relationship.

You can also choose Custom trust policy to write your own trust policy JSON.

### 6. Does AWS automatically give permissions when it creates a Trust Policy?

No. Trust Policy controls who can assume the role. You must separately attach the required permission policies to the role.

### 7. What is AWS STS?

AWS Security Token Service provides temporary security credentials.

### 8. What is a Same-Account Role?

A role assumed by an identity belonging to the same AWS account.

### 9. What is a Cross-Account Role?

A role in one AWS account that can be assumed by a trusted identity from another AWS account.

### 10. What is required for Cross-Account Role Assumption?

The source identity must have permission to call `sts:AssumeRole`, and the target role must trust the source account or identity.

### 11. Can EC2 use an IAM Role?

Yes. We can attach an IAM Role to an EC2 instance through an instance profile.

### 12. Why do we use IAM Roles instead of storing access keys on EC2?

IAM Roles provide temporary credentials without requiring us to store long-term access keys on the instance.

### 13. What is an External ID?

An External ID is an additional value used in certain cross-account trust policies, particularly for third-party access.

### 14. What happens when temporary credentials expire?

They can no longer be used. The identity must obtain new credentials by assuming the role again.

### 15. Can an IAM Role be assumed by an IAM user?

Yes, provided the role's trust policy and the user's applicable identity permissions allow role assumption.

### 16. Can one role be assumed by multiple users?

Yes. A role can trust multiple identities, provided the trust policy and their permissions allow role assumption.

### 17. Does assuming a role permanently change the user's permissions?

No. The role session uses temporary credentials and the role's permissions. The user's original identity is not permanently modified.

### 18. Why do we use cross-account roles instead of creating IAM users in every AWS account?

Cross-account roles provide controlled temporary access without creating permanent IAM users and credentials in every account.

# 18. Lab Completion Checklist

## Same-Account Role

- [ ] Created IAM user `binil`.
- [ ] Selected AWS account as trusted entity.
- [ ] Selected This account.
- [ ] Allowed AWS to generate the trust policy.
- [ ] Created `DeveloperS3Role`.
- [ ] Attached the S3 permission policy.
- [ ] Allowed Binil to call `sts:AssumeRole`.
- [ ] Assumed the role.
- [ ] Verified identity using `aws sts get-caller-identity`.
- [ ] Tested S3 access.

## Cross-Account Role

- [ ] Prepared Account A and Account B.
- [ ] Logged in to Account B.
- [ ] Selected AWS account as trusted entity.
- [ ] Selected Another AWS account.
- [ ] Entered Account A's account ID.
- [ ] Allowed AWS to generate the trust policy.
- [ ] Created `CrossAccountS3Role`.
- [ ] Attached the S3 permission policy.
- [ ] Granted Binil permission to assume the role in Account A.
- [ ] Assumed the role from Account A.
- [ ] Verified the Account B assumed-role ARN.
- [ ] Tested S3 access in Account B.

## EC2 IAM Role

- [ ] Created an EC2 trusted role.
- [ ] Allowed AWS to generate the EC2 trust policy.
- [ ] Attached an S3 permission policy.
- [ ] Attached the role to an EC2 instance.
- [ ] Verified the role using AWS CLI.
- [ ] Tested S3 access without storing access keys.

# 19. Quick Revision

| Topic | Key Point |
|---|---|
| IAM Role | Provides temporary permissions |
| Trust Policy | Defines who can assume the role |
| Permission Policy | Defines what the role can access |
| STS | Issues temporary credentials |
| Same-Account Role | User and role belong to the same account |
| Cross-Account Role | User and role belong to different accounts |
| External ID | Additional condition for certain third-party role assumptions |
| EC2 Role | Gives EC2 temporary AWS credentials |
| Instance Profile | Makes an IAM Role available to EC2 |
| AssumeRole | Requests temporary role credentials |

## Important Points to Remember

- AWS Console can automatically generate trust policies for same-account and cross-account role workflows.
- You can inspect the generated policy under **IAM → Roles → Select Role → Trust relationships**.
- Trust Policy and Permission Policy are different.
- Trust Policy does not automatically give S3, EC2 or other resource permissions.
- The user must also be authorized to call `sts:AssumeRole`.
- AWS STS issues temporary credentials after successful role assumption.
- Always follow least privilege.

---

## Next Topic: IAM Permission Boundaries

Learn how to set the maximum permissions an IAM user or role can receive, even when additional permission policies are attached.
