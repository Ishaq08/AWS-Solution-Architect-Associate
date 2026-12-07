# 04 - IAM Groups

An **IAM group** is a **collection of IAM users**. Permissions are assigned to the group, and every user in it **inherits** those permissions.

![IAM groups: coffee shop example](images/iam-groups.svg)

## Key points

- Groups simplify permission management
- One policy attached to a group applies to **all** users in it
- A user can belong to **multiple groups**
- **Groups cannot contain other groups**, only users

## The coffee shop example (from your slides)

- Instead of giving each cashier permissions one by one, the owner creates a **Cashiers** group
- All cashier users are added to it and **automatically get cashier permissions**
- If one cashier becomes an Inventory Specialist, the owner **moves the user to the Inventory group**: old permissions are removed and new ones are granted

## Groups in the labs

| Lab task | What it shows |
|---|---|
| Create **Admin Group** with the AdministratorAccess policy, add user1 and user6 | Users in the group get admin privileges across the account |
| Create **EC2ReadersGroup** with AmazonEC2ReadOnlyAccess | Group-based permissions in the cross-account lab |

## Group vs attaching to each user *(added by me)*

| | Policy on each user | Policy on a group |
|---|---|---|
| **Adding a new employee** | Attach policies again | Add to the group |
| **Changing permissions** | Edit every user | Edit one policy |
| **Mistakes** | Easy to forget someone | Consistent |

## Summary

> A group is a container of users that share permissions. Attach policies to groups, add users to groups, and move users between groups when their job changes.

**Previous:** [03 - IAM Users](03-iam-users.md) | **Next:** [05 - IAM Roles](05-iam-roles.md)
