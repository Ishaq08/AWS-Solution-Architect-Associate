# Lab 03 - Cross-Account S3 Access Using an IAM Role and STS

You need **two AWS accounts**: **Account-1** (users) and **Account-2** (bucket and role).

![Cross-account access with AssumeRole](../images/iam-cross-account.svg)

![How a role is assumed](../images/iam-role-assume.svg)

> Replace `<ACCOUNT-1-ID>` and `<ACCOUNT-2-ID>` with your 12-digit account IDs. **Never publish them** in screenshots or on GitHub.

---

## Part A: Account-1 (your primary account)

### Step 1: Create the group and users

1. Sign in to **Account-1**.
2. IAM > User groups > Create group **EC2ReadersGroup**.
3. Create two IAM users, **User1** and **User2** (console access), and add both to the group.

### Step 2: Attach a policy to the group

Attach the AWS managed policy **AmazonEC2ReadOnlyAccess** to `EC2ReadersGroup`.

📸 **Shot 1:** EC2ReadersGroup showing the two members and the attached policy.

---

## Part B: Account-2 (the account that owns the bucket)

### Step 3: Create an S3 bucket

Sign in to **Account-2** > S3 > Create bucket. Bucket names are **globally unique**, so choose your own, e.g. `account2-shared-bucket-<yourname>`. Upload a test file.

📸 **Shot 2:** the bucket with the test file.

### Step 4: Create the role for cross-account access

1. IAM > Roles > **Create role**.
2. Trusted entity type: **AWS account > Another AWS account**. Enter the **Account ID of Account-1**.
3. Attach the policy **AmazonS3ReadOnlyAccess**.
4. Name the role **S3ReadRole**.

*(Added by me)* The trust policy this creates looks like [`policies/s3-read-role-trust-policy.json`](policies/s3-read-role-trust-policy.json): it says "principals from Account-1 may call `sts:AssumeRole` on this role". Trusting the account lets Account-1 decide *which* of its users may assume it, using IAM policies (Step 5).

5. Open the role and copy its **ARN**: `arn:aws:iam::<ACCOUNT-2-ID>:role/S3ReadRole`.

📸 **Shot 3:** the trusted-entity step (hide the account ID).
📸 **Shot 4:** the role page with the S3 read-only permission.
📸 **Shot 5:** the Trust relationships tab (hide the account ID).

---

## Part C: Back to Account-1

### Step 5: Create the inline policy for the group

1. IAM > User groups > **EC2ReadersGroup** > Permissions > **Add permissions > Create inline policy**.
2. Service: **STS**. Action: **AssumeRole**.
3. Resource: the **ARN of S3ReadRole** from Account-2.
4. Save.

The JSON is in [`policies/group-assume-role-inline-policy.json`](policies/group-assume-role-inline-policy.json).

**Why both sides are needed:** Account-2's role says *"I trust Account-1"*, and Account-1's policy says *"this group is allowed to use that role"*. Without either one, the assume fails.

📸 **Shot 6:** the inline policy JSON (hide the account ID).

---

## Part D: Test with the users

### Step 6: Sign in as User1 and switch role

1. Sign in as **User1** in Account-1.
2. Top-right menu > **Switch role**.
3. Enter **Account ID**: Account-2's ID and **Role name**: `S3ReadRole`. Switch role.

📸 **Shot 7:** the Switch Role form (hide the account ID).

### Step 7: Check S3

Open **S3**. User1 should see the Account-2 bucket in **read-only** mode.

Extra tests *(added by me)*:
- Open the bucket and download or view the test file: allowed
- Try to **upload** or **delete** a file: **denied**
- Open **EC2** while switched: you **no longer have the EC2 read-only permission**, because assuming a role replaces your previous permissions (see the coffee shop scenario in [05](../05-iam-roles.md))

📸 **Shot 8:** the console banner showing you are using the role, with the bucket visible.
📸 **Shot 9:** objects listed in the bucket.
📸 **Shot 10:** the access denied message when uploading or deleting.

### Step 8: Repeat for User2

📸 **Shot 11:** User2 switched to the role and viewing the bucket.

---

## Role session duration

The role's temporary credentials last **1 hour by default** (15 minutes to 12 hours). After that, switch role again. See [05 - IAM Roles](../05-iam-roles.md).

## Troubleshooting

| Problem | Likely cause |
|---|---|
| "Cannot switch role" | Group inline policy missing, wrong role ARN, or the trust policy does not trust Account-1 |
| Bucket not visible | The role has no S3 permission, or you are not switched |
| Wrong account ID | Check both 12-digit IDs |

## Clean up

Delete the role, bucket and test users. Remove the inline policy.

## Screenshot checklist

| # | Save as (in `screenshots/lab-03/`) | What to capture |
|---|---|---|
| 1 | `01-ec2readers-group.png` | Group with members and policy |
| 2 | `02-account2-bucket.png` | Bucket and test file |
| 3 | `03-role-trusted-entity.png` | Another AWS account step (ID hidden) |
| 4 | `04-s3readrole-permissions.png` | Role with S3 read-only |
| 5 | `05-role-trust-relationship.png` | Trust relationships tab |
| 6 | `06-group-inline-assume-policy.png` | Inline policy JSON |
| 7 | `07-switch-role-form.png` | Switch role form |
| 8 | `08-switched-role-banner.png` | Banner showing the active role |
| 9 | `09-bucket-objects-readonly.png` | Objects visible |
| 10 | `10-upload-denied.png` | Write attempt denied |
| 11 | `11-user2-switched.png` | Same test with User2 |



**Previous:** [Lab 02](lab-02-ec2-permission-boundary.md) | **Back to:** [README](../README.md)
