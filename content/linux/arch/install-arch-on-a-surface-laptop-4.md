# Arch Linux on a Surface Laptop 4

This runbook installs Arch Linux on an Intel Surface Laptop 4 as the only operating system, with the linux-surface kernel, a minimal KDE Plasma desktop, and Catppuccin Mocha colors. Use it for a first install or to rebuild the device from scratch. The AMD model needs different boot fixes and has no touchscreen support, so this runbook doesn't cover it.

## Prerequisites

- A backup of everything on the Surface, stored somewhere else
- The latest Windows and Surface firmware updates, installed before Windows is erased
- A Surface recovery USB drive for this model, in case you want Windows back
- A second USB drive of at least 2 GB for the Arch installer
- A Windows computer to write the installer
- A USB keyboard, as a fallback for unlocking the drive
- The charger

| Placeholder | Value |
| --- | --- |
| `<iso-file>` | Filename of the Arch ISO you downloaded |
| `<wifi-name>` | Name of your Wi-Fi network |
| `<luks-partition>` | Name of the encrypted partition, from `lsblk -f` in step 12 |
| `<dotfiles-repo>` | URL of your dotfiles repo. Use the HTTPS URL unless this laptop has an SSH key on GitHub |
| `<windows-pc>` | Name or IP address of the Windows computer to connect to |
| `<windows-user>` | Your user name on the Windows computer, or your work email address for an Entra joined computer |
| `<snapshot-number>` | Number of the snapshot to restore, from `snapper list` or the snapshot files |
| `<trio-output>` | Name of the Trio panel on the built-in graphics, from `kscreen-doctor -o` in step 23 |
| `<your-username>` | Your user name on this laptop, from `whoami` |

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
2. Hold the **Volume Up** key (F4) and press **Power**. Release it when the UEFI screen appears. The light on the Fn key must be off, or the key acts as F4 instead.
3. Open *Security* and click **Change configuration** under *Secure Boot*.
4. Select **None** and confirm.
5. Open *Boot configuration* and make sure USB boot is enabled.
6. Open *Date and Time* and set the clock to the current UTC time in 24-hour format, not your local time. Read UTC from a phone or another computer.
7. Open *Exit* and click **Restart now**.

A red bar with an open padlock appears at every startup while Secure Boot is off.

The firmware loads its clock into the hardware clock at every power-on, and Linux reads the hardware clock as UTC. Nothing Linux writes to the hardware clock survives a power-off, so set it here.

If the volume keys don't open UEFI, start Windows and open *Settings > System > Recovery*. Click **Restart now** under *Advanced startup*, then select *Troubleshoot > Advanced options > UEFI Firmware Settings*.

If the volume keys don't start the installer in step 3, open UEFI, select *Boot configuration*, and swipe left on **USB Storage** to boot from it once.

## 3. Boot the installer and connect to Wi-Fi

1. Shut the Surface down and plug in the installer drive. Unplug any other USB devices.
2. Hold the **Volume Down** key (F3) and press **Power**. Release it when spinning dots appear under the logo.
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
| Disk configuration | Best-effort default layout, internal SSD, btrfs, default subvolume structure, compression |
| Btrfs snapshots | Leave unset |
| Disk encryption | LUKS on the root partition |
| Swap | Enabled, using zram |
| Bootloader | GRUB, with unified kernel images enabled |
| Kernels | `linux-lts` only |
| Hostname | A name for the device |
| Authentication | A user with sudo rights |
| Profile | Minimal |
| Audio | PipeWire |
| Network configuration | NetworkManager |
| Additional packages | `vim openssh man-db man-pages bash-completion less which rsync htop usbutils xdg-utils` |
| Timezone | Your timezone |
| Automatic time sync | Enabled |

The Wi-Fi firmware comes with the standard `linux-firmware` package, which archinstall installs.

Step 8 sets up snapshots. archinstall's own snapshot option also adds snapshot entries to the GRUB menu, and those entries don't boot with unified kernel images.

> [!WARNING]
> The next step erases Windows and everything else on the selected disk.

1. Select **Install**, review the summary, and confirm.
2. When the installer finishes, choose to **chroot** into the new installation. Don't reboot yet.

If the installer fails, read `/var/log/archinstall/install.log` before rebooting.

## 5. Load the keyboard drivers at boot

The built-in keyboard connects through the Surface Aggregator Module (SAM). Its drivers aren't loaded when the drive asks for its password unless you add them to the boot image. Run these commands in the chroot.

1. Add the drivers in a configuration file:

   ```bash
   mkdir -p /etc/mkinitcpio.conf.d
   echo 'MODULES+=(pinctrl_tigerlake intel_lpss intel_lpss_pci surface_aggregator surface_aggregator_registry surface_aggregator_hub surface_hid_core surface_hid 8250_dw)' \
       > /etc/mkinitcpio.conf.d/surface-keyboard.conf
   ```

2. Rebuild the boot image:

   ```bash
   mkinitcpio -P
   ```

   Warnings about missing firmware are harmless. Stop if the output contains `ERROR`.

3. Leave the chroot and reboot:

   ```bash
   exit
   reboot
   ```

4. Unplug the USB drive when the screen goes black.
5. Unlock the drive with the built-in keyboard. If it doesn't respond, use a USB keyboard and see [the keyboard doesn't work at the unlock prompt](#the-keyboard-doesnt-work-at-the-unlock-prompt).

## 6. Connect the new system to Wi-Fi

The first boot ends at a text login. Log in as **your user**, then open the network tool:

```bash
nmtui
```

Select **Activate a connection**, choose **your network**, and enter **its password**. Check the connection:

```bash
ping -c 3 archlinux.org
```

## 7. Install the Surface kernel

The touchscreen, pen, and some buttons need the linux-surface kernel. The LTS kernel stays installed as a fallback. The keyboard drivers from step 5 apply to both kernels.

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

## 8. Set up snapshots

Snapper takes a snapshot of the system before and after every `pacman` transaction, so you can undo an update that breaks something. Your home folder, logs, and the package cache are separate subvolumes and aren't rolled back.

1. Install snapper and its pacman hook:

   ```bash
   sudo pacman -S snapper snap-pac
   ```

2. Create the configuration for the root subvolume:

   ```bash
   sudo snapper -c root create-config /
   ```

3. Turn off hourly snapshots and keep the last 10 update snapshots:

   ```bash
   sudo snapper -c root set-config TIMELINE_CREATE=no NUMBER_LIMIT=10
   ```

4. Turn on automatic cleanup of old snapshots:

   ```bash
   sudo systemctl enable --now snapper-cleanup.timer
   ```

5. Test it by reinstalling a small package, then list the snapshots:

   ```bash
   sudo pacman -S vim
   sudo snapper -c root list
   ```

   The list shows a *pre* and a *post* snapshot with `pacman -S vim` in the description.

Snapshots don't include the kernels, which live in `/boot`. [An update breaks the system](#an-update-breaks-the-system) covers this when you roll back.

## 9. Install KDE Plasma

1. Install the desktop, everyday apps, password wallet, graphics drivers, and power management:

   ```bash
   sudo pacman -S plasma-desktop sddm sddm-kcm konsole dolphin vivaldi vivaldi-ffmpeg-codecs \
       plasma-nm plasma-pa bluedevil powerdevil power-profiles-daemon kscreen \
       xdg-desktop-portal-kde kwallet-pam kwalletmanager \
       kde-gtk-config breeze-gtk \
       ark spectacle tesseract-data-eng gwenview okular kate \
       mesa vulkan-intel intel-media-driver thermald git wget unzip
   ```

   Spectacle reads text in screenshots with Tesseract, which needs a language pack. `tesseract-data-eng` is the English one, and naming it here keeps pacman from stopping to ask which to install. For another language, swap in its pack from `pacman -Ss tesseract-data`.

2. Enable the services and reboot:

   ```bash
   sudo systemctl enable sddm bluetooth power-profiles-daemon thermald fstrim.timer
   sudo reboot
   ```

3. On the login screen, select the **Plasma (Wayland)** session and log in.
4. Open Vivaldi. In the *KDE Wallet Service* dialog, select **Blowfish encryption** and use **your login password** as the wallet password.

   The login screen unlocks a wallet that shares your login password, so Vivaldi can save passwords without asking. Don't choose *GPG encryption*: it needs a GPG key, and the login screen can't unlock it.

5. Log out, log back in, and open Vivaldi again. It opens without asking for a wallet password.

## 10. Apply Catppuccin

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

## 11. Test the system

### Hardware

Check each of these in the Plasma session:

- Keyboard and touchpad
- Touch and pen input
- Wi-Fi and Bluetooth
- Speakers
- Screen brightness
- Suspend and resume, which linux-surface lists as untested on this model

### Fallback kernel

The LTS kernel is the way back in when a Surface kernel update fails, so confirm that it boots before you need it.

1. Reboot and select the second **Arch Linux** entry in the GRUB menu. Both kernels have the same name there, and the Surface kernel is the one highlighted by default.
2. Unlock the drive, log in, and check that the kernel name contains `lts`:

   ```bash
   uname -r
   ```

3. Reboot without changing the selection to return to the Surface kernel.

The keyboard and touchpad work on the LTS kernel, but touch and pen input don't.

## 12. Back up the encryption header

The LUKS header holds the keys that unlock the drive. If it's damaged and you have no copy, the data can't be recovered, even with the right password.

1. Find the partition with the type `crypto_LUKS`. It's usually `nvme0n1p2`.

   ```bash
   lsblk -f
   ```

2. Save a copy of the header:

   ```bash
   sudo cryptsetup luksHeaderBackup /dev/<luks-partition> \
       --header-backup-file ~/sl4-luks-header.img
   sudo chown "$USER" ~/sl4-luks-header.img
   ```

3. Move the file to a USB drive or another computer. A copy on the encrypted drive is no use when the drive won't unlock.

> [!WARNING]
> Anyone with this file and a password that was valid when you made it can unlock the drive, even if you change the password later. Keep it private.

The header contains no files. Back up your own data separately.

## 13. Set up hibernation

Hibernation saves memory to disk and powers off, then restores your open apps at the next boot. The laptop's sleep mode keeps draining the battery, so this step also sets it to hibernate after one hour asleep.

archinstall's zram swap lives in RAM and can't hold a hibernation image, so you add a swap file on disk. It sits inside the encrypted drive, so the saved memory is encrypted too. Hibernation needs Secure Boot off, as set up in step 2.

1. Check free space and the kernel command line:

   ```bash
   df -h /
   cat /etc/kernel/cmdline
   ```

   The swap file matches your RAM, which `free -h` shows. If free space is short, use half your RAM instead. The command line file has one line, including `cryptdevice=`.

2. Create a separate subvolume for the swap file, so snapshots don't include it:

   ```bash
   sudo mount -o subvolid=5 /dev/mapper/root /mnt
   sudo btrfs subvolume create /mnt/@swap
   sudo umount /mnt
   sudo mkdir /swap
   echo "UUID=$(findmnt -no UUID /) /swap btrfs subvol=/@swap,noatime 0 0" | sudo tee -a /etc/fstab
   sudo systemctl daemon-reload
   sudo mount /swap
   ```

3. Create and turn on the swap file. Replace `32g` with your RAM size:

   ```bash
   sudo btrfs filesystem mkswapfile --size 32g /swap/swapfile
   sudo swapon /swap/swapfile
   echo "/swap/swapfile none swap defaults 0 0" | sudo tee -a /etc/fstab
   swapon --show
   ```

   The output lists both `/dev/zram0` and `/swap/swapfile`. zram keeps the higher priority for everyday swapping.

4. Add the resume hook after the unlock hook:

   ```bash
   sudo sed -i 's/encrypt filesystems/encrypt resume filesystems/' /etc/mkinitcpio.conf
   grep '^HOOKS' /etc/mkinitcpio.conf
   ```

5. Add the swap file's location to the kernel command line:

   ```bash
   off=$(sudo btrfs inspect-internal map-swapfile -r /swap/swapfile)
   sudo sed -i "s|\$| resume=/dev/mapper/root resume_offset=$off|" /etc/kernel/cmdline
   cat /etc/kernel/cmdline
   ```

   The line now ends in `resume=/dev/mapper/root resume_offset=` and a number.

6. Rebuild the boot images and restart:

   ```bash
   sudo mkinitcpio -P
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   reboot
   ```

7. Open an app with nothing unsaved, then hibernate:

   ```bash
   systemctl hibernate
   ```

   The laptop powers off. Start it and unlock the drive, and the app comes back with the keyboard and touchpad working.

8. Set the time asleep before hibernating:

   ```bash
   sudo mkdir -p /etc/systemd/sleep.conf.d
   printf '[Sleep]\nHibernateDelaySec=1h\n' | sudo tee /etc/systemd/sleep.conf.d/hibernate.conf
   ```

9. Open *System Settings > Power Management*. On each tab, set *When sleeping, enter* to **Standby, then hibernate**.
10. Resync the clock after every resume:

    ```bash
    sudo tee /etc/systemd/system/timesync-after-sleep.service > /dev/null <<'EOF'
    [Unit]
    Description=Resync the clock after resuming from sleep
    After=suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target

    [Service]
    Type=oneshot
    ExecStart=/usr/bin/systemctl try-restart systemd-timesyncd.service

    [Install]
    WantedBy=suspend.target hibernate.target hybrid-sleep.target suspend-then-hibernate.target
    EOF
    sudo systemctl enable timesync-after-sleep.service
    ```

    Without it, time sync can take half an hour to notice a clock that came back wrong. See [the clock is wrong after hibernation](#the-clock-is-wrong-after-hibernation).

## 14. Set up Remote Desktop

KRDC is KDE's remote desktop app. It uses FreeRDP to connect to Windows computers over the Remote Desktop Protocol (RDP).

The Windows computer needs Windows Pro or Enterprise, because Windows Home can't accept Remote Desktop connections. On that computer, open *Settings > System > Remote Desktop* and turn on **Remote Desktop**.

1. Install KRDC and FreeRDP:

   ```bash
   sudo pacman -S krdc freerdp libkscreen
   ```

2. Open KRDC from the application launcher.
3. Select **RDP** in the protocol list, type `<windows-pc>` in the address field, and press **Enter**.
4. Sign in with `<windows-user>` and its password.
5. If KRDC asks whether to trust the computer's certificate, accept it. It asks again only if the certificate changes.

To connect from a terminal instead, use the FreeRDP client directly. It sizes the remote desktop to fit the window and shares the clipboard:

```bash
sdl-freerdp3 /v:<windows-pc> /u:<windows-user> /dynamic-resolution +clipboard
```

If Windows rejects your password and you sign in to Windows with a Microsoft account, use the account's email address as `<windows-user>`. Windows Hello sign-in without a password blocks Remote Desktop. On the Windows computer, open *Settings > Accounts > Sign-in options* and turn off the setting that allows only Windows Hello sign-in for Microsoft accounts.

### Microsoft Entra joined computers

A Windows computer joined to Microsoft Entra ID (formerly Azure AD) needs Entra sign-in, which KRDC doesn't offer. Use the FreeRDP client with its sign-in helper instead. The helper opens Vivaldi for the Microsoft sign-in and passes the result back to FreeRDP. Arch builds FreeRDP without the helper, so you download it from the FreeRDP source.

The Windows computer needs Windows 11 with update KB5018418 or later. Your Entra account also needs Remote Desktop rights on it. Run this in an administrator terminal on the Windows computer, then sign out of Windows there:

```powershell
net localgroup "Remote Desktop Users" /add "AzureAD\<windows-user>"
```

Use your full work email address, such as `user@example.com`, as `<windows-user>` in the commands below.

1. Download the helper version that matches the installed FreeRDP:

   ```bash
   v=$(pacman -Q freerdp | awk '{print $2}' | sed 's/^[0-9]*://; s/-[0-9]*$//')
   mkdir -p ~/.local/lib/freerdp
   cd ~/.local/lib/freerdp
   base="https://raw.githubusercontent.com/FreeRDP/FreeRDP/$v/client/common/xdg-aad-helper"
   curl -fsSL -o freerdp-xdg-aad-helper "$base/xdg-aad-helper.py"
   curl -fsSL -o freerdp-aad-handler "$base/freerdp_aad_handler.py"
   chmod +x freerdp-xdg-aad-helper freerdp-aad-handler
   ```

2. Connect with Entra sign-in. Use the computer's name, because Entra sign-in doesn't work with an IP address:

   ```bash
   xfreerdp3 /v:<windows-pc> /u:<windows-user> /sec:aad \
       /azure:auth-helper:$HOME/.local/lib/freerdp/freerdp-xdg-aad-helper \
       /dynamic-resolution +clipboard
   ```

3. When FreeRDP asks *Do you trust the above certificate? (Y/T/N)*, type `T` and press **Enter**. That trusts the certificate for this connection only.
4. Sign in with your work account in the Vivaldi tab that opens.
5. When Vivaldi asks to open the link with *FreeRDP AAD redirect handler*, tick **Always allow** and click **Open**. The remote session starts.
6. In the remote session, open PowerShell and copy the computer's certificate authority to the clipboard:

   ```powershell
   Get-ChildItem "Cert:\LocalMachine\AAD Token Issuer" |
       Where-Object Subject -like "*P2P-Access*" |
       ForEach-Object {
           "-----BEGIN CERTIFICATE-----"
           [Convert]::ToBase64String($_.RawData, "InsertLineBreaks")
           "-----END CERTIFICATE-----"
       } | Set-Clipboard
   ```

   Entra gives the computer a new certificate every day, so FreeRDP would ask about it again every day. A launcher has no terminal to answer in. Trusting the authority that issues those certificates, named MS-Organization-P2P-Access, ends the question.

7. On the laptop, turn the clipboard into a certificate authority FreeRDP accepts:

   ```bash
   sudo pacman -S --needed wl-clipboard
   mkdir -p ~/.config/freerdp/certs
   cd ~/.config/freerdp/certs
   work=$(mktemp -d)
   wl-paste | tr -d '\r' | awk -v d="$work" '/BEGIN CERT/ {n++} n {print > (d "/ca-" n ".pem")}'
   openssl genpkey -algorithm rsa -out "$work/sign.key"
   printf 'basicConstraints=critical,CA:TRUE\n' > "$work/ca.ext"
   for ca in "$work"/ca-*.pem; do
       openssl x509 -in "$ca" -noout -pubkey > "$work/ca.pub"
       openssl x509 -in "$ca" -signkey "$work/sign.key" -force_pubkey "$work/ca.pub" \
           -preserve_dates -clrext -extfile "$work/ca.ext" -out "entra-p2p-${ca##*-}"
   done
   openssl rehash .
   rm -r "$work"
   ```

   OpenSSL prints *Warning: Signature key and public key of cert do not match*, which is expected. Only FreeRDP reads this folder, so nothing else on the laptop trusts the authority. See [why the certificate authority is rebuilt](#why-the-certificate-authority-is-rebuilt).

8. Close the remote session and run the command from step 2 again. FreeRDP opens the Vivaldi sign-in without asking about the certificate.
9. Add a launcher to the application menu, replacing `Work PC` with any name you like:

   ```bash
   cat > ~/.local/share/applications/rdp-work-pc.desktop <<EOF
   [Desktop Entry]
   Type=Application
   Name=Work PC
   Icon=krdc
   Exec=xfreerdp3 /v:<windows-pc> /u:<windows-user> /sec:aad /azure:auth-helper:$HOME/.local/lib/freerdp/freerdp-xdg-aad-helper /dynamic-resolution +clipboard
   EOF
   ```

   Vivaldi stays signed in to Microsoft, so later connections usually only ask you to pick your account.

If the laptop can't find the computer by name, add it to `/etc/hosts` with its IP address.

<details>
<summary>Manual sign-in, instead of the helper</summary>

Leave out the `/azure:auth-helper` option and run the command in Konsole. FreeRDP prints *Browse to:* and a long link. Ctrl+click the link, sign in, and copy the whole address from the address bar of the blank page the browser ends on. Paste it into the terminal at *Paste redirect URL here* and press **Enter**.

</details>

## 15. Switch to zsh and deploy your dotfiles

dfutil installs your command-line tools and links your dotfiles, including `.zshrc`, from your dotfiles repo. Deploy them before you switch shells, so zsh starts with your configuration instead of its first-run setup menu.

1. Install zsh, and wl-clipboard so Zellij can copy to the clipboard:

   ```bash
   sudo pacman -S zsh wl-clipboard
   ```

   Without wl-clipboard, copying in Zellij falls back to `xclip`, which can't reach the clipboard in a Wayland session, so nothing is copied.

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

## 16. Install paru

paru installs and updates packages from the Arch User Repository (AUR) as well as the official repositories. Discover, in step 17, handles official and Flatpak packages but not the AUR.

1. Stop makepkg from building a separate `-debug` package next to every AUR package:

   ```bash
   mkdir -p ~/.config/pacman
   printf 'OPTIONS+=(!debug)\n' >> ~/.config/pacman/makepkg.conf
   ```

   makepkg reads this file after `/etc/makepkg.conf`, and the last `debug` entry in `OPTIONS` wins. Skip this step if your dotfiles already deploy `~/.config/pacman/makepkg.conf`.

2. Install the build tools and download paru's package files:

   ```bash
   sudo pacman -S --needed base-devel git
   mkdir -p ~/src
   cd ~/src
   git clone https://aur.archlinux.org/paru.git
   cd paru
   ```

3. Read the build script, because AUR packages are submitted by users. Press `q` to exit.

   ```bash
   less PKGBUILD
   ```

4. Build and install paru as your normal user, without `sudo`:

   ```bash
   makepkg -sir
   ```

   paru compiles from Rust source, which takes a few minutes. The `-r` option removes the Rust compiler afterward.

## 17. Install Discover and Flatpak

Discover is KDE's app store. With Flatpak, it installs desktop apps from [Flathub](https://flathub.org), each with its own libraries and a sandbox. Use Discover for desktop apps that aren't in the official repositories, and pacman or paru for everything else.

1. Install Discover and Flatpak:

   ```bash
   sudo pacman -S --needed discover flatpak
   ```

   Don't install `packagekit-qt6`. It lets Discover manage Arch packages too, which Arch doesn't recommend because it competes with pacman.

2. Check that Flathub is listed as a source:

   ```bash
   flatpak remotes
   ```

   ```text
   flathub  system
   ```

3. Log out and back in, so apps you install from Flathub appear in the application launcher.
4. Open Discover from the application launcher. Search for an app and click **Install**.

Discover checks for Flatpak updates in the background and shows them in the system tray. pacman and paru still handle system and AUR updates.

## 18. Install FireDragon

[FireDragon](https://gitlab.com/garuda-linux/firedragon/firedragon13) is Garuda Linux's privacy-focused browser, based on Firefox. This step is optional. The `firedragon-catppuccin-bin` package from the AUR is a prebuilt version with Catppuccin colors.

```bash
paru -S firedragon-catppuccin-bin
```

Read the build script when paru shows it, then confirm.

FireDragon syncs through Garuda's server by default, so existing Firefox Sync data doesn't appear in it.

## 19. Install Visual Studio Code

The `visual-studio-code-bin` package from the AUR is Microsoft's official build, with the full extension Marketplace and the Remote SSH and Dev Containers extensions. This step is optional.

Install it with paru, not from Flathub. The Flatpak sandbox hides your shell, toolchains, and SSH agent from the integrated terminal.

1. Install the package. Read the build script when paru shows it, then confirm.

   ```bash
   paru -S visual-studio-code-bin
   ```

2. Turn off telemetry before the first start:

   ```bash
   mkdir -p ~/.config/Code/User
   printf '{\n    "telemetry.telemetryLevel": "off"\n}\n' > ~/.config/Code/User/settings.json
   ```

   Skip this step if your dotfiles already deploy `~/.config/Code/User/settings.json`. The command replaces the settings file, so if you've already started Visual Studio Code, add the `telemetry.telemetryLevel` line to the existing file instead.

3. Check the installed version:

   ```bash
   code --version
   ```

4. Open Visual Studio Code from the application launcher.

The setting stops Visual Studio Code's own usage data, error reports, and crash reports. Extensions can collect their own data, and not all of them follow this setting, so check the settings of each extension you install.

Visual Studio Code runs as a native Wayland app without extra options. To pass it command-line options at every start, put them in `~/.config/code-flags.conf`.

## 20. Install Nix

[Nix](https://nixos.org/) runs and builds software from pinned definitions called flakes, without adding it to the system's packages. This step is optional. You need it to build or deploy NixOS systems from this laptop.

1. Install Nix:

   ```bash
   sudo pacman -S nix
   ```

2. Start its background service whenever something uses it:

   ```bash
   sudo systemctl enable --now nix-daemon.socket
   ```

3. Turn on the `nix` command and flakes:

   ```bash
   mkdir -p ~/.config/nix
   printf 'experimental-features = nix-command flakes\n' >> ~/.config/nix/nix.conf
   ```

   Skip this step if your dotfiles already deploy `~/.config/nix/nix.conf`.

4. Connect to the service once, which creates the store in `/nix/store`:

   ```bash
   nix store info
   ```

   The output includes `Store URL: daemon`. Until the store exists, other commands fail with `opening file "/nix/store": No such file or directory`.

5. Test it by running a small program that isn't installed:

   ```bash
   nix run nixpkgs#hello
   ```

   ```text
   Hello, world!
   ```

   The first run takes longer, because it downloads the package list.

Nix keeps everything it downloads and builds in `/nix`. To delete what nothing uses anymore, run:

```bash
nix-collect-garbage
```

The snapshots from step 8 include `/nix`, so the space is only freed once the snapshots that still hold those files are gone.

## 21. Remap the keyboard with kanata

[kanata](https://github.com/jtroo/kanata) remaps the laptop's own keyboard with layers and with keys that do one thing when tapped and another when held, the way QMK firmware does on a USB keyboard. This step is optional. It needs a dotfiles repo with a `kanata` preset, which installs kanata, its keymap, and the kanata-tray icon that starts it at login.

kanata reads the keyboard and types through a virtual one. Both take access that only root can grant, so this step sets that up before dfutil installs anything.

1. Install the library kanata-tray needs for its tray icon:

   ```bash
   sudo pacman -S libayatana-appindicator
   ```

2. Create the `uinput` group, and add yourself to it and to `input`:

   ```bash
   sudo groupadd --system uinput
   sudo usermod -aG input,uinput "$USER"
   ```

   The `input` group can read the keyboard. The `uinput` group gets the virtual keyboard in the next step.

3. Give the `uinput` group the virtual keyboard device:

   ```bash
   echo 'KERNEL=="uinput", MODE="0660", GROUP="uinput", OPTIONS+="static_node=uinput"' \
       | sudo tee /etc/udev/rules.d/99-uinput.rules
   ```

4. Load the device's driver at boot:

   ```bash
   echo uinput | sudo tee /etc/modules-load.d/uinput.conf
   ```

5. Reboot, so the rule and your new groups take effect:

   ```bash
   sudo reboot
   ```

6. Check the device and your groups:

   ```bash
   ls -l /dev/uinput
   id -nG
   ```

   The first line shows `crw-rw----` and the group `uinput`. The second includes `input` and `uinput`.

7. Select the preset and install it:

   ```bash
   dfutil preset select kanata
   dfutil apply
   ```

8. Log out and back in. The kanata-tray icon appears in the system tray.
9. Test the keymap. With the keymap from this guide's dotfiles repo, holding `Space` and pressing `H` moves the cursor left.

The keymap captures only the built-in keyboard, named `Microsoft Surface 045E:09AE`, so a USB keyboard keeps its own layout. The remap also applies inside SSH and Remote Desktop sessions, because it happens on this laptop before the keys are sent.

To stop kanata when a keymap goes wrong, hold the physical `Left Ctrl`, `Space`, and `Esc` keys together. The keyboard then works unmapped. To start kanata again, choose the keymap in the kanata-tray menu.

## 22. Install Bitwarden

The Bitwarden desktop app blocks hibernation while it's open, because it keeps its memory encryption key in a kind of memory that the kernel refuses to write to disk. This step is optional. It installs the app from Flathub and changes how the app holds that key, so hibernation works with Bitwarden open.

1. Install Bitwarden:

   ```bash
   flatpak install flathub com.bitwarden.desktop
   ```

2. Set the app to hold its key in ordinary locked memory:

   ```bash
   flatpak override --user --env=SECURE_KEY_CONTAINER_BACKEND=mlock com.bitwarden.desktop
   ```

   This gives up some protection. See [why Bitwarden uses mlock](#why-bitwarden-uses-mlock).

3. Open Bitwarden from the application launcher. If it was already running, quit it from the system tray first.
4. With Bitwarden open, check that hibernation is available:

   ```bash
   busctl call org.freedesktop.login1 /org/freedesktop/login1 \
       org.freedesktop.login1.Manager CanHibernate
   ```

   ```text
   s "yes"
   ```

## 23. Connect a MobilePixels Trio 3 Pro

The Trio 3 Pro adds two 2240x1400 panels over one USB-C cable. One panel uses the laptop's own graphics and works right away. The other runs from a USB graphics chip in the Trio, an MCT Trigger 6, which needs the community [mct-linux](https://github.com/XXCoreRangerX/mct-linux) driver. This step is optional.

1. Connect the Trio, then check for its graphics chip:

   ```bash
   lsusb -d 0711:560b
   ```

   The output is one line. If there's none, reconnect the cable.

2. Install Dynamic Kernel Module Support (DKMS), which rebuilds the driver when the kernel updates:

   ```bash
   sudo pacman -S --needed dkms
   ```

3. Download the driver and check it against the published checksum:

   ```bash
   mkdir -p ~/src/mct-linux
   cd ~/src/mct-linux
   base=https://github.com/XXCoreRangerX/mct-linux/releases/download/v0.8.1
   curl -fL -O "$base/mct-dkms-0.8.1.tar.gz" -O "$base/SHA256SUMS"
   sha256sum --ignore-missing -c SHA256SUMS
   ```

   ```text
   mct-dkms-0.8.1.tar.gz: OK
   ```

4. Build and install the driver:

   ```bash
   sudo tar -C /usr/src --no-same-owner -xzf mct-dkms-0.8.1.tar.gz
   sudo dkms install mct/0.8.1
   ```

5. Turn on support for the Trio's chip, which mct-linux 0.8.1 lists as untested:

   ```bash
   echo 'options mct untested_ids=1' | sudo tee /etc/modprobe.d/mct.conf
   ```

6. Load the driver:

   ```bash
   sudo modprobe mct
   ```

   The second panel turns on. The driver loads by itself at every boot after this.

7. List the displays and find the Trio panel whose name starts with `DP-`, such as `DP-1`:

   ```bash
   kscreen-doctor -o
   ```

8. Stop KDE from controlling that panel's brightness, which makes both panels flash on and off:

   ```bash
   kscreen-doctor output.<trio-output>.ddcCi.disallow
   ```

   KDE remembers this setting. Its brightness slider no longer changes that panel.

9. Open *Display Configuration* from the application launcher and arrange the panels.

The driver is built only for kernels that have their headers installed. The LTS fallback kernel has none in this runbook, so the USB panel stays dark there.

## What's next

### Update the system

Update the whole system every week or two. Read [Arch Linux news](https://archlinux.org/news/) for manual steps first, and keep the charger plugged in.

```bash
paru
```

paru updates the official packages first, then AUR packages such as Visual Studio Code and paru itself. It shows what changed in each AUR build script before building.

Then update Flatpak apps, or click **Update All** on Discover's *Updates* page:

```bash
flatpak update
```

After `paru` updates the freerdp package to a new version, repeat step 1 of [Microsoft Entra joined computers](#microsoft-entra-joined-computers) so the sign-in helper matches it.

## Troubleshooting

### The Surface kernel doesn't boot

Select the second **Arch Linux** entry in the GRUB menu. It boots the LTS kernel.

### An update breaks the system

Roll the system back to the snapshot taken before the update. If the system still starts on either kernel, run `sudo snapper -c root list` and note the number of the *pre* snapshot for the bad update. Then do the rollback from the installer USB drive.

1. Boot the installer as in step 3 and unlock the drive:

   ```bash
   cryptsetup open /dev/<luks-partition> root
   ```

2. Mount the top level of the btrfs file system:

   ```bash
   mount -o subvolid=5 /dev/mapper/root /mnt
   ```

3. If you don't have the snapshot number yet, list each snapshot's date and description:

   ```bash
   grep -H -e '<date>' -e '<description>' /mnt/@/.snapshots/*/info.xml
   ```

4. Move the broken system aside and restore the snapshot in its place:

   ```bash
   mv /mnt/@ /mnt/@broken
   btrfs subvolume snapshot /mnt/@broken/.snapshots/<snapshot-number>/snapshot /mnt/@
   ```

5. Move the snapshot history into the restored system:

   ```bash
   rmdir /mnt/@/.snapshots
   mv /mnt/@broken/.snapshots /mnt/@/.snapshots
   ```

6. Unmount and reboot, then unplug the USB drive:

   ```bash
   umount /mnt
   reboot
   ```

7. Log in and reinstall the kernel versions the restored system expects, from the package cache:

   ```bash
   cd /var/cache/pacman/pkg
   sudo pacman -U $(pacman -Q linux-surface linux-surface-headers linux-lts | tr ' ' '-' | sed 's/$/-x86_64.pkg.tar.zst/')
   ```

8. Reboot. When everything works, delete the broken system:

   ```bash
   sudo mount -o subvolid=5 /dev/mapper/root /mnt
   sudo btrfs subvolume delete /mnt/@broken
   sudo umount /mnt
   ```

If the bad update included a kernel, Wi-Fi and sound may not work until you reinstall the kernels. The kernel in `/boot` isn't part of the snapshot, so it's newer than its drivers in the restored system. The package cache keeps every version you've installed unless you clean it, so keep at least the two latest versions if you do.

### The keyboard doesn't work at the unlock prompt

Unlock the drive with a USB keyboard and log in. Write the driver file from step 5 again, then rebuild the boot images:

```bash
sudo mkdir -p /etc/mkinitcpio.conf.d
echo 'MODULES+=(pinctrl_tigerlake intel_lpss intel_lpss_pci surface_aggregator surface_aggregator_registry surface_aggregator_hub surface_hid_core surface_hid 8250_dw)' \
    | sudo tee /etc/mkinitcpio.conf.d/surface-keyboard.conf
sudo mkinitcpio -P
```

If the built-in keyboard still doesn't work at the next boot, check the [linux-surface disk encryption page](https://github.com/linux-surface/linux-surface/wiki/Disk-Encryption) for changes to the driver list.

### The screen freezes or flickers

The linux-surface project reports graphics instability on the Intel Surface Laptop 4. The `nomodeset` kernel option reduces it, but it slows graphics and disables brightness control. See the [linux-surface Surface Laptop 4 page](https://github.com/linux-surface/linux-surface/wiki/Surface-Laptop-4) before trying it.

### A Trio panel stays dark or flashes

If one panel stays dark after a kernel update, check that the driver is built for the running kernel:

```bash
uname -r
dkms status
```

If the output has no `installed` line for that kernel, install the matching headers and rebuild:

```bash
sudo pacman -S --needed linux-surface-headers
sudo dkms autoinstall
sudo modprobe mct
```

If both panels flash, repeat steps 7 and 8 of [Connect a MobilePixels Trio 3 Pro](#23-connect-a-mobilepixels-trio-3-pro). The panel can have a different name on another USB-C port.

### Wi-Fi drops

Unstable Wi-Fi is a known issue on this model. Update the system first, then check the [linux-surface Surface Laptop 4 page](https://github.com/linux-surface/linux-surface/wiki/Surface-Laptop-4) for current workarounds.

### The Hibernate button is missing or does nothing

Check whether an app is blocking hibernation:

```bash
cat /sys/power/disk
```

If the output is `[disabled]`, the kernel is refusing to hibernate. The usual cause is Bitwarden running without the setting from [step 22](#22-install-bitwarden). Apply the setting and restart Bitwarden, or close it before you hibernate. If that doesn't help, check that Secure Boot is still off, as set up in step 2.

### The clock is wrong after hibernation

The firmware resets the hardware clock at every power-on, and Linux uses that clock to work out how long the laptop was off. When the firmware clock isn't set to UTC, the system clock comes back hours off, and `timedatectl` still shows *System clock synchronized: yes*.

1. Correct the clock now:

   ```bash
   sudo systemctl restart systemd-timesyncd
   ```

2. Check that the resync unit from step 13 is enabled:

   ```bash
   systemctl is-enabled timesync-after-sleep.service
   ```

3. Check what the hardware clock held when the laptop last started from cold:

   ```bash
   journalctl -k -b --grep 'setting system clock'
   ```

   If the time in the message is hours away from the UTC time you started the laptop, set the firmware clock as in step 2.

### Vivaldi asks to set up or unlock the wallet

The login screen unlocks the wallet only when `kwallet-pam` is installed, the wallet is named `kdewallet`, it uses Blowfish encryption, and its password matches your login password. Changing your login password breaks the match.

1. Install the wallet packages if they're missing:

   ```bash
   sudo pacman -S --needed kwallet-pam kwalletmanager
   ```

2. Open KDE Wallet Manager and check the `kdewallet` wallet. If its password differs from your login password, change it to match.
3. If the wallet uses GPG encryption, delete it in KDE Wallet Manager, then open Vivaldi and create it again as in step 9. Deleting the wallet removes the passwords saved in it.
4. Log out and back in.

### The Remote Desktop launcher closes right away

A launcher doesn't run through a shell, so it can't expand `$HOME` or follow a `\` line break. If the helper path is wrong, FreeRDP falls back to manual sign-in and quits, because there's no terminal to paste into.

1. Open the launcher file:

   ```bash
   vim ~/.local/share/applications/rdp-work-pc.desktop
   ```

2. Check that the `Exec` command is on one line and uses the full helper path, such as `/home/<your-username>/.local/lib/freerdp/freerdp-xdg-aad-helper`. Run `echo $HOME` for the first part.
3. Remove any `Terminal=true` line.

If it still closes, click the launcher, then read its messages from the system log:

```bash
journalctl --user -b --since "2 min ago" | grep -i -A3 'freerdp\|aad'
```

If the messages include *Could not read answer from stdin*, FreeRDP tried to ask about the computer's certificate. The certificate authority is missing from `~/.config/freerdp/certs`, or the computer's certificates come from a newer one. Run the command from step 2 of [Microsoft Entra joined computers](#microsoft-entra-joined-computers) in Konsole, then repeat steps 6 to 8.

## Background

### Why the certificate authority is rebuilt

The MS-Organization-P2P-Access certificate has no marking that says it may issue certificates. FreeRDP checks certificates with OpenSSL, which refuses such an authority with *invalid CA certificate*. Step 7 of [Microsoft Entra joined computers](#microsoft-entra-joined-computers) writes a copy with the same name and the same public key, marked as a certificate authority.

FreeRDP checks the computer's daily certificate against that public key, so only certificates the real authority issued pass. The copy is signed with a throwaway key because OpenSSL doesn't check the signature on an authority you trust directly.

The authority's certificate is valid for a year. When the computer moves to the next one, the launcher closes again. See [the Remote Desktop launcher closes right away](#the-remote-desktop-launcher-closes-right-away).

### Why Bitwarden uses mlock

Bitwarden encrypts the secrets it holds in memory, and protects the key with the strongest method the system offers. On Linux that's `memfd_secret`, memory that other programs can't read. The kernel turns off hibernation while any app holds memory of this kind, because hibernating would write it to disk.

With `mlock`, the key sits in ordinary memory, so malware that can read Bitwarden's memory can get it more easily. Hibernating can also write the key to the swap file, which is inside the encrypted drive. Lock your vault before you hibernate to leave less in memory.

Bitwarden also supports `keyctl`, which keeps the key in the kernel. The Flatpak sandbox blocks it, so it isn't an option for the Flathub version.
