# PTTS Ping 1.5.0

**Network visibility. Without the complexity.**

Professional network diagnostics for Windows and Linux.

Monitor network availability, identify intermittent connectivity problems, track outages and validate network MTU — all from a single, intuitive desktop application.

Designed for network engineers, infrastructure professionals and system administrators, PTTS Ping delivers practical network diagnostics without unnecessary complexity.

Free for personal, educational and internal commercial use. No cloud service or account is required for network monitoring.

[Download PTTS Ping](https://pttsllc.com/software/ptts-ping/) · [Installation Guide](INSTALL.md) · [Release Notes](RELEASE-1.5.0.md) · [GitHub release](https://github.com/nproctor-dev/PTTS-Ping-Support/releases/tag/v1.5.0) · [Support](https://github.com/nproctor-dev/PTTS-Ping-Support/issues)

![Standard monitoring in dark mode with reachability, latency and packet loss](screenshots/ptts-ping-overview.png)

## A new home for PTTS software

PTTS Ping 1.5.0 marks the transition to our dedicated software distribution platform.

Future releases, direct downloads and software updates will be delivered through repo.pttsllc.com.

This GitHub repository will remain available for documentation, community support, issue reporting and historical releases.

Existing Windows 1.4.0 users can upgrade through **Help > Check for Updates**. Linux users can continue updating through their configured PTTS repository.

Version 1.5.0 is the final GitHub-hosted software release of PTTS Ping.

## Core capabilities

- **Multi-Host Monitoring** — Monitor up to 1,024 IPv4 and IPv6 targets in a single Standard monitoring session.
- **Advanced MTU Diagnostics** — Investigate packet-size limitations and validate jumbo-frame paths with up to 256 targets.
- **Outage and Failure Tracking** — Track latency, packet loss, failure counts, last failure and current outage duration.
- **Flapping Detection** — Identify intermittent network connectivity using configurable detection windows and thresholds.
- **Flexible Target Management** — Work with individual hosts, IPv4 ranges, IPv4 CIDR networks, annotated target lists and numeric IP sorting.
- **Adaptive Workspace** — Fit columns automatically, set manual widths, use a compact toolbar and hide target input.
- **Persistent Configuration** — Retain target lists, monitoring preferences and personalized workspace settings.
- **Native Desktop Experience** — Use light and dark appearances on supported Windows and Linux platforms.
- **Simplified Software Updates** — Get releases through PTTS-hosted downloads and signed Linux package repositories.

![MTU Test in dark mode with target input and packet size controls](screenshots/ptts-ping-mtu-input-dark.png)

<details>
<summary>View PTTS Ping in Light Mode</summary>

![Standard monitoring in light mode with the target editor hidden](screenshots/ptts-ping-compact-light.png)

![MTU Test in light mode with target input and packet size controls](screenshots/ptts-ping-mtu-light.png)

</details>

## Installation and upgrades

Use the [installation guide](INSTALL.md) for platform-specific instructions. On Linux, update through your configured package manager to package revision 1.5.0-4. Keep existing repository settings.

The standalone EXE is identical to the installer contained in the ZIP. The PTTS signing key authenticates the published checksum inventory. The installer has no Windows Authenticode signature, so Windows may display an unknown publisher warning. If verification fails or your organization’s policy blocks installation, stop and contact support. See [download verification](INSTALL.md#verify-your-download) before running setup.

## MTU Test

Select a packet size and compare the result with a known working size. MTU Test supports IPv4 and IPv6 on Linux and IPv4 on Windows. Standard monitoring supports both protocols on both platforms.

Read **Diagnostic** alongside **Status**. Presets keep **Don't Fragment** enabled. In **Custom** mode with that option cleared, an explicit MTU rejection triggers one retry at the same packet size with fragmentation permitted. A timeout alone neither triggers a retry nor establishes the path MTU.

A successful retry shows **UP** with a yellow **Fragmented** diagnostic. This suggests fragmentation was needed. It counts as one success and zero failures. A failed retry counts as one failure.

## Desktop controls

| Menu | What you can do |
| --- | --- |
| **File** | Load a list (Ctrl+O), save a list (Ctrl+S) or exit (Ctrl+Q). |
| **Edit** | Copy selected results with or without headers, select all rows or clear the selection. |
| **Options** | Clear counters, hide the input while monitoring, switch toolbar layouts, fit columns to the window or reset defaults. |
| **Help** | Open PTTS Ping Help, check for updates, contact PTTS, read the privacy policy or open About PTTS Ping. |

**Compact Toolbar** and **Hide Input While Monitoring** are on by default. Turn off **Automatically Fit Columns to Window** to set widths manually. Standard and MTU Test remember separate widths.

![Options menu with monitoring and workspace settings](screenshots/ptts-ping-options.png)

**Reset to Defaults** asks for confirmation, stops monitoring and clears the current and remembered targets. It keeps saved list files, window geometry and manual column widths. Automatic fitting can recalculate displayed widths.

## Monitoring

- Continuous monitoring of IP addresses and hostnames, with latency and
  success/failure/packet-loss counters. Interval changes take effect immediately;
  unfinished batches prevent overlapping cycles. Large lists use adaptive rolling
  monitoring and update progressively.
- **All / Responded** views make large target sets easier to work with. Responded
  retains hosts that have replied at least once, including hosts that later go
  DOWN, across monitoring restarts while the same host list is retained.
- **Last Failure** records the latest applied failed result in local time.
- **Failure Duration** shows the current continuous outage using monotonic time;
  recovery clears the duration but preserves Last Failure.
- **Flapping** highlights unstable hosts using recent results and configurable
  window/threshold controls.
- Clear Counters resets counters and flap history while preserving Last Failure,
  current status, and active outage timing. Changing the timer restarts only
  flap history; changing the threshold reevaluates retained samples immediately.
- Reverse DNS enriches unnamed IP entries independently of ping workers. Windows
  uses asynchronous PTR requests with a two-second application deadline; Linux
  keeps its platform-native resolver path.
- Numeric IP sorting, read-only results, user-resizable columns, horizontal
  scrolling, and a draggable vertical host-input/results splitter.
- Save List / Load List use UTF-8; saves replace files atomically. The last host
  list and window size/state, splitter allocation, and column widths are remembered.
  Under Wayland, exact top-level window placement may remain controlled by the
  compositor/window manager.

Each new Start begins a fresh monitoring session. Stopped or superseded results
cannot update the new session. Unknown latency is displayed as `--`.

## Flapping detection

Flapping requires both successful and failed samples, at least two UP/DOWN
transitions, and a failure percentage at or above the selected threshold within
the rolling time window. **YES** appears yellow with black text and can occur
while the host is currently UP or DOWN. Expired history clears the indication
automatically without requiring a new ping.

## Monitoring controls

**Ping Interval** defaults to 5 seconds. Shorter intervals check hosts more often and increase CPU usage.

In Standard mode, **Flap Timer / Ratio** combines two controls on the compact toolbar. **Timer** sets the rolling window (1–60 minutes, default 5). **Ratio** sets the minimum percentage of failed pings (1–100%, default 20%). A host must also meet the transition criteria above.

Choose **Learn more…** by the input label for target syntax, or press F1 for contextual help.

## Host input

Enter one target or named entry per line:

```text
192.0.2.10
example.com
server01<TAB>198.51.100.20
server01,198.51.100.20
server01 198.51.100.20
192.168.1.0/24
203.0.113.10-203.0.113.20
# Full-line comments are ignored
```

Replace `<TAB>` with an actual tab. A tab/comma row must have exactly two fields;
its target must be nonempty. An empty name uses the target as its display name.
Whitespace-separated rows accept a single target or `Name Target`.

Standard allows 1,024 rows and IPv4 subnets up to /22. MTU Test allows 256 rows and up to /24. Use a space or tab before an inline # comment. Full-line
`#` comments are ignored. Explicit ranges allow whitespace around `-`.
Reversed or malformed numeric ranges are rejected. Ordinary hyphenated hostnames
remain supported. Malformed input is rejected before monitoring starts, with a
line-numbered warning. Option-like targets beginning with `-` are rejected.

## Platforms and saved settings

Windows x64 covers Windows 10 1809 or later, Windows 11 and Windows Server 2019, 2022 and 2025 with Desktop Experience. Linux x86-64 packages target Ubuntu 24.04 and 26.04, Linux Mint 22.3, Fedora 43–45, Rocky Linux and AlmaLinux 9 and 10, and openSUSE Leap 16.0.

On Linux Mint 22.3, installing the Ubuntu 24.04 Noble DEB automatically registers the signed PTTS Noble repository for future updates. Existing repository settings are preserved.

On Linux, some colors may stay unchanged when you switch themes. Restart PTTS Ping to refresh them. Further improvements are planned for 1.5.1.

Settings are separate from the installed package and survive upgrades/uninstall:

- Windows: `%LOCALAPPDATA%\PTTS Ping`
- Linux: `~/.config/ptts-ping`

Monitoring preferences live in `settings.ini`, remembered UTF-8 hosts in
`last_hosts.txt`, and machine/display-specific window state in `ui.ini`.
User-created host-list files stay wherever you saved them.

Remove the Windows application through Installed Apps. On Ubuntu use your
software installer or `sudo apt remove ptts-ping`; on Fedora/Rocky/Alma use
`sudo dnf remove ptts-ping`; on Leap use `sudo zypper remove ptts-ping`.
Uninstall leaves your user settings intact.

## Software updates and privacy

Software update checks are enabled weekly by default. You decide when to download and install updates. Check manually under **Help > Check for Updates** or manage preferences under **Help > About PTTS Ping > Software Updates**. Update checks omit your installation identifier.

Installation statistics are optional. With your consent, PTTS receives a random installation identifier, product, application version, operating system and version, architecture and installation type. Linux reports your distribution’s own ID and version from /etc/os-release, even when it shares packages with another distribution. If the OS supplies no version, the report uses “unknown”. Reports are sent initially and then weekly while the application is running and sharing is enabled. Reports exclude monitored hosts, target lists and diagnostic results.

You can decline at the prompt or disable sharing under **Help > About PTTS Ping** without losing functionality. Turning sharing off stops future reporting. Previously submitted statistics remain.

PTTS retains the installation identifier, first and last report times and latest installation details indefinitely. Weekly activity covers the current and previous 12 weeks.

The reporting database does not store source IP addresses alongside installation identifiers. Network access logs are retained separately for service operations and security. Geographic enrichment is currently disabled.

## Support

For bugs, installation problems, questions or requests, [open an issue](https://github.com/nproctor-dev/PTTS-Ping-Support/issues/new/choose).
Include the PTTS Ping version, operating system/version, expected and actual
behavior, and steps to reproduce. Do not post private host lists or credentials.

## License

PTTS Ping is **Proprietary Freeware**. Free personal, educational and internal
commercial use is permitted. The complete official unmodified package may be
redistributed free of charge under [LICENSE](LICENSE). Modified/derivative
redistribution, sublicensing and resale are not permitted. All other rights reserved.

## Third-party product references

PTTS Ping is independently developed by PTTS LLC. References to third-party
network-monitoring products, including NirSoft PingInfoView, are for factual
comparison only and do not imply affiliation, sponsorship, or endorsement.

[PTTS LLC product website](https://pttsllc.com/software/ptts-ping/)
