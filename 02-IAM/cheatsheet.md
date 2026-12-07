# IAM Cheat Sheet

Quick revision for all IAM topics and labs.

---

## What is IAM?
> **Controls who can sign in (authentication) and what they can do (authorization).**

![How IAM works](images/iam-how-it-works.svg)

| Step | Question | Result |
|---|---|---|
| Authentication | Who are you? | Identity confirmed |
| Authorization | What can you do? | Allow or Deny, from policies |

IAM is global and has no extra charge. Default = **deny**. Explicit **Deny always wins**.

---

## Core entities

| Entity | Meaning | Credentials |
|---|---|---|
| **Root user** | Account owner, unrestricted. Use rarely, protect with MFA | Email + password |
| **User** | Person or app | Password (console) and/or access keys (CLI/API/SDK) |
| **Group** | Collection of users sharing permissions. No groups inside groups | None |
| **Role** | Temporary permissions, assumed via STS | Temporary only |
| **Policy** | JSON document that allows or denies | n/a |

![IAM core entities](images/iam-entities.svg)

---

## Roles and STS

| Item | Value |
|---|---|
| Process | Request AssumeRole > STS gives temporary credentials > use them > session expires, re-assume |
| Credentials | Access key + secret key + session token |
| Default session | **1 hour** (3600 s) |
| Minimum / maximum | **15 minutes** / **12 hours** (if the role allows) |
| Uses | AWS service access, federated users, cross-account, least-privilege elevation |
| Assuming a new role | You **lose** previous permissions and get only the new role's |

---

## Policies

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-bucket/*"
  }]
}
```

| Type | Created by | Reusable |
|---|---|---|
| AWS managed (`AmazonS3ReadOnlyAccess`) | AWS | Yes |
| Customer managed | You | Yes |
| Inline | You | No, one identity only |
| Resource-based (S3 bucket policy) | You | Attached to a resource |

**Permission boundary** = the maximum permissions. Never grants. Effective = identity policy AND boundary.

![Policy evaluation](images/iam-policy-evaluation.svg)

---

## Best practices

- MFA on root, no daily use of root
- One IAM user per person
- Permissions via **groups** or roles
- Least privilege
- Strong password policy
- Roles instead of access keys for services
- **Never** commit keys to GitHub

---

## Labs at a glance

| Lab | Goal | Key idea |
|---|---|---|
| [01](labs/lab-01-secure-account-and-users.md) | Secure account, users, keys, force MFA | Password policy: 10 chars, upper/lower/number/special, history 3, age 45 days |
| [02](labs/lab-02-ec2-permission-boundary.md) | EC2User may start/stop only Production | Boundary with tag condition + explicit Deny on Terminate |
| [03](labs/lab-03-cross-account-s3-sts.md) | Account-1 users read an S3 bucket in Account-2 | Trust policy in Account-2 + `sts:AssumeRole` policy in Account-1 |

## Must-remember terms

| Term | Meaning |
|---|---|
| MFA | Second proof of identity |
| STS | Service that issues temporary credentials |
| ARN | Unique name of an AWS resource |
| Least privilege | Only the permissions needed |
| Trust policy | Who can assume the role |
| Explicit deny | Always overrides allow |

Test yourself with the [quiz](quiz.md).
