# 01 - What is IAM?

> **IAM (Identity and Access Management) is the AWS service that controls who can sign in to your AWS account and what they are allowed to do.**

IAM works in two steps, and then uses **policies** as the rules.

![How AWS IAM works](images/iam-how-it-works.svg)

---

## 1. Authentication: "Who are you?"

Confirms the identity of the entity accessing AWS. The entity can be:

| Entity | How it proves identity |
|---|---|
| **Users** | Individuals with a username and password, or access keys |
| **Roles** | Temporary credentials for AWS services or external accounts |
| **Federated identities** | Single sign-on (SSO) through a corporate directory, Google, Facebook, etc. |

## 2. Authorization: "What can you do?"

After authentication, IAM checks permissions and decides which actions are **allowed or denied**.

**Example:** a user can start and stop an EC2 instance, but cannot delete an S3 bucket if they have not been given that permission.

## 3. Policies: the rules of access

Policies are JSON documents that say *which actions* are allowed or denied on *which resources*. See [06 - IAM Policies](06-iam-policies.md).

---

## The core entities

![IAM core entities](images/iam-entities.svg)

| Entity | One-line meaning | File |
|---|---|---|
| **Root user** | The account owner with unrestricted access | [02](02-root-user.md) |
| **User** | A person or application with its own credentials | [03](03-iam-users.md) |
| **Group** | A collection of users that share permissions | [04](04-iam-groups.md) |
| **Role** | A temporary set of permissions that can be assumed | [05](05-iam-roles.md) |
| **Policy** | A JSON document that allows or denies actions | [06](06-iam-policies.md) |

## Key facts

- IAM is a **global** service: it is not tied to one Region.
- IAM itself has **no extra charge**.
- It connects to the **Shared Responsibility Model** from the cloud basics folder: AWS secures the platform, and *you* are responsible for who has access to your account and resources.

## Summary

> Authentication = who are you. Authorization = what can you do. Policies = the rules. Everything starts denied until a policy allows it.

**Next:** [02 - Root User](02-root-user.md)
