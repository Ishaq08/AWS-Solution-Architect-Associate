# Lab 01 - Secure the Account and Manage IAM Users

**Prerequisite:** access to your AWS account.

## What you will practise

1. Secure the AWS account (MFA, individual users, groups, password policy)
2. Create IAM users with **console access** and with **programmatic access**
3. Enable and disable console access for a user
4. Regenerate a lost secret access key

![IAM user access types](../images/iam-access-types.svg)

## ToDo List 1: Secure the account

### Task 1.1 - Activate MFA on the root account

1. Sign in to the AWS Console as the **root user**.
2. Click your account name (top right) > **Security credentials**.
3. Under **Multi-factor authentication (MFA)**, click **Assign MFA device**.
4. Choose **Authenticator app**, scan the QR code with an app such as Google Authenticator or Microsoft Authenticator, and enter two consecutive codes.
5. Confirm that the MFA device is listed.

![MFA Enabled](../screenshots/lab-01/01-root-mfa-enabled.png)

### Task 1.2 - Create the password policy

Go to **IAM > Account settings > Password policy > Edit > Custom**, then set:

| Setting | Value |
|---|---|
| Minimum password length | 10 characters |
| Require uppercase letters | Yes |
| Require lowercase letters | Yes |
| Require numbers | Yes |
| Require special characters | Yes |
| Prevent password reuse (history) | 3 |
| Password expiration (age) | 45 days |

![Password Policy](../screenshots/lab-01/02-password-policy.png)

---

## ToDo List 2: Users with web console access

> Note from the sheet: these users get **web console access only** (no access keys).

First note your account's sign-in URL on the IAM dashboard (you can set an account alias to make it shorter).

| # | Task | How |
|---|---|---|
| 1 | Create **User1** with **no permissions** | Users > Create user. Console access on. Skip permissions |
| 2 | Create **User2** with **Admin** permissions | Attach the `AdministratorAccess` policy directly to the user |
| 3 | Create **User3** with **read-only** access across the account | Attach `ReadOnlyAccess` |
| 4 | Create **User4** with full permissions on the **IAM service** | Attach `IAMFullAccess` |
| 5 | Create **User5** with full permissions on **EC2** | Attach `AmazonEC2FullAccess` |
| 6 | Create a group called **Admin Group** with admin privileges | IAM > User groups > Create group > attach `AdministratorAccess` |
| 7 | Add **User1** to Admin Group (making him an administrator) | Group > Users > Add users |
| 8 | Create **User6** and add him to Admin Group | Choose "Add user to group" while creating the user |
| 9 | Create **User7** and **copy the permissions from User3** | Choose "Copy permissions" and select User3 |
| 10 | **Reset the password** of User4 | User4 > Security credentials > Manage console access > set a new password |

📸 **Shot 3:** the Users list with User1 to User7.
📸 **Shot 4:** User2's Permissions tab showing `AdministratorAccess`.
📸 **Shot 5:** Admin Group page showing the policy and members (User1, User6).
📸 **Shot 6:** User7's permissions matching User3.
📸 **Shot 7:** User4 password reset confirmation (hide the password).

### Check your understanding

- User1 started with **no permissions**. After step 7, what can User1 do? (Anything an administrator can, because the group gives admin permissions.)
- Why did User7 get the same permissions as User3 even though no policy was attached to User7 by hand? (The permissions were copied.)

---

## ToDo List 3: Users with programmatic access

| # | Task | Command / action |
|---|---|---|
| 1 | Create **User11** with full admin permissions | Attach `AdministratorAccess`. Create an access key (use case: CLI) |
| 2 | Install the **AWS CLI** | From `https://aws.amazon.com/cli` |
| 3 | Configure User11 | `aws configure` and enter the access key ID, secret key, default Region and output format |
| 4 | Check connectivity | `aws s3 ls` |
| 5 | Regenerate a new access key and secret key for User11 | User11 > Security credentials > Create access key, then **deactivate** the old key |
| 6 | Reconfigure the CLI with the new keys | Run `aws configure` again |

*(Added by me)* A handy extra check: `aws sts get-caller-identity` shows which identity the CLI is using.

📸 **Shot 8:** the "access key created" step. **Blur the secret key and the key ID.**
📸 **Shot 9:** terminal showing `aws configure` (keys hidden) and the `aws s3 ls` result.
📸 **Shot 10:** User11 Security credentials showing the new key active and the old key inactive.
📸 **Shot 11:** terminal after reconfiguring, with `aws s3 ls` or `get-caller-identity` working.

> If you lose a secret key, you cannot view it again. Create a new key, update your CLI, then delete the old key.

---

## ToDo List 4: Change access types

| # | Task | How |
|---|---|---|
| 1 | Change **User1** from web console access to **programmatic access** | Disable console access, then create an access key |
| 2 | Give **User11** web console access while **keeping** programmatic access | Enable console access (set a password) and leave the access key as it is |

📸 **Shot 12:** User1 Security credentials showing console access **disabled** and an access key created.
📸 **Shot 13:** User11 showing console access **enabled** and the access key still active.

---

## ToDo List 5: Force MFA

**Goal:** an IAM user must have MFA enabled, or they cannot use any AWS service.

1. Create the policy **ForceMFA** from [`policies/force-mfa-policy.json`](policies/force-mfa-policy.json) (IAM > Policies > Create policy > JSON). *(Adapted from the pattern in the AWS documentation.)*
2. Attach it to a test group or user, **together with** the permissions they normally have.
3. Sign in as that user **without MFA** and try to open a service such as EC2 or S3: you should see "not authorized" errors.
4. Add an MFA device for the user, sign out, sign in with MFA, and confirm access works.

**How it works:** the last statement is a `Deny` with the condition `aws:MultiFactorAuthPresent = false`. An explicit Deny beats any Allow (see [06](../06-iam-policies.md)). The other statements let the user set up their own MFA device, otherwise they could never fix the problem.

📸 **Shot 14:** the ForceMFA policy attached to the group or user.
📸 **Shot 15:** the access denied error when signed in without MFA.

---

## Clean up

- Delete test users and access keys you no longer need (especially User11 and its keys).
- Leave **root MFA** and the **password policy** turned on.

## Screenshot checklist

| # | Save as (in `screenshots/lab-01/`) | What to capture |
|---|---|---|
| 1 | `01-root-mfa-enabled.png` | Root Security credentials with MFA assigned |
| 2 | `02-password-policy.png` | Password policy settings |
| 3 | `03-users-list.png` | Users User1 to User7 |
| 4 | `04-user2-admin-policy.png` | User2 with AdministratorAccess |
| 5 | `05-admin-group.png` | Admin Group: policy and members |
| 6 | `06-user7-copied-permissions.png` | User7 permissions (copied from User3) |
| 7 | `07-user4-password-reset.png` | Password reset confirmation |
| 8 | `08-user11-access-key-created.png` | Access key created page (blurred) |
| 9 | `09-aws-configure-s3-ls.png` | Terminal: configure and `aws s3 ls` |
| 10 | `10-user11-new-key-old-inactive.png` | New key active, old key inactive |
| 11 | `11-cli-after-reconfigure.png` | CLI working with the new key |
| 12 | `12-user1-console-disabled-key-created.png` | User1 changed to programmatic |
| 13 | `13-user11-console-enabled.png` | User11 with console and keys |
| 14 | `14-force-mfa-policy.png` | ForceMFA policy attached |
| 15 | `15-access-denied-without-mfa.png` | Denied error without MFA |

After saving a screenshot, add it to this file, for example:

```markdown
![Root MFA enabled](../screenshots/lab-01/01-root-mfa-enabled.png)
```

## What I learned

**Back to:** [README](../README.md) | **Next:** [Lab 02 - EC2 Permission Boundary](lab-02-ec2-permission-boundary.md)
