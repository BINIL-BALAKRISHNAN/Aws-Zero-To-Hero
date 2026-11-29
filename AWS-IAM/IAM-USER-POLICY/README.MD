# AWS IAM – Users and Policies

## Overview

IAM (Identity and Access Management) is an AWS service used to securely manage access to AWS resources.

It helps control:

- Who can access AWS?
- What actions can they perform?
- Which AWS resources can they access?

### Authentication vs Authorization

- **Authentication:** Verifying who you are.
- **Authorization:** Determining what you are allowed to do.

**Example:** A developer can access EC2 but cannot delete S3 buckets.

---

# 1. IAM User

An IAM User is an identity created inside an AWS account to represent a person or application that needs access to AWS resources.

### Real-World Example

Imagine a company has three employees:

| Employee | Role | Required Access |
|---|---|---|
| Binil | Developer | S3 access |
| Arun | Administrator | Full access |
| Rahul | Tester | Read-only access |

Instead of sharing root account credentials, we create separate IAM users and assign permissions according to their responsibilities.

### Why do we create IAM Users?

- To provide individual AWS access.
- To avoid sharing root credentials.
- To control permissions.
- To track individual user activities.
- To implement least privilege access.

## Types of IAM User Access

### A. Console Access

Allows users to access AWS through a web browser using:

- Account sign-in URL
- Username
- Password

Example: Managing EC2, S3 and RDS through the AWS Management Console.

### B. Programmatic Access

Allows users to interact with AWS through:

- AWS CLI
- AWS SDK
- AWS API

An access key consists of:

- Access Key ID
- Secret Access Key

**Important:** Console access and programmatic access are independent. An IAM user does not need both. Prefer temporary credentials where possible instead of long-lived access keys.

---

# 2. IAM Policies

An IAM Policy is a JSON document that defines what actions an identity is allowed or denied to perform on AWS resources.

### Example

Suppose Binil is a developer.

He needs to:

- View S3 buckets.
- Download files from S3.
- Upload files to S3.

But he should not delete buckets.

We can create a policy that allows the required actions and restricts unwanted actions.

### Important Elements of an IAM Policy

| Element | Description |
|---|---|
| Version | Policy language version |
| Statement | Contains permission rules |
| Effect | Allow or Deny |
| Action | AWS operation |
| Resource | AWS resource |
| Condition | Optional conditions for access |

### Basic IAM Policy JSON

Example: Allow listing all S3 buckets.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*"
    }
  ]
}
```

---

# 3. Types of IAM Policies

There are three main types of policies:

1. AWS Managed Policy
2. Customer Managed Policy
3. Inline Policy

## A. AWS Managed Policy

An AWS Managed Policy is a ready-made policy created and maintained by AWS.

### Examples

| Policy | Purpose |
|---|---|
| AmazonS3FullAccess | Full S3 permissions |
| AmazonS3ReadOnlyAccess | Read-only S3 permissions |
| AmazonEC2FullAccess | Full EC2 permissions |
| AmazonEC2ReadOnlyAccess | Read-only EC2 permissions |
| AdministratorAccess | Broad administrative permissions |

### Important Points

- Created and maintained by AWS.
- Ready-made permissions.
- Can be attached to IAM users, groups and roles.
- AWS controls policy updates.
- Cannot be directly modified by customers.

---

## B. Customer Managed Policy

A Customer Managed Policy is a standalone IAM policy created and maintained by the AWS customer.

### Example

Suppose a company wants a developer to access only one particular S3 bucket.

We can create a custom policy with the required permissions.

### Advantages

- Created according to business requirements.
- Reusable across multiple users, groups and roles.
- Can be modified whenever required.
- Provides better control over permissions.

---

## C. Inline Policy

An Inline Policy is a policy directly embedded into a specific IAM identity.

It can be attached to:

- IAM User
- IAM Group
- IAM Role

### Example

Suppose Binil needs special permissions for a particular project.

Instead of creating a standalone reusable policy, we can directly embed an Inline Policy into Binil's IAM user.

### Important Points

- Directly associated with an identity.
- Not reusable as a standalone policy.
- Deleted when its associated identity is deleted.

---

# 4. Comparison of IAM Policies

| Feature | AWS Managed | Customer Managed | Inline |
|---|---|---|---|
| Created by | AWS | Customer | Customer |
| Maintained by | AWS | Customer | Customer |
| Standalone policy | Yes | Yes | No |
| Reusable | Yes | Yes | No |
| Customization | AWS controls | Customer controls | Customer controls |
| Attached to | User, Group, Role | User, Group, Role | User, Group, Role |

---

# 5. Practical Lab 1 – Create IAM User with AWS Managed Policy

### Lab Objective

Create an IAM user named `binil`, attach S3 read-only permissions and verify access.

### Scenario

A company hires a developer named Binil.

The developer needs to view and download S3 files but should not upload or delete them.

We will attach:

`AmazonS3ReadOnlyAccess`

### Step 1: Open IAM

1. Log in to AWS using your administrator account.
2. Search for IAM.
3. Open IAM.
4. Select Users.
5. Click Create user.

### Step 2: Enter User Details

| Field | Value |
|---|---|
| User name | binil |
| Console access | Enable |
| Console password | Custom password |
| Password reset | According to your choice |

Click Next.

### Step 3: Attach AWS Managed Policy

1. Choose Attach policies directly.
2. Search for `AmazonS3ReadOnlyAccess`.
3. Select the policy.
4. Click Next.
5. Click Create user.

### Step 4: Verify the Policy

1. Open IAM → Users.
2. Click `binil`.
3. Open Permissions.
4. Verify `AmazonS3ReadOnlyAccess`.

### Step 5: Test Permissions

Log in using Binil's IAM sign-in URL:

```text
https://ACCOUNT-ID.signin.aws.amazon.com/console
```

Try the following S3 operations:

| Operation | Expected Result |
|---|---|
| View buckets | Allowed |
| View objects | Allowed |
| Download objects | Allowed |
| Upload objects | Denied |
| Delete objects | Denied |
| Create bucket | Denied |

**Lab Result:** Successfully created an IAM user with an AWS Managed Policy.

---

# 6. Practical Lab 2 – Create Customer Managed Policy

### Lab Objective

Create a custom policy that allows Binil to access only one particular S3 bucket.

### Scenario

Suppose Binil should access only:

`my-company-data`

He should be able to:

- List the bucket.
- Download objects from the bucket.

He should not be able to upload or delete objects.

### Step 1: Open IAM Policies

1. Open IAM.
2. Select Policies.
3. Click Create policy.
4. Select the JSON editor.

### Step 2: Add the Custom Policy

Replace `my-company-data` with your actual bucket name.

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

### Step 3: Understand the ARN

Bucket ARN:

```text
arn:aws:s3:::my-company-data
```

Represents the bucket itself.

Object ARN:

```text
arn:aws:s3:::my-company-data/*
```

Represents objects inside the bucket.

### Step 4: Create the Policy

1. Click Next.
2. Policy name: `BinilS3ReadOnlyCustom`.
3. Description: Allows Binil to list and download objects from a specific S3 bucket.
4. Click Create policy.

### Step 5: Attach the Policy

1. Open IAM → Users.
2. Select `binil`.
3. Open Permissions.
4. Click Add permissions.
5. Select Attach policies directly.
6. Search for `BinilS3ReadOnlyCustom`.
7. Select it.
8. Click Add permissions.

### Step 6: Test Permissions

| Operation | Expected Result |
|---|---|
| List specified bucket | Allowed |
| Download objects | Allowed |
| Upload objects | Denied |
| Delete objects | Denied |
| Access another bucket | Not allowed by this policy |

**Important:** Detach `AmazonS3ReadOnlyAccess` before testing bucket-level restrictions. Otherwise, the broader policy may still provide access to other buckets.

**Lab Result:** Successfully created and attached a Customer Managed Policy.

---

# 7. Practical Lab 3 – Create Inline Policy

### Lab Objective

Create an Inline Policy directly inside the IAM user `binil`.

### Scenario

Suppose Binil needs access to a particular S3 bucket for a project.

We will embed an Inline Policy directly into his IAM user.

### Step 1: Open IAM User

1. Open IAM.
2. Select Users.
3. Click `binil`.
4. Open Permissions.

### Step 2: Create Inline Policy

1. Click Add permissions.
2. Select Create inline policy.
3. Select the JSON editor.

### Step 3: Add JSON Policy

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

### Step 4: Review and Create

1. Click Next or Review, depending on the console screen.
2. Enter policy name:

`BinilInlineS3Policy`

3. Click Create policy.

### Step 5: Verify the Policy

1. Open IAM → Users → `binil`.
2. Open Permissions.
3. Find the Inline policies section.
4. Verify `BinilInlineS3Policy`.

### Step 6: Test Permissions

| Operation | Expected Result |
|---|---|
| List specified bucket | Allowed |
| Download objects | Allowed |
| Upload objects | Denied |
| Delete objects | Denied |

**Lab Result:** Successfully created an Inline Policy directly inside an IAM user.

---

# 8. How Multiple Policies Work Together

Suppose Binil has two policies:

- Policy 1: Allows S3 read access.
- Policy 2: Allows EC2 read access.

His permissions are generally combined, subject to applicable permission boundaries and other authorization controls.

### Important Rule: Explicit Deny

Explicit Deny always overrides Allow.

Example:

| Policy | Permission |
|---|---|
| Policy 1 | Allow S3 access |
| Policy 2 | Deny S3 access |

**Result: Access Denied**

Even if one policy allows access, an applicable explicit Deny prevents that action.

---

# 9. Important IAM Interview Questions

**1. What is an IAM Policy?**

An IAM Policy is a JSON document that defines permissions for AWS resources.

**2. What is an AWS Managed Policy?**

A ready-made policy created and maintained by AWS.

**3. What is a Customer Managed Policy?**

A standalone policy created and maintained by the AWS customer.

**4. What is an Inline Policy?**

A policy directly embedded into an IAM user, group or role.

**5. What is the difference between Customer Managed and Inline Policies?**

Customer Managed Policies are standalone and reusable. Inline Policies are embedded directly into an identity.

**6. Can we attach one Customer Managed Policy to multiple IAM users?**

Yes. We can reuse the same Customer Managed Policy across multiple users, groups and roles.

**7. Can we modify AWS Managed Policies?**

No. We cannot directly edit AWS Managed Policies. We can create our own Customer Managed Policy if customization is required.

**8. What happens to an Inline Policy when its IAM user is deleted?**

The Inline Policy is deleted along with the user.

**9. Can an IAM user have multiple policies?**

Yes. An IAM user can have multiple policies attached directly and can also inherit permissions through groups.

**10. What happens if one policy allows an action and another explicitly denies it?**

Explicit Deny takes precedence.

---

# 10. Practical Lab Checklist

## Lab 1 – AWS Managed Policy

- [ ] Create IAM user `binil`.
- [ ] Enable console access.
- [ ] Attach `AmazonS3ReadOnlyAccess`.
- [ ] Verify attached policy.
- [ ] Test S3 read access.

## Lab 2 – Customer Managed Policy

- [ ] Create a custom S3 policy.
- [ ] Write JSON permissions.
- [ ] Create `BinilS3ReadOnlyCustom`.
- [ ] Attach it to `binil`.
- [ ] Test access to the specified bucket.

## Lab 3 – Inline Policy

- [ ] Open IAM user `binil`.
- [ ] Select Create inline policy.
- [ ] Write JSON permissions.
- [ ] Create `BinilInlineS3Policy`.
- [ ] Verify the Inline Policy.

---

# 11. Key Takeaways

- IAM Users represent individual identities.
- IAM Policies define permissions.
- AWS Managed Policies are maintained by AWS.
- Customer Managed Policies are created and maintained by customers.
- Inline Policies are embedded directly into an identity.
- Customer Managed Policies can be reused.
- Inline Policies are identity-specific.
- Explicit Deny overrides Allow.
- Always follow the Principle of Least Privilege.

**Next Topic:** AWS IAM Groups – Creating groups, attaching policies to groups, adding multiple IAM users and managing permissions centrally.
