# 02 - AWS Account Root User

When you create an AWS account, the **first identity is the Root User**.

- Signed in with the **email and password** used when creating the account
- Has **full, unrestricted access** to all AWS services and resources
- Think of it as the **owner of the business**: ultimate authority

## Best practices

| Do | Why |
|---|---|
| **Do not use the root user for daily tasks** | If its credentials are stolen, the whole account is compromised |
| **Use it only for limited account-level tasks** | See the list below |
| **Turn on MFA for the root user** *(added by me)* | Adds a second proof of identity. This is Step 1 of [Lab 01](labs/lab-01-secure-account-and-users.md) |
| **Do not create access keys for root** | Keys for an all-powerful account are a big risk |

## Tasks that need the root user (from your slides)

- Changing the root user email address
- Updating the AWS Support Plan
- Restoring certain security features

## Root user vs IAM user

| | Root user | IAM user |
|---|---|---|
| **Created** | With the AWS account | By an administrator |
| **Permissions** | Unrestricted, cannot be limited | Only what policies allow |
| **Use for** | Rare account-level tasks | Daily work |
| **Count** | One per account | Many |

## Summary

> Root user = the account owner with full access. Protect it with MFA and use it as little as possible. Do daily work with IAM users.

**Previous:** [01 - What is IAM](01-what-is-iam.md) | **Next:** [03 - IAM Users](03-iam-users.md)
