# AWS CLI Access Using IAM

## Table of Contents

1. [Introduction to AWS CLI](#1-introduction-to-aws-cli)
2. [AWS CLI vs AWS Management Console](#2-aws-cli-vs-aws-management-console)
3. [How AWS CLI Authentication Works](#3-how-aws-cli-authentication-works)
4. [AWS CLI Installation](#4-aws-cli-installation)
5. [IAM User Access Using AWS CLI](#5-iam-user-access-using-aws-cli)
6. [Practical Lab: Configure IAM User CLI Access](#6-practical-lab-configure-iam-user-cli-access)
7. [AWS CLI Configuration Files](#7-aws-cli-configuration-files)
8. [AWS CLI Named Profiles](#8-aws-cli-named-profiles)
9. [AWS CLI Access Using IAM Roles](#9-aws-cli-access-using-iam-roles)
10. [IAM User vs IAM Role CLI Access](#10-iam-user-vs-iam-role-cli-access)
11. [Important AWS CLI Commands](#11-important-aws-cli-commands)
12. [Common AWS CLI Errors](#12-common-aws-cli-errors)
13. [Security Best Practices](#13-security-best-practices)
14. [Interview Questions](#14-interview-questions)
15. [Lab Completion Checklist](#15-lab-completion-checklist)
16. [Quick Revision](#16-quick-revision)

---

# 1. Introduction to AWS CLI

**AWS CLI stands for Amazon Web Services Command Line Interface.**

AWS CLI is a tool that allows us to interact with AWS services using commands instead of using the AWS Management Console.

For example, instead of opening the S3 Console and creating a bucket manually, we can create it using an AWS CLI command.

```bash
aws s3 mb s3://my-cli-demo-bucket-12345
```

### Real-World Example

Imagine you are an AWS administrator managing:

- EC2 instances
- S3 buckets
- IAM users
- VPCs
- RDS databases

Instead of performing every operation manually through the AWS Console, you can use AWS CLI commands.

This makes repetitive operations easier to automate using shell scripts and CI/CD pipelines.

# 2. AWS CLI vs AWS Management Console

| AWS Management Console | AWS CLI |
|---|---|
| Graphical user interface | Command-line interface |
| Uses browser | Uses terminal or PowerShell |
| Click-based operations | Command-based operations |
| Suitable for beginners | Useful for automation |
| Manual resource management | Supports scripting and automation |

### Example: Listing S3 Buckets

**Using AWS Console:**

```text
AWS Console
    |
    v
S3
    |
    v
View Buckets
```

**Using AWS CLI:**

```bash
aws s3 ls
```

Both approaches can list S3 buckets, provided the identity has the necessary permissions.

# 3. How AWS CLI Authentication Works

When you execute an AWS CLI command, AWS needs to identify who is making the request.

For example:

```bash
aws s3 ls
```

AWS needs to know:

1. Who is requesting access?
2. Are the credentials valid?
3. Does that identity have permission to list S3 buckets?

For IAM user-based CLI access, we commonly use:

- Access Key ID
- Secret Access Key

## IAM User Credentials

| Credential | Purpose |
|---|---|
| Access Key ID | Identifies the access key |
| Secret Access Key | Used to sign AWS requests |

### Architecture

```text
          IAM USER
              |
              |
       Access Key ID
       Secret Access Key
              |
              v
           AWS CLI
              |
              |
         AWS API Request
              |
              v
            AWS IAM
              |
       Authentication
       Authorization
              |
              v
          AWS SERVICE
              |
              v
          AMAZON S3
```

**Important:** Authentication confirms who you are. Authorization determines what you are allowed to do.

# 4. AWS CLI Installation

## 4.1 Windows Installation

Download AWS CLI from the official AWS documentation:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

After installation, open PowerShell.

Verify:

```powershell
aws --version
```

Example output:

```text
aws-cli/2.x.x Python/3.x Windows/10 exe/AMD64
```

## 4.2 Linux Installation

For Amazon Linux 2023:

```bash
sudo dnf install awscli -y
```

Verify:

```bash
aws --version
```

For other Linux distributions, use the official AWS CLI installation instructions.

# 5. IAM User Access Using AWS CLI

To access AWS through CLI using an IAM user, we need:

1. An IAM user.
2. Required IAM permissions.
3. An access key.
4. AWS CLI installed.
5. AWS CLI configured with credentials.

### Example

We will create:

| Configuration | Value |
|---|---|
| IAM User | `binil-cli` |
| Access Type | CLI |
| Permission | AmazonS3ReadOnlyAccess |
| Region | `us-east-1` |
| Tool | AWS CLI |

The user will be able to perform permitted S3 read operations.

# 6. Practical Lab: Configure IAM User CLI Access

## Step 1: Create an IAM User

Open:

```text
AWS Console
    |
    v
IAM
    |
    v
Users
    |
    v
Create user
```

Enter:

```text
User name: binil-cli
```

Create the user.

For CLI-only access, the user does not need a console password.

## Step 2: Attach Permissions

Open:

```text
IAM
  |
  v
Users
  |
  v
binil-cli
  |
  v
Permissions
  |
  v
Add permissions
```

Select:

```text
Attach policies directly
```

Search for:

```text
AmazonS3ReadOnlyAccess
```

Select the policy and create the user.

### What Does This Policy Allow?

It provides AWS-managed S3 read-only permissions.

For example:

- Read permitted S3 objects.
- List permitted S3 buckets.
- Perform other S3 read-only operations covered by the policy.

It is not restricted to a single bucket.

## Step 3: Create an Access Key

Open:

```text
IAM
  |
  v
Users
  |
  v
binil-cli
  |
  v
Security credentials
  |
  v
Access keys
  |
  v
Create access key
```

Select the use case:

```text
Command Line Interface (CLI)
```

Acknowledge the recommendation and create the access key.

AWS displays:

```text
Access Key ID: AKIAEXAMPLE
Secret Access Key: EXAMPLESECRET
```

These are illustrative values only.

Save the credentials securely.

**Important:**

- The secret access key is shown only when created.
- Never share it.
- Never upload it to GitHub.
- Do not put it in your README file.

## Step 4: Configure AWS CLI

Open PowerShell or your terminal.

Run:

```bash
aws configure
```

Enter the requested information:

```text
AWS Access Key ID: YOUR_ACCESS_KEY
AWS Secret Access Key: YOUR_SECRET_KEY
Default region name: us-east-1
Default output format: json
```

AWS CLI stores the configuration locally.

## Step 5: Verify the IAM User

Run:

```bash
aws sts get-caller-identity
```

Example output:

```json
{
    "UserId": "AIDAEXAMPLE",
    "Account": "111111111111",
    "Arn": "arn:aws:iam::111111111111:user/binil-cli"
}
```

This confirms which identity is being used.

## Step 6: List S3 Buckets

Run:

```bash
aws s3 ls
```

If the user has the required permissions, the buckets will be listed.

## Step 7: Test S3 Permissions

Try listing objects in an existing bucket:

```bash
aws s3 ls s3://your-existing-bucket/
```

This should work if the user has the required access.

Now try uploading a file:

```bash
echo "Hello AWS CLI" > test.txt

aws s3 cp test.txt s3://your-existing-bucket/
```

Expected result:

```text
AccessDenied
```

Why?

Because `AmazonS3ReadOnlyAccess` does not allow uploading objects.

This verifies that IAM permissions are working.

**Note:** Other applicable policies, such as bucket policies and explicit Deny statements, can also affect the result.

# 7. AWS CLI Configuration Files

When you run:

```bash
aws configure
```

AWS CLI creates two configuration files.

## 7.1 Credentials File

Location:

**Windows:**

```text
C:\Users\YourUsername\.aws\credentials
```

**Linux:**

```text
~/.aws/credentials
```

Example:

```ini
[default]
aws_access_key_id = AKIAEXAMPLE
aws_secret_access_key = EXAMPLESECRET
```

This file stores credentials.

## 7.2 Config File

Location:

**Windows:**

```text
C:\Users\YourUsername\.aws\config
```

**Linux:**

```text
~/.aws/config
```

Example:

```ini
[default]
region = us-east-1
output = json
```

This file stores configuration settings.

### Difference Between Credentials and Config

| Credentials File | Config File |
|---|---|
| Stores access keys | Stores region |
| Stores secret access key | Stores output format |
| Supports named credential profiles | Supports named configuration profiles |

# 8. AWS CLI Named Profiles

Imagine you work with two AWS accounts:

- Development Account
- Production Account

Instead of repeatedly changing credentials, you can configure separate profiles.

## Step 1: Create Development Profile

```bash
aws configure --profile dev
```

Enter development credentials and settings.

## Step 2: Create Production Profile

```bash
aws configure --profile prod
```

Enter production credentials and settings.

## Example Credentials File

```ini
[dev]
aws_access_key_id = DEV_ACCESS_KEY
aws_secret_access_key = DEV_SECRET_KEY

[prod]
aws_access_key_id = PROD_ACCESS_KEY
aws_secret_access_key = PROD_SECRET_KEY
```

## Example Config File

```ini
[profile dev]
region = us-east-1
output = json

[profile prod]
region = ap-south-1
output = json
```

## Step 3: Use Development Profile

```bash
aws sts get-caller-identity --profile dev
```

## Step 4: Use Production Profile

```bash
aws sts get-caller-identity --profile prod
```

### Easy Example

```text
             AWS CLI
                |
        +-------+-------+
        |               |
      DEV             PROD
     Profile          Profile
        |               |
        v               v
   Development      Production
     Account          Account
```

Named profiles help manage multiple AWS accounts from one machine.

# 9. AWS CLI Access Using IAM Roles

So far, we have used IAM user access keys.

But what if an EC2 instance needs AWS CLI access?

We should prefer an IAM Role instead of storing permanent access keys on EC2.

## Example: EC2 Needs S3 Access

Imagine a Python application running on EC2 needs to upload files to S3.

Instead of storing access keys in the application, attach an IAM Role to the EC2 instance.

### Architecture

```text
         EC2 Instance
               |
               v
            IAM Role
               |
               v
       Temporary Credentials
               |
               v
            AWS CLI
               |
               v
           Amazon S3
```

## Steps

1. Create an IAM Role.
2. Select AWS service as the trusted entity.
3. Select EC2 as the use case.
4. Attach the required S3 permission policy.
5. Attach the role to the EC2 instance.
6. Connect to EC2.
7. Execute AWS CLI commands.

Verify:

```bash
aws sts get-caller-identity
```

List S3 buckets, if permitted:

```bash
aws s3 ls
```

No permanent access keys need to be configured manually.

### Why Is This Better?

| IAM User Access Keys | EC2 IAM Role |
|---|---|
| Long-term credentials | Temporary credentials |
| Keys must be stored securely | Credentials provided through the instance role |
| Rotation must be managed | Temporary credentials are refreshed by AWS |
| Risk of key exposure | Avoids storing long-term keys on EC2 |

# 10. IAM User vs IAM Role CLI Access

| Feature | IAM User Access Keys | IAM Role |
|---|---|---|
| Credentials | Long-term keys | Temporary credentials |
| Configuration | `aws configure` | Role-based credential delivery |
| Common use | Local CLI access | EC2 and other workloads |
| Rotation | Must be managed | Temporary credentials refresh through supported providers |
| Security | Keys must be protected | Avoids storing long-term keys on workloads |

# 11. Important AWS CLI Commands

## General Commands

| Command | Purpose |
|---|---|
| `aws --version` | Check CLI version |
| `aws configure` | Configure default credentials |
| `aws configure --profile dev` | Configure named profile |
| `aws configure list` | Show active CLI configuration |
| `aws configure list-profiles` | List configured profiles |
| `aws sts get-caller-identity` | Identify current identity |

## S3 Commands

| Command | Purpose |
|---|---|
| `aws s3 ls` | List S3 buckets |
| `aws s3 mb s3://bucket-name` | Create a bucket |
| `aws s3 rb s3://bucket-name` | Delete an empty bucket |
| `aws s3 cp file.txt s3://bucket-name/` | Upload a file |
| `aws s3 cp s3://bucket-name/file.txt .` | Download a file |
| `aws s3 rm s3://bucket-name/file.txt` | Delete an object |

## EC2 Commands

List EC2 instances:

```bash
aws ec2 describe-instances --region us-east-1
```

## IAM Commands

List IAM users:

```bash
aws iam list-users
```

List IAM roles:

```bash
aws iam list-roles
```

**Remember:** These commands work only when the current identity has the required permissions.

# 12. Common AWS CLI Errors

| Error | Possible Reason |
|---|---|
| `Unable to locate credentials` | No credentials found |
| `InvalidClientTokenId` | Invalid or unrecognized access key |
| `SignatureDoesNotMatch` | Incorrect secret key or signing configuration |
| `AccessDenied` | Identity does not have required permission |
| `ExpiredToken` | Temporary credentials expired |
| `Could not connect to the endpoint URL` | Network, region or endpoint issue |

# 13. Security Best Practices

1. Never share access keys.
2. Never commit AWS credentials to GitHub.
3. Enable MFA for human IAM users.
4. Follow the principle of least privilege.
5. Prefer IAM Roles for EC2 and other AWS workloads.
6. Rotate and deactivate unnecessary access keys.
7. Use separate named profiles for different accounts.
8. Never use root credentials for routine CLI operations.
9. Use temporary credentials wherever possible.
10. Store credentials in approved secure credential stores.

# 14. Interview Questions

### 1. What is AWS CLI?

AWS CLI is a command-line tool used to interact with AWS services.

### 2. How does AWS CLI authenticate an IAM user?

Using an Access Key ID and Secret Access Key, along with other required configuration.

### 3. What is `aws configure`?

It is a command used to configure AWS CLI credentials, default region and output format.

### 4. Where are AWS CLI credentials stored?

In the `.aws/credentials` file by default.

### 5. What is the difference between credentials and config files?

The credentials file stores access keys. The config file stores settings such as region and output format.

### 6. What is a named profile?

A named profile allows us to maintain separate AWS CLI configurations for different accounts or identities.

### 7. How do you verify which IAM identity is being used?

```bash
aws sts get-caller-identity
```

### 8. Should we use IAM user access keys on EC2?

Generally, no. We should attach an IAM Role to EC2 to provide temporary credentials.

### 9. What happens if an IAM user has no S3 permissions?

S3 requests requiring permissions will be denied unless another applicable policy grants access.

### 10. What is the difference between AWS CLI and AWS Console?

The Console uses a graphical interface, while AWS CLI uses terminal commands.

### 11. What is the purpose of the Access Key ID?

It identifies an access key used for AWS programmatic authentication.

### 12. What is the purpose of the Secret Access Key?

It is used to cryptographically sign AWS requests.

### 13. Can we access multiple AWS accounts using AWS CLI?

Yes. We can use named profiles or role-based access.

### 14. Why should EC2 use an IAM Role?

It avoids storing long-term access keys on the instance and provides temporary credentials.

---

# 15. Lab Completion Checklist

- [ ] Installed AWS CLI.
- [ ] Verified CLI installation.
- [ ] Created IAM user `binil-cli`.
- [ ] Attached S3 ReadOnly policy.
- [ ] Created an access key.
- [ ] Configured AWS CLI using `aws configure`.
- [ ] Verified identity using `aws sts get-caller-identity`.
- [ ] Listed S3 buckets.
- [ ] Tested S3 read access.
- [ ] Tested upload and confirmed Access Denied.
- [ ] Learned named profiles.
- [ ] Understood EC2 IAM Role-based CLI access.

# 16. Quick Revision

| Topic | Key Point |
|---|---|
| AWS CLI | Manage AWS using terminal commands |
| Access Key ID | Identifies the access key |
| Secret Access Key | Signs AWS requests |
| `aws configure` | Configures AWS CLI |
| Credentials File | Stores credentials |
| Config File | Stores region and output settings |
| Named Profile | Manages multiple CLI configurations |
| IAM Role | Provides temporary permissions |
| STS | Issues temporary credentials |
| `get-caller-identity` | Identifies current AWS identity |

---

## Important Points to Remember

- AWS CLI is a tool, not an IAM permission.
- IAM decides whether AWS CLI requests are allowed.
- IAM user CLI access commonly uses access keys.
- `aws configure` sets up CLI credentials and defaults.
- Named profiles support multiple configurations.
- EC2 should use an IAM Role instead of permanent access keys.
- Always follow the principle of least privilege.
