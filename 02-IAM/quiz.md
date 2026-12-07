# IAM Quiz

Click an answer to see if it is correct. Covers all 7 IAM topics and the 3 labs.

**How to use it:** read the question, pick an option, and click it to reveal the result. Keep a tally, then check your score at the bottom.

> The click-to-reveal feature works on GitHub (it uses HTML `<details>` tags).

---

## 01 - What is IAM

### Question 1

**What does IAM authentication answer?**

<details>
<summary>A) What can you do?</summary>

❌ **Not quite.** Authentication confirms the identity of whoever is accessing AWS.

</details>

<details>
<summary>B) Who are you?</summary>

✅ **Correct!** Authentication confirms the identity of whoever is accessing AWS.

</details>

<details>
<summary>C) Where is your data stored?</summary>

❌ **Not quite.** Authentication confirms the identity of whoever is accessing AWS.

</details>

<details>
<summary>D) How much does it cost?</summary>

❌ **Not quite.** Authentication confirms the identity of whoever is accessing AWS.

</details>

---

### Question 2

**A user can start and stop EC2 but cannot delete an S3 bucket. Which IAM step decides this?**

<details>
<summary>A) Authentication</summary>

❌ **Not quite.** Authorization checks permissions and decides which actions are allowed or denied.

</details>

<details>
<summary>B) Virtualization</summary>

❌ **Not quite.** Authorization checks permissions and decides which actions are allowed or denied.

</details>

<details>
<summary>C) Authorization</summary>

✅ **Correct!** Authorization checks permissions and decides which actions are allowed or denied.

</details>

<details>
<summary>D) Billing</summary>

❌ **Not quite.** Authorization checks permissions and decides which actions are allowed or denied.

</details>

---

### Question 3

**Which of these is NOT an entity that can be authenticated by IAM?**

<details>
<summary>A) Users</summary>

❌ **Not quite.** Users, roles and federated identities authenticate. A hypervisor is virtualization software.

</details>

<details>
<summary>B) Roles</summary>

❌ **Not quite.** Users, roles and federated identities authenticate. A hypervisor is virtualization software.

</details>

<details>
<summary>C) Federated identities</summary>

❌ **Not quite.** Users, roles and federated identities authenticate. A hypervisor is virtualization software.

</details>

<details>
<summary>D) Hypervisors</summary>

✅ **Correct!** Users, roles and federated identities authenticate. A hypervisor is virtualization software.

</details>

---

## 02 - Root User

### Question 4

**Which statement about the root user is correct?**

<details>
<summary>A) It has full, unrestricted access to the account</summary>

✅ **Correct!** The root user is the first identity, signed in with the account email and password, with unrestricted access.

</details>

<details>
<summary>B) It can be limited with a policy like any user</summary>

❌ **Not quite.** The root user is the first identity, signed in with the account email and password, with unrestricted access.

</details>

<details>
<summary>C) It is created by an administrator later</summary>

❌ **Not quite.** The root user is the first identity, signed in with the account email and password, with unrestricted access.

</details>

<details>
<summary>D) It has no password</summary>

❌ **Not quite.** The root user is the first identity, signed in with the account email and password, with unrestricted access.

</details>

---

### Question 5

**Which task needs the root user?**

<details>
<summary>A) Launching an EC2 instance</summary>

❌ **Not quite.** Changing the root email, updating the Support Plan and restoring certain security features are root-only tasks.

</details>

<details>
<summary>B) Changing the root user email address</summary>

✅ **Correct!** Changing the root email, updating the Support Plan and restoring certain security features are root-only tasks.

</details>

<details>
<summary>C) Creating an IAM group</summary>

❌ **Not quite.** Changing the root email, updating the Support Plan and restoring certain security features are root-only tasks.

</details>

<details>
<summary>D) Creating an S3 bucket</summary>

❌ **Not quite.** Changing the root email, updating the Support Plan and restoring certain security features are root-only tasks.

</details>

---

### Question 6

**What is the best practice for the root user?**

<details>
<summary>A) Use it for all daily work</summary>

❌ **Not quite.** If root credentials are stolen, the whole account is compromised.

</details>

<details>
<summary>B) Share it with the team</summary>

❌ **Not quite.** If root credentials are stolen, the whole account is compromised.

</details>

<details>
<summary>C) Do not use it for daily tasks, and protect it with MFA</summary>

✅ **Correct!** If root credentials are stolen, the whole account is compromised.

</details>

<details>
<summary>D) Create access keys for it</summary>

❌ **Not quite.** If root credentials are stolen, the whole account is compromised.

</details>

---

## 03 - IAM Users

### Question 7

**An IAM user for the AWS CLI uses:**

<details>
<summary>A) Username and password only</summary>

❌ **Not quite.** Access keys (access key ID and secret) are for CLI, API and SDK. Username and password are for the console.

</details>

<details>
<summary>B) Access keys</summary>

✅ **Correct!** Access keys (access key ID and secret) are for CLI, API and SDK. Username and password are for the console.

</details>

<details>
<summary>C) A hypervisor</summary>

❌ **Not quite.** Access keys (access key ID and secret) are for CLI, API and SDK. Username and password are for the console.

</details>

<details>
<summary>D) A bucket policy</summary>

❌ **Not quite.** Access keys (access key ID and secret) are for CLI, API and SDK. Username and password are for the console.

</details>

---

### Question 8

**Why create one IAM user per person, even if their permissions are the same?**

<details>
<summary>A) It is cheaper</summary>

❌ **Not quite.** Individual users avoid credential sharing and let you change or remove one person's access.

</details>

<details>
<summary>B) It is required by law</summary>

❌ **Not quite.** Individual users avoid credential sharing and let you change or remove one person's access.

</details>

<details>
<summary>C) It speeds up the internet</summary>

❌ **Not quite.** Individual users avoid credential sharing and let you change or remove one person's access.

</details>

<details>
<summary>D) It prevents shared credentials and makes it easy to remove access</summary>

✅ **Correct!** Individual users avoid credential sharing and let you change or remove one person's access.

</details>

---

### Question 9

**What is the principle of least privilege?**

<details>
<summary>A) Give only the permissions needed, nothing more</summary>

✅ **Correct!** Users should get just enough access to do their job.

</details>

<details>
<summary>B) Give everyone admin access</summary>

❌ **Not quite.** Users should get just enough access to do their job.

</details>

<details>
<summary>C) Give permissions only to the root user</summary>

❌ **Not quite.** Users should get just enough access to do their job.

</details>

<details>
<summary>D) Never give permissions</summary>

❌ **Not quite.** Users should get just enough access to do their job.

</details>

---

### Question 10

**You lost the secret access key of User11. What should you do?**

<details>
<summary>A) View it again in the console</summary>

❌ **Not quite.** The secret key is shown only once. Create a new key, update your CLI and remove the old key.

</details>

<details>
<summary>B) Ask AWS Support to email it</summary>

❌ **Not quite.** The secret key is shown only once. Create a new key, update your CLI and remove the old key.

</details>

<details>
<summary>C) Create a new access key and delete the old one</summary>

✅ **Correct!** The secret key is shown only once. Create a new key, update your CLI and remove the old key.

</details>

<details>
<summary>D) Delete the user's password</summary>

❌ **Not quite.** The secret key is shown only once. Create a new key, update your CLI and remove the old key.

</details>

---

## 04 - IAM Groups

### Question 11

**Which statement about IAM groups is true?**

<details>
<summary>A) A group can contain other groups</summary>

❌ **Not quite.** Groups contain users only. A user can belong to multiple groups.

</details>

<details>
<summary>B) Groups cannot contain other groups, only users</summary>

✅ **Correct!** Groups contain users only. A user can belong to multiple groups.

</details>

<details>
<summary>C) A user can belong to only one group</summary>

❌ **Not quite.** Groups contain users only. A user can belong to multiple groups.

</details>

<details>
<summary>D) Groups have passwords</summary>

❌ **Not quite.** Groups contain users only. A user can belong to multiple groups.

</details>

---

### Question 12

**A cashier becomes an Inventory Specialist. What is the easiest IAM change?**

<details>
<summary>A) Create a new AWS account</summary>

❌ **Not quite.** Moving the user removes the old group permissions and grants the new group's permissions.

</details>

<details>
<summary>B) Edit every policy by hand</summary>

❌ **Not quite.** Moving the user removes the old group permissions and grants the new group's permissions.

</details>

<details>
<summary>C) Move the user to the Inventory group</summary>

✅ **Correct!** Moving the user removes the old group permissions and grants the new group's permissions.

</details>

<details>
<summary>D) Give the user root access</summary>

❌ **Not quite.** Moving the user removes the old group permissions and grants the new group's permissions.

</details>

---

### Question 13

**A policy attached to a group applies to:**

<details>
<summary>A) Only the first user</summary>

❌ **Not quite.** All users in the group inherit its permissions.

</details>

<details>
<summary>B) Only the root user</summary>

❌ **Not quite.** All users in the group inherit its permissions.

</details>

<details>
<summary>C) Nobody</summary>

❌ **Not quite.** All users in the group inherit its permissions.

</details>

<details>
<summary>D) Every user in the group</summary>

✅ **Correct!** All users in the group inherit its permissions.

</details>

---

## 05 - IAM Roles

### Question 14

**Which is true about IAM roles?**

<details>
<summary>A) They have no passwords or access keys</summary>

✅ **Correct!** Roles use temporary credentials and can be assumed by trusted entities.

</details>

<details>
<summary>B) They have a permanent password</summary>

❌ **Not quite.** Roles use temporary credentials and can be assumed by trusted entities.

</details>

<details>
<summary>C) They belong to one person only</summary>

❌ **Not quite.** Roles use temporary credentials and can be assumed by trusted entities.

</details>

<details>
<summary>D) They cannot be used by AWS services</summary>

❌ **Not quite.** Roles use temporary credentials and can be assumed by trusted entities.

</details>

---

### Question 15

**Which is a typical use of an IAM role?**

<details>
<summary>A) Letting the root user sign in</summary>

❌ **Not quite.** Roles let AWS services access other services without long-term credentials.

</details>

<details>
<summary>B) An EC2 instance accessing S3 without stored credentials</summary>

✅ **Correct!** Roles let AWS services access other services without long-term credentials.

</details>

<details>
<summary>C) Storing a password</summary>

❌ **Not quite.** Roles let AWS services access other services without long-term credentials.

</details>

<details>
<summary>D) Creating billing reports</summary>

❌ **Not quite.** Roles let AWS services access other services without long-term credentials.

</details>

---

### Question 16

**Which service provides the temporary credentials when you assume a role?**

<details>
<summary>A) EC2</summary>

❌ **Not quite.** AWS Security Token Service (STS) issues the temporary credentials.

</details>

<details>
<summary>B) S3</summary>

❌ **Not quite.** AWS Security Token Service (STS) issues the temporary credentials.

</details>

<details>
<summary>C) AWS STS</summary>

✅ **Correct!** AWS Security Token Service (STS) issues the temporary credentials.

</details>

<details>
<summary>D) CloudFront</summary>

❌ **Not quite.** AWS Security Token Service (STS) issues the temporary credentials.

</details>

---

### Question 17

**What is the default duration of temporary credentials for an assumed role?**

<details>
<summary>A) 15 minutes</summary>

❌ **Not quite.** Default 1 hour (3600 seconds). Minimum 15 minutes, maximum 12 hours if the role allows it.

</details>

<details>
<summary>B) 12 hours</summary>

❌ **Not quite.** Default 1 hour (3600 seconds). Minimum 15 minutes, maximum 12 hours if the role allows it.

</details>

<details>
<summary>C) 24 hours</summary>

❌ **Not quite.** Default 1 hour (3600 seconds). Minimum 15 minutes, maximum 12 hours if the role allows it.

</details>

<details>
<summary>D) 1 hour</summary>

✅ **Correct!** Default 1 hour (3600 seconds). Minimum 15 minutes, maximum 12 hours if the role allows it.

</details>

---

### Question 18

**What is the maximum session duration (if the role is configured for it)?**

<details>
<summary>A) 12 hours</summary>

✅ **Correct!** Up to 12 hours (43,200 seconds).

</details>

<details>
<summary>B) 1 hour</summary>

❌ **Not quite.** Up to 12 hours (43,200 seconds).

</details>

<details>
<summary>C) 15 minutes</summary>

❌ **Not quite.** Up to 12 hours (43,200 seconds).

</details>

<details>
<summary>D) 7 days</summary>

❌ **Not quite.** Up to 12 hours (43,200 seconds).

</details>

---

### Question 19

**When you assume a new role, what happens to your previous permissions?**

<details>
<summary>A) You keep all of them</summary>

❌ **Not quite.** Like the coffee shop worker who changes stations, you give up the old access and gain the new.

</details>

<details>
<summary>B) You lose them and get only the new role's permissions</summary>

✅ **Correct!** Like the coffee shop worker who changes stations, you give up the old access and gain the new.

</details>

<details>
<summary>C) They double</summary>

❌ **Not quite.** Like the coffee shop worker who changes stations, you give up the old access and gain the new.

</details>

<details>
<summary>D) They move to the root user</summary>

❌ **Not quite.** Like the coffee shop worker who changes stations, you give up the old access and gain the new.

</details>

---

## 06 - IAM Policies

### Question 20

**In what format are IAM policies written?**

<details>
<summary>A) XML</summary>

❌ **Not quite.** IAM policies are JSON documents.

</details>

<details>
<summary>B) YAML</summary>

❌ **Not quite.** IAM policies are JSON documents.

</details>

<details>
<summary>C) JSON</summary>

✅ **Correct!** IAM policies are JSON documents.

</details>

<details>
<summary>D) CSV</summary>

❌ **Not quite.** IAM policies are JSON documents.

</details>

---

### Question 21

**Which element says whether a policy allows or denies?**

<details>
<summary>A) Resource</summary>

❌ **Not quite.** Effect is either Allow or Deny.

</details>

<details>
<summary>B) Effect</summary>

✅ **Correct!** Effect is either Allow or Deny.

</details>

<details>
<summary>C) Version</summary>

❌ **Not quite.** Effect is either Allow or Deny.

</details>

<details>
<summary>D) Principal</summary>

❌ **Not quite.** Effect is either Allow or Deny.

</details>

---

### Question 22

**What happens when one policy allows an action and another policy explicitly denies it?**

<details>
<summary>A) Allow wins</summary>

❌ **Not quite.** An explicit Deny always overrides any Allow.

</details>

<details>
<summary>B) The newest policy wins</summary>

❌ **Not quite.** An explicit Deny always overrides any Allow.

</details>

<details>
<summary>C) It depends on the user's name</summary>

❌ **Not quite.** An explicit Deny always overrides any Allow.

</details>

<details>
<summary>D) Deny wins</summary>

✅ **Correct!** An explicit Deny always overrides any Allow.

</details>

---

### Question 23

**Which policy type is predefined by AWS, e.g. AmazonS3ReadOnlyAccess?**

<details>
<summary>A) AWS managed policy</summary>

✅ **Correct!** AWS managed policies are created and maintained by AWS.

</details>

<details>
<summary>B) Inline policy</summary>

❌ **Not quite.** AWS managed policies are created and maintained by AWS.

</details>

<details>
<summary>C) Resource-based policy</summary>

❌ **Not quite.** AWS managed policies are created and maintained by AWS.

</details>

<details>
<summary>D) Customer managed policy</summary>

❌ **Not quite.** AWS managed policies are created and maintained by AWS.

</details>

---

### Question 24

**An inline policy is:**

<details>
<summary>A) Shared by all accounts</summary>

❌ **Not quite.** Inline policies are tied to one identity.

</details>

<details>
<summary>B) Embedded in a single user, group or role and not reusable</summary>

✅ **Correct!** Inline policies are tied to one identity.

</details>

<details>
<summary>C) Always created by AWS</summary>

❌ **Not quite.** Inline policies are tied to one identity.

</details>

<details>
<summary>D) Attached to an S3 bucket</summary>

❌ **Not quite.** Inline policies are tied to one identity.

</details>

---

### Question 25

**An S3 bucket policy is an example of a:**

<details>
<summary>A) Inline policy</summary>

❌ **Not quite.** Resource-based policies attach directly to resources like S3 buckets, SNS topics, SQS queues and Lambda functions.

</details>

<details>
<summary>B) AWS managed policy</summary>

❌ **Not quite.** Resource-based policies attach directly to resources like S3 buckets, SNS topics, SQS queues and Lambda functions.

</details>

<details>
<summary>C) Resource-based policy</summary>

✅ **Correct!** Resource-based policies attach directly to resources like S3 buckets, SNS topics, SQS queues and Lambda functions.

</details>

<details>
<summary>D) Permission boundary</summary>

❌ **Not quite.** Resource-based policies attach directly to resources like S3 buckets, SNS topics, SQS queues and Lambda functions.

</details>

---

### Question 26

**What does a permission boundary do?**

<details>
<summary>A) Grants admin access</summary>

❌ **Not quite.** A boundary caps permissions. It never grants anything on its own.

</details>

<details>
<summary>B) Deletes users</summary>

❌ **Not quite.** A boundary caps permissions. It never grants anything on its own.

</details>

<details>
<summary>C) Encrypts data</summary>

❌ **Not quite.** A boundary caps permissions. It never grants anything on its own.

</details>

<details>
<summary>D) Sets the maximum permissions an identity can have</summary>

✅ **Correct!** A boundary caps permissions. It never grants anything on its own.

</details>

---

## Labs

### Question 27

**Lab 02: EC2User tries to stop the Development instance. Why is it denied?**

<details>
<summary>A) The boundary allows Start/Stop only on instances tagged Environment=Production</summary>

✅ **Correct!** The boundary's Allow has a condition on the tag, so the Development instance is outside it.

</details>

<details>
<summary>B) EC2User has no password</summary>

❌ **Not quite.** The boundary's Allow has a condition on the tag, so the Development instance is outside it.

</details>

<details>
<summary>C) The instance is already stopped</summary>

❌ **Not quite.** The boundary's Allow has a condition on the tag, so the Development instance is outside it.

</details>

<details>
<summary>D) Development instances cannot be stopped</summary>

❌ **Not quite.** The boundary's Allow has a condition on the tag, so the Development instance is outside it.

</details>

---

### Question 28

**Lab 02: Why can EC2User never terminate an instance?**

<details>
<summary>A) Terminate does not exist</summary>

❌ **Not quite.** An explicit Deny cannot be overridden by any Allow.

</details>

<details>
<summary>B) The boundary has an explicit Deny for TerminateInstances</summary>

✅ **Correct!** An explicit Deny cannot be overridden by any Allow.

</details>

<details>
<summary>C) The instance is too old</summary>

❌ **Not quite.** An explicit Deny cannot be overridden by any Allow.

</details>

<details>
<summary>D) The tag is lowercase</summary>

❌ **Not quite.** An explicit Deny cannot be overridden by any Allow.

</details>

---

### Question 29

**Lab 03: Which action must the group's inline policy allow to use the role in the other account?**

<details>
<summary>A) s3:GetObject</summary>

❌ **Not quite.** The group needs permission to call sts:AssumeRole on the role ARN.

</details>

<details>
<summary>B) ec2:StartInstances</summary>

❌ **Not quite.** The group needs permission to call sts:AssumeRole on the role ARN.

</details>

<details>
<summary>C) sts:AssumeRole</summary>

✅ **Correct!** The group needs permission to call sts:AssumeRole on the role ARN.

</details>

<details>
<summary>D) iam:CreateUser</summary>

❌ **Not quite.** The group needs permission to call sts:AssumeRole on the role ARN.

</details>

---

### Question 30

**Lab 03: In which account is S3ReadRole created?**

<details>
<summary>A) Account-1, where the users are</summary>

❌ **Not quite.** The role lives in the account that owns the resource, and it trusts Account-1.

</details>

<details>
<summary>B) Account-2, which owns the bucket</summary>

✅ **Correct!** The role lives in the account that owns the resource, and it trusts Account-1.

</details>

<details>
<summary>C) Both at once</summary>

❌ **Not quite.** The role lives in the account that owns the resource, and it trusts Account-1.

</details>

<details>
<summary>D) Neither</summary>

❌ **Not quite.** The role lives in the account that owns the resource, and it trusts Account-1.

</details>

---

### Question 31

**Lab 01 ToDo 5: which condition key checks if the user signed in with MFA?**

<details>
<summary>A) aws:SourceIp</summary>

❌ **Not quite.** The ForceMFA policy denies everything unless aws:MultiFactorAuthPresent is true.

</details>

<details>
<summary>B) aws:username</summary>

❌ **Not quite.** The ForceMFA policy denies everything unless aws:MultiFactorAuthPresent is true.

</details>

<details>
<summary>C) aws:Region</summary>

❌ **Not quite.** The ForceMFA policy denies everything unless aws:MultiFactorAuthPresent is true.

</details>

<details>
<summary>D) aws:MultiFactorAuthPresent</summary>

✅ **Correct!** The ForceMFA policy denies everything unless aws:MultiFactorAuthPresent is true.

</details>

---

### Question 32

**Lab 01: 'Password history 3' in the password policy means:**

<details>
<summary>A) Passwords last 3 days</summary>

❌ **Not quite.** Password history (prevent reuse) stops a user from reusing their last 3 passwords.

</details>

<details>
<summary>B) The last 3 passwords cannot be reused</summary>

✅ **Correct!** Password history (prevent reuse) stops a user from reusing their last 3 passwords.

</details>

<details>
<summary>C) 3 users can share a password</summary>

❌ **Not quite.** Password history (prevent reuse) stops a user from reusing their last 3 passwords.

</details>

<details>
<summary>D) 3 failed logins lock the account</summary>

❌ **Not quite.** Password history (prevent reuse) stops a user from reusing their last 3 passwords.

</details>

---

## Your score

| Score | Level |
|---|---|
| 29-32 | Excellent: ready for the next topic |
| 23-28 | Good: review the topics you missed |
| 16-22 | Fair: reread the notes and try again |
| Below 16 | Start again from [01 - What is IAM](01-what-is-iam.md) |
