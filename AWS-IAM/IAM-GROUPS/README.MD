# AWS IAM Groups – Complete Notes with Practical Labs

## Table of Contents

1. [Introduction to IAM Groups](#1-introduction-to-iam-groups)
2. [Why Do We Use IAM Groups?](#2-why-do-we-use-iam-groups)
3. [How IAM Groups Work](#3-how-iam-groups-work)
4. [Important IAM Group Concepts](#4-important-iam-group-concepts)
5. [IAM Group vs IAM User](#5-iam-group-vs-iam-user)
6. [Practical Lab 1 – Create IAM Users](#6-practical-lab-1--create-iam-users)
7. [Practical Lab 2 – Create an IAM Group](#7-practical-lab-2--create-an-iam-group)
8. [Practical Lab 3 – Attach AWS Managed Policy](#8-practical-lab-3--attach-aws-managed-policy)
9. [Practical Lab 4 – Customer Managed Policy](#9-practical-lab-4--customer-managed-policy)
10. [Practical Lab 5 – Inline Policy](#10-practical-lab-5--inline-policy)
11. [Users Belonging to Multiple Groups](#11-users-belonging-to-multiple-groups)
12. [What Happens When a User Is Removed?](#12-what-happens-when-a-user-is-removed)
13. [How Multiple Policies Work](#13-how-multiple-policies-work)
14. [Best Practices](#14-best-practices)
15. [Interview Questions](#15-interview-questions)
16. [Lab Completion Checklist](#16-lab-completion-checklist)

---

# 1. Introduction to IAM Groups

An **IAM Group** is a collection of IAM users.

Instead of assigning permissions to every user individually, we can assign permissions to a group.

All users who belong to that group inherit the permissions attached to it.

### Real-World Example

Imagine a company has five developers:

| Employee | Job Role |
|---|---|
| Binil | Developer |
| Rahul | Developer |
| Arun | Developer |
| Priya | Tester |
| Anu | Tester |

All developers need access to Amazon S3.

Instead of attaching an S3 policy to each developer individually, we create a group called `Developers` and attach the required S3 policy to that group.

We then add all developers to that group.

Similarly, we can create a `Testers` group and attach the required permissions.

---

# 2. Why Do We Use IAM Groups?

### Without IAM Groups

Suppose five developers need S3 access.

We must:

1. Create five IAM users.
2. Attach the S3 policy to the first user.
3. Attach the same policy to the second user.
4. Repeat for all five users.
5. Update permissions individually whenever requirements change.

This increases administrative work.

### With IAM Groups

We can:

1. Create five IAM users.
2. Create one Developers group.
3. Attach the S3 policy to the group.
4. Add all five users to the group.

All members receive the permissions from the group.

**Main advantage:** Centralized permission management.

---

# 3. How IAM Groups Work

Consider this company structure:

```text
                   AWS Account
                        |
                  IAM Group
                  Developers
                        |
                 S3 Read-Only
                    Policy
                        |
             +----------+----------+
             |          |          |
           Binil      Rahul       Arun
             |          |          |
             +----------+----------+
                        |
               Inherited Permissions
```

All three users receive the permissions attached to the Developers group.

For example:

- Binil can read permitted S3 objects.
- Rahul can read permitted S3 objects.
- Arun can read permitted S3 objects.

If we attach another policy to the Developers group, its members can also receive those permissions.

---

# 4. Important IAM Group Concepts

| Concept | Explanation |
|---|---|
| IAM Group | Collection of IAM users |
| Group Policy | Policy attached to a group |
| Group Membership | Users added to a group |
| Multiple Groups | A user can belong to multiple groups |
| Nested Groups | IAM does not support groups inside other groups |

### Important Points

1. An IAM group cannot contain another IAM group.
2. An IAM group cannot log in to AWS.
3. An IAM group does not have credentials.
4. A group can contain multiple IAM users.
5. One IAM user can belong to multiple IAM groups.
6. Permissions attached to a group are inherited by its members.
7. IAM groups contain IAM users only, not IAM roles.
8. Removing a user from a group removes the permissions inherited from that group.

### Types of Policies That Can Be Attached to Groups

IAM groups support three types of policies:

- AWS Managed Policies
- Customer Managed Policies
- Inline Policies

| Policy Type | Description |
|---|---|
| AWS Managed | Created and maintained by AWS |
| Customer Managed | Created and maintained by the customer |
| Inline | Embedded directly into the group |

---

# 5. IAM Group vs IAM User

| Feature | IAM User | IAM Group |
|---|---|---|
| Represents | Individual identity | Collection of users |
| Login | Can have console access | Cannot log in |
| Credentials | Can have credentials | No credentials |
| Permissions | Directly assigned or inherited | Assigned to group members |
| Contains users | No | Yes |
| Can belong to groups | Yes | No |

---

# 6. Practical Lab 1 – Create IAM Users

## Lab Scenario

We are working as an AWS administrator.

Our company has two developers:

- Binil
- Rahul

We need to create IAM users for both developers.

### Step 1: Open IAM

1. Log in to AWS using an authorized administrator identity.
2. Search for IAM.
3. Open the IAM service.
4. Select Users from the left navigation.

### Step 2: Create the First User

1. Click Create user.
2. Enter the username:

```text
binil
```

3. Enable console access if you want the user to log in through the browser.
4. Configure a password.
5. Choose whether the user must change the password at the next sign-in.
6. Click Next.

### Step 3: Configure Permissions

For this lab, we will add permissions through a group later.

Choose the option to add the user to a group if you have already created one, or continue without attaching permissions if the console allows it.

Do not attach unnecessary direct permissions.

### Step 4: Review and Create

Review the username and console access configuration.

Click Create user.

### Step 5: Create the Second User

Repeat the same steps and create:

```text
rahul
```

### Step 6: Verify Users

Open:

**IAM → Users**

You should see:

| Username | Status |
|---|---|
| binil | Created |
| rahul | Created |

You have successfully created two IAM users.

---

# 7. Practical Lab 2 – Create an IAM Group

## Lab Scenario

We have two developers:

- Binil
- Rahul

Both developers require S3 read-only access.

Instead of assigning permissions individually, we will create a group called `Developers`.

### Step 1: Open User Groups

1. Open IAM.
2. Select User groups from the left navigation.
3. Click Create group.

### Step 2: Enter the Group Name

Enter:

```text
Developers
```

### Step 3: Add Users to the Group

Under Add users to the group, select:

```text
binil
rahul
```

### Step 4: Configure Permissions

For this lab, we will attach the policy in the next section.

If the console offers the option to attach policies during group creation, you can leave it unselected and create the group first.

### Step 5: Create the Group

Click Create group.

### Step 6: Verify Group Membership

Open:

**IAM → User groups → Developers**

You should see:

| User | Group |
|---|---|
| binil | Developers |
| rahul | Developers |

You have successfully created an IAM group and added users.

---

# 8. Practical Lab 3 – Attach AWS Managed Policy

## Lab Scenario

The Developers group needs read-only access to Amazon S3.

We will attach the AWS Managed Policy:

```text
AmazonS3ReadOnlyAccess
```

### Step 1: Open the Developers Group

1. Open IAM.
2. Select User groups.
3. Open `Developers`.

### Step 2: Add Permissions

1. Open the Permissions tab.
2. Click Add permissions.
3. Select Attach policies.
4. Search for:

```text
AmazonS3ReadOnlyAccess
```

5. Select the policy.
6. Click Add permissions.

### Step 3: Verify the Policy

Open:

**IAM → User groups → Developers → Permissions**

You should see:

```text
AmazonS3ReadOnlyAccess
```

### Step 4: Understand What Happens

The group now has the permissions granted by the AWS Managed Policy.

Both Binil and Rahul inherit those group permissions.

```text
               Developers Group
                       |
             AmazonS3ReadOnlyAccess
                       |
                 +-----+-----+
                 |           |
               Binil       Rahul
                 |           |
                 +-----+-----+
                       |
                S3 Read Access
```

### Step 5: Test Permissions

Log in as `binil` or `rahul`.

Open Amazon S3 and test:

| Action | Expected Result |
|---|---|
| View permitted S3 resources | Allowed |
| Download permitted objects | Allowed |
| Upload an object | Denied |
| Delete an object | Denied |

The exact access depends on the policy document and other applicable authorization controls.

**Important:** `AmazonS3ReadOnlyAccess` is a broad AWS Managed Policy. It is not automatically restricted to one specific bucket.

---

# 9. Practical Lab 4 – Customer Managed Policy

## Lab Scenario

The company has an S3 bucket called:

```text
my-company-data
```

The Developers group should be able to:

- List objects in this bucket.
- Download objects.
- Not upload objects.
- Not delete objects.
- Not receive access to other buckets through this policy.

We will create a Customer Managed Policy and attach it to the Developers group.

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

Enter:

```text
DevelopersS3ReadOnly
```

Click Create policy.

### Step 5: Attach the Policy to the Group

1. Open IAM.
2. Select User groups.
3. Open `Developers`.
4. Select Add permissions.
5. Choose Attach policies.
6. Search for:

```text
DevelopersS3ReadOnly
```

7. Select and attach the policy.

Now both Binil and Rahul receive the permissions from this Customer Managed Policy.

### Step 6: Test the Permissions

| Action | Expected Result |
|---|---|
| List objects in my-company-data | Allowed |
| Download an object | Allowed |
| Upload an object | Denied |
| Delete an object | Denied |
| Access another bucket | Not allowed by this policy |

**Important:** If the group still has `AmazonS3ReadOnlyAccess`, detach it before testing the bucket-specific restrictions. Otherwise, the broader policy may still grant access to other S3 resources.

Also, this custom policy does not include `s3:ListAllMyBuckets`. Users might not see all buckets in the S3 console. Test the target bucket directly or grant that permission separately if required.

---

# 10. Practical Lab 5 – Inline Policy

## Lab Scenario

We want to give the Developers group read-only access to a specific S3 bucket using an Inline Policy.

Instead of creating a standalone policy, we will embed the policy directly into the group.

### Step 1: Open the Developers Group

1. Open IAM.
2. Select User groups.
3. Open `Developers`.
4. Select Permissions.

### Step 2: Create an Inline Policy

1. Click Add permissions.
2. Select Create inline policy.
3. Open the JSON tab.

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
DevelopersInlineS3Policy
```

Click Create policy.

### Step 5: Verify the Policy

Open:

**IAM → User groups → Developers → Permissions**

You should see the inline policy.

### Step 6: Test the Permissions

| Action | Expected Result |
|---|---|
| List objects in my-company-data | Allowed |
| Download an object | Allowed |
| Upload an object | Denied |
| Delete an object | Denied |

Because the policy is attached to the group, its permissions apply to the group members.

---

# 11. Users Belonging to Multiple Groups

An IAM user can belong to multiple IAM groups.

### Real-World Example

Suppose Binil is a developer who also needs CloudWatch read-only access for monitoring.

We create two groups:

- Developers
- Monitoring

We attach different policies to each group.

```text
                     Binil
                       |
               +-------+-------+
               |               |
          Developers        Monitoring
               |               |
          S3 Read Only    CloudWatch Read Only
               |               |
               +-------+-------+
                       |
             Combined Applicable
                 Permissions
```

Binil receives permissions from both groups.

This means:

- He can read permitted S3 resources.
- He can view permitted CloudWatch resources.

Other applicable access controls still apply.

### Practical Test

1. Create a group called `Monitoring`.
2. Add `binil` to the group.
3. Attach `CloudWatchReadOnlyAccess`.
4. Log in as `binil`.
5. Test access to S3 and CloudWatch.

Expected result:

| Service | Expected Access |
|---|---|
| S3 | Read-only permissions from Developers |
| CloudWatch | Read-only permissions from Monitoring |

---

# 12. What Happens When a User Is Removed?

Suppose Binil is removed from the Developers group.

```text
Before:

Developers
    |
    +---- Binil
    +---- Rahul

After removing Binil:

Developers
    |
    +---- Rahul
```

Binil no longer receives permissions from the Developers group.

However:

- Permissions directly attached to Binil may remain.
- Permissions from other groups may remain.
- Other applicable authorization mechanisms may still grant or restrict access.

Removing a user from a group does not automatically remove all the user's permissions.

---

# 13. How Multiple Policies Work

Suppose an IAM user belongs to two groups.

**Developers Group:**

Allows S3 read access.

**Uploaders Group:**

Allows S3 upload access.

The user can receive both permissions.

```text
                 IAM User: Binil
                        |
                +-------+-------+
                |               |
           Developers        Uploaders
                |               |
             S3 Read         S3 Upload
                |               |
                +-------+-------+
                        |
                Applicable Allows
```

### Important Rule: Explicit Deny Overrides Allow

Suppose:

- Developers allows `s3:GetObject`.
- Another applicable policy explicitly denies `s3:GetObject`.

The user cannot perform that action.

```text
Explicit Deny > Allow
```

Effective permissions can also be affected by permissions boundaries, SCPs, resource policies, session policies and other authorization controls.

---

# 14. Best Practices

1. Create groups based on job responsibilities.
2. Use groups to manage common permissions centrally.
3. Follow the principle of least privilege.
4. Avoid giving AdministratorAccess to regular developers.
5. Review group membership regularly.
6. Remove users from groups when their job responsibilities change.
7. Prefer customer managed policies for reusable custom permissions.
8. Enable MFA for IAM users with console access.
9. Avoid sharing credentials between users.
10. Prefer IAM roles and temporary credentials over long-term access keys wherever possible.

---

# 15. Interview Questions

### 1. What is an IAM Group?

An IAM Group is a collection of IAM users. We attach policies to the group to manage permissions centrally.

### 2. Can an IAM group log in to AWS?

No. An IAM group is not an identity that can authenticate. It only organizes users and their permissions.

### 3. Can one user belong to multiple groups?

Yes. An IAM user can belong to multiple IAM groups.

### 4. Can one group contain another group?

No. IAM does not support nested groups.

### 5. What happens if we attach a policy to a group?

All IAM users who are members of that group receive the permissions granted by that policy, subject to other access controls.

### 6. What happens if we remove a user from a group?

The user no longer receives permissions from that group. However, permissions granted directly or through other groups may remain.

### 7. What is the advantage of IAM Groups?

Centralized permission management and easier administration.

### 8. Can we attach an inline policy to an IAM Group?

Yes. IAM Groups support inline policies.

### 9. Can an IAM group contain an IAM role?

No. IAM groups contain IAM users only.

### 10. What happens when a user belongs to two groups?

The user can receive permissions from both groups. Explicit Deny and other applicable access controls still apply.

### 11. What is the difference between IAM User and IAM Group?

An IAM User represents an individual identity, whereas an IAM Group is a collection of users used to manage common permissions.

### 12. Can we attach a Customer Managed Policy to multiple groups?

Yes. A Customer Managed Policy can be attached to multiple users, groups and roles.

### 13. What happens if we delete an IAM group?

The group is deleted, but its member IAM users are not deleted. They lose the permissions inherited from that group.

---

# 16. Lab Completion Checklist

## IAM User Creation

- [ ] Created IAM user `binil`.
- [ ] Created IAM user `rahul`.
- [ ] Configured console access if required.
- [ ] Tested IAM user login.

## IAM Group Creation

- [ ] Created the `Developers` group.
- [ ] Added Binil to the group.
- [ ] Added Rahul to the group.
- [ ] Verified group membership.

## AWS Managed Policy

- [ ] Attached `AmazonS3ReadOnlyAccess`.
- [ ] Tested S3 read-only access.

## Customer Managed Policy

- [ ] Created `DevelopersS3ReadOnly`.
- [ ] Wrote the custom JSON policy.
- [ ] Attached the policy to the group.
- [ ] Tested bucket-specific permissions.

## Inline Policy

- [ ] Created an inline policy.
- [ ] Attached it directly to the group.
- [ ] Verified the inline policy.
- [ ] Tested the permissions.

## Multiple Groups

- [ ] Created the `Monitoring` group.
- [ ] Added Binil to Monitoring.
- [ ] Attached CloudWatch read-only permissions.
- [ ] Tested permissions from both groups.

---

# 17. Quick Revision

| Topic | Key Point |
|---|---|
| IAM Group | Collection of IAM users |
| Group Policy | Policy attached to a group |
| Group Membership | Users added to a group |
| Group Login | Not supported |
| Group Credentials | No credentials |
| Multiple Groups | A user can belong to multiple groups |
| Nested Groups | Not supported |
| AWS Managed Policy | Created and maintained by AWS |
| Customer Managed Policy | Created and maintained by customer |
| Inline Policy | Embedded into a group |
| Explicit Deny | Overrides Allow |

---

## Next Topic: IAM Roles

Learn how AWS services and users can assume IAM roles and receive temporary security credentials.

Topics:

1. What is an IAM Role?
2. IAM User vs IAM Role.
3. Trust Policy.
4. Permission Policy.
5. AssumeRole.
6. Temporary Security Credentials.
7. EC2 IAM Role practical lab.
8. Lambda IAM Role practical lab.
