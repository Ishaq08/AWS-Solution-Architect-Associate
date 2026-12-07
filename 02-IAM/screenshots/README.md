# Screenshot Guide

Put your lab screenshots here. Each lab has a numbered checklist at the end of its file with the exact file names.

```
screenshots/
├── lab-01/   (15 screenshots)
├── lab-02/   (10 screenshots)
└── lab-03/   (11 screenshots)
```

## How to take good screenshots

1. **Crop** to the useful part (the page title plus the thing you are proving).
2. Use **PNG**, and keep names in the format `NN-what-it-shows.png`.
3. Capture the **result**, not only the form: a success message, a denied error, or the list after creating something.
4. Take a "before and after" where it helps, e.g. denied first, then allowed after a change.
5. Add a **one-line caption** under each image in the lab file saying what it proves.

## 🔒 What to hide before you push to GitHub

| Hide | Why |
|---|---|
| **Access key ID and secret access key** | Anyone can use them. Delete the key if it ever leaked |
| **12-digit account IDs** | Reveals your account |
| **Email addresses** | Privacy |
| **Passwords and MFA QR codes or secret keys** | Anyone could sign in |
| **Console sign-in URL with your account ID** | Same as the account ID |

Use **blur or a solid black box**, not a light highlight that can be reversed. If a real key appears in a screenshot, **delete that key in IAM** even after blurring.

## How to show them in the lab files

After saving a screenshot, add this line under the matching step:

```markdown
![Root MFA enabled](../screenshots/lab-01/01-root-mfa-enabled.png)
```

## Bonus ideas

- A short **"What I learned"** section under each lab
- A **before and after** screenshot for the permission boundary
- A **Policy Simulator** result for Lab 02
- A screenshot of the **IAM dashboard** security recommendations
