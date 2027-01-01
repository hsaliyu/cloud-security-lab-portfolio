# Lab 01 — Microsoft Intune Application Management

## Overview

This lab demonstrates an end-to-end Windows application deployment lifecycle using Microsoft Intune. The primary exercise packages and deploys 7-Zip as a Win32 application, monitors the installation, removes the application through an assignment change, and configures application supersedence to replace an older release with a newer one.

The lab uses a Microsoft Intune-managed Windows 11 test endpoint (PC2) and a dedicated Entra ID device group. The objective is to practise the operational tasks an endpoint management engineer performs in an enterprise environment: preparing application content, defining install and uninstall behaviour, targeting devices, monitoring deployment results, troubleshooting the Intune Management Extension (IME), and managing application upgrades.

> **Lab scope:** The screenshots in this folder primarily evidence the 7-Zip Win32 application lifecycle. The dynamic group screenshot is included because it demonstrates the targeting mechanism used in the lab. No production devices or users were targeted.

## Objectives

- Prepare a structured application packaging workspace.
- Obtain the 7-Zip x64 MSI installer from its official distribution source.
- Use the Microsoft Win32 Content Prep Tool to generate an `.intunewin` package.
- Create and configure a Win32 application in Intune.
- Configure silent installation, uninstallation, requirements, and MSI detection.
- Assign the application to a dedicated device group and verify deployment.
- Review IME log locations used for deployment troubleshooting.
- Change an app assignment to uninstall the application.
- Create and validate a dynamic device group for PC2.
- Configure supersedence so a newer 7-Zip release replaces an older release.
- Review the application relationship graph and validate the upgrade on the test endpoint.

## Tools & Services Used

- Microsoft Intune admin centre
- Microsoft Entra ID — device security groups and dynamic membership
- Windows 11 Pro test endpoint — PC2
- Windows Server 2022 lab server — packaging workspace
- PowerShell
- Microsoft Win32 Content Prep Tool (`IntuneWinAppUtil.exe`)
- Windows Installer (`msiexec.exe`)
- Intune Management Extension (IME)
- 7-Zip x64 MSI installers

## Lab Environment

| Component | Configuration |
|---|---|
| Management platform | Microsoft Intune |
| Identity platform | Microsoft Entra ID |
| Test endpoint | PC2 — Windows 11 Pro, x64, VMware virtual machine |
| Application | 7-Zip 26.06 (x64) |
| Previous application version | 7-Zip 23.01 (x64) |
| Deployment type | Windows app (Win32) |
| Targeting | Entra ID device security group |
| Installation context | System |
| Detection | MSI product code |

PC2 was already enrolled and managed by Intune before this exercise. It was used as the dedicated endpoint for deployment and upgrade testing.

## Step-by-Step Implementation

### Step 1 — Prepare the application packaging workspace

A dedicated folder structure was created on the Windows packaging machine to keep the source installer, generated Intune package, and any supporting scripts separate.

```text
C:\IntuneApps\
└── 7Zip\
    ├── Source\
    ├── Output\
    └── Scripts\
```

- `Source` stores the original MSI installer.
- `Output` stores the generated `.intunewin` package.
- `Scripts` is reserved for installation, detection, or remediation scripts where required.

This separation makes packaging repeatable and reduces the risk of accidentally including unrelated files in an Intune package.

![PowerShell showing the 7-Zip packaging directory structure](screenshots/01-application-packaging-structure.webp)

### Step 2 — Obtain the 7-Zip MSI installer

The 64-bit MSI installer was downloaded and placed in the `Source` directory:

```text
C:\IntuneApps\7Zip\Source\7z2606-x64.msi
```

Using an MSI package provides a standard Windows Installer deployment path and allows Intune to use MSI metadata for application detection.

![7-Zip x64 MSI in the Source directory](screenshots/02-7zip-msi-source-file.webp)

### Step 3 — Prepare the Microsoft Win32 Content Prep Tool

The Microsoft Win32 Content Prep Tool was extracted to a dedicated tools directory. The executable used for packaging was:

```text
IntuneWinAppUtil.exe
```

The tool wraps the source installer and its required content into an `.intunewin` file that can be uploaded as a Win32 app in Intune.

![Generated 7-Zip IntuneWin package](screenshots/04-intunewin-package-created.webp)

### Step 4 — Generate the `.intunewin` package

The packaging tool was run with the 7-Zip source directory as the input, the MSI as the setup file, and the `Output` directory as the destination.

Example command:

```powershell
.\IntuneWinAppUtil.exe `
  -c "C:\IntuneApps\7Zip\Source" `
  -s "7z2606-x64.msi" `
  -o "C:\IntuneApps\7Zip\Output"
```

Parameter explanation:

| Parameter | Purpose |
|---|---|
| `-c` | Specifies the source folder containing the installer and supporting files |
| `-s` | Specifies the setup file within the source folder |
| `-o` | Specifies where the generated `.intunewin` file is saved |

The resulting package was created in the `Output` directory. The `.intunewin` file, rather than the raw MSI, was uploaded to Intune.

![Microsoft Win32 Content Prep Tool files](screenshots/03-win32-content-prep-tool.webp)

### Step 5 — Create and configure the Win32 application in Intune

In the Intune admin centre, a new Windows app (Win32) was created and the generated `.intunewin` package was uploaded.

The application was configured with the following deployment details:

| Setting | Configuration |
|---|---|
| Application name | 7-Zip 26.06 (x64) |
| Install command | `msiexec.exe /i "7z2606-x64.msi" /qn /norestart` |
| Install behaviour | System |
| Architecture requirement | 64-bit |
| Minimum operating system | Windows 10, version 1607 |
| Detection rule | MSI product code |
| Product code used | `{23170F69-40C1-2702-2606-000001000000}` |

The install command uses Windows Installer (`msiexec.exe`):

- `/i` installs the MSI.
- `/qn` runs without a user interface.
- `/norestart` prevents the installer from initiating a restart.

The MSI detection rule allows Intune to determine whether the application is installed by checking the MSI product code. The product code should always be verified against the actual MSI being packaged before reusing this configuration for another release.

The application was assigned as **Required** to the dedicated device group `INTUNE-APP-TEST`, which contained PC2.

### Step 6 — Monitor and verify the deployment

A device sync was initiated from the PC2 device record in Intune. The application deployment status was then reviewed from the application monitoring views.

The Intune status showed one successful installation, with no failed or pending installations in the displayed results.

![Intune 7-Zip deployment status showing successful installation](screenshots/05-intune-deployment-success.webp)

The endpoint was also checked directly. The 7-Zip application appeared in the Windows Start menu on PC2, confirming that the deployment reached the test device.

![7-Zip visible on the Windows 11 PC2 endpoint](screenshots/06-7zip-installed-on-pc2.webp)

### Step 7 — Identify the Intune Management Extension logs

The Intune Management Extension (IME) is responsible for processing many Win32 app deployment operations. Its logs are useful when an application is not installing, detection is failing, or an assignment remains pending.

The log directory was located on PC2:

```text
C:\ProgramData\Microsoft\IntuneManagementExtension\Logs
```

Relevant logs include:

| Log | Purpose |
|---|---|
| `IntuneManagementExtension.log` | General IME activity, policy processing, and app management |
| `AppWorkload.log` | Win32 application workload processing and installation activity |
| `Win32AppInventory.log` | Win32 application inventory information |

For a failed deployment, correlate the time of the installation attempt with entries in the IME logs. Check the application ID, command line, process exit code, detection result, and any reported error. A successful installer exit code alone is not sufficient; Intune must also detect the application correctly.

![Intune Management Extension Logs directory on PC2](screenshots/07-intune-management-extension-logs.webp)

### Step 8 — Test application removal through an Intune assignment

The application assignment was changed to test the managed uninstall workflow:

1. Opened the 7-Zip application properties in Intune.
2. Removed the device group from the **Required** assignment.
3. Added `INTUNE-APP-TEST` under **Uninstall**.
4. Saved the assignment change.
5. Initiated a device sync on PC2 and checked the endpoint.

This demonstrates that application lifecycle management is driven by the assignment state as well as the application configuration. In a production environment, assignment changes should be planned carefully because an Uninstall assignment can remove the application from every included device.

![7-Zip assignment configured for uninstall](screenshots/08-7zip-uninstall-assignment.webp)

### Step 9 — Create and validate a dynamic device group

A dynamic device group was created in Microsoft Entra ID to demonstrate attribute-based targeting.

Group name:

```text
DYN-WINDOWS-PC2-TEST
```

Dynamic membership rule:

```text
(device.displayName -eq "PC2")
```

The rule was validated against PC1 and PC2. PC2 matched the rule, while PC1 did not. This confirms that the group targets the intended test endpoint based on its device display name.

Dynamic groups can reduce manual membership administration, but the rule must be designed carefully. In a production tenant, display names should be sufficiently unique and the resulting membership should be reviewed before assigning applications or security policies.

![Dynamic membership rule validation showing PC2 included and PC1 excluded](screenshots/09-dynamic-device-group-validation.webp)

### Step 10 — Configure application supersedence

The next exercise tested application version replacement. The older 7-Zip 23.01 (x64) Win32 app had been added as a superseded application under the newer 7-Zip 26.06 (x64) app.

The supersedence relationship was configured with **Uninstall previous version** set to **Yes**.

This tells Intune to uninstall the superseded application before installing the newer application. Supersedence defines the relationship between application objects; it does not, by itself, deploy the newer application. The newer app still requires an appropriate assignment.

Before testing, the older app's Required assignment must be removed or adjusted so it does not continue to compete with the newer deployment.

![7-Zip 26.06 configured to supersede 7-Zip 23.01 and uninstall the previous version](screenshots/10-7zip-supersedence-configuration.webp)

### Step 11 — Review the application relationship

The Intune **Relationship viewer** was opened for 7-Zip 26.06 (x64). It displayed the relationship between the newer 26.06 application and the older 23.01 application.

In the relationship viewer, a double-edge line represents a supersedence relationship, while a single-edge line represents a dependency relationship.

The relationship graph provides a useful visual check that the intended application objects are connected in the correct direction. The endpoint upgrade was subsequently tested on PC2 and reported successful.

![Intune relationship viewer showing 7-Zip 26.06 superseding 7-Zip 23.01](screenshots/11-intune-relationship-viewer.webp)

The final endpoint validation was performed directly on PC2 by opening 7-Zip's **About** dialog. The dialog identifies the installed application as **7-Zip 26.06 (x64)**, providing endpoint-level evidence that the newer release was present after the supersedence exercise.

![7-Zip About dialog on PC2 confirming version 26.06 (x64)](screenshots/12-7zip-version-confirmation-on-pc2.webp)

Together, screenshots 10–12 evidence the upgrade lifecycle: the supersedence configuration, the relationship between the two Intune app objects, and the installed version reported by the endpoint. The About dialog confirms the version present on PC2; the relationship viewer separately confirms how Intune was configured to manage the upgrade.

## Troubleshooting & Challenges

### Challenge 1 — Confirming the application was actually installed

After assigning the Win32 app, it was important to verify more than the assignment itself. An assignment being present does not prove that the application installed successfully.

**Resolution:** Initiated a device sync, checked the Intune application deployment status, and verified that 7-Zip appeared on PC2. The IME log directory was also located for deeper troubleshooting if required.

**Operational lesson:** Always validate deployment from both the management plane (Intune status) and the endpoint (installed application and, where necessary, logs).

### Challenge 2 — Understanding the uninstall assignment

The uninstall test required changing the assignment from Required to Uninstall. Leaving conflicting Required and Uninstall targeting in place can make the intended outcome unclear.

**Resolution:** The group was removed from the Required assignment and added to Uninstall for the removal exercise. For the later upgrade test, the newer application was configured with the older version as superseded, and the old app's Required assignment needed to be removed or adjusted.

**Operational lesson:** Review all assignment states before troubleshooting an application that appears to reinstall or does not follow the expected lifecycle.

### Challenge 3 — Understanding why supersedence did not automatically deploy the newer version

Supersedence defines how one application relates to another. It does not replace the need to assign the newer application.

**Resolution:** The newer 7-Zip 26.06 application was configured to supersede 23.01 and was assigned through the appropriate deployment group. The previous version was configured for removal as part of the supersedence relationship.

**Operational lesson:** Check both the supersedence configuration and the newer application's assignment when an upgrade does not start.

### Useful Win32 app troubleshooting checklist

1. Confirm the device is enrolled, active, and checking in with Intune.
2. Confirm the device is a member of the intended assignment group.
3. Check that the app is assigned as Required, Available, or Uninstall as intended.
4. Review the install command, install context, architecture, and OS requirements.
5. Validate the detection rule against the actual installed application.
6. Check the IME logs under `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs`.
7. Review installer exit codes and application-specific logs.
8. Check whether another assignment or supersedence relationship is affecting the expected result.
9. Trigger a device sync and allow time for policy and application processing.
10. Verify the final application state on the endpoint.

## Key Technical Concepts Demonstrated

- **Win32 application packaging** — Converting traditional Windows installers into the `.intunewin` format required for Intune Win32 app deployment.
- **Silent installation** — Using Windows Installer switches to install software without interactive user prompts.
- **System installation context** — Running the installation in the device's system context rather than relying on an interactive user session.
- **Detection rules** — Giving Intune a reliable method to determine whether an application is installed.
- **Assignment targeting** — Using Entra ID security groups to control which devices receive an application.
- **Dynamic device groups** — Targeting devices automatically based on directory attributes and membership rules.
- **Application supersedence** — Replacing an older application with a newer version and optionally uninstalling the previous version.
- **IME troubleshooting** — Using endpoint-side logs to investigate Win32 app processing and installation failures.
- **Application lifecycle management** — Managing deployment, monitoring, removal, and upgrade as connected operational processes.

## What I Learned

- How to prepare and package an MSI installer for deployment through Microsoft Intune.
- How the Win32 Content Prep Tool converts source content into an `.intunewin` package.
- How install commands, execution context, requirements, and detection rules work together.
- Why successful application deployment must be verified in both Intune and on the endpoint.
- Where to locate the Intune Management Extension logs and which logs are useful for Win32 application troubleshooting.
- How Required and Uninstall assignments affect application lifecycle management.
- How dynamic device groups can provide precise, attribute-based targeting.
- How supersedence can be used to manage application upgrades while removing previous versions.
- Why an application relationship does not replace the need for a valid deployment assignment.

## What's Next — Building on This Lab

- **Lab 02 — Intune Configuration Profiles:** Deploy and validate Windows settings using Settings Catalog and administrative templates.
- **Lab 03 — Compliance Policies:** Configure device compliance, evaluate compliance state, and explore Conditional Access integration.
- **Lab 04 — Endpoint Security:** Configure BitLocker, Microsoft Defender Antivirus, firewall, and related endpoint security controls.
- **Lab 05 — PowerShell and Remediation:** Deploy PowerShell scripts and proactive remediations through Intune.

## References

- [Microsoft Learn — Add, assign, and monitor Win32 apps in Microsoft Intune](https://learn.microsoft.com/en-us/intune/app-management/deployment/add-win32)
- [Microsoft Learn — Prepare Win32 app content for upload](https://learn.microsoft.com/en-us/intune/app-management/deployment/win32)
- [Microsoft Learn — Win32 app management and troubleshooting](https://learn.microsoft.com/en-us/intune/app-management/deployment/win32)
- [Microsoft Learn — Assign apps to groups with Microsoft Intune](https://learn.microsoft.com/en-us/intune/apps/apps-deploy)
- [Microsoft Learn — Add app supersedence relationships](https://learn.microsoft.com/en-us/intune/app-management/deployment/apps-supersedence)
- [Microsoft Learn — Intune Management Extension](https://learn.microsoft.com/en-us/intune/intune-service/apps/intune-management-extension)

