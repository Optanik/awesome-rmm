# Awesome RMM and MSP tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of remote monitoring and management (RMM), PSA, patching, remote access, documentation and security tools for MSPs, IT departments and homelabs.

Tools are listed alphabetically within each section. **OSS** marks open-source projects you can self-host. Descriptions stick to what each tool does, not marketing claims. Maintained by [Optanik](https://optanik.com), which is listed like everyone else. Corrections and additions are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [RMM platforms](#rmm-platforms)
- [Remote access](#remote-access)
- [Patch management](#patch-management)
- [PSA and help desk](#psa-and-help-desk)
- [IT documentation](#it-documentation)
- [Password and secrets management](#password-and-secrets-management)
- [Monitoring](#monitoring)
- [Asset inventory](#asset-inventory)
- [Device management (MDM)](#device-management-mdm)
- [Backup](#backup)
- [Security update tracking](#security-update-tracking)
- [Free scripts and tooling](#free-scripts-and-tooling)
- [Communities](#communities)

## RMM platforms

- [Action1](https://www.action1.com) - Cloud RMM focused on patch management for Windows and third-party apps.
- [Atera](https://www.atera.com) - RMM and PSA in one, priced per technician.
- [ConnectWise Automate](https://www.connectwise.com) - Long-established MSP RMM with deep scripting.
- [Datto RMM](https://www.datto.com) - Cloud RMM for MSPs, part of Kaseya.
- [Kaseya VSA](https://www.kaseya.com) - RMM within Kaseya's IT Complete suite.
- [Level](https://level.io) - Cloud RMM with remote access and automation.
- [ManageEngine Endpoint Central](https://www.manageengine.com/products/desktop-central/) - Endpoint management, patching and software deployment, cloud or on-premises.
- [MeshCentral](https://github.com/Ylianst/MeshCentral) - OSS. Self-hosted remote management and remote desktop for Windows, Linux and macOS.
- [N-able N-central](https://www.n-able.com) - RMM for larger MSPs, with N-sight for smaller teams.
- [NinjaOne](https://www.ninjaone.com) - Cloud RMM with patching, backup and documentation.
- [Optanik](https://optanik.com) - Browser-based RMM for Windows, Linux and macOS with remote desktop, patching, automation, overlay network and BitLocker key vault. Free for homelabs up to 30 endpoints.
- [Pulseway](https://www.pulseway.com) - RMM with a strong mobile app.
- [SuperOps](https://superops.com) - RMM and PSA for MSPs.
- [Syncro](https://syncromsp.com) - RMM and PSA in one, priced per technician.
- [Tactical RMM](https://github.com/amidaware/tacticalrmm) - OSS. Self-hosted RMM built on MeshCentral, with scripting and patching.

## Remote access

- [AnyDesk](https://anydesk.com) - Remote desktop for support and unattended access.
- [Apache Guacamole](https://guacamole.apache.org) - OSS. Clientless RDP, VNC and SSH gateway in the browser.
- [Chrome Remote Desktop](https://remotedesktop.google.com) - Free remote desktop through a Google account.
- [RustDesk](https://github.com/rustdesk/rustdesk) - OSS. Self-hostable remote desktop, an alternative to TeamViewer.
- [ScreenConnect](https://screenconnect.com) - Remote support and access, formerly ConnectWise Control.
- [Splashtop](https://www.splashtop.com) - Remote access and support for IT teams and MSPs.
- [TeamViewer](https://www.teamviewer.com) - Remote access and support.

## Patch management

- [Automox](https://www.automox.com) - Cloud patching for Windows, macOS and Linux.
- [ManageEngine Patch Manager Plus](https://www.manageengine.com/patch-management/) - OS and third-party patching.
- [Optanik](https://optanik.com/free-patch-management-software) - Windows, Linux and macOS patching with policies and maintenance windows.
- [PDQ Deploy and Inventory](https://www.pdq.com) - Software deployment and patching for Windows networks.
- [Windows Server Update Services (WSUS)](https://learn.microsoft.com/windows-server/administration/windows-server-update-services/get-started/windows-server-update-services-wsus) - Microsoft's on-premises update server (deprecated, still supported).

## PSA and help desk

- [Autotask PSA](https://www.datto.com/products/autotask-psa/) - MSP PSA, part of Kaseya.
- [ConnectWise PSA](https://www.connectwise.com) - Ticketing, time, billing and contracts for MSPs.
- [Freshservice](https://www.freshworks.com/freshservice/) - ITSM help desk.
- [HaloPSA](https://halopsa.com) - PSA and ITSM for MSPs.
- [Optanik Support](https://optaniksupport.com) - Help desk with email-to-ticket and tickets linked to the computer; requesters are free.
- [osTicket](https://osticket.com) - OSS. Classic self-hosted ticketing system.
- [Zammad](https://zammad.org) - OSS. Self-hosted help desk with email, chat and phone channels.

## IT documentation

- [BookStack](https://www.bookstackapp.com) - OSS. Self-hosted wiki for documentation.
- [Hudu](https://www.hudu.com) - IT documentation for MSPs.
- [IT Glue](https://www.itglue.com) - IT documentation for MSPs, part of Kaseya.
- [NetBox](https://github.com/netbox-community/netbox) - OSS. Network source of truth: IPAM and data center inventory.

## Password and secrets management

- [1Password](https://1password.com) - Password manager for teams.
- [Bitwarden](https://bitwarden.com) - OSS. Password manager with a self-hosting option.
- [Keeper](https://www.keepersecurity.com) - Password manager with an MSP console.
- [Optanik Keyring](https://optanikkeyring.com) - Team password vault with BitLocker keys and rotating local admin passwords; read-only users are free.
- [Passbolt](https://www.passbolt.com) - OSS. Password manager built for teams.
- [Vaultwarden](https://github.com/dani-garcia/vaultwarden) - OSS. Lightweight Bitwarden-compatible server.

## Monitoring

- [Checkmk](https://checkmk.com) - Infrastructure and application monitoring, with an open-source edition.
- [LibreNMS](https://www.librenms.org) - OSS. Network monitoring with auto-discovery.
- [probectl](https://github.com/ctlplne/probectl) - Self-hosted monitoring of network devices, interface counters and traps with separate views for each tenant.
- [PRTG](https://www.paessler.com/prtg) - Sensor-based network monitoring.
- [Uptime Kuma](https://github.com/louislam/uptime-kuma) - OSS. Self-hosted uptime monitoring with notifications.
- [Zabbix](https://www.zabbix.com) - OSS. Enterprise monitoring for servers, networks and apps.

## Asset inventory

- [GLPI](https://glpi-project.org) - OSS. IT asset management and service desk.
- [Lansweeper](https://www.lansweeper.com) - Network discovery and IT asset inventory.
- [OCS Inventory NG](https://ocsinventory-ng.org) - OSS. Hardware and software inventory with agents.
- [Snipe-IT](https://github.com/snipe/snipe-it) - OSS. Asset and license management.

## Device management (MDM)

- [Fleet](https://fleetdm.com) - OSS. Device management and osquery at scale for macOS, Windows and Linux.
- [Jamf Pro](https://www.jamf.com) - Apple device management.
- [Kandji](https://www.kandji.io) - Apple device management with automation.
- [Microsoft Intune](https://www.microsoft.com/security/business/microsoft-intune) - Cloud endpoint management for Windows, macOS, iOS and Android.

## Backup

- [Acronis Cyber Protect](https://www.acronis.com) - Backup and security for MSPs.
- [restic](https://github.com/restic/restic) - OSS. Fast, encrypted command-line backup.
- [UrBackup](https://www.urbackup.org) - OSS. Client/server image and file backup.
- [Veeam](https://www.veeam.com) - Backup for VMs, servers, endpoints and Microsoft 365.

## Security update tracking

- [CISA Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - Vulnerabilities confirmed exploited in the wild.
- [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide) - Microsoft's official CVE and update database.
- [Optanik Patch Tuesday tracker](https://optanik.com/patch-tuesday) - Each month's Microsoft updates summarized, exploited zero-days first, with an RSS feed. Also [Linux](https://optanik.com/linux-security-updates) and [macOS](https://optanik.com/macos-security-updates).
- [Ubuntu Security Notices](https://ubuntu.com/security/notices) - Official USN feed.

## Free scripts and tooling

- [it-admin-scripts](https://github.com/Optanik/it-admin-scripts) - Read-only PowerShell and shell scripts: patch status, BitLocker report, local admins, stale AD computers.
- [osquery](https://github.com/osquery/osquery) - OSS. Query your operating system like a database.
- [PSWindowsUpdate](https://www.powershellgallery.com/packages/PSWindowsUpdate) - PowerShell module to manage Windows Update.
- [Sysinternals Suite](https://learn.microsoft.com/sysinternals/) - Microsoft's free Windows troubleshooting tools.

## Communities

- [MSPGeek](https://mspgeek.org) - Community for MSP automation and RMM scripting.
- [r/msp](https://www.reddit.com/r/msp/) - Reddit community for managed service providers.
- [r/sysadmin](https://www.reddit.com/r/sysadmin/) - Reddit community for system administrators.
- [r/homelab](https://www.reddit.com/r/homelab/) - Reddit community for home labs.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright to this list.
