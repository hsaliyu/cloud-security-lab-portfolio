# Cloud & Endpoint Security Lab Portfolio

Hands-on Microsoft cloud, identity, and endpoint management labs built in a self-managed Microsoft 365 environment. This portfolio documents practical configuration, deployment, troubleshooting, validation, and the technical reasoning behind each control — not just screenshots of a finished state.

The portfolio is organised into two complementary tracks:

- **Microsoft Entra ID & Identity Security** — identity protection, privileged access, governance, hybrid identity, and detection.
- **Microsoft Intune & Endpoint Management** — application packaging and deployment, endpoint configuration, compliance, and device administration.

The labs use a consistent test environment and build practical skills relevant to enterprise IAM, Microsoft 365, endpoint engineering, and security operations.

---

## 📁 Microsoft Entra ID Labs

| # | Lab | Focus | Key Skills Demonstrated |
|---|-----|-------|--------------------------|
| 01 | [Privileged Identity Management](entra-id-labs/01-PIM-labs) | Just-in-time privileged access | Eligible vs Active role assignment, MFA/approval-gated activation, PIM audit log |
| 02 | [Conditional Access Policies](entra-id-labs/02-conditional-access) | Zero Trust access control | MFA enforcement, Named Locations, risk-based sign-in policies, report-only testing |
| 03 | [Identity Protection & Risk Policies](entra-id-labs/03-identity-protection) | Identity threat detection | Sign-in risk vs user risk, Tor-based risk simulation, risk investigation and remediation |
| 04 | [Access Reviews](entra-id-labs/04-access-reviews) | Access governance | Group and privileged role access reviews, auto-remediation, access creep prevention |
| 05 | [Microsoft Sentinel](entra-id-labs/05-microsoft-sentinel) | SIEM / threat hunting | Data connectors, analytics rules, KQL threat-hunting queries, Log Analytics architecture |
| 06 | [Hybrid Identity](entra-id-labs/06-hybrid-identity) | On-premises to cloud identity synchronisation | Microsoft Entra Connect, UPN suffix migration, Password Hash Synchronisation |
| 07 | [Defender for Identity](entra-id-labs/07-defender-for-identity) | Hybrid threat detection | MDI sensor deployment, AD audit policy configuration, Advanced Hunting, attack simulation |

---

## 📁 Microsoft Intune & Endpoint Management Labs

| # | Lab | Focus | Key Skills Demonstrated |
|---|-----|-------|--------------------------|
| 01 | [Application Management](intune-labs/01-application-management) | Enterprise application deployment and lifecycle management | Win32 app packaging, `.intunewin` creation, MSI install/uninstall commands, detection rules, device-group targeting, deployment monitoring, IME log investigation, app supersedence and upgrade validation |

### Intune Lab 01 — Application Management

This lab demonstrates an end-to-end application lifecycle using Microsoft Intune and a Windows 11 test endpoint (PC2).

Practical exercises include:

- Preparing application source files and packaging a Windows Installer (MSI) using the Microsoft Win32 Content Prep Tool.
- Creating and configuring a Win32 application in Intune, including install and uninstall commands, installation context, requirements, and detection rules.
- Assigning an application to a device security group and validating deployment on the managed endpoint.
- Reviewing deployment status in Intune and investigating the Intune Management Extension (IME) logs.
- Testing application removal through an **Uninstall** assignment.
- Deploying an earlier 7-Zip release and configuring the newer release to supersede it, with **Uninstall previous version** enabled.
- Validating the upgrade on PC2 and reviewing the application relationship in Intune.
- Creating and validating a dynamic Entra device group using a device display-name membership rule.

**Application used for the Win32 deployment exercise:** 7-Zip x64 (versions 23.01 and 26.06).

**Additional application deployment practice:** Windows Terminal through the Microsoft Store app (new) experience, using a user-targeted assignment.

> The lab is performed in a controlled test environment. PC2 is the designated endpoint for deployment and validation. DC01 is used for low-impact packaging preparation only; applications are not installed on the domain controller.

---

## 🧠 What This Portfolio Demonstrates

- **Zero Trust architecture** — Conditional Access, PIM, and Identity Protection working together as layered, adaptive controls rather than static rules.
- **Identity governance** — access reviews and least-privilege enforcement, including the auto-remediation of stale access.
- **Detection and response** — a hybrid pipeline spanning cloud sign-in logs (Sentinel/KQL) and on-premises Active Directory activity (Defender for Identity).
- **Endpoint application lifecycle management** — packaging, deploying, detecting, upgrading, and uninstalling applications through Intune.
- **Device and group targeting** — using assigned and dynamic Entra security groups to control which users or devices receive deployments.
- **Endpoint troubleshooting** — reviewing deployment status and IME logs to investigate application installation behaviour and failures.
- **Real troubleshooting** — labs document actual misconfigurations, portal navigation issues, deployment behaviour, and the root-cause fixes used during the exercises.
- **Enterprise context** — each lab explains why a control matters, including its relationship to least privilege, operational reliability, compliance, and security frameworks such as ISO 27001, NIST 800-53, and CIS Controls.

---

## 🛠️ Tools & Platforms Used

### Identity and security
Microsoft Entra ID · Privileged Identity Management · Conditional Access · Identity Protection · Access Reviews · Microsoft Sentinel · Microsoft Defender for Identity · Microsoft Defender portal · Azure Log Analytics · KQL · Microsoft Entra Connect · Windows Server 2022 · Active Directory Domain Services

### Endpoint management
Microsoft Intune · Intune Management Extension (IME) · Win32 app deployment · Microsoft Win32 Content Prep Tool · Windows Installer (MSI) · Microsoft Store apps (new) · Entra ID security groups · Dynamic device groups · Windows 11 · PowerShell

### General administration and troubleshooting
PowerShell · Windows Event Viewer · Intune deployment and device status reporting · IME application logs · Microsoft 365 admin centres

---

## 📖 How to Read This Repository

Each lab folder contains a self-contained `README.md` with:

- **Overview and Objectives** — what the lab covers and why it matters.
- **Environment and Prerequisites** — the tenant, test identities, devices, and tools used.
- **Step-by-Step Walkthrough** — configuration and operational steps, supported by screenshots.
- **Key Concepts Demonstrated** — the technical and security principles behind the exercise.
- **Challenges and How I Solved Them** — issues encountered, investigation steps, and resolutions.
- **Validation and Results** — how the outcome was confirmed, rather than relying only on a successful configuration screen.
- **What I Learned** — practical skills and lessons from the exercise.
- **References** — relevant official Microsoft documentation.

Screenshots are stored in each lab's `screenshots/` directory and linked from the corresponding walkthrough steps. This allows the reader to follow the process and inspect the evidence alongside the explanation.

The Entra ID and Intune tracks are separate learning paths. Their lab numbers are independent; for example, **Entra ID Lab 01** and **Intune Lab 01** cover different technical areas.

---

## 📬 About

This portfolio is a practical demonstration of Microsoft cloud and endpoint engineering capabilities, with a focus on identity security, hybrid identity, Zero Trust controls, endpoint management, and operational troubleshooting. It is intended to show how these technologies are configured, tested, and investigated in a realistic lab environment.
