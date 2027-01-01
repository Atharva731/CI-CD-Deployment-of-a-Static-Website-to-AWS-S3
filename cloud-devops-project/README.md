# CI/CD Deployment of a Static Website to AWS S3

A cafe website ("Chai Corner", fictional) that is checked and deployed automatically with GitHub Actions. GitHub logs in to AWS with an IAM role through OIDC, so no AWS access keys are stored anywhere.

## Architecture

```mermaid
flowchart LR
  U[Developer] -->|push / pull request| G[GitHub repo]
  G -->|CI| A[GitHub Actions]
  A -->|assume role via OIDC| I[IAM Role]
  I -->|upload files| S[S3 bucket]
  S -->|CD| W[Live website]
```

- Pull request: only CI runs (checks the website).
- Push or merge to `main`: CI runs, then CD uploads the website to S3.

## Folder structure

```
website/                  the website files
.github/workflows/        the CI/CD pipeline
aws/                      IAM and S3 policies
```

## Setup

You need a GitHub account, an AWS account and Git installed.

### 1. Push the code to GitHub

Create an empty repository on GitHub (without a README), then run this inside the project folder:

```bash
git init -b main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```

### 2. Copy your OIDC subject

Open the repo's **Actions** tab and open the first run. In the **CD** job, open **Show OIDC subject** and copy the text after `OIDC subject:`.

The run will **fail at the AWS login step**. That is expected, because AWS is not set up yet.

The value looks like `repo:name@12345/repo-name@67890:ref:refs/heads/main`. Older repositories may show it without the numbers. Copy exactly what you see. Many older tutorials show only the format without numbers, which does not match new repositories.

### 3. Create the S3 bucket

1. S3 > **Create bucket**. Pick a unique name and region `ap-south-1` (Mumbai).
2. Untick **Block all public access** and confirm the warning. This makes the site public, so keep only website files in this bucket.
3. Open the bucket > **Properties** > **Static website hosting** > Enable. Index document `index.html`, error document `error.html`.
4. **Permissions** > **Bucket policy**: paste `aws/bucket-policy.json` after replacing `YOUR_BUCKET_NAME`.

### 4. Add GitHub as an identity provider (once per AWS account)

IAM > **Identity providers** > **Add provider** > OpenID Connect

- Provider URL: `https://token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

### 5. Create the IAM role

1. IAM > **Roles** > **Create role** > **Custom trust policy**.
2. Paste `aws/trust-policy.json`. Replace `YOUR_ACCOUNT_ID` (12 digits, top right of the AWS console) and `PASTE_OIDC_SUBJECT_HERE` (from step 2).
3. Name the role `github-s3-deploy` and create it.
4. Open the role > **Add permissions** > **Create inline policy** > JSON. Paste `aws/permissions-policy.json` after replacing `YOUR_BUCKET_NAME`.
5. Copy the role **ARN**.

### 6. Add variables in GitHub

Repo > **Settings** > **Secrets and variables** > **Actions** > **Variables** tab

| Name | Value |
|---|---|
| `AWS_ROLE_ARN` | the role ARN from step 5 |
| `AWS_REGION` | `ap-south-1` |
| `S3_BUCKET` | your bucket name only |

### 7. Deploy

**Actions** > open the failed run > **Re-run all jobs**. When it turns green, open the website URL shown under the bucket's **Properties** > **Static website hosting**.

## Test the full flow with a pull request

```bash
git checkout -b change-menu
# edit website/index.html
git commit -am "Update menu"
git push -u origin change-menu
```

Open a pull request on GitHub. CI runs. Merge it, and CD updates the live site.

## If something fails

| Error | Check |
|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | The subject in the trust policy must match step 2 exactly |
| `Could not load credentials` | `AWS_ROLE_ARN` variable is missing or misspelled |
| `AccessDenied` during upload | Bucket name in the permissions policy and in `S3_BUCKET` |
| `403 Forbidden` on the website | Block Public Access (bucket and account level) and the bucket policy |
| CI fails on "Validate HTML" | Read the log; it gives the file and line |

## Explain it in an interview

- **CI** checks every change before it can reach the live site.
- **CD** uploads only from `main`, and only after CI passes.
- **OIDC** gives the pipeline short-lived credentials instead of stored access keys.
- **Least privilege:** the role can only list, upload and delete files in one bucket.

## Possible improvements

- CloudFront in front of S3 for HTTPS (the S3 website address is HTTP only).
- Create the AWS resources with Terraform.

## Clean up

When you are done, empty and delete the bucket and delete the IAM role, to avoid charges.
