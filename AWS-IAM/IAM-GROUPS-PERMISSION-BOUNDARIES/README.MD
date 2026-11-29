# AWS IAM Groups and Permission Boundaries – Detailed Notes and Practical Labs

## 1. What is an IAM Group?

An **IAM Group** is a collection of IAM users. We create groups to manage permissions for multiple users together instead of attaching the same policies to each user individually.

### Real-world example

Imagine a company has five developers. All five developers need read-only access to Amazon S3.

Instead of attaching an S3 policy to each developer individually, we can:

1. Create an IAM group called `Developers`.
2. Attach an S3 read-only policy to the group.
3. Add all five developers to the group.

All members receive the permissions granted by the group's policies, subject to other applicable permission controls.

```text
                 AWS Account
                      |
                 Developers
                      |
          -------------------------
          |           |           |
        binil        rahul       john
          |           |           |
          -------- S3 Access ------
```

## 2. Why Do We Use IAM Groups?

IAM Groups make permission management easier.

For example:

| Department | IAM Group | Permissions |
|---|---|---|
| Development | Developers | S3 read-only, EC2 access |
| Testing | Testers | S3 read-only |
| Administration | Admins | Administrative permissions |
| Monitoring | Monitoring | CloudWatch read-only |

Without groups, administrators would need to manage permissions for every user separately.

With groups, permissions can be managed centrally.

## 3. Important IAM Group Concepts

### A. Group contains users

An IAM group can contain multiple IAM users.

```text
Developers
   |
   |--- User1
   |--- User2
   |--- User3
   |--- User4
```

All four users receive the permissions granted by the Developers group's policies.

### B. A user can belong to multiple groups

An IAM user can be a member of more than one group.

```text
                 User: binil
                 /        \
                /          \
       Developers         Monitoring
            |                  |
         S3 Access        CloudWatch Access
```

Here, `binil` receives permissions from both groups, subject to other applicable permission controls.

### C. Groups cannot contain other groups

IAM groups can contain only IAM users.

You cannot:
- Add another IAM group inside a group.
- Add an IAM role to a group.
- Log in using an IAM group.

### D. Groups do not have credentials

An IAM group does not have:
- Username
- Password
- Access keys
- Console login

Only IAM users can sign in using their own credentials.

## 4. How IAM Groups Work

The process:

1. Create an IAM user.
2. Create an IAM group.
3. Add the IAM user to the group.
4. Attach a policy to the group.
5. The user receives the permissions granted by that policy.

**Important:** Creating a group alone does not give users permissions. You must attach a policy to the group.

## 5. Types of Policies You Can Attach to Groups

IAM groups support three policy types:

| Policy type | Description |
|---|---|
| AWS Managed Policy | Created and maintained by AWS |
| Customer Managed Policy | Created and maintained by you |
| Inline Policy | Directly embedded into a group |

### A. AWS Managed Policy

AWS creates and maintains these policies.

Example:

`AmazonS3ReadOnlyAccess`

Other examples:
- `AmazonEC2ReadOnlyAccess`
- `CloudWatchReadOnlyAccess`
- `AmazonVPCReadOnlyAccess`

AWS manages and can update these policies.

### B. Customer Managed Policy

A customer managed policy is created by you according to your requirements.

For example, suppose developers should access only one S3 bucket named `my-company-data`.

Create this policy:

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

This policy allows users to:
- List the specified bucket.
- Read objects inside the specified bucket.

It does not allow uploading or deleting objects.

### C. Inline Policy

An inline policy is directly attached to a particular IAM group.

It is not a separate reusable policy.

For example, we can create an inline policy called `DevelopersInlinePolicy` and attach it directly to the Developers group.

## 6. Practical Lab – Create IAM Users and Groups

**Lab objective:** Create two IAM users, create a Developers group, and give both users S3 read-only permissions through the group.

### Lab 1: Create IAM Users

1. Sign in to the AWS Management Console using an administrator account.
2. Open IAM.
3. Select **Users**.
4. Click **Create user**.
5. Enter the username `binil`.
6. Enable AWS Management Console access if you want to test console login.
7. Set the console password and complete user creation.
8. Repeat the process and create another user named `rahul`.

Now you have:

```text
IAM Users
   |
   |--- binil
   |--- rahul
```

### Lab 2: Create an IAM Group

1. Open IAM.
2. Select **User groups**.
3. Click **Create group**.
4. Enter the group name:

```text
Developers
```

5. Select the users:
   - binil
   - rahul
6. Click **Create user group**.

Now the group looks like this:

```text
Developers
   |
   |--- binil
   |--- rahul
```

### Lab 3: Attach an AWS Managed Policy

1. Open IAM.
2. Select **User groups**.
3. Click the `Developers` group.
4. Open the **Permissions** tab.
5. Click **Add permissions**.
6. Select **Attach policies**.
7. Search for:

```text
AmazonS3ReadOnlyAccess
```

8. Select the policy.
9. Click **Add permissions**.

Now both users receive the S3 read-only permissions granted by the group policy.

### Lab 4: Test Group Permissions

Log in as `binil` using the IAM user sign-in URL.

Open Amazon S3.

| Action | Expected result |
|---|---|
| View accessible S3 buckets and objects | Allowed, subject to policy scope |
| Read an accessible object | Allowed |
| Upload an object | Denied |
| Delete an object | Denied |

Repeat the test with `rahul`.

**Note:** `AmazonS3ReadOnlyAccess` is an AWS-managed policy with broad S3 read-only permissions. It is not restricted to one particular bucket.

## 7. Practical Lab – Customer Managed Policy for a Group

**Scenario:** Developers should access only the `my-company-data` bucket.

### Step 1: Create a customer managed policy

1. Open IAM.
2. Select **Policies**.
3. Click **Create policy**.
4. Select the JSON editor.
5. Add the following policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::my-company-data"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-company-data/*"
    }
  ]
}
```

6. Click **Next**.
7. Enter the policy name:

```text
DevelopersS3ReadOnly
```

8. Click **Create policy**.

### Step 2: Attach the policy to the group

1. Open IAM → User groups.
2. Select `Developers`.
3. Open Permissions.
4. Click Add permissions.
5. Select Attach policies.
6. Search for `DevelopersS3ReadOnly`.
7. Select the policy and attach it.

### Step 3: Test the permissions

Log in as `binil` or `rahul`.

| Action | Expected result |
|---|---|
| List `my-company-data` bucket | Allowed |
| Read objects in the bucket | Allowed |
| Upload an object | Denied |
| Delete an object | Denied |

For this bucket-specific test, detach `AmazonS3ReadOnlyAccess` from the group first. Otherwise, its broader permissions may also apply.

**Important:** The custom policy does not include `s3:ListAllMyBuckets`. The user may not see every bucket in the S3 console listing. You can test access by opening the specific bucket directly.

## 8. What Is an IAM Permission Boundary?

An **IAM Permission Boundary** is an advanced IAM feature that defines the maximum permissions an IAM user or role can receive.

It does not grant permissions by itself.

It only limits the permissions that can be granted through identity-based policies.

### Real-world example

Imagine a company has a Developers group.

The group has an S3 Full Access policy.

But the company wants developers to have only S3 read-only access.

How can we restrict them?

We can attach a Permission Boundary to each IAM user.

```text
             Developers Group
                    |
             S3 Full Access
                    |
          ---------------------
          |                   |
        binil                rahul
          |                   |
     Permission           Permission
      Boundary              Boundary
          |                   |
       S3 Read Only         S3 Read Only
          |                   |
       Effective             Effective
       Permission            Permission
```

Even though the group policy allows S3 full access, the boundary limits the maximum permissions to the actions allowed by the boundary.

### Important characteristics

- A permission boundary does not grant permissions.
- It defines the maximum permissions an IAM user or role can receive.
- It can restrict permissions inherited from IAM groups.
- It can be attached to IAM users and roles.
- It cannot be attached directly to an IAM group.
- An explicit Deny still overrides an Allow.

## 9. IAM Policy vs Permission Boundary

| IAM Policy | Permission Boundary |
|---|---|
| Grants permissions through Allow statements | Sets the maximum permissions |
| Can be attached to users, groups, and roles (depending on policy type) | Attached to IAM users or roles |
| Can allow an action | Does not independently grant an action |
| Controls what an identity can do | Limits what an identity can be allowed to do |

### Simple example

Suppose the Developers group has this permission:

```text
S3 Full Access
```

But the permission boundary allows only:

```text
S3 Read Access
```

The developer cannot use S3 upload or delete operations, even though the group policy allows them.

**Remember:**

A normal policy grants permissions. A permission boundary limits the maximum permissions that can be granted.

## 10. Practical Lab – Create and Attach a Permission Boundary

**Lab objective:** Give a group S3 Full Access through a group policy, but restrict its members to S3 read-only access using permission boundaries attached to the individual users.

### Step 1: Create a group policy with S3 Full Access

1. Open IAM.
2. Select **User groups**.
3. Open `Developers`.
4. Select **Add permissions**.
5. Attach the AWS managed policy:

```text
AmazonS3FullAccess
```

Now the group policy allows S3 full access.

### Step 2: Create a customer managed permission boundary

1. Open IAM.
2. Select **Policies**.
3. Click **Create policy**.
4. Select the JSON editor.
5. Add this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListAllMyBuckets",
        "s3:ListBucket",
        "s3:GetObject"
      ],
      "Resource": [
        "*"
      ]
    }
  ]
}
```

6. Click **Next**.
7. Enter the policy name:

```text
DevelopersS3ReadOnlyBoundary
```

8. Click **Create policy**.

This example boundary allows S3 listing and object-reading actions, while excluding S3 upload and delete actions.

For a production environment, use resource-specific permissions where possible.

### Step 3: Attach the permission boundary to binil

1. Open IAM.
2. Select **Users**.
3. Click `binil`.
4. Find the **Permissions boundary** section.
5. Select **Set permissions boundary** or the equivalent edit option.
6. Search for:

```text
DevelopersS3ReadOnlyBoundary
```

7. Select the policy.
8. Save the changes.

### Step 4: Attach the same boundary to rahul

Repeat the same process for `rahul`.

**Important:** You must attach the boundary separately to each user. The boundary cannot be attached directly to the Developers group.

### Step 5: Test the permissions

Both users are members of Developers.

The group allows S3 Full Access, but the permission boundary limits their maximum permissions.

| Action | Group policy | Boundary | Expected effective result |
|---|---|---|---|
| List S3 buckets | Allowed | Allowed | Allowed |
| List bucket | Allowed | Allowed | Allowed |
| Read object | Allowed | Allowed | Allowed |
| Upload object | Allowed | Not allowed | Denied |
| Delete object | Allowed | Not allowed | Denied |

The boundary does not grant read access by itself. The group policy must also allow the action.

### What did we learn?

```text
Group Policy:
AmazonS3FullAccess
        |
        v
User: binil
        |
        v
Permission Boundary:
S3 Read-Only Maximum
        |
        v
Effective Permissions:
S3 Read-Only
```

This is useful when an administrator wants to give users access through groups but prevent them from receiving permissions beyond a defined limit.

## 11. How IAM Permissions Are Evaluated

For a simplified identity-policy example:

- An applicable Allow must exist.
- The permission boundary must allow the action.
- Other applicable controls must also permit the action.
- An explicit Deny overrides an Allow.

A simplified way to remember it:

```text
Identity-based permissions
          +
Permission boundary
          |
          v
Maximum permissions available
          |
          v
Other applicable authorization controls
          |
          v
Final access decision
```

The actual IAM evaluation can also involve resource-based policies, SCPs, session policies, and other controls.

**Important:** A permission boundary is not an additional Allow policy. It does not give the user permissions that the identity policies have not granted.

## 12. Multiple Groups Example

Suppose a company has three departments:

```text
                 AWS Account
                      |
          -------------------------
          |           |           |
      Developers    Testers    Monitoring
          |           |           |
        binil        rahul       binil
          |           |           |
       S3 Access    S3 Access  CloudWatch
                              Access
```

Here, `binil` belongs to both Developers and Monitoring.

Therefore, `binil` receives permissions from both groups, subject to his permission boundary and other applicable authorization controls.

## 13. What Happens When We Remove a User from a Group?

Suppose:

```text
Developers
   |
   |--- binil
   |--- rahul
```

If we remove `binil` from Developers:

```text
Developers
   |
   |--- rahul
```

Then:
- `rahul` continues receiving the group's permissions.
- `binil` loses permissions inherited from Developers.
- `binil` may still have permissions from other groups or policies directly attached to the user.
- A permission boundary attached to `binil` remains attached until it is changed or removed.

Removing a user from a group does not delete the IAM user.

## 14. IAM User vs IAM Group vs Permission Boundary

| Feature | IAM User | IAM Group | Permission Boundary |
|---|---|---|---|
| Purpose | Represents an identity | Organizes users | Limits maximum permissions |
| Has login credentials | Can have them | No | No |
| Can contain users | No | Yes | No |
| Receives permissions | Directly or through groups | Through attached policies | Does not grant permissions |
| Attached to | Individual identity | Group | IAM user or role |
| Grants permissions | Policies can grant them | Group policies grant permissions to members | No |

## 15. Best Practices

1. Create groups based on job roles or departments.
2. Attach permissions to groups instead of repeating policies for every user.
3. Follow the principle of least privilege.
4. Avoid giving administrator access to ordinary users.
5. Review group memberships regularly.
6. Remove users from groups when they change departments.
7. Use customer managed policies when you need precise permission control.
8. Use permission boundaries when you need to restrict the maximum permissions users or roles can receive.
9. Remember that boundaries must be attached to individual users or roles, not groups.
10. Enable MFA for IAM users who need console access.
11. Prefer temporary credentials and IAM roles for workloads rather than long-term access keys.

## 16. Interview Questions

**1. What is an IAM Group?**

An IAM Group is a collection of IAM users used to manage permissions centrally.

**2. Can an IAM group log in to AWS?**

No. Groups do not have credentials. Individual IAM users log in.

**3. Can one IAM user belong to multiple groups?**

Yes. A user can belong to multiple IAM groups.

**4. Can we add a group inside another group?**

No. IAM groups can contain only IAM users.

**5. How do users get permissions from a group?**

When a policy is attached to a group, its member users receive the permissions granted by that policy, subject to other applicable controls.

**6. What happens if we delete a group?**

The group is deleted, but its member IAM users are not deleted.

**7. What happens if we remove a user from a group?**

The user loses permissions inherited from that group but may retain permissions from other sources.

**8. What is a Permission Boundary?**

A permission boundary defines the maximum permissions that an IAM user or role can receive.

**9. Does a Permission Boundary grant permissions?**

No. It only limits the maximum permissions. An identity-based policy must still grant the action.

**10. Can we attach a Permission Boundary to an IAM Group?**

No. Permission boundaries can be attached to IAM users and roles, not groups.

**11. If a group has S3 Full Access but a user has an S3 Read-Only boundary, what happens?**

The user is restricted to the permissions allowed by the boundary. S3 upload and delete operations are denied if the boundary does not allow them.

**12. Can two users in the same group have different Permission Boundaries?**

Yes. A boundary is attached individually to each user, so users in the same group can have different maximum permission limits.

**13. What is the difference between an IAM Policy and a Permission Boundary?**

An IAM policy can grant permissions. A permission boundary limits the maximum permissions an identity can receive.

## 17. Lab Completion Checklist

### IAM Groups

- [ ] Created IAM user `binil`.
- [ ] Created IAM user `rahul`.
- [ ] Created Developers group.
- [ ] Added both users to Developers.
- [ ] Attached an AWS managed policy.
- [ ] Tested S3 permissions.
- [ ] Created a customer managed policy.
- [ ] Attached the custom policy to Developers.
- [ ] Tested bucket-specific permissions.
- [ ] Removed a user from the group and verified the result.

### Permission Boundaries

- [ ] Created a group policy with S3 Full Access.
- [ ] Created `DevelopersS3ReadOnlyBoundary`.
- [ ] Attached the boundary to `binil`.
- [ ] Attached the boundary to `rahul`.
- [ ] Verified that reading S3 objects works.
- [ ] Verified that uploading objects is denied.
- [ ] Verified that deleting objects is denied.
- [ ] Confirmed that the boundary does not independently grant permissions.

## 18. Quick Revision

- IAM Group = Collection of IAM users.
- Groups help manage permissions centrally.
- A group cannot log in to AWS.
- A group has no password or access keys.
- One user can belong to multiple groups.
- Groups can contain only IAM users.
- Policies can be attached to groups.
- Removing a user from a group removes that group's inherited permissions.
- Deleting a group does not delete its users.
- Permission Boundary = Maximum permissions an IAM user or role can receive.
- Permission Boundary does not grant permissions.
- Permission Boundary cannot be attached directly to a group.
- Attach boundaries individually to users or roles.
- Explicit Deny overrides Allow.

**Recommended learning order:** IAM Users → IAM Policies → IAM Groups → Permission Boundaries → IAM Roles → AWS Organizations and SCPs → IAM Identity Center.
