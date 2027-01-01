# Static Website Hosting & Automated CI/CD Pipeline (AWS)

[![Deploy Static Website to AWS](https://github.com/navamanim/aws-static-site-cicd/actions/workflows/deploy.yml/badge.svg)](https://github.com/navamanim/aws-static-site-cicd/actions/workflows/deploy.yml)

Automated static website deployment using **GitHub Actions**, **Amazon S3 (private + versioned)**, and **Amazon CloudFront (HTTPS via Origin Access Control)** — built for near-\$0 cost on the AWS Free Plan.

## Live Site
- **CloudFront HTTPS URL:** *(to be added after AWS account verification)*
- **S3 Bucket:** `rahul-static-site-cicd` (`ap-south-1`, private, Versioning enabled)

## Architecture

```mermaid
flowchart LR
  Dev["Developer Push (main)"] --> GH["GitHub Repository"]
  GH --> GHA["GitHub Actions Workflow"]
  GHA -->|"aws s3 sync --delete"| S3["Amazon S3 (Private + Versioned)"]
  GHA -->|"CreateInvalidation /*"| CF["Amazon CloudFront (OAC + HTTPS)"]
  Users["Global Users"] -->|"HTTPS"| CF
  CF -->|"Origin Access Control"| S3
```

## Security & Cost Controls
- **Zero-Spend Budget:** `practice-zero-spend` alert configured in AWS Budgets.
- **Private S3 Bucket:** Block all public access ON; accessible publicly only through CloudFront OAC.
- **Least-Privilege CI/CD User:** Dedicated IAM user (`rahul`) with `StaticSiteCICDDeployPolicy` (scoped strictly to S3 deploy + CloudFront invalidation) and an explicit `Deny` guardrail blocking Organizations, IAM Identity Center, Control Tower, and account-level changes.
- **No Paid Add-ons:** GitHub Actions replaces CodePipeline; CloudFront's default `*.cloudfront.net` HTTPS domain avoids Route 53 hosted zone / domain charges.

## Steps Completed
1. Created AWS Budgets zero-spend alert (`practice-zero-spend`).
2. Created private, versioned S3 bucket (`rahul-static-site-cicd`) in `ap-south-1`.
3. Created GitHub repository (`navamanim/aws-static-site-cicd`) with static site (`index.html`).
4. Replaced broad `PowerUserAccess` on IAM user `rahul` with `StaticSiteCICDDeployPolicy` (retaining explicit `Deny` guardrails) and stored credentials in GitHub Repository Secrets.
5. Created `.github/workflows/deploy.yml` to sync files to S3 and invalidate CloudFront cache automatically on push to `main`.
6. Tested automated deployment (`v1.0` → `v2.0`) and confirmed S3 Versioning retains prior objects for rollback.
7. *(Pending AWS verification)* Create CloudFront distribution with OAC, add `CLOUDFRONT_DISTRIBUTION_ID` secret, and verify live HTTPS URL & cache invalidation.

## Rollback Verification
With S3 Bucket Versioning enabled, prior versions of `index.html` (`v1.0`) remain stored in S3 and can be restored by downloading/restoring the previous version object or reverting the commit on `main`.
