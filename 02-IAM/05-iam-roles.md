# 05 - IAM Roles

An **IAM role** is an identity with specific permissions that **trusted entities can assume temporarily**. Unlike users, roles have **no passwords or access keys**. They use temporary security credentials instead.

## Key features

- No long-term credentials: temporary credentials only
- Can be assumed by AWS services such as **EC2, Lambda or ECS**
- **Cross-account access:** grant access to AWS accounts outside your own
- Fine-grained permissions through attached policies
- Not tied to one person: any trusted entity (AWS service, external user, another account) can assume it

## Key uses of roles

| Use | Example |
|---|---|
| **AWS service access** | An EC2 instance reads an S3 bucket without storing credentials |
| **Federated user access** | Google, Active Directory or SAML users access AWS without IAM users |
| **Cross-account access** | One AWS account securely accesses resources in another |
| **Least-privilege access** | Users temporarily assume elevated permissions instead of holding them permanently |

> **Best practice:** use roles when access should be **temporary**, not long-term.

## The coffee shop scenario (from your slides)

An employee rotates between workstations: register, inventory system, online orders. They don't keep access to every station at once. When they move, they **give up previous access and gain new access**.

Roles work the same way. When someone **assumes a new role, they lose their previous permissions** and get only the permissions of the new role.

## How a role is assumed (AssumeRole and STS)

**AssumeRole** means switching to a role to temporarily gain its permissions. Think of it as **"borrowing permissions" for a limited time**. It is done through the **AWS Security Token Service (STS)**.

![How an IAM role is assumed](images/iam-role-assume.svg)

1. A **trusted entity** (user, AWS service or another account) requests to assume the role
2. **STS** provides temporary credentials (access key, secret key and session token)
3. The entity uses the credentials to interact with AWS services
4. When the session expires, the entity must **re-assume** the role

## Duration of temporary credentials

| | Duration |
|---|---|
| **Default** | 1 hour (3600 seconds) |
| **Minimum** | 15 minutes (900 seconds) |
| **Maximum** | 12 hours (43,200 seconds), only if the role allows a longer session |

## Two policies on a role 

| Policy type | Question it answers | Example |
|---|---|---|
| **Trust policy** | *Who* can assume this role? | "Account-1 may assume it" |
| **Permissions policy** | *What* can the role do once assumed? | "Read S3" |

You will write both in [Lab 03 - Cross-Account S3 Access](labs/lab-03-cross-account-s3-sts.md).

## Users vs roles 

| | User | Role |
|---|---|---|
| **Credentials** | Long-term (password, access keys) | Temporary, issued by STS |
| **Belongs to** | One person or app | Whoever assumes it |
| **Best for** | People who need a permanent login | Services, cross-account, temporary access |

## Summary

> A role is a temporary set of permissions that a trusted entity assumes through STS. No passwords or keys. Default session 1 hour (15 minutes to 12 hours).

**Previous:** [04 - IAM Groups](04-iam-groups.md) | **Next:** [06 - IAM Policies](06-iam-policies.md)
