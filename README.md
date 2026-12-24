![Awesome Azure Virtual Desktop](img/awesome_azure_virtual_desktop.png)

# Awesome Azure Virtual Desktop

A curated list of links and resources for **Azure Virtual Desktop** and its related technologies. Inspired by [Awesome Azure Architecture](https://aka.ms/AwesomeAzureArchitecture), which follows a similar model for Azure architecture links, this repository centralizes knowledge for professionals deploying or managing cloud-hosted virtual desktops and remote applications.

---

## Table of Contents

- [Official](#official)
  - [Important Announcements](#important-announcements)
  - [What's new in Azure Virtual Desktop](#whats-new-in-azure-virtual-desktop)
  - [Microsoft Ignite 2026](#microsoft-ignite-2026)
  - [Azure Virtual Desktop](#azure-virtual-desktop)
  - [Azure Virtual Desktop Hybrid and Azure Local](#azure-virtual-desktop-hybrid-and-azure-local)
  - [FSLogix](#fslogix)
  - [Azure Files](#azure-files)
  - [App Attach](#app-attach)
  - [Windows App](#windows-app)
  - [Windows 365](#windows-365)
  - [Windows 365 Link](#windows-365-link)
  - [Microsoft Intune](#microsoft-intune)
  - [Monitoring and Insights](#monitoring-and-insights)
  - [Network](#network)
  - [Architecture and Best Practices](#architecture-and-best-practices)
  - [GitHub Repositories](#github-repositories)
- [Third Party](#third-party)
  - [Management Platforms](#management-platforms)
    - [Nerdio](#nerdio)
    - [ControlUp](#controlup)
    - [Hydra by Login VSI](#hydra-by-login-vsi)
    - [Citrix](#citrix)
  - [Testing and Assessment](#testing-and-assessment)
    - [Login VSI](#login-vsi)
    - [Lakeside SysTrack](#lakeside-systrack)
    - [WorkspaceDNA (formerly Rimo3)](#workspacedna-formerly-rimo3)
    - [FinOps Beacon](#finops-beacon)
  - [Thin Clients](#thin-clients)
    - [IGEL](#igel)
    - [10ZiG](#10zig)
- [Community](#community)
  - [Blog](#blog)
  - [LinkedIn](#linkedin)
  - [YouTube](#youtube)
  - [GitHub Repos and Tools](#github-repos-and-tools)
  - [Chats and Channels](#chats-and-channels)
  - [Trainings](#trainings)
  - [Events](#events)

---
<!-- AWESOMEAZUREVIRTUALDESKTOP:START -->
## Official
*Only official links published or maintained by Microsoft or Azure.*

### Important Announcements

> ⚠️ **Host pools with a session host configuration will require a managed identity.** In a future service update, Microsoft will block adding session hosts to host pools that use a session host configuration unless the host pool has a system-assigned or user-assigned managed identity. This replaces the reliance on the Azure Virtual Desktop service principal. No date has been announced yet, so assign the managed identity and its permissions now to avoid failed scale-out and deployment pipelines. More info: [Configure managed identity in Azure Virtual Desktop](https://learn.microsoft.com/en-us/azure/virtual-desktop/configure-managed-identity?wt.mc_id=MVP_579217).

### What's new in Azure Virtual Desktop

[What's new in Azure Virtual Desktop?](https://learn.microsoft.com/en-us/azure/virtual-desktop/whats-new?wt.mc_id=MVP_579217)

Azure Virtual Desktop receives continuous monthly service updates. Below is a summary of key updates from December 2025 onward.

#### Autoscale and Host Pool Management
- **Azure Virtual Desktop Hybrid** *(Public preview: May 2026; GA: September 2026; Windows Server 2025 multi-user AI development environments in private preview: November 2026)* - running session hosts on any on-premises hypervisor (Hyper-V, VMware vSphere, Nutanix AHV) or headless physical Windows Server through Azure Arc, for a service fee of $10 per user per month on top of the usual Windows or RDS user licenses. Windows multi-session, autoscale, power management, Start VM on Connect and session host configuration aren't supported.
- **Regional host pools** *(GA: September 2026; more regions: November 2026; Regional as portal default, phased rollout: December 2026)* - storing host pool metadata in the selected Azure region instead of a shared geographical database, removing cross-region dependencies and limiting the impact of infrastructure issues to the affected region. The Azure portal offers a Regional or Geographical deployment scope for new host pools, and in the 23 regions that support both it now selects Regional by default, with all customers expected to have the change by the end of January 2027. Existing host pools don't change. Only objects with the same deployment scope can be associated, so a Regional application group can't join a Geographical workspace: before creating a host pool that will reuse a workspace, check the workspace's deployment scope and pick the same one.
- **Managed identity support for host pools** *(GA: September 2026)* - using managed identities for session host configuration, autoscale, Start VM on Connect and Azure Virtual Desktop on Azure Local instead of assigning permissions to the Azure Virtual Desktop service principal. A future service update makes it mandatory for adding session hosts to host pools with a session host configuration.
- **Windows 11, version 26H2 images** *(Available: September 2026)* - Windows 11 Enterprise and Windows 11 Enterprise + Microsoft 365 Apps 26H2 images in Azure Marketplace for new session hosts.
- **Automated host pools** *(GA: June 2026)* - using a single session host configuration to automatically enforce settings across all session hosts in a pool, updated by editing the configuration instead of each host individually.
- **Dynamic autoscaling** *(GA: June 2026)* - creating and deleting session host virtual machines automatically based on usage patterns for pooled host pools that use session host configuration.
- **Ephemeral OS disk support** *(GA: June 2026)* - enabling stateless session hosts to use local VM storage for faster provisioning, reimaging and performance.
- **RDP Multipath** *(Enhanced session resilience preview: April 2026; redundant TCP GA: July 2026; Windows App on macOS beta: September 2026; Azure Government GA: October 2026)* - improving connection reliability by using multiple network paths between the client and session host or Cloud PC.

#### App Delivery and Profile Management
- **App Attach** *(Windows Server 2025 and 2022 support: April 2026; App-V packages with multiple user configuration files: August 2026)* - supports MSIX, Appx and App-V package formats and simplifies the staging and assignment workflow through the Azure portal.
- **Pin RemoteApp shortcuts to local desktops** *(Public preview: September 2026)* - letting administrators or users pin RemoteApp shortcuts to local desktops for faster access to frequently used apps.
- **Remote assistance for RemoteApp sessions with Intune Remote Help** *(July 2026)* - letting helpers see and control the published apps a user is running without access to the rest of the desktop.
- **FSLogix support for cloud-only and external identities** *(GA: May 2026)* - enabling FSLogix profile containers for both cloud-only and external identities in pooled host pools.
- **RemoteApp enhancements** *(GA: November 2026)* - improving RemoteApp window moving and resizing, Windows Snap, z-ordering, full-screen behavior and visual integration with the local Windows desktop.

#### Security and Compliance
- **Input and Output Protection** *(Display Protection public preview: September 2026; Display Protection GA: November 2026; Input Protection still in preview)* - securing the display path between the session host and supported endpoint devices with Display Protection, configurable per host pool in the Azure portal, while Input Protection (formerly Windows Cloud Keyboard Input Protection) encrypts keystrokes to protect sessions from keyloggers on the local device.
- **In-session passwordless authentication** *(Android preview: July 2026; macOS preview: August 2026; iOS preview: September 2026)* - completing WebAuthn challenges inside the remote session with passkeys on the local device or a connected security key.
- **Screen capture protection for web connections** *(August 2026)* - extending screen capture protection to sessions opened from supported web browsers.
- **Context-based redirections** *(Public preview: June 2026; RemoteApp support preview: October 2026; GA: November 2026)* - dynamically controlling clipboard, printer, drive and low-level USB redirection based on user identity, device compliance and network conditions through Microsoft Entra authentication context, for full desktops and RemoteApp sessions.
- **External identity support** *(Windows App for US Government GA: April 2026; Android GA: July 2026; macOS GA: September 2026; iOS GA: October 2026)* - allowing external identities to access Azure Virtual Desktop resources with Windows App on every major client platform.
- **Centralized RDP Shortpath management** *(GA: January 2026)* - enabling administrators to configure RDP Shortpath transport modes through Microsoft Intune or Group Policy.
- **RDP Shortpath over Private Link** *(GA: February 2026)* - enabling UDP-based RDP Shortpath connections over Azure Private Link with explicit opt-in.

#### Client Experience
- **Direct Stream** *(November 2026)* - new name for the cloud streaming technology behind Azure Virtual Desktop and Windows 365, covering RDP Multipath, fast reconnect and graphics encoding. Existing deployments, features and pricing stay the same and no action is required.
- **TWAIN scanner redirection** *(Public preview: September 2026)* - redirecting supported scanners on local Windows devices into the remote session through high-level redirection, with a better scanning experience than USB redirection.
- **RAW printing support** *(Public preview: August 2026)* - sending redirected print jobs as RAW instead of XPS for devices such as label printers, reducing the need for printer drivers on session hosts.
- **Modern Auto-Reconnect** *(Public preview and phased rollout: August 2026; GA: December 2026)* - preserving session state during temporary network interruptions and automatically restoring connectivity when network conditions improve, for faster recovery and fewer user-visible disruptions than the classic reconnect model. It is enabled automatically for connections that support Direct Stream Multipath and use Windows App for Windows 2.0.1314.0 or later, with no extra configuration. Other clients keep classic Auto-Reconnect.
- **Microsoft Teams media optimization** *(WebRTC-based Teams GA and macOS preview: March 2026)* - reducing latency and improving call quality for meetings running inside AVD sessions through newer optimization architectures.
- **RDP Shortpath with TURN relay in Azure Government** *(Public preview: September 2026; GA: October 2026)* - providing relayed UDP connectivity when a direct connection isn't possible, which requires allowing 20.140.236.0/22 over UDP 3478 in the network configuration.

### Microsoft Ignite 2026

Announcements from Microsoft Ignite (November 17-20, 2026) that affect Azure Virtual Desktop, Windows 365, Windows App and Intune. Sources: [Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/), [Windows 365 at Ignite 2026 (Tech Community)](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-365-at-ignite-2026-introducing-new-cloud-pc-capabilities-for-people-agen/4570006?wt.mc_id=MVP_579217) and [What's new in Microsoft Intune at Microsoft Ignite (Tech Community)](https://techcommunity.microsoft.com/blog/microsoftintuneblog/what%E2%80%99s-new-in-microsoft-intune-at-ignite/4570003?wt.mc_id=MVP_579217).

#### Azure Virtual Desktop and Windows 365
- **Direct Stream** *(GA)* - the renamed streaming stack behind AVD and Windows 365, with Microsoft reporting about 300% better connection reliability. GPU streaming for GPU-enabled Cloud PCs with NVIDIA RTX PRO 6000 Blackwell, up to two 4K streams at 60 fps, is in limited preview in select regions with a public preview planned for early 2027.
- **Context-based redirections** *(GA)* - redirection control by Microsoft Entra authentication context for Windows 365, Windows 365 Flex dedicated, AVD and RemoteApp sessions.
- **Input and Output Protection** *(Display Protection GA; Input Protection in preview)* - securing the display path and keyboard input of Cloud PC and AVD sessions against threats on the local device such as keyloggers.
- **Windows Server 2025 with AVD Hybrid** *(Private preview)* - multi-user AI development environments on Windows Server, managed through Windows Server and Azure Virtual Desktop infrastructure.

#### Windows 365
- **Monitoring and reporting in Intune** *(GA)* - a single place to monitor Cloud PC health, connection quality and configuration, with scope tags. Exporting connection and network logs to Azure Monitor is in public preview.
- **Windows 365 admin assistant** *(Public preview)* - AI experience in the Intune admin center for investigating Cloud PC issues in natural language, starting with connectivity troubleshooting.
- **Cloud PC Move** *(Public preview)* - moving selected Cloud PCs to another supported region or network without editing the provisioning policy.
- **License and utilization report** *(Public preview)* - assigned and unassigned licenses by SKU, peak concurrent connections and usage hours for up to 180 days.
- **Windows 365 Reserve** *(Bulk actions for up to 1,000 Cloud PCs GA; license stacking in private preview from December 2026)* - provisioning or deprovisioning up to 1,000 Reserve Cloud PCs in one request.
- **Windows 365 Flex shared mode** *(Snapshot-based reset in public preview)* - a snapshot-based reset option for shared Cloud PCs.
- **WinRE Startup Repair for Cloud PCs** *(Preview planned for early 2027)* - repairing Cloud PCs that fail to boot through the Windows Recovery Environment.
- **Windows 365 for Agents** *(Persistent Cloud PCs in Frontier private preview; Copilot Studio harness preview from December 2026; Microsoft Foundry preview early 2027)* - Cloud PCs that AI agents use to run apps, now eligible for Copilot Credits.
- **Windows 365 Link** *(Webex and Zoom VDI plugins in preview from December 2026)* - optimized Webex and Zoom calls on Windows 365 Link devices.

#### Windows App
- **Mobile Application Management (MAM) for Windows** *(Public preview)* - protecting Cloud PC data with app protection policies when users connect from managed or unmanaged Windows devices.
- **New in-session connection experience and HID redirection** *(Public preview, opt-in)* - an updated in-session experience in Windows App for Windows and redirection of human interface devices.

#### Microsoft Intune
- **Windows Server management in Intune** *(Insider preview)* - managing eligible Windows Server machines in Intune, including persistent virtual desktop session scenarios and Windows Autopatch update management for servers and clients.
- **Enterprise App Management** *(Automatic updates for more Windows apps and app in-use detection in private preview)* - keeping more eligible and verified Windows apps up to date automatically.
- **CIS benchmark auditing** *(Public preview)* - auditing devices against Center for Internet Security benchmarks in Intune Advanced Analytics.
- **Vulnerability Remediation Agent** *(Limited public preview)* - AI agent in Intune that helps remediate vulnerabilities on managed devices.

### Azure Virtual Desktop

- [Azure Virtual Desktop Documentation (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/?wt.mc_id=MVP_579217)  
  Complete documentation for deploying and managing Azure Virtual Desktop.
- [Azure Virtual Desktop Product Page](https://azure.microsoft.com/en-us/products/virtual-desktop/?wt.mc_id=MVP_579217)  
  Official product page for Azure Virtual Desktop on the Azure website.
- [What's new in Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/whats-new?wt.mc_id=MVP_579217)  
  Monthly updates listing the latest features and improvements in Azure Virtual Desktop.
- [Azure Virtual Desktop Pricing](https://azure.microsoft.com/en-us/pricing/details/virtual-desktop/?wt.mc_id=MVP_579217)  
  Overview of the per-user access pricing model and session host virtual machine costs, plus the per user per month fee for Azure Virtual Desktop Hybrid and the per virtual core fee for Azure Virtual Desktop on Azure Local.
- [Regional host pools (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/regional-host-pools?wt.mc_id=MVP_579217)  
  How regional host pools store host pool metadata in the selected Azure region to remove cross-region dependencies, generally available since September 2026.
- [Prerequisites for Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/prerequisites?wt.mc_id=MVP_579217)  
  Network, identity and subscription requirements before deploying Azure Virtual Desktop.
- [Deploy Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/deploy-azure-virtual-desktop?wt.mc_id=MVP_579217)  
  Step-by-step guide to creating pooled or personal host pools, workspaces, application groups and session hosts in Azure Virtual Desktop.
- [Create and assign an autoscale scaling plan (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/autoscale-create-assign-scaling-plan?wt.mc_id=MVP_579217)  
  How to configure scaling plans to automatically start and stop session hosts based on demand, reducing compute costs.
- [Personal desktop assignment (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/configure-host-pool-personal-desktop-assignment-type?wt.mc_id=MVP_579217)
  How to configure automatic or direct assignment for personal desktops, including multiple personal desktops per user.
- [RemoteApp streaming (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/publish-applications-stream-remoteapp?wt.mc_id=MVP_579217)  
  How to publish individual applications instead of full desktops using RemoteApp, reducing bandwidth and simplifying the user experience.
- [Watermarking in Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/watermarking?wt.mc_id=MVP_579217)  
  How to enable QR-code watermarks in RDP sessions to deter and trace unauthorized screen captures.
- [Configure context-based redirections (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/context-based-redirections?tabs=azure-virtual-desktop&wt.mc_id=MVP_579217)  
  Combined Azure Virtual Desktop and Windows 365 guide for controlling clipboard, drive, printer and USB redirection with Microsoft Entra authentication context and Conditional Access, including RemoteApp sessions. Generally available since November 2026.
- [Screen capture protection (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/screen-capture-protection?wt.mc_id=MVP_579217)  
  Policy that prevents client-side tools from capturing session content, relevant for regulated industries.
- [Display Protection for Windows 365 and Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/display-protection?wt.mc_id=MVP_579217)  
  How to secure the display path between session hosts or Cloud PCs and supported endpoint devices, configured per host pool. It's the output part of Input and Output Protection and generally available since November 2026.
- [Input Protection (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/input-protection?wt.mc_id=MVP_579217)  
  How to protect keyboard input in remote sessions against keyloggers on the local device (preview), including the RDP property for host pools and the cleanup of the older `fWCIOKeyboardInputProtection` registry setting.
- [RemoteApp enhancements (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/remoteapp-enhancements?wt.mc_id=MVP_579217)  
  Overview of the RemoteApp window, Snap, z-order and full-screen improvements that became generally available in November 2026.
- [Licensing Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/licensing?wt.mc_id=MVP_579217)
  Eligible Windows, Microsoft 365 and Remote Desktop Services licenses for Azure Virtual Desktop deployments.
- [Security recommendations for Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/security-recommendations?wt.mc_id=MVP_579217)  
  Security guidance for AVD deployments covering identity, networking, session security and data protection.
- [Secure Boot Certificate Updates for Azure Virtual Desktop (Microsoft Support, KB5080931)](https://support.microsoft.com/en-us/servicing/os/secure-boot/2026/02/secure-boot-certificate-updates-for-azure-virtual-desktop)  
  Guidance for moving Secure Boot enabled session hosts and Azure Compute Gallery golden images to the 2023 certificates, since the 2011 certificates started expiring in June 2026. Covers inventory and monitoring options, automatic and IT-initiated deployment methods and known issues.
- [Optimize Azure Virtual Desktop using insights from a Well-Architected Review Assessment (Tech Community)](https://techcommunity.microsoft.com/blog/AzureArchitectureBlog/optimize-azure-virtual-desktop-using-insights-from-a-well-architected-review-assessment/4375459?wt.mc_id=MVP_579217)  
  Guidance on evaluating AVD environments with the Well-Architected Framework assessment to identify risks, measure maturity and improve architecture quality.

### Azure Virtual Desktop Hybrid and Azure Local

- [Azure Virtual Desktop Hybrid Overview (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/hybrid-overview?wt.mc_id=MVP_579217)  
  Overview of Azure Virtual Desktop Hybrid, which keeps the AVD service in Azure while running session hosts on any on-premises hypervisor or bare-metal Windows Server through Azure Arc. Generally available since September 2026, it does not support Windows 10 or Windows 11 Enterprise multi-session, autoscale, power management or Start VM on Connect.
- [Azure Virtual Desktop Hybrid is now generally available (Tech Community)](https://techcommunity.microsoft.com/blog/azurevirtualdesktopblog/microsoft-azure-virtual-desktop-hybrid-is-now-generally-available/4550523?wt.mc_id=MVP_579217)  
  General availability announcement from September 2026 for session hosts on Arc-enabled servers running on Hyper-V, VMware vSphere, Nutanix AHV or physical hardware.
- [Deploy Azure Virtual Desktop Hybrid (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/deploy-azure-virtual-desktop-hybrid?wt.mc_id=MVP_579217)  
  How to install the Azure Virtual Desktop Arc extension on an Arc-enabled machine to install the AVD components and register it with a host pool.
- [Azure Virtual Desktop Hybrid pricing and licensing (Microsoft, PDF)](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/azure/Azure-Virtual-Desktop-Hybrid-Per-user-per-month-pricing.pdf)  
  One-page summary of the AVD Hybrid service fee of $10 per user per month, which covers the AVD service for Windows 11 single-session and Windows Server session hosts. Users still need a Windows license (Microsoft 365 E3/E5/F3/F5, Business Premium, Windows Enterprise E3/E5 or Windows VDA) or an RDS license (RDS CAL with Software Assurance, RDS User Subscription or RDS SAL). Purchase goes through the Microsoft account team.
- [Azure Virtual Desktop on Azure Local (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/azure-local-overview?wt.mc_id=MVP_579217)  
  Running Azure Virtual Desktop session hosts on Azure Local for data residency, latency and on-premises scenarios. In contrast to generic AVD Hybrid, Azure Local also supports Windows 11 and Windows 10 Enterprise multi-session alongside single-session desktops and Windows Server images. The AVD service fee on Azure Local is billed per session host virtual core per hour instead of per user, which usually comes out cheaper with multi-session.
- [Microsoft Entra only join for AVD on Azure Local (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/azure-local-overview?wt.mc_id=MVP_579217#limitations)  
  AVD session hosts on Azure Local support native Microsoft Entra join, removing the need for an AD DS domain. Deploy these session hosts through PowerShell or other automated methods, since the AVD portal only adds session hosts to an AD DS domain.

### FSLogix

- [FSLogix Documentation (Microsoft Docs)](https://learn.microsoft.com/en-us/fslogix/?wt.mc_id=MVP_579217)  
  Complete documentation for FSLogix profile and Office container solutions, now part of Microsoft 365.
- [FSLogix profile containers with Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/fslogix-profile-containers?wt.mc_id=MVP_579217)
  How FSLogix profile containers redirect and persist user profiles in non-persistent virtual environments, replacing roaming profiles and folder redirection.
- [Configure FSLogix profile containers with Azure Files (Microsoft Docs)](https://learn.microsoft.com/en-us/fslogix/how-to-configure-profile-container-azure-files-active-directory?wt.mc_id=MVP_579217)
  How to use Azure Files (SMB) as a storage backend for FSLogix profile containers, suitable for most small and medium deployments.
- [Configure FSLogix profile containers with Azure NetApp Files (Microsoft Docs)](https://learn.microsoft.com/en-us/fslogix/how-to-configure-profile-container-netapp?wt.mc_id=MVP_579217)
  How to use Azure NetApp Files for high-performance FSLogix profile storage in large deployments or latency-sensitive workloads.
- [FSLogix Cloud Cache (Microsoft Docs)](https://learn.microsoft.com/en-us/fslogix/concepts-fslogix-cloud-cache?wt.mc_id=MVP_579217)
  How to use FSLogix Cloud Cache to replicate profile containers across multiple storage locations for resilience and business continuity.
- [FSLogix release notes (Microsoft Docs)](https://learn.microsoft.com/en-us/fslogix/overview-release-notes?wt.mc_id=MVP_579217)  
  Release notes and update history for FSLogix versions.
- [Action required: Windows Kerberos hardening (RC4) may affect FSLogix profiles on SMB storage (Microsoft Tech Community)](https://techcommunity.microsoft.com/blog/fslogix-blog/action-required-windows-kerberos-hardening-rc4-may-affect-fslogix-profiles-on-sm/4506378?wt.mc_id=MVP_579217)  
  Background on the Windows Kerberos hardening change that started in April 2026 and defaults unset AD object encryption to AES-SHA1 instead of RC4. Enforcement completed in July 2026, so FSLogix profiles on SMB storage integrated with Active Directory can fail to authenticate until service accounts and AD objects support AES-SHA1.

### Azure Files

- [Azure Files Documentation (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/storage/files/?wt.mc_id=MVP_579217)
  Documentation hub for Azure Files, the managed SMB file share service commonly used as FSLogix profile container storage for AVD.
- [Overview of Azure Files identity-based authentication for SMB access (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-active-directory-overview?wt.mc_id=MVP_579217)
  Overview of identity-based access for Azure Files over SMB, including share-level, directory-level and file-level permission models.
- [Enable Microsoft Entra Kerberos authentication for hybrid and cloud-only identities on Azure Files (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable?tabs=azure-portal%2Cintune&wt.mc_id=MVP_579217)
  How to enable Kerberos authentication for Azure Files with hybrid identities and cloud-only identities, useful for FSLogix profile containers on Entra-joined AVD session hosts.
- [Assign share-level permissions for Azure file shares (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-assign-share-level-permissions?wt.mc_id=MVP_579217)
  How to grant SMB access with Azure RBAC roles or default share-level permissions, including the default permission model required for cloud-only identities.
- [Configure directory and file-level permissions for Azure Files (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-configure-file-level-permissions?wt.mc_id=MVP_579217)
  How to configure Windows ACLs for Azure file shares, including differences between hybrid identities and cloud-only identities when using Microsoft Entra Kerberos.
- [Entra-only identities for Azure Files SMB now generally available (Azure Blog)](https://azure.microsoft.com/en-us/blog/azure-files-entra-only-identities-advancing-cloud-native-identity-and-security/?wt.mc_id=MVP_579217)
  Announcement of the general availability (May 19, 2026) of Microsoft Entra-only identities for Azure Files SMB, enabling identity-based access to SMB file shares using cloud-only Entra ID accounts without on-premises Active Directory, which is directly relevant to FSLogix profile containers on Entra-joined AVD session hosts.

### App Attach

- [App Attach overview (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/app-attach-overview?wt.mc_id=MVP_579217)  
  Introduction to App Attach, which allows MSIX, Appx and App-V packages to be staged and delivered dynamically to AVD session hosts without installation.
- [Set up App Attach (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/app-attach-setup?wt.mc_id=MVP_579217)  
  Step-by-step guide to configuring App Attach in the Azure portal, including image storage in Azure Files and assignment to host pools.
- [MSIX Packaging Tool (Microsoft Docs)](https://learn.microsoft.com/en-us/windows/msix/packaging-tool/tool-overview?wt.mc_id=MVP_579217)  
  Documentation for the MSIX Packaging Tool used to convert existing application installers to MSIX format for use with App Attach.
- [Test MSIX App Attach packages (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/app-attach-test-msix-packages?wt.mc_id=MVP_579217)  
  How to validate MSIX packages before deploying them through App Attach to avoid session host issues.

### Windows App

- [Windows App Documentation (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-app/?wt.mc_id=MVP_579217)  
  Documentation for Windows App, the unified Microsoft client for Azure Virtual Desktop, Windows 365 and Remote Desktop Services.
- [Get started with Windows App on Windows (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-app/get-started-connect-devices-desktops-apps?wt.mc_id=MVP_579217)  
  How to install and connect to Azure Virtual Desktop resources using Windows App on Windows.
- [Windows App on macOS (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-app/get-started-connect-devices-desktops-apps?pivots=macos&wt.mc_id=MVP_579217)  
  How to use Windows App to access AVD on macOS devices.
- [Compare Windows App features across platforms and devices (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-app/compare-platforms-features?pivots=azure-virtual-desktop&wt.mc_id=MVP_579217)
  Feature matrix comparing Windows App support for Azure Virtual Desktop across Windows, macOS, iOS, iPadOS, Android, Chrome OS, web browsers and Meta Quest.
- [What's new in Windows App (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-app/whats-new?wt.mc_id=MVP_579217)  
  Release notes and changelogs for the Windows App client across all supported platforms, including public release downloads for Windows outside of the Microsoft Store.
  - [Windows App public release download - Windows 64-bit](https://go.microsoft.com/fwlink/?linkid=2262633)
    Direct Windows App installer for 64-bit Windows devices outside of the Microsoft Store.
  - [Windows App public release download - Windows 32-bit](https://go.microsoft.com/fwlink/?linkid=2318514)
    Direct Windows App installer for 32-bit Windows devices outside of the Microsoft Store.
  - [Windows App public release download - Windows Arm64](https://go.microsoft.com/fwlink/?linkid=2318621)
    Direct Windows App installer for Arm64 Windows devices outside of the Microsoft Store.

### Windows 365

- [Windows 365 Documentation (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/?wt.mc_id=MVP_579217)
  Documentation hub for Windows 365, Microsoft's Cloud PC service for streaming personalized Windows desktops from the Microsoft Cloud.
- [What is Windows 365? (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/overview?wt.mc_id=MVP_579217)
  Overview of Windows 365 editions, Cloud PC concepts, licensing and access options including Windows App, the web client and Windows 365 Link.
- [Windows 365 Enterprise and Frontline Documentation (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/?wt.mc_id=MVP_579217)
  Documentation for planning, provisioning, managing and securing Cloud PCs with Microsoft Intune.
- [Windows 365 Business Documentation (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/business/?wt.mc_id=MVP_579217)
  Documentation for smaller organizations using Windows 365 Business Cloud PCs with streamlined setup and management.
- [Windows 365 requirements (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/requirements?wt.mc_id=MVP_579217)
  Identity, licensing, Intune, Azure and role requirements for Windows 365 Enterprise, Frontline and Government deployments.
- [Provisioning in Windows 365 (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/provisioning?wt.mc_id=MVP_579217)
  Overview of the automated process that creates, configures and assigns Cloud PCs to licensed users.
- [Create provisioning policies (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/create-provisioning-policy?wt.mc_id=MVP_579217)
  How to define the rules Windows 365 uses to provision Cloud PCs for assigned Microsoft Entra groups.
- [Access a Cloud PC (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/end-user-access-cloud-pc?wt.mc_id=MVP_579217)
  Supported client and browser options for users connecting to Windows 365 Cloud PCs.
- [Windows 365 Azure network connection (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/virtual-desktop/windows-365-azure-network-connection?wt.mc_id=MVP_579217)
  Architecture guidance for connecting Windows 365 Cloud PCs to customer-managed Azure networks and on-premises resources.
- [What's new in Windows 365 Enterprise and Frontline (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/whats-new?wt.mc_id=MVP_579217)
  Release notes for Windows 365 Enterprise and Frontline features, updates and service improvements.
- [What is Windows 365 Flex? (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/introduction-windows-365-flex?wt.mc_id=MVP_579217)
  Overview of Windows 365 Flex in dedicated mode (up to three Cloud PCs per license with one concurrent session) and shared mode, including intelligent prestart and Session State Retention, which hibernates idle dedicated Cloud PCs instead of powering them off (GA: October 2026).
- [Managing Windows 365 Reserve (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/windows-365-reserve-manage?wt.mc_id=MVP_579217)
  Setup and operations guide for Reserve Cloud PCs with 10 days of access per user and year, including optional auto-deprovisioning of unused Reserve Cloud PCs that keeps the remaining access days (preview: October 2026).
- [Remote connection experience (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/remote-connection-experience?wt.mc_id=MVP_579217)
  How to set the default display experience for Cloud PCs (GA: October 2026) and target remote connection settings at device groups or all devices, while Cloud PC configurations and Windows App settings can target all users (preview: October 2026).
- [Deprovision or end grace period for Cloud PCs in Windows 365 (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/end-grace-period?wt.mc_id=MVP_579217)
  How to deprovision Cloud PCs in the grace period, now in bulk from the provisioning policy view or the Intune Bulk Action Wizard for Enterprise and Flex dedicated Cloud PCs (GA: October 2026).
- [Requirements for Azure storage accounts used with Windows 365 (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/requirements-azure-storage-accounts?wt.mc_id=MVP_579217)
  Requirements for the customer storage accounts that receive Cloud PC snapshots for forensics, compliance and disaster recovery.
- [Monitor Cloud PCs (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/monitor-cloud-pcs-overview?wt.mc_id=MVP_579217)
  Overview of the Cloud PC monitoring and reporting experience in the Intune admin center for health, connection quality and configuration, generally available since November 2026.
- [Send Windows 365 log data to Azure Storage, Event Hub, or Log Analytics (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/w365diagnosticsettings?wt.mc_id=MVP_579217)
  How to export Cloud PC connection, connection error and network logs to Azure Monitor destinations (preview).
- [Cloud PC Move (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/move-cloud-pc?wt.mc_id=MVP_579217)
  How to move selected Cloud PCs to a different supported region or network without changing the provisioning policy (preview).
- [License and utilization (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/license-utilization?wt.mc_id=MVP_579217)
  Report of assigned and unassigned Windows 365 licenses, peak concurrent connections and usage over up to 180 days (preview).

### Windows 365 Link

- [Windows 365 Link Documentation (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/link/?wt.mc_id=MVP_579217)
  Documentation hub for Windows 365 Link, Microsoft's purpose-built Cloud PC hardware device.
- [What is Windows 365 Link? (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/link/overview?wt.mc_id=MVP_579217)
  Overview of the secure Cloud PC device experience, hardware concept, Intune management model and core requirements.
- [Windows 365 Link deployment overview (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/link/deployment-overview?wt.mc_id=MVP_579217)
  Admin guidance for preparing Microsoft Entra ID, Intune enrollment, filters and Conditional Access before onboarding devices.
- [Requirements for Windows 365 Link deployment (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/link/requirements?wt.mc_id=MVP_579217)
  Licensing, Microsoft Entra ID, Intune and Windows 365 single sign-on requirements for deploying Windows 365 Link devices.
- [Set up your Windows 365 Link and sign in (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/link/setup?wt.mc_id=MVP_579217)
  First-run setup flow for users connecting Windows 365 Link to their work or school account and Cloud PC.
- [Sign in to, sign out, or lock your Windows 365 Link (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/link/sign-in?wt.mc_id=MVP_579217)
  User guidance for daily sign-in, sign-out and lock workflows on Windows 365 Link.
- [What's new in Windows 365 Link (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/link/whats-new?wt.mc_id=MVP_579217)
  Release notes for Windows 365 Link builds, product improvements and device updates.

### Microsoft Intune

- [Microsoft Intune Documentation (Microsoft Docs)](https://learn.microsoft.com/en-us/intune/?wt.mc_id=MVP_579217)
  Documentation hub for Microsoft Intune endpoint management, app management, endpoint security and device compliance.
- [Manage the operating system of Azure Virtual Desktop session hosts (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/management?wt.mc_id=MVP_579217)
  Overview of using Microsoft Intune or Configuration Manager to manage Azure Virtual Desktop session hosts.
- [Using Azure Virtual Desktop single-session with Microsoft Intune (Microsoft Docs)](https://learn.microsoft.com/en-us/intune/solutions/azure-virtual-desktop?wt.mc_id=MVP_579217)
  How to manage personal desktop session hosts with Intune policy, apps, compliance policy and Conditional Access.
- [Using Azure Virtual Desktop multi-session with Microsoft Intune (Microsoft Docs)](https://learn.microsoft.com/en-us/intune/solutions/azure-virtual-desktop-multi-session?wt.mc_id=MVP_579217)
  How to manage Windows Enterprise multi-session session hosts using device-scope and user-scope Intune policies.
- [Use the Intune settings catalog (Microsoft Docs)](https://learn.microsoft.com/en-us/intune/device-configuration/settings-catalog/?wt.mc_id=MVP_579217)
  How to create granular configuration profiles with device and user scope settings, including Windows Enterprise multi-session filters.
- [Intune security baselines (Microsoft Docs)](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/overview?wt.mc_id=MVP_579217)
  Overview of Intune security baseline profiles for Windows devices and endpoint security configuration.
- [Windows App Deployment by Using Microsoft Intune (Microsoft Docs)](https://learn.microsoft.com/en-us/intune/app-management/deployment/deploy-windows?wt.mc_id=MVP_579217)
  How to deploy Windows applications to managed devices with Intune, including app assignment and deployment behavior. It covers Windows apps in general, not only the Windows App client.
- [Configure clipboard redirection with Microsoft Intune (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/redirection-configure-clipboard?tabs=intune&wt.mc_id=MVP_579217)
  How to configure clipboard redirection for Azure Virtual Desktop session hosts using Intune settings catalog or Group Policy.
- [Manage Windows Update ring policies with Intune (Microsoft Docs)](https://learn.microsoft.com/en-us/intune/device-updates/windows/manage-update-rings?wt.mc_id=MVP_579217)
  How Windows Update ring policies define update behavior for Windows devices; for AVD multi-session, use supported Windows Update settings in the Settings catalog.

### Monitoring and Insights

- [Azure Virtual Desktop Insights (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/insights?wt.mc_id=MVP_579217)  
  How to use AVD Insights, an Azure Monitor workbook, to monitor session host health, user connections and resource consumption from a single view.
- [Azure Virtual Desktop Insights glossary (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/insights-glossary?wt.mc_id=MVP_579217)  
  Definitions of the terms and metrics used in Azure Virtual Desktop Insights, useful when reading its reports or building custom Log Analytics queries.
- [Diagnostic settings in Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/diagnostics-log-analytics?wt.mc_id=MVP_579217)  
  How to enable and route AVD diagnostic logs to Log Analytics for custom querying and long-term retention.
- [Azure Virtual Desktop Insights use cases (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/insights-use-cases?wt.mc_id=MVP_579217)
  How to use Azure Virtual Desktop Insights to review host performance, connection reliability, latency and client usage.
- [Set up service alerts for Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/set-up-service-alerts?wt.mc_id=MVP_579217)
  How to create Azure Service Health alerts for Azure Virtual Desktop service issues, health advisories and planned maintenance.

### Network

- [Network connectivity in Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/network-connectivity?wt.mc_id=MVP_579217)  
  Explains how RDP Shortpath, reverse connect transport and the AVD Gateway work together, with guidance for optimizing network paths.
- [RDP Shortpath for Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/rdp-shortpath?wt.mc_id=MVP_579217)  
  How to enable direct UDP-based connectivity between clients and session hosts to reduce latency and improve session quality.
- [Private Link for Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/private-link-overview?wt.mc_id=MVP_579217)  
  Overview of using Azure Private Link to route AVD control plane and session traffic over private networks, removing the need for public internet exposure.
- [Set up Private Link with Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/private-link-setup?wt.mc_id=MVP_579217)  
  Step-by-step guide to creating private endpoints for the AVD feed, connection and global discovery, including the private DNS zones required for name resolution.
- [Azure Private Endpoint private DNS zone values (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns?wt.mc_id=MVP_579217)  
  Reference of the recommended private DNS zone names for Azure services that support private endpoints, including the `privatelink.wvd.microsoft.com` and `privatelink-global.wvd.microsoft.com` zones used by Azure Virtual Desktop.
- [Required FQDNs and endpoints for Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/required-fqdn-endpoint?wt.mc_id=MVP_579217)  
  List of FQDNs and endpoints that session hosts and clients must be able to reach for Azure Virtual Desktop to deploy and connect, grouped by session host virtual machines and end user devices.
- [Check access to required FQDNs and endpoints for Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/check-access-validate-required-fqdn-endpoint?wt.mc_id=MVP_579217)  
  How to run the Azure Virtual Desktop Agent URL Tool on a session host to validate that all required FQDNs and endpoints are reachable.
- [Use Azure Firewall to protect Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/firewall/protect-azure-virtual-desktop?wt.mc_id=MVP_579217)  
  How to filter session host outbound traffic with Azure Firewall using the `WindowsVirtualDesktop` FQDN tag and service tag, including a sample policy from the RDS-Templates repository.
- [Azure service tags overview (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview?wt.mc_id=MVP_579217)  
  How service tags group Azure service IP ranges so they can be used in network security group rules, Azure Firewall and user-defined routes instead of maintaining IP lists manually.
- [Network endpoints for Microsoft Intune (Microsoft Docs)](https://learn.microsoft.com/en-us/intune/fundamentals/endpoints?wt.mc_id=MVP_579217)  
  Consolidated list of IP addresses, FQDNs and ports that Intune-managed devices need through firewalls and proxies, relevant when managing AVD session hosts and Cloud PCs with Intune.
- [Network requirements for Windows 365 (Microsoft Docs)](https://learn.microsoft.com/en-us/windows-365/enterprise/requirements-network?wt.mc_id=MVP_579217)  
  Virtual network, DNS, service URL and port requirements for provisioning and connecting to Windows 365 Cloud PCs on a customer-managed Azure network.
- [Microsoft 365 URLs and IP address ranges (Microsoft Docs)](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges?wt.mc_id=MVP_579217)  
  Authoritative list of Microsoft 365 endpoints, including Microsoft Entra ID and Office 365, that AVD session hosts and clients often need to reach in restricted networks.

### Architecture and Best Practices

- [Get started with virtual desktop architecture design (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/virtual-desktop/virtual-desktop-get-started?wt.mc_id=MVP_579217)  
  Entry point for Azure Virtual Desktop architecture guidance. The former Cloud Adoption Framework and Well-Architected Framework articles for AVD now redirect to the general product overview, so this page is the place to start.
- [Azure Virtual Desktop landing zone design guide (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/landing-zones/azure-virtual-desktop/design-guide?wt.mc_id=MVP_579217)  
  Design areas and baseline reference architecture for running AVD in an application landing zone, covering networking, identity, storage and management. The AVD Accelerator implements it in Bicep and Terraform.
- [Multi-region BCDR for Azure Virtual Desktop (Azure Architecture Center)](https://learn.microsoft.com/en-us/azure/architecture/example-scenario/azure-virtual-desktop/azure-virtual-desktop-multi-region-bcdr?wt.mc_id=MVP_579217)  
  Architecture for deploying AVD across multiple Azure regions to meet business continuity and disaster recovery requirements.
- [Image lifecycle management for Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/set-up-golden-image?wt.mc_id=MVP_579217)  
  Guidance on building and maintaining golden images (session host templates) using Azure Compute Gallery and Azure Image Builder.
- [Azure Image Builder overview (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-machines/image-builder-overview?wt.mc_id=MVP_579217)  
  Overview of the Azure Image Builder service used to automate the creation and distribution of custom AVD session host images.
- [RBAC for Azure Virtual Desktop (Microsoft Docs)](https://learn.microsoft.com/en-us/azure/virtual-desktop/rbac?wt.mc_id=MVP_579217)  
  Overview of built-in roles and how to delegate management tasks across operations, helpdesk and infrastructure teams in AVD.

### GitHub Repositories

- [AVD Accelerator (GitHub)](https://github.com/Azure/avdaccelerator)  
  Official Microsoft repository with Bicep and Terraform reference implementations for deploying AVD following the enterprise-scale landing zone pattern.
- [RDS-Templates (GitHub)](https://github.com/Azure/RDS-Templates)  
  Official Microsoft repository containing ARM templates and PowerShell scripts for host pool creation, session host provisioning and application group management.

---

## Third Party

*Independent vendors offering management, testing, assessment and access solutions for Azure Virtual Desktop environments.*

### Management Platforms

*Software commonly used to manage, automate and optimize Azure Virtual Desktop infrastructure.*

#### Nerdio

- [Nerdio Manager for Enterprise](https://getnerdio.com/nerdio-manager/enterprise/)
  Enterprise AVD management platform for automating host pool sizing, image management, cost optimization and session lifecycle from a single console.
- [Nerdio Resource Hub](https://getnerdio.com/resources/)
  Official Nerdio resources covering deployment, automation and day-to-day operations.
- [Nerdio Cost Estimator](https://getnerdio.com/pricing/msp/nerdio-cost-estimator/)  
  Wizard in Nerdio Manager for MSP for calculating infrastructure, Microsoft service and Nerdio implementation costs when quoting AVD environments for customers.
- [Nerdio - AVD for Azure Local](https://getnerdio.com/azure-local/)
  Nerdio overview of Azure Local capabilities and how Nerdio Manager supports Azure Virtual Desktop on hybrid infrastructure.
- [Nerdio - Azure Virtual Desktop for Hybrid Environments](https://getnerdio.com/avd-hybrid/)
  Nerdio overview for managing Azure Virtual Desktop session hosts across hybrid infrastructure.

#### ControlUp

- [ControlUp - Windows 365 and Azure Virtual Desktop](https://www.controlup.com/solutions/microsoft/)  
  ControlUp landing page for Windows 365 and AVD, covering real-time session analytics, automated remediation and user experience monitoring.
- [ControlUp - Platform Overview](https://www.controlup.com/platform/)  
  Overview of ControlUp's agent-based telemetry, script-based automation and multi-tenant management capabilities for AVD and hybrid EUC environments.

#### Hydra by Login VSI

- [Hydra - Landing Page](https://www.loginvsi.com/products/hydra/)  
  Hydra product overview from Login VSI, covering image lifecycle management and AVD host pool automation. Hydra was created by Marcel Meurer at ITProCloud, which has been part of Login VSI since June 2025.
- [Hydra - Product Documentation](https://docs.loginvsi.com/hydra)  
  Official Hydra documentation from Login VSI covering installation, configuration and day-to-day operations.
- [Hydra - Deployment Repository (GitHub)](https://github.com/MarcelMeurer/WVD-Hydra)  
  Public repository with the Hydra deployment templates, release binaries and setup guides. Hydra is a proprietary product. A free community edition covers up to 5 session hosts per host pool, 5 host pools, 100 users and a single tenant. The licensed edition costs $5 per concurrent user per month.
- [Hydra - Imaging, Rollout and Management for Azure Virtual Desktop](https://blog.itprocloud.de/AVD-Hydra-For-Azure-Stack-HCI-Deplyoment-Management/)  
  Article by Marcel Meurer on configuring Hydra for automated image management and rollout in AVD and Azure Local environments.

#### Citrix

- [Citrix DaaS for Azure](https://docs.citrix.com/us/en/citrix-daas-azure.html)  
  Citrix Desktop as a Service offering on Azure, providing Citrix application delivery and management capabilities on top of Azure compute infrastructure.
- [Citrix DaaS Documentation](https://docs.citrix.com/us/en/home/citrix-daas.html)  
  Complete Citrix DaaS documentation covering site configuration, machine catalog creation and Citrix policy management.
- [Citrix Virtual Apps and Desktops - Connecting Azure Local (Docs)](https://docs.citrix.com/us/en/citrix-virtual-apps-desktops/2507-ltsr/install-configure/connections/connection-azure-local.html)  
  Guide on using Citrix Virtual Apps and Desktops with Azure Local infrastructure as the hosting layer.

### Testing and Assessment

*Tools used to test application compatibility, simulate user load and measure session host performance and cost.*

#### Login VSI

- [Login VSI - Login Enterprise for Azure Virtual Desktop](https://www.loginvsi.com/solutions/avd-login-enterprise/)  
  Login VSI landing page for AVD, covering how to benchmark session host capacity and validate user density before production rollout with Login Enterprise.
- [Login VSI - Documentation](https://docs.loginvsi.com/)  
  Documentation hub for Login VSI products, including Login Enterprise and Hydra.

#### Lakeside SysTrack

- [Lakeside SysTrack - Azure Virtual Desktop](https://www.lakesidesoftware.com/solution-briefs/right-size-virtual-desktops-azure-systrack/)  
  SysTrack landing page for AVD, covering digital experience monitoring, right-sizing and migration readiness assessments for moving workloads to AVD.
- [Lakeside SysTrack - Digital Experience Monitoring](https://www.lakesidesoftware.com/blog/what-is-digital-experience-monitoring/)  
  How Lakeside collects continuous endpoint telemetry to measure user experience quality inside AVD sessions and identify degradation before it affects users.

#### WorkspaceDNA (formerly Rimo3)

- [WorkspaceDNA - Citrix to AVD Migration](https://www.workspacedna.com/citrix-to-avd-migration)  
  WorkspaceDNA landing page for automated application compatibility and regression testing in AVD and Windows 365 migration projects. Rimo3 rebranded as WorkspaceDNA in July 2026 and kept its product names (Change360, Patch360 and others).
- [WorkspaceDNA - Platform Overview](https://www.workspacedna.com/platform)  
  How WorkspaceDNA automates application testing at scale, reducing manual effort and risk for large application portfolios migrating to AVD.

#### FinOps Beacon

- [FinOps Beacon - AVD Cost per User Calculator](https://finopsbeacon.com/avd-cost-per-user)  
  Free browser worksheet that compares host pool cost per active user across two seven-day periods around a change, plus a KQL query on WVDConnections that counts distinct connected users in each period. It needs no sign-in or upload and works without the paid FinOps Beacon cost scanning service. The page explains the query's limits, such as sessions that stay connected across the period boundary.

### Thin Clients

*Hardware and software vendors offering purpose-built thin client endpoints for accessing Azure Virtual Desktop.*

#### IGEL

- [IGEL - Azure Virtual Desktop](https://www.igel.com/microsoft/)  
  IGEL landing page for AVD, covering how IGEL OS provides a secure and managed thin client endpoint for accessing AVD sessions with minimal local attack surface.
- [IGEL Community](https://www.igel.de/community/)  
  Community hub for IGEL users and administrators with AVD-specific discussions, how-to guides and troubleshooting resources.
- [IGEL Ready Program](https://www.igel.de/ready/)  
  Partner ecosystem listing hardware and peripherals certified to work with IGEL OS in AVD environments.

#### 10ZiG

- [10ZiG - Azure Virtual Desktop](https://www.10zig.com/resource/azure-virtual-desktop/)  
  10ZiG resource page for AVD, covering thin client hardware and 10ZiG NOS purpose-built for accessing Azure Virtual Desktop environments.
- [10ZiG Manager - Central Management](https://www.10zig.com/product/solutions/10zig-manager/)  
  Overview of 10ZiG's endpoint management platform for deploying and maintaining 10ZiG thin clients at scale in AVD deployments.

---

## Community

*Resources from the Azure Virtual Desktop community, plus the channels, trainings and events where Microsoft and the community meet. Vendor products are listed in the Third Party section.*

### Blog

*To avoid an excessive list, only entire blogs are referenced, not individual posts.*

- [schmitt-nieto.com](https://schmitt-nieto.com/tags/#azure-virtual-desktop)  
  Blog with hands-on content about AVD implementation and management.
- [gettothe.cloud](https://www.gettothe.cloud/)  
  Blog by [Alex ter Neuzen](https://www.linkedin.com/in/aterneuzen) focused mainly on AVD, Windows Cloud and IaC.
- [AVD Community Newsletter](https://avdcommunity.com/category/newsletter/)
  Community-run newsletter curated mainly by Aresh Sarkari, with recurring AVD links, Microsoft announcements and contributions from authors such as Johan Vanneuville, Marcel Meurer and Travis Roberts.
- [Windows365, AVD Weekly News](https://www.linkedin.com/newsletters/windows365-avd-weekly-news-7409581308168806400/)
  LinkedIn newsletter by [Michel Roth](https://www.linkedin.com/in/michelroth/) collecting weekly Windows 365, Azure Virtual Desktop and endpoint management news from Microsoft and community authors.
- [Golden Image](https://weekly.modern-euc.com/)
  Weekly EUC digest by Wayne Bellows, Senior TAM at Nerdio, published every Monday with Microsoft releases, community blogs, videos and upcoming deadlines for Azure Virtual Desktop, Windows 365, Intune and Entra. His blog [Modern EUC](https://modern-euc.com/) adds field notes from enterprise AVD and Windows 365 projects.
- [AskAresh](https://askaresh.com/)
  Blog by Aresh Sarkari with hands-on AVD, Terraform, automation and end-user computing content frequently referenced by the AVD Community Newsletter.
- [johanvanneuville.com](https://johanvanneuville.com/category/avd/)
  Blog by MVP [Johan Vanneuville](https://www.linkedin.com/in/johan-vanneuville-64142b4b/) covering Azure Virtual Desktop, Windows 365, Nerdio and cloud endpoint security.
- [whyazure.in](https://whyazure.in/category/azure-virtual-desktop/)
  Blog by Azure Virtual Desktop and Windows 365 MVP [Aavisek Choudhury](https://www.linkedin.com/in/aavisek-choudhury-43b6196/) with more than 150 articles on AVD and Windows 365 features, deployment and troubleshooting, plus Citrix and Azure infrastructure content.
- [blog.itprocloud.de](https://blog.itprocloud.de/)  
  Blog by [Marcel Meurer](https://www.linkedin.com/in/marcelmeurer/) featuring AVD automation tools, Hydra technical deep dives and host pool management patterns.
- [ciraltos.com](https://www.ciraltos.com/)
  Blog by Microsoft MVP Travis Roberts with practical AVD networking, regional host pool, Windows 365 and Azure infrastructure walkthroughs.
- [rozemuller.com](https://rozemuller.com/)  
  Blog by MVP [Sander Rozemuller](https://www.linkedin.com/in/sanderrozemuller/) focused on Azure Virtual Desktop automation using the REST API, PowerShell and infrastructure-as-code.
- [imab.dk](https://www.imab.dk/)
  Blog by [Martin Bengtsson](https://www.linkedin.com/in/mwbengtsson/) with practical Intune, Microsoft 365 and PowerShell content focused on implementation and scripted automation.
- [andrewstaylor.com](https://andrewstaylor.com/)
  Blog by Andrew Taylor covering Intune, FSLogix configuration without Group Policy, application packaging, AVD automation and EUC tooling.
- [All about Endpoint Management](https://eskonr.com/)
  Blog by Eswar Koneti covering Intune, Configuration Manager, Conditional Access, Windows Update for Business and AVD or Windows 365 operational scenarios.
- [All about Microsoft Intune](https://petervanderwoude.nl/)
  Blog by Peter van der Woude covering Intune, Windows 365, Cloud PCs, Conditional Access and endpoint configuration.
- [Benoit Hamet](https://blog.hametbenoit.info/)
  Blog by Benoit Hamet covering Microsoft Intune, Azure Virtual Desktop clipboard redirection and Microsoft 365 administration.
- [Call4Cloud](https://call4cloud.nl/)
  Blog by Rudy Ooms focused on Intune internals, Windows Autopilot, Endpoint Privilege Management and endpoint troubleshooting.
- [mikemdm.de](https://mikemdm.de/)  
  Blog by MVP [Michael Meier](https://www.linkedin.com/in/michael-meier-ba3b72210/) covering AVD and Azure Local labs and real-world implementations.
- [joeyverlinden.com](https://joeyverlinden.com/)  
  Blog by [Joey Verlinden](https://www.linkedin.com/in/joeyverlinden/) featuring AVD implementation guides, FSLogix tips and automation scripts.
- [msendpointmgr.com](https://msendpointmgr.com/)  
  Multi-author blog covering endpoint management including AVD image management, Intune integration and application packaging for virtual environments.
- [michaelsendpoint.com](https://michaelsendpoint.com/)  
  Blog by [Michael Frank](https://www.linkedin.com/in/michaelsendpoint/) with step-by-step Microsoft guides covering Intune, Microsoft Entra ID, Windows 365, security and PowerShell automation relevant to endpoint and AVD management.
- [blog.rjz.de](https://blog.rjz.de/)  
  Blog by [Ruben Zimmermann](https://www.linkedin.com/in/ruben-zimmermann-9908081a/) on Azure monitoring and automation. His post [Observability for Azure Virtual Desktop](https://blog.rjz.de/observability_for_avd/) covers AVD observability with SquaredUp Cloud, Log Analytics and focused KQL queries for VM state, agent health, performance metrics, user connections, configuration changes and session usage.

### LinkedIn

*Most day-to-day news on Azure Virtual Desktop arrives first on LinkedIn. Here are relevant community profiles.*

- [Christiaan Brinkhoff](https://www.linkedin.com/in/christiaanbrinkhoff/)  
  Senior Director of Product R&D at Nerdio and former Microsoft Windows Cloud product leader who publishes cloud endpoint strategy, AVD, Windows 365 and community content.
- [Ryan Mangan](https://www.linkedin.com/in/ryanmangan01/)  
  UK-based MVP who publishes detailed AVD content covering new features, optimization techniques and real-world troubleshooting cases.
- [Marcel Meurer](https://www.linkedin.com/in/marcelmeurer/)  
  Creator of WVD Admin and Hydra who shares AVD tooling updates, automation patterns and community resources.
- [Sander Rozemuller](https://www.linkedin.com/in/sanderrozemuller/)  
  Dutch MVP publishing AVD automation content focused on REST API usage, Bicep and infrastructure-as-code approaches.
- [Stefan Dingemanse](https://www.linkedin.com/in/sdingemanse/)  
  Netherlands-based MVP and AVD specialist who publishes practical content covering networking, identity and deployment automation.
- [Tom Hickling](https://www.linkedin.com/in/tomhickling/)  
  Microsoft Senior Product Manager for Azure Virtual Desktop Engineering covering enterprise deployments, service resilience and best practices.
- [Johan Vanneuville](https://www.linkedin.com/in/johan-vanneuville-64142b4b/)
  Windows and Devices MVP, Nerdio NVP and co-author of *Securing Cloud PCs and Azure Virtual Desktop* who publishes practical AVD and Windows 365 security guidance.
- [Thomas Marcussen](https://www.linkedin.com/in/thomasmarcussen/)
  Microsoft MVP and early AVD Community contributor involved in newsletter publishing and broader Microsoft endpoint community work.
- [Shabaz Darr](https://www.linkedin.com/in/shabaz-darr-900b8361/)
  Microsoft MVP and I Am IT Geek creator publishing Azure Virtual Desktop, Windows 365, Nerdio and Microsoft cloud architecture content.
- [Andrew Taylor](https://www.linkedin.com/in/andrew-taylor-41707916/)
  Microsoft MVP publishing Intune automation, AVD deployment, FSLogix configuration and endpoint management tooling.
- [Joey Verlinden](https://www.linkedin.com/in/joeyverlinden/)
  AVD and Intune community contributor publishing implementation guides, FSLogix tips, automation scripts and Envoy user environment management updates.
- [Peter van der Woude](https://www.linkedin.com/in/peterwoude/)
  Microsoft MVP focused on Microsoft Intune, Windows 365, Conditional Access and modern endpoint management.
- [Benoit Hamet](https://www.linkedin.com/in/benoithamet/)
  Microsoft cloud specialist publishing Intune, Azure Virtual Desktop, Microsoft 365 and security configuration content.
- [Rudy Ooms](https://www.linkedin.com/in/rudyooms/)
  Microsoft MVP focused on Intune internals, Windows Autopilot, Endpoint Privilege Management and endpoint troubleshooting.
- [Bas van Kaam](https://www.linkedin.com/in/basvankaamnl/)  
  End-user computing specialist and author who regularly shares community updates, book insights and technical deep dives.

### YouTube

*Channels with recurring Azure Virtual Desktop, Windows 365, Windows Cloud and related Azure infrastructure content.*

- [Azure Academy](https://www.youtube.com/c/AzureAcademy)
  Channel by Dean Cefola with Azure Virtual Desktop, Windows 365, Azure infrastructure and Microsoft cloud operations walkthroughs.
- [Microsoft Mechanics](https://www.youtube.com/@MSFTMechanics)
  Official Microsoft channel with demos and product walkthroughs for Azure Virtual Desktop, Windows 365, Windows App and Microsoft 365 services.
- [I Am IT Geek](https://www.youtube.com/@IamITGeek)
  Channel by Microsoft MVP Shabaz Darr covering Azure Virtual Desktop, Windows 365, Nerdio, Azure security and Microsoft cloud architecture.
- [John Savill's Technical Training](https://www.youtube.com/@NTFAQGuy)
  Technical training channel by John Savill covering Azure platform services, identity, networking and selected Azure Virtual Desktop scenarios.
- [Travis Roberts](https://www.youtube.com/@Ciraltos)
  Channel by Microsoft MVP Travis Roberts with Azure, AVD, Windows 365 and infrastructure tutorials often paired with Ciraltos blog posts.
- [Jonathan Edwards](https://www.youtube.com/@bearded365guy)
  Channel covering Microsoft 365, Intune, Windows 365, security and endpoint management topics relevant to AVD operations.
- [Neil McLoughlin](https://www.youtube.com/@virtualmanc)
  Channel by Neil McLoughlin covering Azure Virtual Desktop, Windows 365, Nerdio and EUC architecture topics.
- [Susanth Sutheesh](https://www.youtube.com/@SusanthSutheesh)
  Channel covering Azure Virtual Desktop, Windows 365, Intune, Microsoft 365 and endpoint administration.
- [Mike in the Cloud](https://www.youtube.com/@mwcloud)
  Channel covering Microsoft cloud administration, Azure Virtual Desktop, Windows 365 and endpoint management.

### GitHub Repos and Tools

*Official Microsoft repositories such as the AVD Accelerator and RDS-Templates are listed under [GitHub Repositories](#github-repositories) in the Official section.*

- [Awesome Azure Local - Azure Virtual Desktop (GitHub)](https://github.com/schmittnieto/awesome-azure-local#avd)  
  Companion curated list for Azure Local with a dedicated Azure Virtual Desktop section covering deployment, management tooling and community resources for running AVD on Azure Local.
- [GetToThe-Cloud - Website (GitHub)](https://github.com/GetToThe-Cloud/Website)  
  Source repository for the GetToThe.Cloud website, including AVD-related Terraform and deployment scripts used across the site.
- [Sander Rozemuller - GitHub](https://github.com/srozemuller)  
  GitHub profile of Sander Rozemuller (MVP) with scripts and modules for managing Azure Virtual Desktop through the REST API and PowerShell, covering host pools, session hosts and application groups.
- [Intune Drive Mapping Generator](https://intunedrivemapping.azurewebsites.net/DriveMapping)  
  Web generator by Nicola Suter for building Intune PowerShell scripts that map network drives on Intune-managed Windows devices. The [GitHub repository](https://github.com/nicolonsky/IntuneDriveMapping) includes source code, documentation and examples for migrating existing Group Policy drive mappings or creating mappings from scratch.
- [Envoy (GitHub)](https://github.com/j0eyv/Envoy)
  Open-source lightweight user environment manager by Joey Verlinden for Intune-managed Windows devices, useful in AVD and Windows 365 environments that need logon-time drive mappings, printer mappings, registry settings, file actions and shortcuts targeted by Microsoft Entra ID group membership.
- [Intunewin Downloader (GitHub)](https://github.com/call4cloud-code/Intunewin-Downloader-Public)  
  Windows troubleshooting tool by Rudy Ooms (Call4Cloud) that downloads and decrypts Win32 app packages and remediation scripts a device is already assigned in Microsoft Intune, without needing Graph API permissions or an app registration. Useful for inspecting and validating app delivery on AVD and Windows 365 session hosts from within the existing Intune enrollment context.
- [FSLogix Profile Status (GitHub)](https://github.com/DrazenNikolic/FSLogix-Profile-Status)  
  PowerShell tool by Drazen Nikolic for checking FSLogix profile status on session hosts in a simple and centralized way, filling the gap left by the deprecated FSLogix tray tool. The repository contains the Profile Monitor for FSLogix source and releases. His [LinkedIn post](https://www.linkedin.com/posts/drazen-nikolic-816906142_avd-microsoft-azurevirtualdesktop-ugcPost-7364022385827557376-NEle) introduces it.
- [Profile Toolkit for FSLogix (GitHub)](https://github.com/DrazenNikolic/Profile-Toolkit-for-FSLogix/releases)  
  GUI toolkit by Drazen Nikolic for enterprise FSLogix management, built with Electron and React. It covers real-time profile monitoring, profile migration, diagnostics, best practice assessment and advanced VDI operations, extending his earlier FSLogix Profile Status script into a full desktop application.

### Chats and Channels

- [Azure Virtual Desktop Tech Community (Microsoft)](https://techcommunity.microsoft.com/category/AzureVirtualDesktop?wt.mc_id=MVP_579217)  
  Official Microsoft Tech Community space for Azure Virtual Desktop announcements, Q&A and community discussions moderated by the product team.
- [AVD Community User Groups](https://avdcommunity.com/user-groups/)
  Community hub for Azure Virtual Desktop user groups and newsletter-driven community updates.

### Trainings

- [AZ-140: Configuring and Operating Azure Virtual Desktop (Microsoft Learn)](https://learn.microsoft.com/en-us/credentials/certifications/azure-virtual-desktop-specialty/?wt.mc_id=MVP_579217)  
  Official Microsoft certification exam covering AVD deployment, configuration, access management, monitoring and performance optimization.
- [Deliver remote desktops and apps from Azure with Azure Virtual Desktop (Microsoft Learn)](https://learn.microsoft.com/en-us/training/paths/m365-wvd/?wt.mc_id=MVP_579217)  
  Free official Microsoft Learn path covering the core concepts and deployment tasks for Azure Virtual Desktop.
- [Introduction to Azure Virtual Desktop (Microsoft Learn)](https://learn.microsoft.com/en-us/training/modules/m365-wvd-intro/?wt.mc_id=MVP_579217)  
  Introductory module explaining the AVD service model, key components and use cases for organizations considering adoption.
- [Create and configure host pools and session hosts for Azure Virtual Desktop (Microsoft Learn)](https://learn.microsoft.com/en-us/training/modules/create-configure-host-pools-session-hosts/?wt.mc_id=MVP_579217)
  Hands-on module covering host pool assignment, session hosts, RDP properties and Windows client licensing for AVD.

### Events

| Name | Description | Price | Remote | Date |
|------|-------------|-------|--------|------|
| ~~[AVD Tech Fest 2025 - Berlin (Germany)](https://www.controlup.com/avd-techfest-2025/)~~ | Community-driven EUC event focused on Azure Virtual Desktop, Windows 365, Citrix, Omnissa and digital workspace solutions. | ~~99 EUR~~ | ~~No~~ | ~~September 10-11, 2025~~ |
| ~~[EUC World Virtual 2026](https://worldofeuc.org/EUCWorld2026_Virtual)~~ | Vendor-neutral virtual EUC conference with sessions on digital workspaces, Intune, Nerdio Manager and desktop modernization. | ~~Not listed~~ | ~~Yes~~ | ~~April 29, 2026~~ |
| ~~[NerdioCon 2026 - Palm Springs (USA)](https://nerdiocon.com/)~~ | Nerdio conference focused on Microsoft cloud endpoint management, Azure Virtual Desktop, Windows 365, Intune and AI-driven operations. | ~~Not listed~~ | ~~No~~ | ~~May 4-6, 2026~~ |
| ~~[EUCforumDE Community Day 2026 - Darmstadt (Germany)](https://www.eucforum.de/25-06-2026-eucforumde-community-day-2026/)~~ | Community-driven end-user computing conference covering digital workplace architectures, security and automation topics. | ~~Free~~ | ~~No~~ | ~~June 25, 2026~~ |
| ~~[Windows Cloud Workshop series - multiple cities](https://getnerdio.com/events/)~~ | Hands-on Nerdio and Microsoft workshop series for Azure Virtual Desktop, Windows 365, cloud endpoint strategy and guided lab practice. | ~~Not listed~~ | ~~No~~ | ~~May 13 - June 11, 2026~~ |
| ~~[EUC World 2026 - Milwaukee (USA)](https://worldofeuc.org/EUCWorld2026)~~ | Community-driven EUC conference covering virtual desktops, DaaS, Windows in the Cloud, app delivery and digital workspace operations. | ~~$250-$400, depending on registration date~~ | ~~No~~ | ~~September 29 - October 1, 2026~~ |
| ~~[Security Ninjas Germany 2026 - Munich (Germany)](https://www.secninjas-germany.com/)~~ | Microsoft security community conference at Microsoft Germany HQ with two parallel tracks on identity, endpoint, cloud and detection across the Microsoft security stack. | ~~Not listed~~ | ~~No~~ | ~~October 20, 2026~~ |
| ~~[EUCforumDE - Karlsruhe (Germany)](https://www.eucforum.de/22-10-2026-eucforumde-karlsruhe/)~~ | Community evening at Hoepfner Burghof with sessions on Citrix Provisioning Services, an open "Ask Euch Anything" talk and thin and zero clients for VDI and DaaS by 10ZiG. | ~~Free~~ | ~~No~~ | ~~October 22, 2026~~ |
| ~~[SwissEUC - Zurich (Switzerland)](https://swisseuc.ch/events/2610)~~ | Community afternoon at Digicomp Academy with sessions on automated Azure Virtual Desktop deployment, AVD landing zones at scale and Windows 365 and AVD in real-world operations. | ~~Free~~ | ~~No~~ | ~~October 27, 2026~~ |
| ~~[EUCforumDE - Cologne (Germany)](https://www.eucforum.de/05-11-2026-eucforumde-koeln/)~~ | Community evening with sessions on deploying XenServer at scale with configuration as code and on AI-assisted software creation for non-developers. | ~~Free~~ | ~~No~~ | ~~November 5, 2026~~ |
| ~~[Microsoft Ignite 2026 - San Francisco (USA)](https://ignite.microsoft.com/en-US/home)~~ | Microsoft flagship conference at Moscone Center for Azure, Windows, Microsoft 365 and security, where Windows Cloud, Azure Virtual Desktop and Windows 365 announcements usually land. Optional pre-day on November 16. | ~~Free digital pass; in person $1,625 (Hub only) or $2,325 (conference pass)~~ | ~~Yes, free online event November 17-19~~ | ~~November 17-20, 2026~~ |
| [M365 Con 27 - Breaking the Platform Barrier: AVD Hybrid on Any Hypervisor](https://m365con.net/talks/breaking-the-platform-barrier-avd-hybrid-on-any-hypervisor/) | Online community convention session by Marcel Meurer (Login VSI) on running Azure Virtual Desktop in your own datacenter with AVD Hybrid across different hypervisor platforms, covering application and lifecycle management and operational best practices. | Free | Yes | January 18, 2027 |
| [Webinar: How do you build for a future you can't predict? - Executive Leaders Network](https://www.eventbrite.co.uk/e/webinar-how-do-you-build-for-a-future-you-cant-predict-tickets-2001376794869) | One-hour webinar with Steve Downs (Nerdio) on moving from legacy VDI or Citrix to Azure Virtual Desktop Hybrid at your own pace and managing hybrid, cloud and Windows 365 environments from one console with Nerdio Manager. | Not listed | Yes | January 28, 2027 |
| [Experts Live Denmark 2027 - Copenhagen (Denmark)](https://eldk27.eventhub.expertslive.dk/Agenda) | Microsoft community conference at Bella Center with 78 sessions over two days, including Azure Virtual Desktop and Windows 365 networking (Dieter Kempeneers and Dominiek Verham), AVD performance tuning (Marcel Meurer) and moving off legacy VDI with AVD Hybrid (Adam Nichols). | Early bird DKK 2,000 (1 day) or DKK 3,000 (2 days), regular DKK 2,500 or DKK 3,500, excluding VAT | No | February 9-10, 2027 |
| [Windows Cloud Workshop - London (UK)](https://getnerdio.com/events/windows-cloud-workshop-london-2027/) | Hands-on Nerdio and Microsoft workshop at Microsoft Paddington on deploying, managing and optimizing Azure Virtual Desktop and Windows 365 with Nerdio Manager, with a guided lab you run from your own laptop. | Free | No | February 24, 2027 |
| [NerdioCon 2027 - Fort Lauderdale, Florida (USA)](https://nerdiocon.com/) | Nerdio conference at the Signia Diplomat Beach Resort on Azure Virtual Desktop, Windows 365, Intune and cloud endpoint management, with an optional training pre-day on March 15. | $699; pre-day $99 | No | March 15-17, 2027 |
| [E2E EUCDEX.Ai - Nice (France)](https://e2emvc.com/) | Independent EUC conference at the Novotel Nice Arénas Airport with 40-50 sessions on server, application, desktop and storage virtualization, preceded by the "Ai in EUC III" master class on April 8. | 449 EUR super early bird, including the master class | No | April 9-11, 2027 |
| [MMS 2027 at MOA - Bloomington, Minnesota (USA)](https://mmsmoa.com/) | Midwest Management Summit at the Radisson Blu with deep technical sessions on Configuration Manager, Intune, Windows and endpoint management. | Not listed | No | May 2-6, 2027 |
| [SwissEUC - Bern (Switzerland)](https://swisseuc.ch/events) | Community afternoon at Digicomp Academy with a vendor technical session, community talks and a tech talk on EUC technologies. Agenda and registration to be published. | Free | No | May 25, 2027 |
| [EUCtech Denmark 2027 - Billund (Denmark)](https://euctech.dk) | 10th edition of the Danish EUC conference at LEGOLAND Hotel & Conference, with 40-minute sessions at level 200-500 on cloud infrastructure and DaaS, EUC datacenter operations, security and governance, plus modern workplace management. | Not listed | No | May 26-27, 2027 |
| [ECS 2027 - Düsseldorf (Germany)](https://ecs.events/en/sessions-list-2027) | European Collaboration Summit at Congress Center Düsseldorf. The infrastructure track includes "Let's WAC That AVD! From Azure Arc to On-Premises with Azure Local or AVD Hybrid" by Wim Matthyssen and Jens Du Four. | Not listed | No | May 31 - June 2, 2027 |
| [Workplace Ninja Summit 2027 - Baden (Switzerland)](https://summit.wpninjas.global/) | European modern workplace community conference at Trafo Baden covering Intune, Azure Virtual Desktop, Windows 365, Windows 11, Defender and Entra. | Early bird full pass CHF 1,426.57, no hotel included | No | September 20-23, 2027 |
| [MMS 2027 Music City Edition - Nashville, Tennessee (USA)](https://mmsmoa.com/) | Autumn edition of the Midwest Management Summit at the Grand Hyatt with sessions on Configuration Manager, Intune, Windows and endpoint management. | Not listed | No | October 10-13, 2027 |
| [SwissEUC - Zurich (Switzerland)](https://swisseuc.ch/events) | Community afternoon at Digicomp Academy with a vendor technical session, community talks and a tech talk on EUC technologies. Agenda and registration to be published. | Free | No | October 19, 2027 |

<!-- AWESOMEAZUREVIRTUALDESKTOP:END -->
---

> Contributions are welcome. Please submit a pull request or an issue with verified links or improvements.
