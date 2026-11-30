# Khori Roberts | IAM Portfolio

<a href="https://www.linkedin.com/in/khori-roberts-10869217a"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0072B1?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" /></a>

I’m a CompTIA Security+ certified professional transitioning from workers’ compensation management into cybersecurity. I’m building these labs around Northstar Services, a fictional company, to show how an IAM team grants access, updates it when people change roles, and reviews whether it’s still needed.

## Objective

I’m pursuing an IAM Analyst role focused on identity lifecycle management, access controls, and access governance. My background in claims investigation and policy interpretation shapes how I approach the work. I trace decisions to evidence and document why access was granted, changed, or removed.

## Skills

| Skill area | Associated project |
| --- | --- |
| Joiner, mover, and leaver automation with PowerShell | [01. Active Directory lifecycle automation](#01-active-directory-lifecycle-automation) |
| Role-based group assignment and removal | [01. Active Directory lifecycle automation](#01-active-directory-lifecycle-automation) |
| MFA, device compliance, and location-based policy design | [02. Microsoft Entra Conditional Access](#02-microsoft-entra-conditional-access) |
| Access recertification, least privilege, and audit documentation | [03. Access review and recertification](#03-access-review-and-recertification) |
| Service account, API key, and app registration governance | [04. Non-human identity inventory](#04-non-human-identity-inventory) |
| Cross-platform identity administration | [05. AD vs. Entra ID vs. Okta](#05-ad-vs-entra-id-vs-okta) |

## Tools

### Directory Services
<div>
    <a href="https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview">
        <img alt="Active Directory Domain Services" src="https://img.shields.io/badge/-Active_Directory_Domain_Services-0078D4?style=for-the-badge" />
    </a>
    <a href="https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2022">
        <img alt="Windows Server 2022" src="https://img.shields.io/badge/-Windows_Server_2022-0078D4?style=for-the-badge" />
    </a>
</div>

### Scripting and Automation
<div>
    <a href="https://learn.microsoft.com/en-us/powershell/">
        <img alt="PowerShell" src="https://img.shields.io/badge/-PowerShell-5391FE?style=for-the-badge" />
    </a>
</div>

### Cloud Identity
<div>
    <a href="https://learn.microsoft.com/en-us/entra/identity/">
        <img alt="Microsoft Entra ID" src="https://img.shields.io/badge/-Microsoft_Entra_ID-0078D4?style=for-the-badge" />
    </a>
    <a href="https://help.okta.com/">
        <img alt="Okta" src="https://img.shields.io/badge/-Okta-00297A?style=for-the-badge&amp;logo=okta&amp;logoColor=white" />
    </a>
</div>

### Virtualization
<div>
    <a href="https://getutm.app/">
        <img alt="UTM" src="https://img.shields.io/badge/-UTM-2563EB?style=for-the-badge" />
    </a>
</div>

### Directory and automation

<div>
  <img alt="Active Directory Domain Services" src="https://img.shields.io/badge/Active_Directory_Domain_Services-0078D4?style=for-the-badge" />
  <img alt="Windows Server" src="https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge" />
  <img alt="PowerShell" src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge" />
</div>

### Cloud identity platforms

<div>
  <img alt="Microsoft Entra ID" src="https://img.shields.io/badge/Microsoft_Entra_ID-0078D4?style=for-the-badge" />
  <img alt="Okta" src="https://img.shields.io/badge/Okta-00297A?style=for-the-badge&amp;logo=okta&amp;logoColor=white" />
</div>

## Certifications

<img alt="CompTIA Security+" src="https://img.shields.io/badge/CompTIA_Security%2B-C8202F?style=for-the-badge" />

## Projects

### 01. Active Directory lifecycle automation

**In progress.** I wrote a PowerShell script and sample HR feeds for onboarding, role changes, and offboarding. The script uses an employee ID to preserve the same AD account through a transfer and replaces prior managed group memberships with the groups approved for the new role. Next I’ll run the scenarios in Windows Server AD DS and capture before-and-after evidence.

### 02. Microsoft Entra Conditional Access

**Planned.** Design policies for MFA, compliant devices, and location-based restrictions. Document the business justification, scope, exceptions, and test cases for each policy.

### 03. Access review and recertification

**Planned.** Review access in a simulated enterprise. Investigate a stale account, excessive privileges, and access accumulated through role changes. Document reviewer decisions, remediation, and verification.

### 04. Non-human identity inventory

**Planned.** Inventory service accounts, API keys, and application registrations. Check ownership, credential rotation, permission scope, and continued business need. Record which identities or credentials to keep, restrict, rotate, or retire.

### 05. AD vs. Entra ID vs. Okta

**Planned.** Compare how Active Directory, Microsoft Entra ID, and Okta handle account creation, MFA, role changes, and offboarding for the same workforce scenario.
