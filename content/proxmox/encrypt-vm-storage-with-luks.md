# Encrypted VM storage on Proxmox VE

This runbook builds a ZFS mirror for guest disks on two drives that are each encrypted with LUKS, so the guest data can't be read while the host is powered off. Use it when a Proxmox VE host has two drives you can give over to guest disks. The host's own system pool stays unencrypted.

Each drive is unlocked by a passphrase typed at boot, and no key is stored on the host. The reasons are in [Background](#background).

> [!NOTE]
> Steps 1 to 7 were run on one Proxmox VE 9 host. Step 8 hasn't been run.

## Prerequisites

- A host running Proxmox VE 9, with its system on a pool or drive of its own
- Two drives of the same size that hold nothing you need, since step 2 erases them
- A root shell on the host, since every command on this page runs as root
- Console access at every boot, at the machine or through IPMI or a network KVM
- A password manager to hold the passphrase, and a place offline for the recovery passphrase, such as paper in a safe

The host waits at the console for both passphrases before it starts SSH or the web interface, so you can't unlock it over the network.

| Placeholder | Value |
| --- | --- |
| `<disk-1>` | Name of the first drive under `/dev/disk/by-id`, from step 2 |
| `<disk-2>` | Name of the second drive under `/dev/disk/by-id`, from step 2 |
| `<uuid-1>` | LUKS UUID of the first drive, printed in step 4 |
| `<uuid-2>` | LUKS UUID of the second drive, printed in step 4 |

The commands use the names below as written. To use other names, change them in every step.

| Name | What it is |
| --- | --- |
| `vmpool` | The ZFS pool, and the Proxmox storage built on it |
| `luks-vmpool-1` | The first drive once it's unlocked, under `/dev/mapper` |
| `luks-vmpool-2` | The second drive once it's unlocked, under `/dev/mapper` |

## 1. Install the packages

```bash
apt update
apt install cryptsetup systemd-cryptsetup
```

The systemd-cryptsetup package holds the units that unlock the drives at boot. Debian 13, which Proxmox VE 9 is built on, ships it separately from systemd.

## 2. Encrypt both drives

> [!WARNING]
> Formatting erases everything on the drive. Check both names before you run `cryptsetup luksFormat`.

1. List the drives by their stable names:

   ```bash
   ls -l /dev/disk/by-id/
   ```

   Each name links to a kernel name such as `nvme0n1`. Note the name of each of the two drives, choosing the entry for the whole drive and not one that ends in a partition number. Kernel names can change order between boots, so every command here uses the stable name.

2. Format the first drive:

   ```bash
   cryptsetup luksFormat /dev/disk/by-id/<disk-1>
   ```

   Type `YES` to confirm, then enter **your passphrase** twice.

3. Format the second drive with the same passphrase, so there's one secret to keep:

   ```bash
   cryptsetup luksFormat /dev/disk/by-id/<disk-2>
   ```

4. Unlock both drives:

   ```bash
   cryptsetup open --allow-discards /dev/disk/by-id/<disk-1> luks-vmpool-1
   cryptsetup open --allow-discards /dev/disk/by-id/<disk-2> luks-vmpool-2
   ```

   The unlocked drives appear as `/dev/mapper/luks-vmpool-1` and `/dev/mapper/luks-vmpool-2`.

The `--allow-discards` option lets TRIM requests reach a solid-state drive. Without it the encryption layer drops them, whatever ZFS is set to do. The cost is that someone reading the raw drive can see which blocks are in use.

## 3. Create the pool

1. Create the mirror on the two unlocked drives and set its options:

   ```bash
   zpool create -o ashift=12 -O compression=lz4 vmpool mirror \
     /dev/mapper/luks-vmpool-1 /dev/mapper/luks-vmpool-2
   zpool set autotrim=on vmpool
   zfs set atime=off vmpool
   ```

2. Check the pool:

   ```bash
   zpool status vmpool
   ```

   The output shows a mirror with both members `ONLINE`.

The pool has no ZFS encryption properties, because the encryption sits below ZFS.

## 4. Unlock the drives at boot

1. Print the LUKS UUID of each drive:

   ```bash
   cryptsetup luksUUID /dev/disk/by-id/<disk-1>
   cryptsetup luksUUID /dev/disk/by-id/<disk-2>
   ```

2. Add these two lines to `/etc/crypttab`:

   ```text
   luks-vmpool-1 UUID=<uuid-1> none luks,discard
   luks-vmpool-2 UUID=<uuid-2> none luks,discard
   ```

   The `none` field makes the host ask for a passphrase. The `discard` option does at boot what `--allow-discards` did in step 2.

## 5. Import the pool at boot

1. Create `/usr/local/sbin/zpool-import-vmpool.sh` with this content:

   ```sh
   #!/bin/sh
   set -e
   DEVICES="/dev/mapper/luks-vmpool-1 /dev/mapper/luks-vmpool-2"

   zpool list vmpool >/dev/null 2>&1 || zpool import -d /dev/mapper vmpool

   for dev in $DEVICES; do
       zpool online vmpool "$dev" 2>/dev/null || true
   done
   ```

   The script imports the pool if nothing else has, then brings both members online in case the pool was imported with only one.

2. Make the script executable:

   ```bash
   chmod +x /usr/local/sbin/zpool-import-vmpool.sh
   ```

3. Create `/etc/systemd/system/zpool-import-vmpool.service` with this content:

   ```ini
   [Unit]
   Description=Import vmpool after LUKS devices are unlocked
   After=systemd-cryptsetup@luks\x2dvmpool\x2d1.service systemd-cryptsetup@luks\x2dvmpool\x2d2.service
   Before=pve-guests.service
   Requires=systemd-cryptsetup@luks\x2dvmpool\x2d1.service systemd-cryptsetup@luks\x2dvmpool\x2d2.service

   [Service]
   Type=oneshot
   ExecStart=/usr/local/sbin/zpool-import-vmpool.sh
   RemainAfterExit=yes

   [Install]
   WantedBy=multi-user.target
   ```

   The unit waits for both drives to be unlocked and finishes before Proxmox starts any guests. systemd writes a hyphen inside a unit name as `\x2d`, which is why the two unlock units are spelled that way.

4. Reload systemd and check that it generated an unlock unit for each line in `/etc/crypttab`:

   ```bash
   systemctl daemon-reload
   systemctl list-units --all 'systemd-cryptsetup@*'
   ```

   The list holds the two unit names used in the file from step 3. If you changed the names, `systemd-escape --template=systemd-cryptsetup@.service luks-vmpool-1` shows how to print the spelling for one.

5. Enable and start the import unit:

   ```bash
   systemctl enable --now zpool-import-vmpool.service
   ```

6. Check that it ran:

   ```bash
   systemctl status zpool-import-vmpool.service
   ```

   The output includes `active (exited)`.

## 6. Add the pool to Proxmox

1. Register the pool as storage for guest disks and container volumes:

   ```bash
   pvesm add zfspool vmpool -pool vmpool -content images,rootdir -sparse 1
   ```

2. Check the storage:

   ```bash
   pvesm status
   ```

   The line for `vmpool` reads `active` and shows the capacity of one drive.

## 7. Reboot and check

1. Shut down or migrate any running guests, then reboot the host:

   ```bash
   reboot
   ```

2. At the console, enter **your passphrase** once for each drive.

3. Log in and check the pool and the storage:

   ```bash
   zpool status vmpool
   pvesm status
   ```

   The pool shows both members `ONLINE` and the storage reads `active`, with no manual unlock or import.

## 8. Add a recovery passphrase

Each drive has its own LUKS header, so every command in this step runs once per drive.

1. Add a second passphrase to each drive:

   ```bash
   cryptsetup luksAddKey /dev/disk/by-id/<disk-1>
   cryptsetup luksAddKey /dev/disk/by-id/<disk-2>
   ```

   Each command asks for the existing passphrase, then for **the recovery passphrase** twice.

2. Check that the recovery passphrase opens each drive on its own:

   ```bash
   cryptsetup open --test-passphrase /dev/disk/by-id/<disk-1>
   cryptsetup open --test-passphrase /dev/disk/by-id/<disk-2>
   ```

   Enter the recovery passphrase at each prompt. A command that prints nothing accepted it.

3. Store the recovery passphrase offline, away from the password manager that holds the first one.

Either passphrase unlocks a drive. Removing one with `cryptsetup luksRemoveKey` leaves the other working.

## What's next

- Create new guests on `vmpool`. Choose it as the storage when you create a guest by hand, and set it as the target storage in whatever provisions guests for you.
- Add a hardware key. `systemd-cryptenroll` enrolls a FIDO2 key in a slot of its own on each drive. The key has to be plugged into the host when the drives unlock, so decide where it lives before you enroll it. [YubiKey setup on Arch Linux](../linux/arch/set-up-yubikeys.md) enrolls keys in a LUKS header the same way.

## Troubleshooting

### No passphrase prompt at boot

Run `systemctl list-units --all 'systemd-cryptsetup@*'`. If the units are missing or marked `not-found`, the systemd-cryptsetup package isn't installed. Install it as in step 1 and reboot.

### The import unit fails to start

A status of `203/EXEC` in `systemctl status zpool-import-vmpool.service` means systemd couldn't run the script. Check that the script is executable and that its first line starts with `#!/bin/sh`, with no space before it:

```bash
head -1 /usr/local/sbin/zpool-import-vmpool.sh | cat -A
```

The output must be exactly `#!/bin/sh$`.

### The pool is degraded with both drives unlocked

Run the import unit again, which brings both members online:

```bash
systemctl restart zpool-import-vmpool.service
```

ZFS then copies the missing writes to the member that was offline, and `zpool status vmpool` shows the progress.

## Background

### LUKS under ZFS

ZFS has its own encryption, and this design doesn't use it. A LUKS header holds several key slots that work and can be revoked independently, so a passphrase, a recovery passphrase, and later a hardware key can each unlock the same drive without re-encrypting it. ZFS never sees the encryption layer, so replication and migration work as they do on any pool.

### Passphrases typed at boot

No key file sits on the host and no key is sealed in its TPM. Either one would let someone who takes the whole server read the guest disks, where a typed passphrase protects against that as well as against a drive pulled on its own.

The same reasoning gives one prompt per drive. Unlocking the second drive automatically would need its key stored on the host, which hands a full copy of the mirror to whoever holds the server. The prompts stay separate even when both drives share a passphrase.

A drive listed in `/etc/crypttab` without the `nofail` option is a hard dependency of the boot, so the host waits at the prompt and starts SSH only after both drives are unlocked.

### The import unit

Proxmox imports a registered ZFS pool by itself when it finds the pool missing, and a mirror imports with only one member present. Unlocking the drives one at a time on a running host can therefore leave the pool imported and degraded. A script that only skipped an imported pool would leave it that way, so the script brings both members online on every run.

### What stays unencrypted

Only the guest disks on `vmpool` are encrypted. The host's system pool, including the Proxmox configuration and anything else stored on the host, stays readable. Encrypting it means unlocking a drive before the system starts, which is a separate job.
