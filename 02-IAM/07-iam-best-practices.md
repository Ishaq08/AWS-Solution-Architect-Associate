# 07 - IAM Best Practices

Everything recommended in your slides and lab sheet, in one checklist.

## Secure your AWS account (Lab 01, Part 1)

| # | Practice | Why |
|---|---|---|
| 1 | **Activate MFA on the root account** | Stolen password alone cannot open the account |
| 2 | **Create individual IAM users** | No shared credentials. Easy to remove access |
| 3 | **Use groups to assign permissions** | One place to manage permissions |
| 4 | **Apply an IAM password policy** | Enforces strong passwords |

## Password policy used in Lab 01

| Setting | Value |
|---|---|
| Minimum length | 10 characters |
| Uppercase letters | Required |
| Lowercase letters | Required |
| Numbers | Required |
| Special characters | Required |
| Password history | 3 (cannot reuse the last 3 passwords) |
| Password age | 45 days (password expires) |

## From the slides

- Do **not** use the root user for daily tasks
- Create **one IAM user per person**
- Assign permissions through **groups or roles**
- **Enforce MFA**
- Follow **least privilege**
- Use **roles** for temporary access and AWS services

## Added by me

- **Never put access keys in code, screenshots or GitHub.** This matters for your repo.
- **Use roles instead of access keys** for EC2, Lambda and other services.
- **Rotate access keys** regularly, and delete keys that are not used.
- **Review permissions** now and then and remove what is not needed.
- **Use permission boundaries** to cap what delegated admins can grant.

## Summary

> MFA on root, one user per person, permissions via groups, roles for services, least privilege, strong password policy, and never leak keys.

**Previous:** [06 - IAM Policies](06-iam-policies.md) | **Next:** [Lab 01 - Secure Account and Users](labs/lab-01-secure-account-and-users.md)
