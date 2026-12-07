# 03 - IAM Users

An **IAM user** is an identity in AWS that represents **a person or an application** interacting with AWS resources.

## What a user consists of

![IAM user access types](images/iam-access-types.svg)

| Credential | Used for |
|---|---|
| **Username + password** | AWS Management Console (web) |
| **Access keys** (access key ID + secret access key) | CLI, API and SDK |

A user can have one or both. A new user has **no permissions** until you give them some.

## Best practices

1. **Create an individual IAM user for each person**, even if they need the same permissions. This prevents sharing credentials and makes it easy to remove or change access when someone leaves.
2. **Assign permissions through groups or roles**, not directly to each user. This is easier to manage in large teams.
3. **Enforce MFA** (multi-factor authentication) for better security.
4. **Follow the principle of least privilege:** give only the permissions a user needs.

## Managing users (used in the labs)


| Task | Where in the console |
|---|---|
| Create a user | IAM > Users > Create user |
| Give console access | Tick "Provide user access to the AWS Management Console" and set a password |
| Create access keys | User > Security credentials > Create access key |
| Disable console access | User > Security credentials > Console access > Manage > Disable |
| Reset a password | User > Security credentials > Console access > Manage > set new password |
| Copy permissions | When creating a user: "Copy permissions" from an existing user |

## Lost secret access key?

The secret access key is shown **only once**, when the key is created. You cannot view it again. The fix:

1. Create a **new** access key for the user
2. Update your CLI or app with the new key
3. **Deactivate**, then delete, the old key

(A user can have at most 2 access keys, so delete the old one when done.) This is ToDo List 3 in [Lab 01](labs/lab-01-secure-account-and-users.md).

## Summary

> An IAM user is a person or app with its own credentials: password for the console, access keys for CLI/API/SDK. One user per person, permissions through groups, MFA on, least privilege.

**Previous:** [02 - Root User](02-root-user.md) | **Next:** [04 - IAM Groups](04-iam-groups.md)
