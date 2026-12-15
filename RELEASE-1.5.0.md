# PTTS Ping 1.5.0

**A more flexible workspace. A simpler way to stay current.**

PTTS Ping 1.5.0 delivers an improved monitoring workspace, refined desktop integration and a dedicated PTTS software distribution platform.

## What's new in 1.5.0

### More visibility. Less clutter.

Automatic column sizing adapts to your window, display scaling and font size. Hide the target input area when you need more room for results, or retain manual control of column widths.

### A workspace that works your way.

Standard and MTU Test retain independent manual column widths. Inline comments let you keep useful notes alongside your monitoring targets.

### At home on your desktop.

Light and dark themes remain available on Windows and Linux. On Linux, some colors may stay unchanged when you switch themes. Restart PTTS Ping to refresh them. Further improvements are planned for 1.5.1. The compact toolbar leaves more room for monitoring results.

### A simpler way to stay current.

Manage software update checks under **Help > About PTTS Ping > Software Updates**. Windows users can check for new releases directly. Linux users can update through their configured package manager.

### A new home for PTTS software.

PTTS Ping is moving to our dedicated software distribution platform for direct downloads, signed Linux repositories and future releases.

### MTU diagnostics and target lists

Monitor up to 1,024 rows in Standard mode (IPv4 subnets up to /22) or 256 in MTU Test (up to /24). Add a space or tab before an inline `#` comment. Choose **Learn more…** by the target input for examples.

MTU Test supports IPv4 and IPv6 on Linux and IPv4 on Windows. Standard monitoring supports both protocols on both platforms.

Read **Diagnostic** alongside **Status**. Presets keep **Don't Fragment** enabled. In **Custom** mode with that option cleared, an explicit MTU rejection triggers one retry at the same packet size with fragmentation permitted. A timeout alone neither triggers a retry nor establishes the path MTU.

A successful retry shows **UP** with a yellow **Fragmented** diagnostic. This suggests fragmentation was needed. It counts as one success and zero failures. A failed retry counts as one failure.

## Moving downloads to PTTS

This is the final GitHub-hosted release of PTTS Ping. Future releases and update checks will use repo.pttsllc.com. GitHub remains available for [support](https://github.com/nproctor-dev/PTTS-Ping-Support/issues), documentation and historical releases. GitHub-generated source archives contain public support files only. They exclude the proprietary application source code.

### Windows

In 1.4.0, choose **Help > Check for Updates**. The existing updater looks for `ptts-ping-1.5.0-windows-x64-setup.exe`. You can also download the [standalone EXE](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/windows/x64/ptts-ping-1.5.0-windows-x64-setup.exe) or the [Windows x64 ZIP](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/windows/x64/ptts-ping-1.5.0-windows-x64.zip). Verify the download before opening it. If you chose the ZIP, extract it first. Close PTTS Ping before running setup.

The standalone EXE is identical to the installer contained in the ZIP. The PTTS signing key authenticates the published checksum inventory. The installer has no Windows Authenticode signature, so Windows may display an unknown publisher warning. If verification fails or your organization’s policy blocks installation, stop and contact support.

### Linux

On Linux Mint 22.3, installing the Ubuntu 24.04 Noble DEB automatically registers the signed PTTS Noble repository for future updates. Existing repository settings are preserved.

Refresh your configured PTTS repository and update `ptts-ping` to **1.5.0-4** with APT, DNF or Zypper. Keep your existing repository settings. For a new installation, choose your distribution in the [installation guide](https://github.com/nproctor-dev/PTTS-Ping-Support/blob/v1.5.0/INSTALL.md).

### Verify direct downloads

Verify the [detached signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc) on [SHA256SUMS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) using the [PTTS signing key](https://repo.pttsllc.com/keys/ptts-linux-repo.asc). Check its fingerprint against the [installation guide](https://github.com/nproctor-dev/PTTS-Ping-Support/blob/v1.5.0/INSTALL.md#linux-repository-trust). Compare the SHA-256 of the downloaded file with the entry for its exact filename. Stop if either check fails.

## Privacy and appearance

Software update checks are enabled weekly by default. You decide when to download and install updates. Check manually under **Help > Check for Updates** or manage preferences under **Help > About PTTS Ping > Software Updates**. Update checks omit your installation identifier.

Installation statistics are optional. With your consent, PTTS receives a random installation identifier, product, application version, operating system and version, architecture and installation type. Linux reports your distribution’s own ID and version from /etc/os-release, even when it shares packages with another distribution. If the OS supplies no version, the report uses “unknown”. Reports are sent initially and then weekly while the application is running and sharing is enabled. Reports exclude monitored hosts, target lists and diagnostic results.

You can decline at the prompt or disable sharing under **Help > About PTTS Ping** without losing functionality. Turning sharing off stops future reporting. Previously submitted statistics remain.

PTTS retains the installation identifier, first and last report times and latest installation details indefinitely. Weekly activity covers the current and previous 12 weeks.

The reporting database does not store source IP addresses alongside installation identifiers. Network access logs are retained separately for service operations and security. Geographic enrichment is currently disabled.

### Known issue on KDE

On KDE, some controls may retain poor contrast after switching live from dark to light mode. Restarting the application restores the normal startup palette for the affected controls.

Further improvements to live theme switching are planned for 1.5.1.
