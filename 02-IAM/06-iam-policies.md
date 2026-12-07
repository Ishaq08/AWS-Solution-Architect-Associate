# 06 - IAM Policies

An **IAM policy** is a **JSON document** that **allows or denies** permissions to AWS services and resources.

**Purpose:** control *who* can access AWS resources, and define *what actions* they can perform on *which resources*.

**Example use:** allow a user to access all S3 buckets in the account, **or** restrict access to just one bucket.

---

## Anatomy of a policy

![Anatomy of an IAM policy](images/iam-policy-anatomy.svg)

| Element | Meaning |
|---|---|
| **Version** | Policy language version (always `2012-10-17`) |
| **Effect** | `Allow` or `Deny` |
| **Action** | What can be done, such as `s3:GetObject` |
| **Resource** | Which resource it applies to (an ARN) |
| **Condition** *(optional)* | When the rule applies, e.g. only for resources with a certain tag |

## Example from your slides

A coffee shop owner hires a cashier who only needs to view receipts stored in one S3 bucket, `AWSDOC-EXAMPLE-BUCKET`:

```json
{
  "Version": "2012-10-17",
  "Statement": {
    "Effect": "Allow",
    "Action": "s3:ListObject",
    "Resource": "arn:aws:s3:::AWSDOC-EXAMPLE-BUCKET"
  }
}
```

- **Effect: Allow** grants permission
- **Action** lets the user list/view objects in S3
- **Resource** limits it to this one bucket

> **Correction to check with your instructor:** `s3:ListObject` is not a real S3 action name in AWS. To list the objects in a bucket the action is **`s3:ListBucket`** (resource = the bucket ARN), and to read the files inside you need **`s3:GetObject`** (resource = `bucket/*`). A working version:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::AWSDOC-EXAMPLE-BUCKET" },
    { "Effect": "Allow", "Action": "s3:GetObject",  "Resource": "arn:aws:s3:::AWSDOC-EXAMPLE-BUCKET/*" }
  ]
}
```

## Least privilege (best practice)

Give users **only the permissions they need to do their job, and nothing more.** Start with few permissions and add more when needed.

## Types of IAM policies

![Types of IAM policies](images/iam-policy-types.svg)

| Type | Created by | Attached to | Reusable? | Example |
|---|---|---|---|---|
| **1. AWS managed** | AWS | Users, groups, roles | Yes | `AmazonS3ReadOnlyAccess` |
| **2. Customer managed** | You | Users, groups, roles | Yes | Access only to the `my-company-logs` bucket |
| **3. Inline** | You | **One** user, group or role | **No** | Start/stop EC2 only, for one user |
| **4. Resource-based** | You | A **resource** (not an identity) | n/a | S3 bucket policy, SNS, SQS, Lambda |

## How AWS decides: allow or deny
*(Added by me.)*

![How AWS decides allow or deny](images/iam-policy-evaluation.svg)

1. Everything is **denied by default** (implicit deny)
2. An **Allow** in a policy grants access
3. An **explicit Deny always wins** over any Allow

## Permission boundaries

A **permission boundary** is an advanced feature that sets the **maximum permissions** an IAM user or role can ever have. It **does not grant** permissions by itself. The user's **effective permissions** are the overlap of the identity policy and the boundary.

![Permission boundary](images/iam-permission-boundary.svg)

You will build one in [Lab 02 - EC2 Permission Boundary](labs/lab-02-ec2-permission-boundary.md).

## Common AWS managed policies in your labs

| Policy | Gives |
|---|---|
| `AdministratorAccess` | Full access to everything |
| `ReadOnlyAccess` | Read-only access across the account |
| `IAMFullAccess` | Full access to the IAM service |
| `AmazonEC2FullAccess` | Full access to EC2 |
| `AmazonEC2ReadOnlyAccess` | View EC2 resources |
| `AmazonS3ReadOnlyAccess` | Read-only access to all S3 buckets |

## Summary

> A policy is a JSON document: Effect, Action, Resource (and optional Condition). Four types: AWS managed, customer managed, inline and resource-based. Default deny, explicit deny wins, and a permission boundary caps the maximum.

**Previous:** [05 - IAM Roles](05-iam-roles.md) | **Next:** [07 - IAM Best Practices](07-iam-best-practices.md)
