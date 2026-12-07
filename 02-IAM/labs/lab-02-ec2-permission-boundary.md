# Lab 02 - Start/Stop Only Production EC2 Instances (Permission Boundary)


## Scenario

You are a **Cloud Administrator**. Your manager wants a junior engineer (**EC2User**) to be able to **start and stop only Production EC2 instances**.

The junior engineer must **not**:
- start or stop **non-Production** instances
- **terminate** any instance

![Lab 02: EC2User and the permission boundary](../images/lab-ec2-permission-boundary.svg)

## The idea in one picture

![Permission boundary](../images/iam-permission-boundary.svg)

- The **identity policy** (`ec2-basic-access.json`) is broad: Describe, Start, Stop on everything.
- The **permission boundary** (`EC2UserPermissionBoundary`) narrows it: Start/Stop only where the tag `Environment=Production`, and Terminate is denied.
- **Effective permissions = the overlap.** The boundary on its own grants nothing.

---

## Step 1: Create the IAM user EC2User

1. IAM > Users > **Create user**, name `EC2User`.
2. Give console access with a password.
3. Do **not** attach permissions yet.

📸 **Shot 1:** EC2User created.

## Step 2: Create the permission boundary policy

1. IAM > Policies > **Create policy** > **JSON** tab.
2. Paste [`policies/ec2-user-permission-boundary.json`](policies/ec2-user-permission-boundary.json).
3. Name it **EC2UserPermissionBoundary**.

What it contains:

| Statement | Meaning |
|---|---|
| Allow `DescribeInstances`, `DescribeInstanceStatus` on `*` | EC2User can view instances |
| Allow `StartInstances`, `StopInstances` **if** `ec2:ResourceTag/Environment = Production` | Start/stop only Production |
| **Deny** `TerminateInstances` on `*` | Nobody with this boundary can terminate |

📸 **Shot 2:** the boundary policy JSON in the policy editor (or the saved policy page).

Then set it on the user: **IAM > Users > EC2User > Permissions tab > Permissions boundary > Set permissions boundary** > choose `EC2UserPermissionBoundary`.

📸 **Shot 4:** the Permissions boundary section showing the boundary is set.

## Step 3: Attach the IAM policy (basic EC2 permissions)

1. Create a policy from [`policies/ec2-basic-access.json`](policies/ec2-basic-access.json) and name it, for example, **EC2BasicAccess** (view, start, stop).
2. Attach it to **EC2User**.

📸 **Shot 3:** EC2User's permissions showing the attached policy.

## Step 4: Launch two EC2 instances

| Instance | Tag key | Tag value |
|---|---|---|
| Instance 1 | `Environment` | `Production` |
| Instance 2 | `Environment` | `Development` |

Use a free-tier instance type. The tag key and value are **case-sensitive**: `Environment` and `Production` must match the policy exactly.

📸 **Shot 5:** the Instances list with both instances (show the Name and tags).
📸 **Shot 6:** the Tags tab of the Production instance.

---

## Step 5: Test as EC2User

Sign in to the console as **EC2User** (using the account's sign-in URL).

| Test | Action | Expected result |
|---|---|---|
| 1 | View the instances | Both visible |
| 2 | **Stop** the Production instance, then **Start** it | **Works** |
| 3 | **Stop** the Development instance | **Denied**: "You are not authorized to perform this operation" |
| 4 | **Terminate** either instance | **Denied** (explicit Deny) |

You may see other panels in the EC2 console show errors. That is expected: the boundary only allows two Describe actions.

📸 **Shot 7:** stopping/starting the Production instance succeeds.
📸 **Shot 8:** the denied message for the Development instance.
📸 **Shot 9:** the denied message for terminate.

### Optional: IAM Policy Simulator *(suggestion)*

The **IAM Policy Simulator** lets you test "can EC2User do X?" without touching real resources. It is a good screenshot for your repo.

📸 **Shot 10 (optional):** Policy Simulator showing `StopInstances` allowed for the Production-tagged resource and denied otherwise.

---

## Why does this work?

1. The identity policy allows Start/Stop on all instances.
2. The boundary allows Start/Stop **only** on Production-tagged ones.
3. AWS gives only the **overlap**, so Development is denied.
4. For Terminate: the identity policy does not allow it, **and** the boundary has an explicit Deny. An explicit Deny can never be overridden.

*(Added by me)* Another way to get the same result is to put the tag condition directly in the identity policy. A boundary is most useful when you let someone else create roles or users and want to cap what they can grant.

## Clean up

Terminate both instances (as admin), then delete EC2User and the two policies to avoid costs and clutter.

## Screenshot checklist

| # | Save as (in `screenshots/lab-02/`) | What to capture |
|---|---|---|
| 1 | `01-ec2user-created.png` | EC2User in the Users list |
| 2 | `02-boundary-policy-json.png` | Boundary policy JSON |
| 3 | `03-ec2user-permissions.png` | Attached identity policy |
| 4 | `04-boundary-set-on-user.png` | Permissions boundary section |
| 5 | `05-two-instances-tags.png` | Production and Development instances |
| 6 | `06-production-tag-detail.png` | Tags tab of the Production instance |
| 7 | `07-prod-stop-start-ok.png` | Production stop/start works |
| 8 | `08-dev-stop-denied.png` | Development stop denied |
| 9 | `09-terminate-denied.png` | Terminate denied |
| 10 | `10-policy-simulator.png` | (Optional) Policy Simulator result |



**Previous:** [Lab 01](lab-01-secure-account-and-users.md) | **Next:** [Lab 03 - Cross-Account S3 Access](lab-03-cross-account-s3-sts.md)
