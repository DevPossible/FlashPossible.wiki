# Installing

This page covers downloading, installing, verifying, updating and uninstalling FlashPossible on Windows and Linux.

The [README](https://github.com/DevPossible/FlashPossible#readme) holds the full one-paste install scripts for both systems. They download the latest release, check its checksum and signature, and start the installer. This page gives the manual route and the checks.

## Download

Get the latest version from [Releases](https://github.com/DevPossible/FlashPossible/releases/latest).

| System | File |
|--------|------|
| Windows 10 or 11, 64-bit | `FlashPossible-Windows-x64.msi` |
| Ubuntu 24.04 or later, Debian 13 or later | `FlashPossible-Debian-amd64.deb` |
| Fedora and other RPM distributions with GTK 4 and WebKitGTK 6.0 | `FlashPossible-Fedora-x86_64.rpm` |

Linux packages are for 64-bit x86 computers.

## Install on Windows

1. Double-click `FlashPossible-Windows-x64.msi`.
2. Approve the administrator prompt.
3. Start **FlashPossible** from the Start menu.

The app draws its window with Microsoft's WebView2 runtime. Windows 11 includes it. If it is missing, the installer fetches it, which needs an internet connection.

To install without any prompts, run this from an administrator terminal:

```powershell
msiexec /i FlashPossible-Windows-x64.msi /qn
```

## Install on Linux

In the folder with the download, run one of:

```bash
sudo apt install ./FlashPossible-Debian-amd64.deb    # Ubuntu and Debian
sudo dnf install ./FlashPossible-Fedora-x86_64.rpm   # Fedora
```

Then start **FlashPossible** from your applications menu, or run `flashpossible`.

Run FlashPossible as your normal user, not with `sudo`. Writing a drive needs administrator rights, which the app requests through polkit (`pkexec`). See [Troubleshooting](Troubleshooting) if the prompt does not appear.

## Check a download

Each release includes a `SHA256SUMS` file.

On Linux, in the folder with your download:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

On Windows, compare the result of this command with the line for your file in `SHA256SUMS`:

```powershell
Get-FileHash .\FlashPossible-Windows-x64.msi -Algorithm SHA256
```

The Windows installer is signed by DevPossible. Right-click the file, choose **Properties**, and look at the **Digital Signatures** tab.

The Linux packages are GPG-signed. Download [FlashPossible-signing-key.asc](https://github.com/DevPossible/FlashPossible/releases/latest/download/FlashPossible-signing-key.asc) into the same folder, then:

```bash
# Fedora
sudo rpm --import FlashPossible-signing-key.asc
rpm -K FlashPossible-Fedora-x86_64.rpm

# Ubuntu and Debian
gpg --import FlashPossible-signing-key.asc
mkdir check && cd check && ar x ../FlashPossible-Debian-amd64.deb
cat debian-binary control.tar.* data.tar.* | gpg --verify _gpgorigin -
```

## Update

FlashPossible checks for a newer version shortly after it starts, and again every few hours. When one is out, an **Update to** button with the new version number appears at the top of the window. The **About** dialog also shows whether a newer version is available.

1. Select **Update to** the new version.
2. Select **Update now**. Leave **Reopen FlashPossible afterwards** ticked if you want the app to start again.
3. FlashPossible downloads the installer, checks that DevPossible signed it, and closes while the installer runs.

On Windows, approve the administrator prompt. On Linux, the app installs the package with `apt` or `dnf` and asks for your password.

You are asked to save unsaved project changes first. **Update now** is not available while a drive is being written.

If the dialog says to download the new version from the releases page, install it over the current one yourself. Linux versions 1.0.3 and earlier cannot update themselves yet. Update those by running the install script from the README again.

## Uninstall

- **Windows:** open *Settings > Apps > Installed apps*, find FlashPossible, and choose **Uninstall**.
- **Ubuntu and Debian:** `sudo apt remove flashpossible`
- **Fedora:** `sudo dnf remove flashpossible`

Uninstalling does not touch the drives you built. See [Settings](Settings) for where FlashPossible keeps downloaded images and saved projects on your computer.

Next: [Getting Started](Getting-Started).
