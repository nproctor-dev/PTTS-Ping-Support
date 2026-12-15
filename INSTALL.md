# Download & Install PTTS Ping 1.5.0

PTTS Ping is available for **Microsoft Windows** and supported **Linux distributions**. Choose your operating system below for the recommended installation method.

- **Windows:** verify your download before running the PTTS Ping installer.
- **Linux:** installation from the signed PTTS Linux repository is recommended on supported distributions. Direct `.deb` and `.rpm` downloads remain available as an alternative; their hashes are published in the signed aggregate `SHA256SUMS` manifest.

Read the [migration notice](RELEASE-1.5.0.md) before upgrading. Use existing repositories where configured. Only run setup commands on systems without a PTTS source. Direct packages can register the PTTS repository on supported distributions. Check existing disabled or customized entries yourself.

**New installation:** expand the section for your distribution, click GitHub's **Copy** control on the command block, paste into a terminal, and run. The commands configure the signed PTTS Linux repository and install PTTS Ping. After setup, updates arrive through your normal package manager; existing users do not need to repeat repository configuration.

<details>
<summary><strong>Windows x64</strong></summary>

**Recommended — Windows x64 ZIP**

[**Download PTTS Ping 1.5.0 for Windows x64 (ZIP)**](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/windows/x64/ptts-ping-1.5.0-windows-x64.zip) · [SHA-256 checksums](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS)

1. [Verify your download](#verify-your-download). If you chose the ZIP, extract it first.
2. Run `ptts-ping-1.5.0-windows-x64-setup.exe` and follow setup.
3. Launch **PTTS Ping** from the Start menu.

The ZIP contains the installer and its `.sha256` checksum. The [standalone installer EXE](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/windows/x64/ptts-ping-1.5.0-windows-x64-setup.exe) remains available for PTTS Ping's built-in update link. Windows x64 support covers Windows 10 version 1809 or later and Windows 11, plus Windows Server 2019, 2022 and 2025 with Desktop Experience.

The standalone EXE is identical to the installer contained in the ZIP. The PTTS signing key authenticates the published checksum inventory. The installer has no Windows Authenticode signature, so Windows may display an unknown publisher warning. If verification fails or your organization’s policy blocks installation, stop and contact support.

</details>

<details>
<summary><strong>Ubuntu 24.04 Noble / Linux Mint 22.3 Zena</strong></summary>

On Linux Mint 22.3, installing the Ubuntu 24.04 Noble DEB automatically registers the signed PTTS Noble repository for future updates. Existing repository settings are preserved.

**Recommended — PTTS Linux repository**

```sh
sudo apt update && sudo apt install -y curl ca-certificates
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://repo.pttsllc.com/keys/ptts-linux-repo.asc -o /etc/apt/keyrings/ptts-linux-repo.asc
echo 'deb [arch=amd64 signed-by=/etc/apt/keyrings/ptts-linux-repo.asc] https://repo.pttsllc.com/apt noble main' | sudo tee /etc/apt/sources.list.d/ptts.list >/dev/null
sudo apt update && sudo apt install -y ptts-ping
```

**Alternative:** [Download the `.deb` directly from PTTS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/linux/deb/ptts-ping_1.5.0-4_amd64.deb) · [SHA256SUMS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) · [signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc)

</details>

<details>
<summary><strong>Ubuntu 26.04 Resolute</strong></summary>

**Recommended — PTTS Linux repository**

```sh
sudo apt update && sudo apt install -y curl ca-certificates
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://repo.pttsllc.com/keys/ptts-linux-repo.asc -o /etc/apt/keyrings/ptts-linux-repo.asc
echo 'deb [arch=amd64 signed-by=/etc/apt/keyrings/ptts-linux-repo.asc] https://repo.pttsllc.com/apt resolute main' | sudo tee /etc/apt/sources.list.d/ptts.list >/dev/null
sudo apt update && sudo apt install -y ptts-ping
```

**Alternative:** [Download the `.deb` directly from PTTS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/linux/deb/ptts-ping_1.5.0-4_amd64.deb) · [SHA256SUMS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) · [signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc)

</details>

<details>
<summary><strong>Fedora 43</strong></summary>

**Recommended — PTTS Linux repository**

```sh
sudo rpm --import https://repo.pttsllc.com/keys/ptts-linux-repo.asc
sudo dnf config-manager addrepo --id=ptts --set=baseurl=https://repo.pttsllc.com/rpm/fedora/43/x86_64 --set=enabled=1 --set=gpgcheck=1 --set=repo_gpgcheck=1 --set=gpgkey=https://repo.pttsllc.com/keys/ptts-linux-repo.asc
sudo dnf install -y ptts-ping
```

**Alternative:** [Download the Fedora 43 RPM directly from PTTS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/linux/rpm/ptts-ping-1.5.0-4.fc43.x86_64.rpm) · [SHA256SUMS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) · [signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc)

</details>

<details>
<summary><strong>Fedora 44</strong></summary>

**Recommended — PTTS Linux repository**

```sh
sudo rpm --import https://repo.pttsllc.com/keys/ptts-linux-repo.asc
sudo dnf config-manager addrepo --id=ptts --set=baseurl=https://repo.pttsllc.com/rpm/fedora/44/x86_64 --set=enabled=1 --set=gpgcheck=1 --set=repo_gpgcheck=1 --set=gpgkey=https://repo.pttsllc.com/keys/ptts-linux-repo.asc
sudo dnf install -y ptts-ping
```

**Alternative:** [Download the Fedora 44 RPM directly from PTTS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/linux/rpm/ptts-ping-1.5.0-4.fc44.x86_64.rpm) · [SHA256SUMS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) · [signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc)

</details>

<details>
<summary><strong>Fedora 45</strong></summary>

**Recommended — PTTS Linux repository**

```sh
sudo rpm --import https://repo.pttsllc.com/keys/ptts-linux-repo.asc
sudo dnf config-manager addrepo --id=ptts --set=baseurl=https://repo.pttsllc.com/rpm/fedora/45/x86_64 --set=enabled=1 --set=gpgcheck=1 --set=repo_gpgcheck=1 --set=gpgkey=https://repo.pttsllc.com/keys/ptts-linux-repo.asc
sudo dnf install -y ptts-ping
```

**Alternative:** [Download the Fedora 45 RPM directly from PTTS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/linux/rpm/ptts-ping-1.5.0-4.fc45.x86_64.rpm) · [SHA256SUMS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) · [signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc)

</details>

<details>
<summary><strong>Rocky Linux 9 / AlmaLinux 9</strong></summary>

**Recommended — PTTS Linux repository.** EL9 also requires EPEL and CRB for PTTS Ping runtime dependencies.

```sh
sudo dnf install -y dnf-plugins-core epel-release
sudo dnf config-manager --set-enabled crb
sudo rpm --import https://repo.pttsllc.com/keys/ptts-linux-repo.asc
sudo tee /etc/yum.repos.d/ptts.repo >/dev/null <<'EOF_REPO'
[ptts]
name=PTTS LLC
baseurl=https://repo.pttsllc.com/rpm/el/9/x86_64
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://repo.pttsllc.com/keys/ptts-linux-repo.asc
EOF_REPO
sudo dnf install -y ptts-ping
```

**Alternative:** [Download the EL9 RPM directly from PTTS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/linux/rpm/ptts-ping-1.5.0-4.el9.x86_64.rpm) · [SHA256SUMS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) · [signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc)

</details>

<details>
<summary><strong>Rocky Linux 10 / AlmaLinux 10</strong></summary>

**Recommended — PTTS Linux repository**

```sh
sudo rpm --import https://repo.pttsllc.com/keys/ptts-linux-repo.asc
sudo dnf config-manager addrepo --id=ptts --set=baseurl=https://repo.pttsllc.com/rpm/el/10/x86_64 --set=enabled=1 --set=gpgcheck=1 --set=repo_gpgcheck=1 --set=gpgkey=https://repo.pttsllc.com/keys/ptts-linux-repo.asc
sudo dnf install -y ptts-ping
```

**Alternative:** [Download the EL10 RPM directly from PTTS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/linux/rpm/ptts-ping-1.5.0-4.el10.x86_64.rpm) · [SHA256SUMS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) · [signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc)

</details>

<details>
<summary><strong>openSUSE Leap 16.0</strong></summary>

**Recommended — PTTS Linux repository**

```sh
sudo rpm --import https://repo.pttsllc.com/keys/ptts-linux-repo.asc
sudo zypper --non-interactive ar -f https://repo.pttsllc.com/rpm/opensuse/leap/16.0/x86_64 ptts
sudo zypper refresh
sudo zypper install --from ptts ptts-ping
```

**Alternative:** [Download the Leap 16.0 RPM directly from PTTS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/linux/rpm/ptts-ping-1.5.0-4.lp160.x86_64.rpm) · [SHA256SUMS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) · [signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc)

</details>

<details>
<summary><strong>Other Linux / Debian</strong></summary>

Debian and other unlisted Linux distributions have not been validated. Use only a package intended for your system.

[View all PTTS Ping 1.5.0 release downloads](https://github.com/nproctor-dev/PTTS-Ping-Support/releases/tag/v1.5.0)

</details>

## Verify your download

1. Check the [PTTS signing key](https://repo.pttsllc.com/keys/ptts-linux-repo.asc) against the [fingerprint below](#linux-repository-trust).
2. Use an OpenPGP tool to verify the [detached signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc) on [SHA256SUMS](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) with that key.
3. Calculate the SHA-256 of the downloaded file and compare it with the entry for its exact filename. On Windows use PowerShell’s `Get-FileHash`. On Linux use `sha256sum`. Stop if any check fails.

## Linux repository trust

The following trust information applies to installation through the PTTS Linux repository.

Repository metadata is signed by **PTTS LLC Linux Software Signing**.

```text
C611 38A4 9D40 5036 D599 2E45 AEB9 E7DE 9F21 AE57
```

**Linux package revision 1.5.0-4 across all targets.** PTTS Ping installs `/usr/lib/sysctl.d/50-ptts-ping.conf` to permit native unprivileged IPv4 ICMP on systems where restrictive `net.ipv4.ping_group_range` defaults would otherwise interfere. Administrator overrides take precedence. The signed PTTS APT/RPM repository is the recommended installation and upgrade method. All six RPM packages have individual PTTS package signatures, and repository metadata is signed separately.

Direct Windows and Linux 1.5.0 downloads use the signed aggregate [`SHA256SUMS`](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS) manifest and its [detached signature](https://repo.pttsllc.com/downloads/ptts-ping/1.5.0/SHA256SUMS.asc).

## Release resources

[PTTS Ping 1.5.0 release](https://github.com/nproctor-dev/PTTS-Ping-Support/releases/tag/v1.5.0) · [Product website](https://pttsllc.com/software/ptts-ping/) · [Support](https://github.com/nproctor-dev/PTTS-Ping-Support/issues)
