# SolarWinds TFTP Server 11.4.0.60030 Download for Windows (x64)

![version](https://img.shields.io/badge/version-11.4.0.60030-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-1.05_MB_1%2C101%2C353_bytes%3B_MSI_inside_the_ZIP-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

SolarWinds TFTP Server is a free Windows service that moves configuration files and firmware images to routers, switches and other network gear over TFTP, with IP-based access control and concurrent transfers.

<p align="center">
  <a href="https://downloads.solarwinds.com/solarwinds/Release/FreeTool/SolarWinds-TFTP-Server.zip" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-SolarWinds_TFTP_Server_11.4.0.60030_%C2%B7_1.05_MB_1,101,353_bytes;_MSI_inside_the_ZIP-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download SolarWinds TFTP Server">
  </a>
</p>

| | |
|---|---|
| **Version** | 11.4.0.60030 |
| **OS** | Windows 11, Windows 10, Windows Server 2016–2025 (x64) |
| **License** | Free (registration on the product page) |
| **Size** | 1.05 MB (1,101,353 bytes); MSI inside the ZIP |
| **SHA-256** | `272619307f8e274d8950fc48baa8271097e73e3ab69b8255a63f2eeb84e08c58` |

## Key Features

TFTP is the smallest file transfer protocol in the network toolbox. It runs over UDP 69, has no authentication, no encryption and no directory listing, and it fits in firmware that was written before security became a design goal. That is exactly why routers and switches still use it for configuration upload and firmware recovery.

The server listens on UDP 69 and hands out files from a root folder you choose. Uploads land in the same folder. Access control is an IP allow list: single addresses or ranges, everything else refused. Transfers run in parallel, so a batch job that saves twenty switch configs does not queue behind one slow device. The allow list is checked on every request, which means a device that changes address needs its rule updated before the next backup.

The service starts with Windows and keeps running without a console window. A small tray icon opens the configuration: root folder, security tab, logging, bind address. Logs record client address, file name and result, which is enough to prove that a backup ran.

Version 11.4.0.60030 is the current build distributed through the free-tools page. The archive contains a single MSI, signed by SolarWinds. It installs to `Program Files (x86)\SolarWinds\TFTP Server` and registers the service as `SolarWinds TFTP Server`. The service account needs write access to the root folder, so a directory under a user profile is a poor choice.

## Works with

| | |
|---|---|
| Windows client | Windows 11, Windows 10 |
| Windows Server | 2016, 2019, 2022, 2025 |
| Architecture | 32-bit service, runs on x64 Windows |
| Protocol | TFTP over UDP 69, plus an ephemeral port per transfer |
| File systems | NTFS recommended for the root folder |
| Memory | 512 MB free |
| Disk | 100 MB plus space for images and configs |
| Rights | Local administrator for install and for the service account |

## Install

1. Download the ZIP and unblock it in PowerShell.
2. Extract `SolarWinds-TFTP-Server.msi` to a local folder.
3. Run the MSI with administrator rights and accept the licence.
4. Open the tray icon and set the root folder for configs and images.
5. Add the management subnet on the Security tab and start the service.
6. Allow UDP 69 inbound in Windows Firewall for the management network.

```powershell
New-NetFirewallRule -DisplayName "TFTP" -Direction Inbound -Protocol UDP -LocalPort 69 -Action Allow
```

## Silent install

```cmd
msiexec.exe /i SolarWinds-TFTP-Server.msi /qn /norestart
```

The MSI accepts the standard Windows Installer switches. After installation the service starts automatically, but the root folder and the allow list stay at defaults until configured. For a scripted setup, write the settings through the registry or copy a prepared configuration file, then restart the service.

```powershell
Restart-Service -Name "SolarWinds TFTP Server"
```

## Verify the download

```powershell
Get-FileHash .\SolarWinds-TFTP-Server.zip -Algorithm SHA256
Get-AuthenticodeSignature .\SolarWinds-TFTP-Server.msi
```

The ZIP hash must match the value above; the MSI signature must resolve to SolarWinds Worldwide. A file that fails either check should not be installed on a management network.

## Troubleshooting

**Transfers time out.** UDP 69 must be open inbound, and the reply uses a random high port. A firewall that inspects TFTP or a NAT device without a TFTP helper will drop the transfer after the first packet.

**Service does not start.** Another TFTP server may hold the port. Check `netstat -ano | findstr :69`, stop the other service, then start the SolarWinds one.

**Uploads fail with access denied.** The service account needs write permission on the root folder. A folder under a user profile is a common cause; use `C:\TFTP-Root` instead.

**Files are not visible to the client.** TFTP requests are case-sensitive on some devices. Match the exact file name the router asks for, including the extension.

**Nothing in the log.** Logging is off by default in some builds. Enable it on the configuration tab and reproduce the transfer once.

## FAQ

**Is it free?**
Yes. The tool is free, though SolarWinds asks for registration before the download link is shown.

**Is TFTP secure?**
No. There is no authentication and no encryption. Run it on a management VLAN, restrict the allow list to the network gear and never expose UDP 69 to the internet.

**Can it back up switch configurations?**
Yes. Point the device's TFTP client at the server and upload the running config; the file lands in the root folder with the name the device sends.

**Does it run on Windows Server 2025?**
Yes. The service is 32-bit and runs on current x64 Windows builds, including Server 2025.

Extract the MSI, install the service, add one management subnet to the allow list and copy a test config from a switch to confirm the root folder and firewall rule before the first scheduled backup.
