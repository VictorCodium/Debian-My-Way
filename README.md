<div align="center">
    <br>
    <img alt="Debian Emblem" src="assets/readme_logo.png" />
    <h1>Debian My Way</h1>
    <p>
        <strong>
            Lightweight Debian Trixie Installation with GNOME 
        </strong>
        <br>
        Minimal installation intentionally. Less bloat. Set up my way.
    </p>
</div>

---

## Overview

Debian My Way is my personal installation guide for setting up Debian GNU/Linux 13 (Trixie) from a minimal base, featuring a lightweight GNOME desktop environment and a carefully selected collection of my preferred settings, applications, and utilities.

## Content Table

- [Post-Installation](#post-installation)
    - [Update System Repositories](#update-system-repositories)
    - [Configure Sudo Privileges](#configure-sudo-privileges)
    - [Bash Completion](#bash-completion)
    - [Bash Customization](#bash-customization)
    - [NetworkManager](#networkmanager)
    - [Bluetooth](#bluetooth)
    - [Uncomplicated Firewall](#uncomplicated-firewall)
    - [Automatic LUKS Unlock with TPM 2.0](#automatic-luks-unlock-with-tpm-20)
    - [NVIDIA Driver Installation](#nvidia-driver-installation)
        - [Fix Secure Boot Blocked NVIDIA Modules](#fix-secure-boot-blocked-nvidia-modules)
    - [GNOME Desktop Environment](#gnome-desktop-environment)
    - [Custom Keyboard Shortcuts](#custom-keyboard-shortcuts)
    - [TLP Power Management](#tlp-power-management)
- [Additional Configuration](#additional-configuration)
    - [Git/GitHub](#gitgithub)
        - [Configure SSH Commit and Tag Signing](#configure-ssh-commit-and-tag-signing)
    - [GNU Compiler Collection](#gnu-compiler-collection)
    - [Docker Engine](#docker-engine)
    - [Node.js](#nodejs)
    - [Flatpak](#flatpak)
- [License](#license)
- [Contact](#contact)

## Post-Installation

### Update System Repositories

Keep system repositories up to date, install available package upgrades, remove unnecessary dependencies, and clean up cached package files.

```bash
su -

apt update
apt full-upgrade
apt autoremove --purge
apt autoclean

exit
```

### Configure Sudo Privileges

Install and configure `sudo` to grant administrative privileges to a regular user. 

```bash
su -

apt update
apt install sudo
adduser YOUR_USER sudo

exit
```

Optionally, enable humorous messages when an incorrect password is entered during `sudo` authentication.

Open a dedicated sudoers configuration file using `visudo`:

```bash
sudo visudo -f /etc/sudoers.d/insults
```

Add the following line:

```text
Defaults insults
```

### Bash Completion

Install `bash-completion` to enable programmable command-line completion in Bash, allowing you to automatically complete commands by pressing the Tab key.

```bash
sudo apt update
sudo apt install bash-completion
```

### Bash Customization

Customize the terminal prompt and terminal window title by editing `PS1` in `~/.bashrc`.

Open the `~/.bashrc` configuration file:

```bash
nano ~/.bashrc
```

Locate the existing prompt configuration and replace its corresponding `PS1` block with the following:

```bash
if [ "$color_prompt" = true ]; then
    PS1='${debian_chroot:+($debian_chroot)} \[\033[01;32m\]\w\[\033[00m\] $ '
else
    PS1='${debian_chroot:+($debian_chroot)} \w $ '
fi
```

To set the terminal window title, locate the existing terminal-title `case` block and use:

```bash
case "$TERM" in
    xterm*|rxvt*)
        PS1="\[\e]0;${debian_chroot:+($debian_chroot)}Terminal\a\]$PS1"
        ;;
    *)
        ;;
esac
```

Reload `~/.bashrc` to apply the changes immediately in the current shell session:

```bash
. ~/.bashrc
```

### NetworkManager

Install NetworkManager to manage wired and wireless network connections.

```bash
sudo apt update
sudo apt install network-manager
sudo systemctl enable --now NetworkManager
```

Before removing `ifupdown`, inspect its configuration:

```bash
sudo cat /etc/network/interfaces
```

Do not purge `ifupdown` if the system still depends on interfaces configured there. Removing it may interrupt network connectivity. If you choose to remove it, first make sure that NetworkManager can manage the required interfaces and that you have a way to recover network access.

The `[ifupdown]` option in `/etc/NetworkManager/NetworkManager.conf` controls how NetworkManager treats interfaces listed in `/etc/network/interfaces`.

Open the `/etc/NetworkManager/NetworkManager.conf` configuration file:

```bash
sudo nano /etc/NetworkManager/NetworkManager.conf
```

Change `managed=false` to `managed=true` only when NetworkManager is intended to take over those interfaces:

```ini
[ifupdown]
managed=true
```

Reboot to apply network-management changes:

```bash
sudo systemctl reboot
```

After rebooting, enable Wi-Fi, scan for available networks, and connect to a network. Replace `YOUR_SSID` with the network name:

```bash
nmcli radio wifi on
nmcli device wifi list
nmcli device wifi connect "YOUR_SSID" --ask
```

### Bluetooth

Install `bluez` to support Bluetooth hardware, and enable the Bluetooth service so it starts automatically on boot and runs immediately.

```bash
sudo apt update
sudo apt install bluez
sudo systemctl enable --now bluetooth
```

Use `bluetoothctl` to access the Bluetooth command-line interface and manage Bluetooth devices:

```bash
bluetoothctl
```

List available Bluetooth controllers and select the desired controller using its MAC address:

```plaintext
[bluetooth]# list
[bluetooth]# select XX:XX:XX:XX:XX:XX
```

Power on the Bluetooth controller, scan for nearby devices, and list the discovered devices:

```plaintext
[bluetooth]# power on
[bluetooth]# scan on
[bluetooth]# devices
```

Connect to your Bluetooth device using its MAC address. After successfully connecting, stop scanning and exit the Bluetooth command-line interface:

```plaintext
[bluetooth]# connect XX:XX:XX:XX:XX:XX
[bluetooth]# scan off
[bluetooth]# exit
```

### Uncomplicated Firewall

Install `ufw` (Uncomplicated Firewall) to manage firewall rules and protect the system from unauthorized incoming network connections.

Configure the default firewall policies to deny all incoming connections while allowing outgoing connections.

```bash
sudo apt update
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

> **Warning:** If the computer is administered remotely through SSH, allow the SSH service or port before enabling UFW. Otherwise, the firewall may block the current remote connection.

### Automatic LUKS Unlock with TPM 2.0

> **Optional and hardware-dependent.** This section describes an `initramfs-tools` integration using `tpm2-initramfs-tool`. It must be tested on the target computer before relying on it. At boot, a keyscript asks the TPM to unseal that key and passes it to `cryptsetup` from the initramfs.

This procedure assumes:

- The encrypted device is LUKS2.
- TPM 2.0 is enabled and visible to Linux.
- The system uses Debian's `initramfs-tools`.
- The system has a working LUKS passphrase that has been tested at boot.

> **Compatibility note**: This procedure is based on the upstream `tpm2-initramfs-tool` documentation. The project's documented installation example targets Ubuntu 20.04. This guide adapts the procedure for Debian 13 (Trixie), using `initramfs-tools`. Package availability in Debian does not necessarily mean that every upstream configuration step has been validated for this release. Review the upstream documentation and verify the configuration on your own hardware before relying on automatic disk unlocking.

Install `tpm2-initramfs-tool` and seal the LUKS passphrase into the TPM 2.0 (Trusted Platform Module) chip so the encrypted drive unlocks automatically during boot.

```bash
sudo apt update
sudo apt install tpm2-initramfs-tool
tpm2-initramfs-tool seal --data "PASSWORD"
```

Open `/etc/crypttab` to configure automatic unsealing on boot:

```bash
sudo nano /etc/crypttab
```

Modify the existing entry for the encrypted root device. Keep its existing mapper name and UUID, replace the key-file field `none` with unseal, and add `keyscript` to the options field. Example:

```text
cryptroot UUID=YOUR_LUKS_UUID unseal luks,keyscript=/usr/bin/tpm2-initramfs-tool
```

Create an initramfs hook to include the keyscript and TPM tool:

```bash
su -
cat > /etc/initramfs-tools/hooks/tpm2-initramfs-tool <<EOF
. /usr/share/initramfs-tools/hook-functions

copy_exec /usr/lib/x86_64-linux-gnu/libtss2-tcti-device.so.0
copy_exec /usr/bin/tpm2-initramfs-tool
EOF
exit
```

Set executable permissions on the hook script and rebuild the `initramfs` image:

```bash
sudo chmod 755 /etc/initramfs-tools/hooks/tpm2-initramfs-tool
sudo update-initramfs -u
```

Reboot and verify that the system unlocks successfully:

```bash
sudo shutdown -r now
```

### NVIDIA Driver Installation

> **Optional.** This section applies only to systems with a compatible NVIDIA GPU. Driver support depends on the GPU generation, Debian driver package, and running kernel. Check the current [Debian NVIDIA Graphics Drivers documentation](https://wiki.debian.org/NvidiaGraphicsDrivers) before installing anything.

Enable the `contrib`, `non-free`, and `non-free-firmware` repository components if they are not already enabled.

Open the `/etc/apt/sources.list` configuration file:

```bash
sudo nano /etc/apt/sources.list
```

Locate the Debian repository entries and enable the `main`, `contrib`, `non-free`, and `non-free-firmware` components:

```bash
deb http://deb.debian.org/debian/ trixie main contrib non-free non-free-firmware
deb-src http://deb.debian.org/debian/ trixie main contrib non-free non-free-firmware

deb http://security.debian.org/debian-security trixie-security main contrib non-free non-free-firmware
deb-src http://security.debian.org/debian-security trixie-security main contrib non-free non-free-firmware

deb http://deb.debian.org/debian/ trixie-updates main contrib non-free non-free-firmware
deb-src http://deb.debian.org/debian/ trixie-updates main contrib non-free non-free-firmware
```

Update the package lists and inspect the candidate driver version:

```bash
sudo apt update
apt policy nvidia-driver
lspci -nn | grep -Ei 'VGA|3D|Display'
```

Before installing, confirm that the GPU is supported by the candidate driver and that the driver supports the running kernel.

For a supported GPU and a driver/kernel combination confirmed by the Debian documentation, install the matching kernel headers, DKMS, and driver:

```bash
sudo apt update
sudo apt install "linux-headers-$(uname -r)"
sudo apt install dkms
sudo apt install nvidia-driver
```

Install `firmware-linux` only if the machine needs the broader firmware collection:

```bash
sudo apt update
sudo apt install firmware-linux
```

Optionally remove NVIDIA Settings if the graphical control panel is not needed:

```bash
sudo apt purge nvidia-settings
```

Reboot after installation:

```bash
sudo shutdown -r now
```

After rebooting, verify that the module was built and the driver is working:

```bash
dkms status
nvidia-smi
```

#### Fix Secure Boot Blocked NVIDIA Modules

When Secure Boot is enabled, DKMS-built kernel modules must be signed with a key trusted by the boot chain. Debian's DKMS tooling uses a Machine Owner Key (MOK) for this purpose.

Install the required utilities:

```bash
sudo apt update
sudo apt install mokutil
sudo apt install openssl
sudo apt install dkms
```

DKMS normally creates its MOK during the first module build. Check whether the public certificate exists:

```bash
sudo test -f /var/lib/dkms/mok.pub && echo "DKMS MOK found"
```

If the key has not been generated, create it:

```bash
sudo dkms generate_mok
```

Import the public certificate into the MOK enrollment process:

```bash
sudo mokutil --import /var/lib/dkms/mok.pub
sudo mokutil --list-new
sudo shutdown -r now
```

Reboot and follow the firmware's MOK Manager screen to enroll the key. Confirm the enrollment when prompted, then reboot into Debian.

Verify Secure Boot and DKMS status:

```bash
mokutil --sb-state
dkms status
sudo dmesg | grep -Ei 'secure boot|module verification|nvidia'
```

### GNOME Desktop Environment

Install a minimal GNOME desktop environment along with essential utilities:

```bash
sudo apt update
sudo apt install gnome-terminal
sudo apt install gnome-session
sudo apt install gnome-shell
sudo apt install nautilus
sudo apt install showtime
sudo apt install loupe
sudo apt install gdm3
```

- `gnome-terminal`: Official GNOME terminal emulator for running command-line sessions.
- `gnome-session`: GNOME session manager and session definitions.
- `gnome-shell`: Core GNOME desktop shell providing the interface, window overview, and system menus.
- `nautilus`: Default GNOME graphical file manager (GNOME Files).
- `showtime`: Lightweight GNOME video player.
- `loupe`: Modern GNOME image viewer.
- `gdm3`: GNOME Display Manager, which provides the graphical login screen.

Remove unnecessary packages and clean up unused dependencies and cached package files:

```bash
sudo apt purge gnome-browser-connector
sudo apt purge gnome-menus
sudo apt purge gnome-remote-desktop
sudo apt purge gnome-user-docs
sudo apt purge gnome-user-share
sudo apt purge gnome-sushi
sudo apt purge nm-connection-editor
sudo apt purge malcontent
sudo apt purge reportbug
sudo apt purge im-config
sudo apt purge aspell
sudo apt purge yelp
sudo apt autoremove --purge
sudo apt autoclean
```

- `gnome-browser-connector`: Native messaging host for integrating browser extensions with GNOME Shell.
- `gnome-menus`: Legacy library and utilities for desktop menu layout specifications.
- `gnome-remote-desktop`: Remote desktop daemon for VNC/RDP access to a GNOME session.
- `gnome-user-docs`: Built-in user help documentation pages for GNOME.
- `gnome-user-share`: Service for sharing local folders over WebDAV or Bluetooth.
- `gnome-sushi`: Quick-preview plugin for viewing files directly from Nautilus.
- `nm-connection-editor`: Standalone GTK network connection editor GUI for NetworkManager.
- `malcontent`: Parental controls framework and service.
- `reportbug`: Command-line bug reporting tool for Debian packages.
- `im-config`: Input method configuration framework for non-Latin scripts.
- `aspell`: Interactive spell-checking utility and library.
- `yelp`: GNOME help browser application.

Disable only background services that are not used by this computer:

```bash
sudo systemctl disable --now cups
sudo systemctl disable --now cups-browsed
sudo systemctl disable --now avahi-daemon
sudo systemctl disable --now nmbd
sudo systemctl disable --now smbd
sudo systemctl disable --now rpcbind
```

- `cups`: Common UNIX Printing System daemon for managing local and network printers.
- `cups-browsed`: Helper daemon that discovers and manages remote/network CUPS printers.
- `avahi-daemon`: Zeroconf/mDNS service discovery daemon for local network name resolution (.local).
- `nmbd`: NetBIOS name server daemon used by Samba for legacy Windows network browsing.
- `smbd`: Samba SMB/CIFS file and print sharing daemon.
- `rpcbind`: RPC portmapper daemon used by services such as NFS.

Hide unnecessary desktop entries from application launchers by editing their `.desktop` files:

```bash
sudo nano /usr/share/applications/org.gnome.Settings.desktop
sudo nano /usr/share/applications/org.gnome.Terminal.desktop
sudo nano /usr/share/applications/org.gnome.Nautilus.desktop
sudo nano /usr/share/applications/org.gnome.Showtime.desktop
sudo nano /usr/share/applications/org.gnome.Loupe.desktop
```

Append `NoDisplay=true` under the `[Desktop Entry]` section in each file:

```ini
[Desktop Entry]
...
NoDisplay=true
```

Enable GNOME Display Manager to start the graphical login screen automatically on boot:

```bash
sudo systemctl enable --now gdm3
```

### Custom Keyboard Shortcuts

Open GNOME Settings and navigate to **Keyboard** → **View and Customize Shortcuts** → **Custom Shortcuts**. Add the following shortcuts:

<table width="100%">
    <tr>
        <th>Shortcut</th>
        <th>Description</th>
        <th>Command</th>
    </tr>
    <tr>
        <td><code>Super + T</code></td>
        <td>Open GNOME Terminal</td>
        <td><code>gnome-terminal</code></td>
    </tr>
    <tr>
        <td><code>Super + E</code></td>
        <td>Open GNOME Files</td>
        <td><code>nautilus</code></td>
    </tr>
</table>

### TLP Power Management

Install TLP to optimize power consumption and battery life on laptops:

```bash
sudo apt update
sudo apt install --purge tlp
```

> TLP can conflict with `power-profiles-daemon`, which may be installed by a desktop environment. Review APT's proposed package changes before confirming installation. Do not assume that `--purge` is required; it only requests removal of configuration files for packages that are removed.

Open `/etc/tlp.conf` to configure power management settings:

```bash
sudo nano /etc/tlp.conf
```

Apply custom CPU and disk performance and power-saving settings for AC and battery operation:

```ini
# CPU frequency governors
CPU_SCALING_GOVERNOR_ON_AC=performance
CPU_SCALING_GOVERNOR_ON_BAT=powersave

# HWP (Hardware-controlled P-States) energy preference
CPU_ENERGY_PERF_POLICY_ON_AC=balance_performance
CPU_ENERGY_PERF_POLICY_ON_BAT=power

# Min/max performance percentage
CPU_MIN_PERF_ON_AC=0
CPU_MAX_PERF_ON_AC=100
CPU_MIN_PERF_ON_BAT=0
CPU_MAX_PERF_ON_BAT=30

# Turbo boost
CPU_BOOST_ON_AC=1
CPU_BOOST_ON_BAT=0

# Intel P-State min/max (0 = leave at kernel default)
CPU_SCALING_MIN_FREQ_ON_AC=0
CPU_SCALING_MAX_FREQ_ON_AC=0
CPU_SCALING_MIN_FREQ_ON_BAT=0
CPU_SCALING_MAX_FREQ_ON_BAT=0

# Disk APM level (1=max saving, 254=max performance, 255=off)
DISK_APM_LEVEL_ON_AC="254 254"
DISK_APM_LEVEL_ON_BAT="128 128"

# Disk spin-down timeout (0=disabled, units of 5s)
DISK_SPINDOWN_TIMEOUT_ON_AC="0 0"
DISK_SPINDOWN_TIMEOUT_ON_BAT="60 60"   # 5 minutes

# SATA ALPM (Aggressive Link Power Management)
SATA_LINKPWR_ON_AC="med_power_with_dipm"
SATA_LINKPWR_ON_BAT="med_power_with_dipm"

# NVMe power saving
PCIE_ASPM_ON_AC=performance
PCIE_ASPM_ON_BAT=powersupersave
```

Enable and start the TLP service so it runs automatically on boot and applies the configuration immediately:

```bash
sudo systemctl enable --now tlp
sudo tlp-stat --system
sudo tlp-stat --config
```

## Additional Configuration

### Git/GitHub

Install `git` to manage source code and track changes in projects:

```bash
sudo apt update
sudo apt install git
```

Set your Git username and email address. Replace the placeholders with your own information:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

#### Configure SSH Commit and Tag Signing

Generate an `ed25519` SSH key to sign Git commits and tags:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Start the SSH agent and add your private key:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Display the public key so it can be registered with your Git hosting provider:

```bash
cat ~/.ssh/id_ed25519.pub
```

Configure Git to use SSH signatures and automatically sign commits and tags:

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

### GNU Compiler Collection

Install GCC (GNU Compiler Collection) from the Debian repositories:

```bash
sudo apt update
sudo apt install gcc
```

For a more complete C/C++ development environment that also includes
tools such as `g++` and `make`, install `build-essential` instead:

```bash
sudo apt update
sudo apt install build-essential
```

### Node.js

For installation instructions and available versions, visit the official
[Node.js Download page](https://nodejs.org/en/download).

### Docker Engine

For installation instructions specific to Debian, follow the official
[Docker Engine installation
guide](https://docs.docker.com/engine/install/debian/).

### Flatpak

For installation instructions and Flathub configuration on Debian,
follow the official [Flatpak setup guide for
Debian](https://flathub.org/en/setup/Debian).

## License

Distributed under the MIT license. See [LICENSE](LICENSE.md) for more information.

## Contact

Victor Gabriel • [Github](https://github.com/VictorCodium/)