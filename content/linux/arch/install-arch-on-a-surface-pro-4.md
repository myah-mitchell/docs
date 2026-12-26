# Arch Linux on a Surface Pro 4

This runbook installs Arch Linux on a Surface Pro 4 as the only operating system, with the linux-surface kernel, a minimal KDE Plasma desktop, and Catppuccin Mocha colors. Use it for a first install or to rebuild the device from scratch.

## Prerequisites

- A backup of everything on the Surface, stored somewhere else
- The latest Windows and Surface firmware updates, installed before Windows is erased
- A Surface recovery USB drive, in case you want Windows back
- A second USB drive of at least 2 GB for the Arch installer
- A Windows computer to write the installer
- A Type Cover or USB keyboard
- The charger

| Placeholder | Value |
| --- | --- |
| `<iso-file>` | Filename of the Arch ISO you downloaded |
| `<wifi-name>` | Name of your Wi-Fi network |
| `<luks-partition>` | Name of the encrypted partition, from `lsblk -f` in step 10 |
| `<dotfiles-repo>` | URL of your dotfiles repo. Use the HTTPS URL unless this device has an SSH key on GitHub |

## 1. Write the installer to USB

1. Download the ISO from the [Arch Linux download page](https://archlinux.org/download/).
2. Get its checksum in PowerShell, then compare the result with the SHA256 value on the download page:

   ```powershell
   Get-FileHash "$HOME\Downloads\<iso-file>" -Algorithm SHA256
   ```

3. Open [Rufus](https://rufus.ie) and select **the USB drive** under *Device*.
4. Click **SELECT** and choose the ISO.
5. Click **START**. If Rufus asks how to write the image, choose **DD Image mode**.
6. Eject the drive when Rufus finishes. If Windows offers to format it, click **Cancel**.

> [!WARNING]
> Rufus erases the selected drive. Check its size and drive letter, and don't select the recovery drive.

## 2. Disable Secure Boot

If Windows is still installed and you might need it again, save the BitLocker recovery key first. Changing Secure Boot can make Windows ask for it. Run this in PowerShell as administrator:

```powershell
manage-bde -protectors -get C:
```

1. Shut the Surface down completely.
2. Hold **Volume Up** and press **Power**. Release Volume Up when the UEFI screen appears.
3. Open *Security* and click **Change configuration** under *Secure Boot*.
4. Select **None** and confirm.
5. Open *Boot configuration* and make sure USB boot is enabled.
6. Open *Exit* and click **Restart now**.

A red bar with an open padlock appears at every startup while Secure Boot is off.

## 3. Boot the installer and connect to Wi-Fi

1. Shut the Surface down and plug in the installer drive.
2. Hold **Volume Down** and press **Power**. Release Volume Down when the Surface starts loading from USB.
3. Select the first Arch Linux entry.
4. Increase the console font size:

   ```bash
   setfont ter-132b
   ```

5. Connect to Wi-Fi. If `wlan0` isn't found, run `iwctl device list` to find the device name.

   ```bash
   iwctl station wlan0 connect "<wifi-name>"
   ```

6. Check the connection:

   ```bash
   ping -c 3 archlinux.org
   ```

## 4. Install the base system

Identify the internal SSD by its size. It's usually `nvme0n1`, and the USB drive is usually `sda`.

```bash
lsblk
```

Start the installer:

```bash
archinstall
```

Set these options. Menu names vary slightly between archinstall versions.

| Menu | Setting |
| --- | --- |
| Locales | Your keyboard layout and language |
| Mirrors | Your country |
| Disk configuration | Best-effort default layout, internal SSD, ext4, no separate `/home` |
| Disk encryption | LUKS on the root partition |
| Swap | Enabled, using zram |
| Bootloader | GRUB, with unified kernel images enabled |
| Kernels | `linux-lts` only |
| Hostname | A name for the device |
| Authentication | A user with sudo rights |
| Profile | Minimal |
| Audio | PipeWire |
| Network configuration | NetworkManager |
| Additional packages | `linux-firmware-marvell vim openssh man-db man-pages bash-completion less which rsync htop usbutils xdg-utils` |
| Timezone | Your timezone |
| Automatic time sync | Enabled |

The `linux-firmware-marvell` package holds the Surface Pro 4 Wi-Fi firmware. Disk encryption needs a physical keyboard at every boot.

> [!WARNING]
> The next step erases Windows and everything else on the selected disk.

1. Select **Install**, review the summary, and confirm.
2. When the installer finishes, choose to reboot.
3. Unplug the USB drive when the screen goes black.

If the installer fails, read `/var/log/archinstall/install.log` before rebooting.

## 5. Connect the new system to Wi-Fi

The first boot ends at a text login. Log in as **your user**, then open the network tool:

```bash
nmtui
```

Select **Activate a connection**, choose **your network**, and enter **its password**. Check the connection:

```bash
ping -c 3 archlinux.org
```

## 6. Install the Surface kernel

Touch and pen input need the linux-surface kernel. The LTS kernel stays installed as a fallback.

1. Import the package signing key and display its fingerprint:

   ```bash
   curl -s https://raw.githubusercontent.com/linux-surface/linux-surface/master/pkg/keys/surface.asc \
       | sudo pacman-key --add -
   sudo pacman-key --finger 56C464BAAC421453
   ```

2. Compare the fingerprint with the one in the [linux-surface installation guide](https://github.com/linux-surface/linux-surface/wiki/Installation-and-Setup).
3. If they match, trust the key:

   ```bash
   sudo pacman-key --lsign-key 56C464BAAC421453
   ```

4. Add the package repository. Run this only once, because it appends to the file.

   ```bash
   printf '\n[linux-surface]\nServer = https://pkg.surfacelinux.com/arch/\n' \
       | sudo tee -a /etc/pacman.conf
   ```

5. Update the system and install the Surface packages:

   ```bash
   sudo pacman -Syu
   sudo pacman -S linux-surface linux-surface-headers iptsd
   ```

6. Configure the Surface kernel to build a unified kernel image (UKI), then check the result:

   ```bash
   sudo sed -i -e 's|^default_image=|#&|' \
       -e 's|^#default_uki="/efi/|default_uki="/boot/|' \
       /etc/mkinitcpio.d/linux-surface.preset
   grep '^default' /etc/mkinitcpio.d/linux-surface.preset
   ```

   The output is one line:

   ```text
   default_uki="/boot/EFI/Linux/arch-linux-surface.efi"
   ```

7. Check that the kernel command line contains `cryptdevice=` and `root=`:

   ```bash
   cat /etc/kernel/cmdline
   ```

8. Build the image, then check that both `arch-linux-lts.efi` and `arch-linux-surface.efi` exist:

   ```bash
   sudo mkinitcpio -p linux-surface
   sudo ls -lh /boot/EFI/Linux
   ```

9. Make the Surface kernel the default:

   ```bash
   sudo sed -i 's|^GRUB_DEFAULT=.*|GRUB_DEFAULT="arch-linux-surface.efi"|' /etc/default/grub
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   ```

10. Reboot:

    ```bash
    sudo reboot
    ```

11. Log in and check that the kernel name contains `surface`:

    ```bash
    uname -r
    ```

GRUB finds UKIs at boot, so `grub-mkconfig` doesn't list the kernels. Its `os-prober` warning is harmless because no other operating system is installed.

## 7. Install KDE Plasma

1. Install the desktop, everyday apps, graphics drivers, and power management:

   ```bash
   sudo pacman -S plasma-desktop sddm sddm-kcm konsole dolphin firefox \
       plasma-nm plasma-pa bluedevil powerdevil power-profiles-daemon kscreen \
       plasma-keyboard iio-sensor-proxy xdg-desktop-portal-kde \
       kde-gtk-config breeze-gtk \
       ark spectacle gwenview okular kate \
       mesa vulkan-intel intel-media-driver thermald git wget unzip
   ```

2. Enable the services and reboot:

   ```bash
   sudo systemctl enable sddm bluetooth power-profiles-daemon thermald fstrim.timer
   sudo reboot
   ```

3. On the login screen, select the **Plasma (Wayland)** session and log in.
4. Open *System Settings*, search for `Virtual Keyboard`, and select **Plasma Keyboard**.

## 8. Apply Catppuccin

### Plasma

Run these commands in Konsole as your normal user, without `sudo`. The numbers select the Mocha flavor, Mauve accent, and Modern window decorations.

```bash
mkdir -p ~/src
cd ~/src
git clone --depth=1 https://github.com/catppuccin/kde catppuccin-kde
cd catppuccin-kde
./install.sh 1 4 1 auto
```

Log out and back in to finish applying the cursors.

### Konsole

1. Install the color schemes:

   ```bash
   cd ~/src
   git clone --depth=1 https://github.com/catppuccin/konsole catppuccin-konsole
   mkdir -p ~/.local/share/konsole
   cp catppuccin-konsole/themes/*.colorscheme ~/.local/share/konsole/
   ```

2. Restart Konsole.
3. Open *Settings > Manage Profiles* and click **New**.
4. Select **Default Profile**.
5. Open *Appearance*, select **Catppuccin Mocha**, and click **OK**.

### Firefox

1. Install the [Firefox Color add-on](https://addons.mozilla.org/firefox/addon/firefox-color/).
2. Open the [Catppuccin Firefox page](https://github.com/catppuccin/firefox) and click **Mauve** in the Mocha list.

### Boot menu

GRUB reads its theme before the root partition is unlocked, so the theme goes in the unencrypted `/boot` partition.

```bash
cd ~/src
git clone --depth=1 https://github.com/catppuccin/grub catppuccin-grub
sudo mkdir -p /boot/grub/themes
sudo cp -r catppuccin-grub/src/catppuccin-mocha-grub-theme /boot/grub/themes/
sudo sed -i '/^GRUB_THEME=/d' /etc/default/grub
echo 'GRUB_THEME="/boot/grub/themes/catppuccin-mocha-grub-theme/theme.txt"' \
    | sudo tee -a /etc/default/grub
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

The output includes `Found theme:` followed by the theme path.

### Login screen

1. Install the theme:

   ```bash
   sudo pacman -S --needed qt6-svg qt6-declarative
   cd ~/src
   wget https://github.com/catppuccin/sddm/releases/download/v1.1.2/catppuccin-mocha-mauve-sddm.zip
   sudo unzip catppuccin-mocha-mauve-sddm.zip -d /usr/share/sddm/themes/
   ```

2. Preview it in a window:

   ```bash
   sddm-greeter-qt6 --test-mode --theme /usr/share/sddm/themes/catppuccin-mocha-mauve
   ```

3. Open *System Settings* and search for `SDDM`.
4. Select **Catppuccin Mocha mauve** and click **Apply**.
5. Log out to check the login screen.

## 9. Test the system

### Hardware

Check each of these in the Plasma session:

- Touch and pen input
- Wi-Fi and Bluetooth
- Speakers
- Screen rotation
- On-screen keyboard
- Suspend and resume

### Fallback kernel

The LTS kernel is the way back in when a Surface kernel update fails, so confirm that it boots before you need it.

1. Reboot and select the second **Arch Linux** entry in the GRUB menu. Both kernels have the same name there, and the Surface kernel is the one highlighted by default.
2. Unlock the drive, log in, and check that the kernel name contains `lts`:

   ```bash
   uname -r
   ```

3. Reboot without changing the selection to return to the Surface kernel.

Touch and pen input don't work on the LTS kernel.

## 10. Back up the encryption header

The LUKS header holds the keys that unlock the drive. If it's damaged and you have no copy, the data can't be recovered, even with the right password.

1. Find the partition with the type `crypto_LUKS`. It's usually `nvme0n1p2`.

   ```bash
   lsblk -f
   ```

2. Save a copy of the header:

   ```bash
   sudo cryptsetup luksHeaderBackup /dev/<luks-partition> \
       --header-backup-file ~/sp4-luks-header.img
   sudo chown "$USER" ~/sp4-luks-header.img
   ```

3. Move the file to a USB drive or another computer. A copy on the encrypted drive is no use when the drive won't unlock.

> [!WARNING]
> Anyone with this file and a password that was valid when you made it can unlock the drive, even if you change the password later. Keep it private.

The header contains no files. Back up your own data separately.

## 11. Switch to zsh and deploy your dotfiles

dfutil installs your command-line tools and links your dotfiles, including `.zshrc`, from your dotfiles repo. Deploy them before you switch shells, so zsh starts with your configuration instead of its first-run setup menu.

1. Install zsh:

   ```bash
   sudo pacman -S zsh
   ```

2. Download the latest dfutil release and its checksum:

   ```bash
   cd /tmp
   v=$(curl -fsSL https://api.github.com/repos/myah-mitchell/dfutil/releases/latest | sed -n 's/.*"tag_name": *"\([^"]*\)".*/\1/p')
   f="dfutil-$v-x86_64-unknown-linux-musl.tar.gz"
   curl -fsSLO "https://github.com/myah-mitchell/dfutil/releases/download/$v/$f"
   curl -fsSLO "https://github.com/myah-mitchell/dfutil/releases/download/$v/$f.sha256"
   ```

3. Check the download, then install dfutil into `~/.local/bin`:

   ```bash
   sha256sum -c "$f.sha256"
   tar -xzf "$f"
   install -Dm755 dfutil ~/.local/bin/dfutil
   ~/.local/bin/dfutil --version
   ```

   `sha256sum` prints `OK`. Stop if it doesn't.

4. Point dfutil at your dotfiles repo, and choose presets and variables when it asks:

   ```bash
   ~/.local/bin/dfutil init --repo <dotfiles-repo>
   ```

5. Install your tools and link your dotfiles:

   ```bash
   ~/.local/bin/dfutil apply
   ```

6. Make zsh your login shell. It asks for your password:

   ```bash
   chsh -s /usr/bin/zsh
   ```

7. Log out of Plasma and log back in, then open Konsole and check the shell:

   ```bash
   echo $0
   ```

   The output is `zsh`.

If `dfutil` isn't found in the new shell, your `.zshrc` doesn't put `~/.local/bin` on your `PATH`. Add `path=(~/.local/bin $path)` to `.zshrc` in your dotfiles repo, then run `~/.local/bin/dfutil deploy`.

## 12. Install paru and Octopi

paru installs and updates packages from the Arch User Repository (AUR) as well as the official repositories. Octopi is a graphical package manager that uses paru for AUR packages.

1. Install the build tools and download paru's package files:

   ```bash
   sudo pacman -S --needed base-devel git
   mkdir -p ~/src
   cd ~/src
   git clone https://aur.archlinux.org/paru.git
   cd paru
   ```

2. Read the build script, because AUR packages are submitted by users. Press `q` to exit.

   ```bash
   less PKGBUILD
   ```

3. Build and install paru as your normal user, without `sudo`:

   ```bash
   makepkg -sir
   ```

   paru compiles from Rust source, which takes a few minutes. The `-r` option removes the Rust compiler afterward.

4. Install Octopi:

   ```bash
   paru -S octopi
   ```

   paru shows the build scripts for Octopi and its `qt-sudo` dependency before building. Read them and confirm.

5. Open Octopi from the application launcher and select paru as the AUR tool in its settings.

## 13. Install FireDragon

[FireDragon](https://gitlab.com/garuda-linux/firedragon/firedragon13) is Garuda Linux's privacy-focused browser, based on Firefox. This step is optional. The `firedragon-catppuccin-bin` package from the AUR is a prebuilt version with Catppuccin colors.

```bash
paru -S firedragon-catppuccin-bin
```

Read the build script when paru shows it, then confirm.

Keep Firefox installed for sites that don't work with FireDragon's stricter privacy settings. FireDragon syncs through Garuda's server by default, so existing Firefox Sync data doesn't appear in it.

## What's next

### Update the system

Update the whole system every week or two. Read [Arch Linux news](https://archlinux.org/news/) for manual steps first, and keep the charger plugged in.

```bash
paru
```

paru updates the official packages first, then AUR packages such as FireDragon, Octopi, and paru itself. It shows what changed in each AUR build script before building. You can also update from Octopi.

## Troubleshooting

### The Surface kernel doesn't boot

Select the second **Arch Linux** entry in the GRUB menu. It boots the LTS kernel.

### The screen registers phantom touches

This is a known `iptsd` problem on the Surface Pro 4. Confirm that you're in the Wayland session, then try the settings on the [linux-surface Surface Pro 4 page](https://github.com/linux-surface/linux-surface/wiki/Surface-Pro-4).
