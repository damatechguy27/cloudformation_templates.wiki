<html>
<body>
<!--StartFragment--><html><head></head><body><h1>AWS Organizations &amp; Control Tower Setup Guide</h1>
<p><strong>Landing Zone | Identity Center | Sandbox Account Deployment</strong></p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#1-overview--architecture">Overview &amp; Architecture</a></li>
<li><a href="https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#2-prerequisites">Prerequisites</a></li>
<li><a href="https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#3-setting-up-aws-organizations">Setting Up AWS Organizations</a></li>
<li><a href="https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#4-deploying-aws-control-tower-with-landing-zone">Deploying AWS Control Tower with Landing Zone</a></li>
<li><a href="https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#5-configuring-aws-iam-identity-center-sso">Configuring AWS IAM Identity Center (SSO)</a></li>
<li><a href="https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#6-deploying-a-sandbox-aws-account">Deploying a Sandbox AWS Account</a></li>
<li><a href="https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#7-landing-zone-drift-detection--remediation">Landing Zone Drift Detection &amp; Remediation</a></li>
<li><a href="https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#8-best-practices--governance">Best Practices &amp; Governance</a></li>
<li><a href="https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#9-troubleshooting-common-issues">Troubleshooting Common Issues</a></li>
</ol>
<hr>
<h2>1. Overview &amp; Architecture</h2>
<p>This guide covers the end-to-end process of setting up a multi-account AWS environment using AWS Organizations, AWS Control Tower, IAM Identity Center, and Account Factory. The goal is to establish a secure, governed, and scalable foundation for your AWS workloads.</p>
<h3>Architecture Overview</h3>

Component | Description
-- | --
Management Account | Root account that owns the Organization. Hosts Control Tower, billing, and SCPs.
Log Archive Account | Centralized logging for CloudTrail, Config, and other audit logs.
Audit Account | Security and compliance monitoring. Used by security teams for cross-account access.
Security OU | Organizational Unit containing the Log Archive and Audit accounts.
Sandbox OU | OU for developer experimentation and non-production workloads.
Identity Center | Centralized SSO for federated access across all accounts.

</body></html><!--EndFragment-->
</body>
</html># AWS Organizations & Control Tower Setup Guide

**Landing Zone | Identity Center | Sandbox Account Deployment**

---

## Table of Contents

1. [[Overview & Architecture](https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#1-overview--architecture)](#1-overview--architecture)
2. [[Prerequisites](https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#2-prerequisites)](#2-prerequisites)
3. [[Setting Up AWS Organizations](https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#3-setting-up-aws-organizations)](#3-setting-up-aws-organizations)
4. [[Deploying AWS Control Tower with Landing Zone](https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#4-deploying-aws-control-tower-with-landing-zone)](#4-deploying-aws-control-tower-with-landing-zone)
5. [[Configuring AWS IAM Identity Center (SSO)](https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#5-configuring-aws-iam-identity-center-sso)](#5-configuring-aws-iam-identity-center-sso)
6. [[Deploying a Sandbox AWS Account](https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#6-deploying-a-sandbox-aws-account)](#6-deploying-a-sandbox-aws-account)
7. [[Landing Zone Drift Detection & Remediation](https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#7-landing-zone-drift-detection--remediation)](#7-landing-zone-drift-detection--remediation)
8. [[Best Practices & Governance](https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#8-best-practices--governance)](#8-best-practices--governance)
9. [[Troubleshooting Common Issues](https://claude.ai/chat/7c73b1ce-d42c-46eb-8b41-4075d1a11c7c#9-troubleshooting-common-issues)](#9-troubleshooting-common-issues)

---

## 1. Overview & Architecture

This guide covers the end-to-end process of setting up a multi-account AWS environment using AWS Organizations, AWS Control Tower, IAM Identity Center, and Account Factory. The goal is to establish a secure, governed, and scalable foundation for your AWS workloads.

### Architecture Overview

| Component | Description |
|-----------|-------------|
| **Management Account** | Root account that owns the Organization. Hosts Control Tower, billing, and SCPs. |
| **Log Archive Account** | Centralized logging for CloudTrail, Config, and other audit logs. |
| **Audit Account** | Security and compliance monitoring. Used by security teams for cross-account access. |
| **Security OU** | Organizational Unit containing the Log Archive and Audit accounts. |
| **Sandbox OU** | OU for developer experimentation and non-production workloads. |
| **Identity Center** | Centralized SSO for federated access across all accounts. |

---

## 2. Prerequisites

### Account Requirements

- A standalone AWS account to serve as the Management Account (must not already be a member of an Organization).
- The management account should be a dedicated account — do not run production workloads in this account.
- Two unique email addresses for the Log Archive and Audit accounts (email+alias format works, e.g. `admin+logarchive@company.com`).
- Root account must have MFA enabled and a strong password.

### Permissions Required

- `AdministratorAccess` on the management account.
- Ability to create new AWS accounts.
- No existing AWS Config, CloudTrail, or AWS SSO setup in the management account (Control Tower will configure these).

### Region Selection

Choose your home Region before deploying Control Tower. This is the primary Region where Control Tower operates and **cannot be changed after deployment**. Governed Regions can be added later.

> ⚠️ Control Tower does not support all AWS Regions. Verify your chosen home Region is supported.

---

## 3. Setting Up AWS Organizations

AWS Organizations is the foundation for multi-account management. Control Tower builds on top of Organizations, but understanding the base layer is essential.

### Step-by-Step: Create an Organization

1. Sign in to the AWS Management Console with the account that will become the management account.
2. Navigate to **AWS Organizations**.
3. Click **Create an organization**. Select "All features" to enable full governance capabilities including SCPs.
4. The account is now the management account with a Root OU created automatically.

> ⚠️ If Control Tower will manage the Organization, you can skip manual OU creation — Control Tower will create the required OUs during setup.

### Key Concepts

**Service Control Policies (SCPs):** JSON policies attached to OUs or accounts that define the maximum available permissions. SCPs do not grant permissions — they set guardrails.

**Organizational Units (OUs):** Logical groupings for accounts. Control Tower creates a Security OU and optionally a Sandbox OU during setup.

**Delegated Administrator:** You can delegate administration of specific AWS services to member accounts, reducing the need to operate from the management account.

---

## 4. Deploying AWS Control Tower with Landing Zone

AWS Control Tower automates the setup of a secure multi-account environment (landing zone) with pre-configured governance, logging, and identity management.

### Step-by-Step: Set Up the Landing Zone

1. Navigate to **AWS Control Tower** in the management account console.
2. Click **Set up landing zone**.
3. Select your **Home Region** (this cannot be changed later).
4. Choose additional governed Regions (optional; can be added later).
5. Configure the foundational OUs: Security OU is mandatory; a Sandbox OU is optional but recommended.
6. Provide email addresses for the shared accounts:
   - **Log Archive Account** — for centralized AWS CloudTrail and AWS Config logs
   - **Audit Account** — for security review and cross-account auditing
7. Configure CloudTrail settings: Enable or verify that an organization-level trail will be created.
8. Configure log retention in S3 (default is indefinite; consider setting lifecycle policies).
9. Enable KMS encryption for logs (optional but recommended for compliance).
10. Review the configuration and click **Set up landing zone**.
11. Wait for provisioning to complete (typically 30–60 minutes).

> ⚠️ Do not close the browser or navigate away during setup. You can monitor progress in the Activities panel.

### What Control Tower Creates

| Resource | Details |
|----------|---------|
| **Security OU** | Contains the Log Archive and Audit accounts. |
| **Sandbox OU** | Optional OU for developer and experimentation accounts. |
| **Log Archive Account** | S3 buckets for CloudTrail and Config logs with bucket policies preventing deletion. |
| **Audit Account** | Cross-account roles for security tooling and SNS topics for compliance notifications. |
| **IAM Identity Center** | Pre-configured SSO with the `AWSControlTowerAdmin` group and `AWSAdministratorAccess` permission set. |
| **Guardrails** | Mandatory, strongly recommended, and elective controls applied via SCPs and AWS Config rules. |
| **CloudTrail Trail** | Organization-wide trail logging all management and data events. |
| **AWS Config** | Config recorder and delivery channel in all governed Regions. |

---

## 5. Configuring AWS IAM Identity Center (SSO)

AWS IAM Identity Center (formerly AWS SSO) is automatically enabled by Control Tower and provides centralized, federated access management across all accounts in your Organization.

### Initial Configuration

1. Navigate to **IAM Identity Center** in the management account console.
2. Verify the **Identity Source**. Default is the Identity Center built-in directory. You can switch to an external IdP (Okta, Azure AD, etc.) or Active Directory via AWS Directory Service.
3. Note the **AWS Access Portal URL** (e.g., `https://d-xxxxxxxxxx.awsapps.com/start`). This is the SSO login page for all users.
4. Optionally, customize the access portal URL to a branded subdomain.

### Creating Users and Groups

1. Go to **Users** in Identity Center and click **Add user**.
2. Provide username, email, first name, last name. An invitation email will be sent.
3. Go to **Groups** and create groups that map to your team structure (e.g., `Admins`, `Developers`, `SecurityAudit`, `SandboxUsers`).
4. Add users to the appropriate groups.

### Permission Sets

Permission sets define the level of access users have when they assume a role in a specific account. Control Tower pre-creates the `AWSAdministratorAccess` permission set.

Recommended permission sets to create:

| Permission Set | Policy | Use Case |
|----------------|--------|----------|
| **AdministratorAccess** | AWS Managed: AdministratorAccess | Full admin for account owners |
| **PowerUserAccess** | AWS Managed: PowerUserAccess | Developers needing broad access without IAM management |
| **ReadOnlyAccess** | AWS Managed: ReadOnlyAccess | Auditors and read-only viewers |
| **SandboxDeveloper** | Custom: Scoped to sandbox-safe services | Sandbox account developers |

### Assigning Access

1. In Identity Center, go to **AWS accounts**.
2. Select the account you want to assign access to.
3. Click **Assign users or groups**.
4. Select a group (preferred over individual users for scalability).
5. Select the permission set to associate (e.g., `SandboxDeveloper` for the Sandbox account).

> ✅ **Tip:** Always assign groups (not individual users) to accounts. This makes onboarding/offboarding much simpler.

---

## 6. Deploying a Sandbox AWS Account

The Sandbox account is a developer-friendly environment for experimentation with appropriate guardrails applied via Control Tower.

### Method 1: Control Tower Console (Account Factory)

1. In Control Tower, go to **Organization → Create account**.
2. Fill in the account details:

| Field | Value / Notes |
|-------|---------------|
| **Account email** | Unique email not used by any other AWS account (e.g., `aws+sandbox@company.com`). |
| **Display name** | Descriptive name (e.g., "Dev-Sandbox-01"). |
| **SSO user email** | Email of the Identity Center user who will be the initial admin. |
| **SSO first/last name** | Name for the SSO user. |
| **Organizational Unit** | Select the Sandbox OU. |

3. Click **Create account** and wait for provisioning (20–30 minutes).
4. Monitor progress under **Activities** in the Control Tower dashboard.
5. Once complete, verify the account appears in the Sandbox OU and that the SSO user can log in via the Access Portal.

### Method 2: Service Catalog (Advanced / Workaround)

Use this method if the Control Tower console shows a drift error preventing account creation.

- Navigate to **AWS Service Catalog → Products**.
- Find **"AWS Control Tower Account Factory"** and click **Launch product**.
- Fill in the same account details as above.
- This bypasses the Control Tower UI but still uses the Account Factory provisioning pipeline.

### Method 3: Account Factory for Terraform (AFT)

For automated, repeatable account provisioning as Infrastructure as Code. AFT deploys a CodePipeline that monitors a Git repository for account request definitions.

> ✅ **Tip:** AFT is recommended for organizations planning to create many accounts or requiring GitOps-style governance.

### Post-Creation Steps

- Assign Identity Center groups and permission sets to the new account.
- Verify guardrails are applied by checking the Controls page in Control Tower.
- Set a budget alert on the sandbox account via AWS Budgets to prevent unexpected spend.
- Consider enabling AWS Nuke or similar cleanup tooling on a schedule for sandbox accounts.
- Document the account ID, email, and purpose in your internal account registry.

---

## 7. Landing Zone Drift Detection & Remediation

Drift occurs when resources managed by Control Tower are modified outside of Control Tower (e.g., manual SCP edits, OU moves, or account changes made directly in AWS Organizations).

### Common Causes of Drift

| Drift Type | Cause |
|------------|-------|
| **SCP drift** | An SCP managed by Control Tower was modified or deleted in Organizations. |
| **OU drift** | An OU was created, renamed, or deleted directly in Organizations. |
| **Account drift** | An account was moved between OUs outside of Control Tower. |
| **Config drift** | AWS Config recorder or delivery channel was modified in a governed account. |

### Resolving Drift

**Check for drift:** Go to Control Tower → Landing zone settings. A banner will display if drift is detected.

**Re-register the OU:** Go to Organization, select the drifted OU, and click Re-register OU. This reapplies baselines without affecting running workloads.

**Repair the landing zone:** Go to Landing zone settings → Modify settings (or Repair). This re-baselines the entire landing zone.

**Update the landing zone:** If a new version of Control Tower is available, updating will also resolve most drift.

> ⚠️ Always resolve drift before creating new accounts. Account Factory will fail if landing zone drift is detected.

---

## 8. Best Practices & Governance

### Account Strategy

**Separate accounts by workload:** Use dedicated accounts for production, staging, development, and shared services. This provides blast-radius isolation.

**Restrict the management account:** Never deploy workloads in the management account. Use it only for Organization and Control Tower administration.

**Use email aliases:** Use email+alias format (e.g., `aws+prod@company.com`) so all account root emails go to a shared mailbox.

### Security

**Enable MFA everywhere:** Require MFA for all Identity Center users. Enable MFA on all account root users.

**Use SCPs defensively:** Deny actions like leaving the Organization, disabling CloudTrail, or modifying Control Tower resources.

**Enable guardrails progressively:** Start with mandatory controls, then enable strongly recommended controls, and finally evaluate elective controls.

**Centralize logging:** Ensure CloudTrail and Config logs flow to the Log Archive account. Protect the Log Archive bucket with an SCP preventing deletion.

### Operations

**Tag accounts consistently:** Use tags for cost allocation, environment, team ownership, and compliance scope.

**Automate with AFT:** Use Account Factory for Terraform for repeatable account creation and customization.

**Review controls regularly:** As AWS releases new Control Tower controls, evaluate and enable those relevant to your compliance posture.

**Monitor for drift:** Set up SNS notifications for Control Tower drift events and review them promptly.

---

## 9. Troubleshooting Common Issues

| Issue | Resolution |
|-------|------------|
| **Account creation fails with drift error** | Resolve landing zone drift first (Section 7). As a workaround, use Service Catalog to launch Account Factory directly. |
| **Landing zone setup fails** | Check for pre-existing AWS Config recorders or CloudTrail trails in the management account. Delete them and retry. |
| **SSO user cannot access account** | Verify the user's group has a permission set assigned to that account in Identity Center → AWS accounts. |
| **Cannot delete an enrolled account** | First unenroll the account from Control Tower, then remove it from the Organization. Close the account from its root user. |
| **Guardrail shows "Not enabled" after account creation** | Re-register the OU to re-apply all controls to new accounts. |
| **Landing zone update stuck** | Check CloudFormation stacks in the management account for `ROLLBACK_COMPLETE` status. Resolve stack issues and retry. |
| **Email already in use error** | Each AWS account requires a globally unique email. Use a different email alias. |