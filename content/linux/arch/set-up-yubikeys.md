# YubiKey setup on Arch Linux

This runbook sets up two YubiKey 5 keys as a matched pair on an Arch Linux laptop: Bitwarden login, SSH keys, SSH certificates, disk unlock at boot, and desktop login. Use it when you first set up the pair, and again when you replace a lost key.

FIDO2 credentials can't be copied from one key to another. Every step enrolls each key separately, so the two keys end up interchangeable without ever holding the same secret.

## Prerequisites

- Two YubiKey 5 keys on firmware 5.2.3 or later
- An Arch Linux install with the root partition on LUKS, unlocked by a passphrase through mkinitcpio's `encrypt` hook
- Unified kernel images in `/boot/EFI/Linux`, one per installed kernel
- KDE Plasma with the SDDM login screen
- Your Bitwarden master password
- A USB keyboard, as a fallback for unlocking the drive
- The Arch installer USB drive, in case a boot or login change locks you out
- A place away from the laptop to store recovery codes, such as paper in a safe

[Arch Linux on a Surface Laptop 4](install-arch-on-a-surface-laptop-4.md) builds a system with the LUKS setup, kernel images, and login screen listed here.

| Placeholder | Value |
| --- | --- |
| `<key-label>` | Short name for the key that's plugged in, such as `yk-a` or `yk-b`. Write it on the key |
| `<luks-partition>` | Name of the encrypted partition, from `lsblk -f`. It's usually `nvme0n1p2` |
| `<principal>` | User name the certificate may log in as on your servers |
| `<server>` | Host name of a server you log in to over SSH |
| `<boot-image>` | File name, without `.efi`, of the boot image for the kernel you start every day, from `ls /boot/EFI/Linux`. On a Surface Laptop 4 with the linux-surface kernel it's `arch-linux-surface` |
| `<slot-number>` | Number of a lost key's slot in the LUKS header, from the list in step 5 |

## 1. Prepare both keys

Do this step once per key, with only that key plugged in.

1. Install the tools:

   ```bash
   sudo pacman -S --needed yubikey-manager libfido2 pam-u2f
   ```

2. Check the firmware version:

   ```bash
   ykman info
   ```

   The output includes a line such as `Firmware version: 5.7.4`.

3. If the key has no FIDO2 PIN yet, set one. Use a different PIN from your LUKS passphrase, and the same PIN on both keys if you want one thing to remember.

   ```bash
   ykman fido access change-pin
   ```

4. List the passkeys already stored on the key, so you know which sites need the other key registered too:

   ```bash
   ykman fido credentials list
   ```

Eight wrong PIN attempts in a row block the FIDO2 function until you reset it, and a reset erases every credential on that key.

## 2. Protect Bitwarden

Register both keys in each part of this step before you move on. Keep the web app tab open until you've tested a login in a private window.

The steps are the same on a self-hosted Vaultwarden server, which serves the same web app. Logging in with a passkey needs Vaultwarden 1.38.0 or later.

### Two-step login

1. Log in to the Bitwarden web app and open *Settings > Security > Two-step login*.
2. Find *Passkey* and click **Manage**.
3. Enter **your master password** and click **Continue**.
4. Type `<key-label>` in *Name*.
5. Plug in the key, click **Read Key**, and touch the key. A green check appears next to the key. If an error appears instead, see [The browser can't read the security key](#the-browser-cant-read-the-security-key).
6. Click **Save**.
7. Repeat steps 2 to 6 with the second key.
8. Get **your recovery code** from the *Two-step login* screen and store it away from the laptop.

A free Bitwarden account holds five keys and a Premium account holds ten.

### Log in with a passkey

This part lets a key log in and decrypt the vault without the master password. It works in the web app and in the browser extension on Chromium-based browsers. On Linux, pop the extension out into its own window before you use the passkey.

1. Open *Settings > Security* and select *Master password*.
2. Under *Log in with passkey*, click **Turn on**. For the second key the button reads *New passkey*.
3. Enter **your master password** and click **Continue**.
4. Follow the browser prompts: enter the key's PIN and touch the key.
5. Type `<key-label>` in *Name*.
6. Leave *Use for vault encryption* checked.
7. Click **Turn on**.
8. Repeat steps 2 to 7 with the second key.
9. Open a private window, click **Log in with passkey** on the login screen, and check that each key opens the vault.

Each login passkey uses one of the key's 100 passkey slots. Your master password still works and is the only way in if both keys are lost, so keep it strong and written down with the recovery code.

## 3. Create SSH keys

Each YubiKey gets its own SSH key. The private half never leaves the YubiKey; the file on disk is only a handle that's useless without it.

1. Plug in one key and generate its SSH key:

   ```bash
   ssh-keygen -t ed25519-sk -O resident -O verify-required \
       -O application=ssh:<key-label> -C "<key-label>" \
       -f ~/.ssh/id_ed25519_sk_<key-label>
   ```

   Enter the key's PIN and touch it when asked. Leave the file passphrase empty, because the PIN already protects the key.

2. Swap keys and run the command again with the second key's label.

3. Add both keys to your SSH client configuration:

   ```bash
   cat >> ~/.ssh/config <<'EOF'

   Host *
       IdentityFile ~/.ssh/id_ed25519_sk_yk-a
       IdentityFile ~/.ssh/id_ed25519_sk_yk-b
   EOF
   ```

   Change the two file names if your labels differ.

4. If you aren't setting up certificates in step 4, append both `.pub` files to `~/.ssh/authorized_keys` on each server.

5. Log in to a server with each key in turn:

   ```bash
   ssh <server>
   ```

   SSH asks for the PIN, then waits for a touch.

On another computer, plug in a key and run `ssh-keygen -K` in `~/.ssh` to write the handle files back from the key.

## 4. Set up SSH certificates

Skip this step if you only log in to a few servers. A certificate authority (CA) saves work once you have many: servers trust the CA instead of individual keys, so a replacement YubiKey works everywhere as soon as you sign it.

Each YubiKey holds its own CA key, and servers trust both. See [Background](#background) for why.

1. Plug in one key and create its CA key:

   ```bash
   ssh-keygen -t ed25519-sk -O resident -O verify-required \
       -O application=ssh:ca-<key-label> -C "ca-<key-label>" \
       -f ~/.ssh/ca_<key-label>
   ```

2. With the same key still plugged in, sign both SSH keys from step 3:

   ```bash
   ssh-keygen -s ~/.ssh/ca_<key-label> -I "$USER-yk-a" -n <principal> \
       -V +52w -O verify-required ~/.ssh/id_ed25519_sk_yk-a.pub
   ssh-keygen -s ~/.ssh/ca_<key-label> -I "$USER-yk-b" -n <principal> \
       -V +52w -O verify-required ~/.ssh/id_ed25519_sk_yk-b.pub
   ```

   Each command writes a file ending in `-cert.pub` next to the key. SSH offers it automatically.

3. Swap keys and repeat step 1 with the second key's label. You don't need to sign again; the second CA exists so that either key can sign a replacement.

4. Copy both CA public keys to each server:

   ```bash
   scp ~/.ssh/ca_yk-a.pub ~/.ssh/ca_yk-b.pub <server>:
   ```

5. On each server, trust the CA keys and reload the SSH service:

   ```bash
   cat ~/ca_yk-a.pub ~/ca_yk-b.pub | sudo tee /etc/ssh/user_ca.pub
   echo 'TrustedUserCAKeys /etc/ssh/user_ca.pub' | \
       sudo tee /etc/ssh/sshd_config.d/50-user-ca.conf
   sudo sshd -t && sudo systemctl reload sshd
   ```

   The service is named `ssh` on Debian and Ubuntu.

6. From the laptop, check that the server accepts the certificate:

   ```bash
   ssh -v <server> true 2>&1 | grep -i 'cert'
   ```

   The output includes a line with `ED25519-SK-CERT` and `Server accepts key`.

7. Once every server accepts certificates, remove your individual keys from `~/.ssh/authorized_keys` on each one.

The certificates expire after 52 weeks. Sign again with step 2 before then.

## 5. Unlock the drive with a key

After this step the unlock prompt at boot asks for the YubiKey's PIN and a touch. Your LUKS passphrase keeps working as a fallback.

This step changes how the laptop boots. Do it with both YubiKeys and the Arch installer USB drive at hand.

1. Check that the partition uses LUKS2:

   ```bash
   sudo cryptsetup luksDump /dev/<luks-partition> | grep '^Version'
   ```

   The output is `Version: 2`. Stop here if it shows `1`, because LUKS1 can't hold FIDO2 keys.

2. Add a recovery key and store it with your Bitwarden recovery code:

   ```bash
   sudo systemd-cryptenroll --recovery-key /dev/<luks-partition>
   ```

3. Plug in one YubiKey and enroll it:

   ```bash
   sudo systemd-cryptenroll --fido2-device=auto \
       --fido2-with-client-pin=yes --fido2-with-user-presence=yes \
       /dev/<luks-partition>
   ```

   Enter your LUKS passphrase, then the key's PIN, then touch the key when it blinks.

4. Swap keys and run the same command for the second YubiKey.

5. Check that the header lists a recovery key and two FIDO2 keys alongside your passphrase:

   ```bash
   sudo systemd-cryptenroll /dev/<luks-partition>
   ```

   ```text
   SLOT TYPE
      0 password
      1 recovery
      2 fido2
      3 fido2
   ```

6. Keep a copy of your working boot image as a way back:

   ```bash
   df -h /boot
   sudo ls /boot/EFI/Linux
   sudo cp /boot/EFI/Linux/<boot-image>.efi \
       /boot/EFI/Linux/<boot-image>-passphrase.efi
   ```

   A Surface Laptop 4 lists `arch-linux-surface.efi` and `arch-linux-lts.efi`. Copy the first one, so the command reads `sudo cp /boot/EFI/Linux/arch-linux-surface.efi /boot/EFI/Linux/arch-linux-surface-passphrase.efi`.

   The copy needs about as much free space as the original file.

7. Restart and boot the copy. Every entry in the GRUB menu is named *Arch Linux*, so highlight one and press `e` to see its file name on the `chainloader` line. Press **Esc** to go back, and **Enter** to boot the entry that ends in `-passphrase.efi`.

   After you log in, check which image booted:

   ```bash
   bootctl status 2>/dev/null | grep 'Stub: '
   ```

   ```text
   Stub: └─/EFI/Linux/<boot-image>-passphrase.efi
   ```

   If the menu doesn't list the copy or it doesn't boot, stop and fix that before you continue.

8. Tell the boot process which volume to unlock and how:

   ```bash
   echo "root UUID=$(sudo cryptsetup luksUUID /dev/<luks-partition>) none fido2-device=auto,x-initrd.attach" | \
       sudo tee -a /etc/crypttab
   ```

   The first word, `root`, is the name the unlocked volume gets. It has to match `root=/dev/mapper/root` in `/etc/kernel/cmdline`, so change it here if yours differs.

9. Switch the early boot environment to the systemd hooks, which are the ones that can talk to a FIDO2 key:

   ```bash
   sudo sed -i \
       -e '/^HOOKS=/s/ udev / systemd /' \
       -e '/^HOOKS=/s/ keymap consolefont / sd-vconsole /' \
       -e '/^HOOKS=/s/ encrypt / sd-encrypt /' \
       -e '/^HOOKS=/s/ resume / /' \
       /etc/mkinitcpio.conf
   grep '^HOOKS' /etc/mkinitcpio.conf
   ```

   ```text
   HOOKS=(base systemd autodetect microcode modconf kms keyboard sd-vconsole block sd-encrypt filesystems fsck)
   ```

10. Remove the `cryptdevice=` option, which the systemd hooks don't read:

    ```bash
    sudo sed -i -E 's/cryptdevice=[^ ]+ //' /etc/kernel/cmdline
    cat /etc/kernel/cmdline
    ```

    The line still contains `root=/dev/mapper/root`, `resume=`, and `resume_offset=`.

11. Rebuild the boot images:

    ```bash
    sudo mkinitcpio -P
    ```

    This rebuilds the image for every installed kernel, so you don't edit any `.efi` file yourself. On a Surface Laptop 4 it rewrites both `arch-linux-surface.efi` and `arch-linux-lts.efi`, and leaves the copy from step 6 alone.

12. Restart with a YubiKey plugged in and boot the entry for `<boot-image>.efi`, not the copy. On a Surface Laptop 4 it's the one highlighted when the menu opens. The prompt asks for the key's PIN, then the key blinks until you touch it.

    If the prompt asks for your passphrase straight away, you may have booted the copy. Check with the `bootctl` command from step 7.

13. Restart with no key plugged in. After about 30 seconds the prompt falls back to asking for your passphrase.

14. Hibernate and resume once to check that the swap file still works:

    ```bash
    systemctl hibernate
    ```

15. Delete the copy from step 6 once both restarts and the resume work:

    ```bash
    sudo rm /boot/EFI/Linux/<boot-image>-passphrase.efi
    ```

16. Back up the LUKS header again, because any earlier copy doesn't contain the new keys. Move the file off the laptop afterward.

    ```bash
    sudo cryptsetup luksHeaderBackup /dev/<luks-partition> \
        --header-backup-file ~/luks-header.img
    sudo chown "$USER" ~/luks-header.img
    ```

### Remove the passphrase (optional)

After this part only a YubiKey or the recovery key unlocks the drive. It protects you if someone guesses your passphrase or sees you type it. If your passphrase is long and unique, the gain is small and you can skip this.

> [!WARNING]
> If you lose both YubiKeys and the recovery key, the data on the drive is gone. Store the recovery key on paper, away from the laptop.

1. Check that the header lists one `password`, one `recovery`, and two `fido2` slots. Stop if any are missing.

   ```bash
   sudo systemd-cryptenroll /dev/<luks-partition>
   ```

2. Unplug both YubiKeys and test the recovery key by typing it from your written copy:

   ```bash
   sudo cryptsetup open --test-passphrase /dev/<luks-partition>
   ```

   The command prints nothing when the key is correct.

3. Restart once with each YubiKey and check that both unlock the drive.

4. Restart with no key plugged in, wait for the passphrase prompt, and type the recovery key.

5. Remove the passphrase:

   ```bash
   sudo systemd-cryptenroll --wipe-slot=password /dev/<luks-partition>
   ```

6. Run the command from step 1 again and check that the `password` slot is gone.

7. Back up the LUKS header again with the commands from step 16 above, then delete every older header backup. The removed passphrase still unlocks the drive through an older header.

From then on, type the recovery key wherever this runbook asks for your LUKS passphrase.

Keep the recovery key even though it's a way in without a YubiKey. It's random and too long to guess, and it's the only way in if both keys are lost.

## 6. Require a key at login

This step makes sudo, the login screen, and the lock screen ask for a YubiKey touch as well as your password.

Check that the `pam-u2f` package from step 1 is installed:

```bash
pacman -Q pam-u2f
```

The output is the package name and version. If it says the package wasn't found, install it before you continue, because a login file that points to a missing module locks you out:

```bash
sudo pacman -S --needed pam-u2f
```

> [!WARNING]
> A mistake in a PAM file can lock you out of sudo and the desktop. Keep a root shell open in a second terminal with `sudo -s` until step 5 passes.

1. Register the first key in a file only root can change:

   ```bash
   pamu2fcfg -u "$USER" | sudo tee /etc/u2f_mappings
   ```

   Touch the key when it blinks.

2. Swap keys and append the second one to the same line:

   ```bash
   pamu2fcfg -n | sudo tee -a /etc/u2f_mappings
   ```

3. Check that the file has one line that starts with your user name and holds two entries separated by colons:

   ```bash
   sudo awk -F: '{print $1, NF-1}' /etc/u2f_mappings
   ```

   The output is your user name followed by `2`.

4. Add the key check to sudo, directly under the `#%PAM-1.0` line:

   ```bash
   sudo sed -i '1a auth       required     pam_u2f.so authfile=/etc/u2f_mappings cue' \
       /etc/pam.d/sudo
   ```

5. Open a new terminal and test it. Don't close the root shell yet.

   ```bash
   sudo -k
   sudo true
   ```

   The terminal prints *Please touch the FIDO authenticator.*, waits for the touch, then asks for your password.

6. Add the same line to the login screen:

   ```bash
   sudo sed -i '1a auth       required     pam_u2f.so authfile=/etc/u2f_mappings cue' \
       /etc/pam.d/sddm
   ```

7. Add it to the lock screen, this time below the password line. Plasma's own file lives under `/usr/lib`, so copy it to `/etc` first:

   ```bash
   sudo cp /usr/lib/pam.d/kde /etc/pam.d/kde
   sudo sed -i '/^auth/a auth       required     pam_u2f.so authfile=/etc/u2f_mappings cue' \
       /etc/pam.d/kde
   ```

   The order matters here. With the key check first, the lock screen can [discard your touch](#the-lock-screen-ignores-the-touch).

8. Lock the screen with `Meta+L` and unlock it, then log out and back in. On both screens, type your password, press `Enter`, and touch the key when it blinks.

To let a touch replace the password for sudo, change `required` to `sufficient` in `/etc/pam.d/sudo`. That's convenient, but it means anyone holding the key at an unlocked session can become root.

> [!WARNING]
> Keep `required` in `/etc/pam.d/kde`. The key check comes after the password there, so `sufficient` lets the password unlock the screen without the key.

## What's next

- Store the second key away from the laptop, and test it every few months.
- Register both keys on every other account that supports security keys.
- For encrypted removable storage, format a flash drive with LUKS2 and enroll both keys with the commands from step 5.
- Renew the SSH certificates before their 52 weeks run out.

### Replace a lost key

1. Remove the lost key from Bitwarden under *Two-step login* and under *Log in with passkey*, then register the new key with step 2.
2. Create the new key's SSH key and CA key with steps 3 and 4, sign the new SSH key with the surviving CA, and replace the lost CA's line in `/etc/ssh/user_ca.pub` on each server.
3. Remove the lost key's slot from the drive, then enroll the new key with step 5. The slot number comes from the list in step 5.

   ```bash
   sudo systemd-cryptenroll --wipe-slot=<slot-number> /dev/<luks-partition>
   ```

4. Rebuild `/etc/u2f_mappings` with step 6.

## Troubleshooting

### The browser can't read the security key

The key blinks, you touch it, and the page shows *There was a problem reading the security key. Try again.* The browser console shows `NotAllowedError`.

Register the key in Firefox instead:

```bash
sudo pacman -S --needed firefox
```

A key registered in Firefox logs in from any browser afterward.

This happens in Vivaldi with Vaultwarden 1.38.0 and a YubiKey on firmware 5.8. The server lists the ES384 signing algorithm first, the key creates an ES384 credential, and the browser discards the key's reply. To confirm that's the cause, open `vivaldi://device-log`, set the level to *Debug*, and try again. The log shows `rejected CBOR structure` right after the key answers.

Registering in Firefox works for both two-step login and logging in with a passkey.

### The unlock prompt never asks for the PIN

Wait 30 seconds for the passphrase prompt and unlock with your passphrase. Then check that `/etc/crypttab` has the line from step 5 and that `sudo lsinitcpio /boot/EFI/Linux/<boot-image>.efi | grep fido2` prints library paths.

### The laptop doesn't boot after step 5

Boot the copy from step 5, which still uses the earlier boot image and your passphrase. Every entry in the GRUB menu is named *Arch Linux*, so press `e` on each one to find the file name that ends in `-passphrase.efi`, and **Esc** to go back.

Put the earlier `HOOKS` line and the `cryptdevice=` option back, then run `sudo mkinitcpio -P`.

### sudo or the login screen rejects the key

Use the root shell you kept open to remove the `pam_u2f.so` line from the file under `/etc/pam.d`. With no root shell, boot the Arch installer, unlock and mount the drive, and remove the line from the file under `/mnt/etc/pam.d`:

```bash
cryptsetup open /dev/<luks-partition> root
mount -o subvol=@ /dev/mapper/root /mnt
```

Leave out `-o subvol=@` if the root file system isn't on a btrfs subvolume named `@`.

A changed host name also causes this, because the registration in `/etc/u2f_mappings` is tied to the host name. Redo step 6 after renaming the laptop.

### The lock screen ignores the touch

The key blinks and you touch it, but the correct password doesn't unlock the screen and the key starts blinking again. This happens when the `pam_u2f.so` line is above the password line in `/etc/pam.d/kde`. Plasma restarts authentication when the lock screen's controls hide and reappear, which discards a touch it already accepted.

Repeat the lock screen step in [step 6](#6-require-a-key-at-login) to put the lines in the right order.

If you're locked out, unlock the desktop from a console, which doesn't ask for the key at login:

1. Press `Ctrl+Alt+F3` and log in with your user name and password.
2. Run `loginctl unlock-sessions`.
3. Press `Ctrl+Alt+F1` to return to the desktop. If it isn't there, try `Ctrl+Alt+F2`.

### SSH fails with "agent refused operation"

The SSH agent can't ask for the PIN without a graphical prompt. Install `ksshaskpass` and set `SSH_ASKPASS=/usr/bin/ksshaskpass`, or run SSH without the agent by adding `IdentityAgent none` for that host.

## Background

### Why each YubiKey holds its own CA

A CA key kept in a file has to be stored, encrypted, and backed up. A CA key on a YubiKey has no file worth stealing, but it can't be copied to the second YubiKey. Two CAs with both trusted on every server gives the same result as one shared CA: either key can sign, and losing one key leaves a working CA to sign its replacement.

### Why SSH keys aren't post-quantum

OpenSSH 10.6 has a hybrid post-quantum key type, `ssh-mldsa44-ed25519`, but only for keys stored in files. No security key holds one yet. The session encryption is already post-quantum by default, which is the part that protects recorded traffic from later decryption. Replace the `ed25519-sk` keys when hardware-backed post-quantum keys exist.

### Why the PIN stands in for a password at boot

The drive unlocks with something you have and something you know: the YubiKey and its PIN. The PIN is checked by the key itself, which blocks after eight wrong attempts, so it can't be guessed offline the way a passphrase can. Combining the full LUKS passphrase with the key needs the YubiKey's older challenge-response mode and a third-party boot hook, which this runbook avoids.
