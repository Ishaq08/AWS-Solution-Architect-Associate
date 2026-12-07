# 02 - IAM: Identity and Access Management

Notes, labs, diagrams and a quiz for AWS IAM (Module 1, Week 1 of the AWS Cloud Practitioner / Solutions Architect Associate program).

## Topics

| # | Topic | Diagram |
|---|---|---|
| 01 | [What is IAM?](01-what-is-iam.md) | ![](images/iam-how-it-works.svg) |
| 02 | [Root User](02-root-user.md) | Best practices |
| 03 | [IAM Users](03-iam-users.md) | Console vs programmatic access |
| 04 | [IAM Groups](04-iam-groups.md) | Coffee shop example |
| 05 | [IAM Roles](05-iam-roles.md) | AssumeRole and STS flow |
| 06 | [IAM Policies](06-iam-policies.md) | Anatomy, types, evaluation, permission boundary |
| 07 | [IAM Best Practices](07-iam-best-practices.md) | Checklist |

## Labs

| Lab | Topic |
|---|---|
| [Lab 01](labs/lab-01-secure-account-and-users.md) | Secure the account, users, access keys, force MFA (ToDo Lists 1 to 5) |
| [Lab 02](labs/lab-02-ec2-permission-boundary.md) | Permission boundary: start/stop only Production EC2 |
| [Lab 03](labs/lab-03-cross-account-s3-sts.md) | Cross-account S3 access with an IAM role and STS |

Policy files for the labs are in [`labs/policies/`](labs/policies/). Add your screenshots to [`screenshots/`](screenshots/README.md).

## Revision

- [Cheat sheet](cheatsheet.md)
- [Quiz](quiz.md): 32 click-to-reveal questions

## Learning path

```mermaid
flowchart LR
    A[What is IAM] --> B[Root user] --> C[Users] --> D[Groups] --> E[Roles] --> F[Policies] --> G[Best practices] --> H[Labs 01 to 03]
```
