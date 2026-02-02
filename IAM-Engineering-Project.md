# IAM Engineering Project

## Overview

This wiki serves as a comprehensive guide for AWS identity and account management projects. It covers the following key topics:

- **Deploying AWS Organizations** - Setting up a multi-account AWS environment with centralized management
- **Configuring Landing Zone** - Establishing a secure, well-architected foundation for your AWS workloads
- **Setting up AWS IAM Identity Center** - Implementing centralized access management across all AWS accounts
- **Creating a Sandbox AWS Account** - Provisioning test accounts using AWS Organizations for safe experimentation
- **Integrating Identity Center with Entra ID** - Connecting Azure Active Directory (Entra ID) with AWS for unified identity management

## Related Guides

Explore the detailed guides below to implement each component:

| Guide | Description |
|-------|-------------|
| [AWS Control Tower Setup Guide](https://github.com/damatechguy27/cloudformation_templates/wiki/Aws-control-tower-setup-guide) | Step-by-step instructions for deploying AWS Control Tower |
| [AWS IAM Identity Center - CloudFormation Deployment Guide](https://github.com/damatechguy27/cloudformation_templates/wiki/AWS-IAM-Identity-Center-%E2%80%90-CloudFormation-Deployment-Guide) | Deploy Identity Center using CloudFormation templates |
| [Integrating Entra ID with AWS Identity Center](https://github.com/damatechguy27/cloudformation_templates/wiki/Integrating-Entra-ID-with-AWS-Identity-Center) | Configure SSO between Azure Entra ID and AWS |

## Deployment Architecture Map

The following diagram illustrates the complete deployment flow, from initial AWS Organizations setup through Entra ID integration and user provisioning.

```mermaid
graph TB
    Start([Start Deployment]) --> OrgSetup[1. Setup AWS Organizations]
    OrgSetup --> OrgDetails[Create Organization<br/>- Enable all features<br/>- Set up root account<br/>- Configure organizational units]

    OrgDetails --> LZ[2. Configure Landing Zone<br/>AWS Control Tower]
    LZ --> LZDetails[Deploy Control Tower<br/>- Create Security OU<br/>- Create Sandbox OU<br/>- Enable guardrails<br/>- Setup Audit & Log Archive accounts]

    LZDetails --> SandboxAcct[3. Create Sandbox AWS Account]
    SandboxAcct --> SandboxDetails[Via AWS Organizations<br/>- Select Sandbox OU<br/>- Configure account settings<br/>- Apply SCPs]

    SandboxDetails --> IC[4. Setup AWS IAM Identity Center]
    IC --> ICDetails[Enable Identity Center<br/>- Choose AWS Region<br/>- Configure identity source<br/>- Create permission sets]

    ICDetails --> SAML[5. Entra ID Integration<br/>SAML Configuration]

    SAML --> SAMLStep1[Step 1: Download AWS Metadata]
    SAMLStep1 --> SAMLStep1Details[In AWS Identity Center:<br/>- Go to Settings<br/>- Download SAML metadata file<br/>- Save XML file locally]

    SAMLStep1Details --> SAMLStep2[Step 2: Upload to Entra ID]
    SAMLStep2 --> SAMLStep2Details[In Entra ID:<br/>- Create Enterprise App 'AWS IAM Identity Center'<br/>- Configure SAML SSO<br/>- Upload AWS metadata XML file<br/>- Configure attributes & claims]

    SAMLStep2Details --> SAMLStep3[Step 3: Download Entra ID Metadata]
    SAMLStep3 --> SAMLStep3Details[In Entra ID Enterprise App:<br/>- Go to SAML Signing Certificate<br/>- Download Federation Metadata XML<br/>- Save XML file locally]

    SAMLStep3Details --> SAMLStep4[Step 4: Upload to AWS]
    SAMLStep4 --> SAMLStep4Details[In AWS Identity Center:<br/>- Go to Settings > Identity Source<br/>- Choose External Identity Provider<br/>- Upload Entra ID metadata XML<br/>- Review & Accept]

    SAMLStep4Details --> SCIM[6. Enable Automatic Provisioning<br/>SCIM Configuration]
    SCIM --> SCIMDetails[Configure SCIM in AWS Identity Center<br/>- Generate SCIM endpoint URL<br/>- Generate access token<br/>- Configure in Entra ID provisioning<br/>- Map attributes<br/>- Enable sync]

    SCIMDetails --> Users[7. User Provisioning]
    Users --> UserFlow[User Creation Flow:<br/>1. Create user in Entra ID<br/>2. Assign to AWS IAM Identity Center app<br/>3. User auto-provisioned to AWS<br/>4. Assign AWS permission sets<br/>5. User can access AWS via SSO]

    UserFlow --> Complete([Deployment Complete])

    style Start fill:#90EE90
    style Complete fill:#90EE90
    style SAML fill:#FFD700
    style SAMLStep1 fill:#87CEEB
    style SAMLStep2 fill:#87CEEB
    style SAMLStep3 fill:#87CEEB
    style SAMLStep4 fill:#87CEEB
    style SCIM fill:#FFB6C1
```

## Understanding the SAML Integration Process

The SAML (Security Assertion Markup Language) integration between Entra ID and AWS Identity Center establishes a trust relationship that enables Single Sign-On (SSO). This is a **bidirectional metadata exchange** process:

### What is SAML Metadata?

SAML metadata is an XML file that contains configuration information about an identity provider (IdP) or service provider (SP). It includes:
- Entity IDs (unique identifiers)
- Endpoints (URLs for authentication)
- Certificates (for signing and encryption)
- Supported protocols and bindings

### The Metadata Exchange Flow

#### Phase 1: AWS → Entra ID

**Step 1: Download AWS Identity Center Metadata**
- **Location**: AWS Identity Center Console → Settings → Identity Source
- **What you download**: SAML metadata XML file from AWS
- **What it contains**:
  - AWS Identity Center's entity ID
  - Assertion Consumer Service (ACS) URL
  - AWS's public certificate for signature validation
  - Supported SAML bindings

**Step 2: Upload to Entra ID Enterprise Application**
- **Location**: Entra ID Portal → Enterprise Applications → AWS IAM Identity Center app → Single Sign-On → SAML
- **Action**: Upload the AWS metadata XML file
- **Result**: Entra ID now knows:
  - Where to send SAML assertions (ACS URL)
  - How to encrypt assertions for AWS
  - How AWS identifies itself (Entity ID)

#### Phase 2: Entra ID → AWS

**Step 3: Download Entra ID Metadata**
- **Location**: Entra ID Enterprise App → Single Sign-On → SAML Signing Certificate section
- **What you download**: Federation Metadata XML file from Entra ID
- **What it contains**:
  - Entra ID's entity ID (IdP identifier)
  - SSO service URL (where users authenticate)
  - Entra ID's public certificate for validating SAML assertions
  - Logout URLs

**Step 4: Upload to AWS Identity Center**
- **Location**: AWS Identity Center → Settings → Identity Source → External Identity Provider
- **Action**: Upload the Entra ID metadata XML file
- **Result**: AWS now knows:
  - Where to redirect users for authentication
  - How to validate SAML assertions from Entra ID
  - Entra ID's public key for signature verification

### Why Both Metadata Files Are Needed

This bidirectional exchange establishes mutual trust:

1. **AWS metadata → Entra ID**: Tells Entra ID "this is where to send authenticated users and how to securely communicate with AWS"
2. **Entra ID metadata → AWS**: Tells AWS "trust SAML assertions from this Entra ID tenant and redirect users here for authentication"

### After SAML Configuration: SCIM Provisioning

Once SAML SSO is established, SCIM (System for Cross-domain Identity Management) handles automatic user provisioning:

1. **AWS generates**: SCIM endpoint URL + access token
2. **Configure in Entra ID**: Add these to the Enterprise App provisioning settings
3. **Result**: When users are assigned to the app in Entra ID, they're automatically created in AWS Identity Center

## Getting Started

1. Start with the **AWS Control Tower Setup Guide** to establish your AWS Organizations foundation
2. Follow the **AWS IAM Identity Center - CloudFormation Deployment Guide** to set up centralized access
3. Complete the **Integrating Entra ID with AWS Identity Center** guide to enable Azure AD SSO