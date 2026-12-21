# Move a 1TB disk from balthazar to casper's RAID 5

One-time procedure, top to bottom:

1. Take the four unused WD Blue 1TB disks out of balthazar.
2. Move balthazar's boot SSD to a new SSD with a `dd` copy made on the laptop.
3. Replace casper `sda` (WD Black 1TB, serial `WD-WCAW33653945`, early read-error counts) in casper's RAID 5 with one of the 1TB disks.

The SSD copy keeps balthazar's whole state: etcd member, k3s node password, Longhorn disk and replicas, CNPG instance, SSH host keys and Tailscale identity. For the cluster, balthazar's part is an ordinary power-off and boot. Nothing is reinstalled, rejoined or evicted.

Degraded service is accepted during the procedure: Longhorn volumes run with fewer replicas, pods whose volumes live on the node that is down stay Pending, and NFS clients hang while casper is off. What is protected is etcd quorum and the data on casper's RAID 5.

| Phase | Node | Downtime |
|---|---|---|
| [0. Preparation](#0-preparation) | all | none |
| [1. Power off balthazar](#1-power-off-balthazar) | balthazar | starts |
| [2. Copy the SSD and power on balthazar](#2-copy-the-ssd-and-power-on-balthazar) | balthazar, laptop | ends (about 1 hour, mostly the copy) |
| [3. Power off casper](#3-power-off-casper) | casper | starts: NFS, casper's Longhorn replicas |
| [4. Substitute the disk](#4-substitute-the-disk) | casper | |
| [5. Power on casper](#5-power-on-casper) | casper | ends; RAID 5 rebuild runs about 2 to 3 hours without redundancy |
| [6. Cleanup](#6-cleanup) | all | none |

**Conventions:**
- `kubectl` commands run on the laptop.
- Commands marked **on <node>** run as root on that node (`ssh <user>@<ip>`, then `sudo -i`). Node users and IPs are in `ansible/inventory.ini`.
- Commands marked **on the laptop (root)** run with `sudo -i` on the laptop.

**Disks involved**

| Node | Device (at the time of writing) | Model | Serial | Role |
|---|---|---|---|---|
| balthazar | sda | Crucial_CT275MX300SSD1 (256GB) | `174119352D12` | Boot SSD, source of the copy. Kept untouched as fallback. |
| balthazar | sdb | WD10EZEX-21WN4A0 | `WCC6Y5HK6HRA` | Replacement disk for casper (fewest power-on hours) |
| balthazar | sdc | WD10EZEX-21WN4A0 | `WCC6Y0LJAHLU` | Cold spare |
| balthazar | sdd | WD10EZEX-21WN4A0 | `WCC6Y3TEJKL2` | Cold spare |
| balthazar | sde | WD10EZEX-21WN4A0 | `WCC6Y5DFKATE` | Cold spare |
| casper | sda | WD1002FAEX-00Y9A0 | `WD-WCAW33653945` | Disk to replace |
| casper | sdf | WD1003FZEX-00MK2A0 | `WD-WCC3F4AADLEZ` | RAID 5 member with 4 UDMA CRC errors: reseat or replace its SATA cable in phase 4 |

**Identify disks by serial, not by device name.** Device names change across reboots and disk swaps. On the nodes, use `ls -l /dev/disk/by-id/ | grep <serial>` rather than `sdX` alone.

**No disk change while powered on.** Neither node has SATA hot-plug enabled (AHCI `HPCP=0` on every port), and casper has no free SATA port. Every disk change is done powered off.

**Requirements:**
- **New SSD:** must meet two conditions, both recorded in 1.1:
  - At least as large as the old one, in bytes: 275,064,201,216 at the time of writing. The old SSD is a 275GB model, so a typical "256GB" SSD is too small. The root filesystem is XFS, which cannot shrink, so a smaller SSD cannot take the copy.
  - The same logical sector size (512).

  Chosen at the time of writing: HPE-branded Micron 5100 MAX 480GB (480,103,981,056 bytes). It has power-loss protection, which matters on a node that has recorded 153 unexpected power losses, and high write endurance for etcd and Longhorn.
- **USB to SATA adapter** for the laptop.
- **Free space on the laptop** for the compressed image: up to 256GB, usually much less.

---

## 0. Preparation

**Block Kured.** Kured reboots nodes that have `/var/run/reboot-required` between 01:00 and 05:00. While balthazar is off, etcd runs on two of its three members (magi, caelium) and needs both. An automatic reboot of either would take the API down. The manual lock blocks every Kured reboot until it is removed in phase 6:

```bash
kubectl -n kube-system annotate ds kured weave.works/kured-node-lock='{"nodeID":"manual"}'
```

**Take an etcd snapshot.** **On magi:**

```bash
k3s etcd-snapshot save --name pre-disk-swap
ls -lh /var/lib/rancher/k3s/server/db/snapshots/
```

**Record the starting state**, to compare against at the end:

```bash
kubectl get nodes
kubectl get volumes.longhorn.io -n longhorn-system
kubectl cnpg status homelab-db -n database
```

**Avoid the Borg backup window for phases 3 to 5.** The backup on magi reads casper's `/mnt/vault` at 02:00 every second day.

---

## 1. Power off balthazar

### 1.1 Confirm the 1TB disks are unused and record the SSD layout

**On balthazar:**

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS,SERIAL
findmnt -T /var/lib/longhorn
cat /proc/mdstat
grep -v '^#' /etc/fstab
blockdev --getsize64 /dev/sda      # old SSD size in bytes: the new SSD must be at least this
blockdev --getss /dev/sda          # logical sector size (512 at the time of writing): the new SSD must match
findmnt /                          # /dev/mapper/... means LVM, /dev/sdaN means a plain partition
```

Continue only if all of the following hold:

- `sdb` to `sde` have no mount points.
- `/var/lib/longhorn` is on the SSD (`sda`).
- No md array is active on the 1TB disks.
- `/etc/fstab` has no entry for the 1TB disks (by device, UUID or label). If it has one, remove the entry now. The copied system would otherwise stop in emergency mode at boot, because the disk is gone.

Keep the `lsblk` output: phase 2 needs the number of the partition that holds `/`.

### 1.2 Long test on the replacement disk

The replacement disk has only had short tests. Run a full surface test before it goes into a RAID 5. **On balthazar** (about 2 hours):

```bash
NEW=$(ls /dev/disk/by-id/ata-*WCC6Y5HK6HRA)
smartctl -d sat -t long "$NEW"
# later:
smartctl -d sat -c "$NEW" | grep -A1 'Self-test execution'   # % remaining
smartctl -d sat -l selftest "$NEW" | sed -n '/^Num/,+1p'      # expect: Extended offline  Completed without error
smartctl -d sat -A "$NEW" | grep -E '^ *(5|197|198) '         # expect raw value 0
```

If the test fails, or attributes 5, 197 or 198 are not 0, pick another of the four disks and repeat.

### 1.3 Wipe the 1TB disks

The disks may carry old filesystem, LVM or md signatures. If they stay, casper could auto-assemble a foreign md array or LVM volume at boot. Wipe all four, so the cold spares are clean too. **On balthazar:**

```bash
for s in WCC6Y5HK6HRA WCC6Y0LJAHLU WCC6Y3TEJKL2 WCC6Y5DFKATE; do
  d=$(ls /dev/disk/by-id/ata-*"$s")
  echo "== $s -> $(readlink -f "$d")"
  for p in "$d"-part*; do [ -e "$p" ] && { mdadm --zero-superblock "$p" 2>/dev/null; wipefs -a "$p"; }; done
  mdadm --zero-superblock "$d" 2>/dev/null
  wipefs -a "$d"
done
lsblk -o NAME,SIZE,FSTYPE,SERIAL     # sdb to sde: no partitions, no FSTYPE
```

### 1.4 Drain and shut down

```bash
kubectl cordon balthazar.fferrando.homelab
kubectl drain balthazar.fferrando.homelab --ignore-daemonsets --delete-emptydir-data --timeout=20m
```

Then, **on balthazar:** `systemctl poweroff`.

**From now on etcd has two members up (magi, caelium) and needs both.** Do not reboot or patch magi or caelium until balthazar is back in phase 2.

### 1.5 Remove the disks

1. Remove the four 1TB disks. Label each with its serial. `WCC6Y5HK6HRA` goes to casper in phase 4.
2. Remove the SSD (`174119352D12`) and label it "balthazar, original".

---

## 2. Copy the SSD and power on balthazar

The copy is made in two steps on the laptop: old SSD to a compressed image file, then image file to the new SSD. Only one SSD is attached to the laptop at a time. Two reasons:

- **No device mix-up.** Only one external disk is on the USB adapter at each step.
- **No duplicate IDs.** Both SSDs carry the same LVM and filesystem UUIDs once copied.

The image file also stays on the laptop as a backup of balthazar's disk.

### 2.1 Read the old SSD into an image

1. Connect the old SSD to the laptop through the USB adapter.
2. Identify it. Check that `TRAN` is `usb` and that the size matches the 256GB SSD. USB adapters often report their own serial instead of the disk's, so rely on size and model as well as serial. **On the laptop (root):**
   ```bash
   lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,FSTYPE,MOUNTPOINTS
   OLD=/dev/sdX                       # the old SSD; double-check, the laptop's own disk must not be chosen
   ```
3. Make sure nothing on it is mounted or active. Desktop automount and LVM autoactivation can grab it:
   ```bash
   lsblk -o NAME,MOUNTPOINTS "$OLD"   # no mount points; unmount any with umount
   vgs 2>/dev/null                    # if the SSD's VG is listed (almalinux_balthazar):
   vgchange -an almalinux_balthazar
   ```
4. Read it into a compressed image (about 10 to 20 minutes over USB 3):
   ```bash
   df -h ~                            # enough free space (worst case 256GB)
   dd if="$OLD" bs=16M status=progress | zstd -T0 -3 -o ~/balthazar-ssd.img.zst
   blockdev --getsize64 "$OLD"        # same value as recorded in 1.1
   ```
5. Verify the image before disconnecting the old SSD:
   ```bash
   zstd -t ~/balthazar-ssd.img.zst                                 # file intact (zstd checksum)
   zstd -dc ~/balthazar-ssd.img.zst | wc -c                        # = old SSD size from 1.1 (dd stops early on a read error)
   zstd -dc ~/balthazar-ssd.img.zst | cmp - "$OLD" && echo IDENTICAL
   ```
   Do not continue without `IDENTICAL`. If `cmp` reports a difference or `dd` printed an input/output error, the old SSD has unreadable sectors: run `smartctl -d sat -a "$OLD"` and do not proceed until the cause is clear.
6. Disconnect the old SSD. Store it untouched: it is the fallback.

### 2.2 Write the image to the new SSD

1. Connect the new SSD through the USB adapter and identify it as in 2.1 (it has a different size or model). **On the laptop (root):**
   ```bash
   lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,FSTYPE,MOUNTPOINTS
   NEW=/dev/sdX                       # the new SSD; everything on it is overwritten
   blockdev --getsize64 "$NEW"        # >= the old SSD size from 1.1; if smaller, stop here
   blockdev --getss "$NEW"            # same logical sector size as the old SSD (512); if different, stop here
   smartctl -d sat -a "$NEW"          # health: PASSED, no reallocated or pending sectors, wear level acceptable
   ```
   If the sector size differs, the copied partition table points to the wrong offsets and the system does not boot. Some enterprise drives can be reformatted to 512-byte sectors with the vendor tool, which erases the drive.
2. Write the image:
   ```bash
   zstd -dc ~/balthazar-ssd.img.zst | dd of="$NEW" bs=16M status=progress conv=fsync
   ```
3. Verify the copy. Compare only the image's length, because the new SSD is larger:
   ```bash
   zstd -dc ~/balthazar-ssd.img.zst | cmp -n <old-ssd-size> - "$NEW" && echo IDENTICAL   # old SSD size from 1.1
   ```
4. Make the laptop forget the new partitions, and deactivate the copied LVM if it was autoactivated:
   ```bash
   partprobe "$NEW"
   vgchange -an almalinux_balthazar 2>/dev/null
   ```

### 2.3 Grow the partition (only if the new SSD is larger)

The extra space stays unused until the partition is grown. Use the number of the partition that holds `/`, from the `lsblk` output in 1.1. It must be the last partition on the disk. **On the laptop (root):**

```bash
fdisk -l "$NEW" | grep 'Disklabel type'      # gpt or dos
sgdisk -e "$NEW"                             # gpt only: move the backup GPT header to the new end of the disk
parted "$NEW" resizepart <partition-number> 100%   # 3 at the time of writing (sda3, the LVM PV)
partprobe "$NEW"
```

The filesystem is grown after boot, in 2.5. Disconnect the new SSD.

### 2.4 Boot balthazar from the new SSD

1. Install the new SSD in balthazar, in the old SSD's port. Do not connect the 1TB disks or the old SSD.
2. Power on. **Expect emergency mode** (`Timed out waiting for device dev-disk-by-uuid-...`, the `/home` entry in fstab).

   **Why:** since AlmaLinux 9, LVM only uses the disks listed in `/etc/lvm/devices/system.devices`, which are identified by model and serial. The copy carried over the old SSD's ID. Root still mounts, because the initramfs activates it explicitly from the kernel command line. The other volumes are activated by udev, which skips the new SSD.

   Do not press Ctrl+D: it retries the same failing mount. Type the root password at the prompt, or, if the root account is locked, reboot and add `rd.break` to the `linux` line in GRUB (`e` to edit, `Ctrl+X` to boot). Then:
   ```bash
   lvm vgchange -ay --devicesfile ""  # activate every volume, ignoring the devices file
   systemctl default                  # continue booting
   ```
3. Make the fix permanent. **On balthazar:**
   ```bash
   mv /etc/lvm/devices/system.devices /root/system.devices.old-ssd
   vgimportdevices -a                 # recreate system.devices from the active volumes (the new SSD)
   lvmdevices                         # one entry: the new SSD's model and serial
   dracut -f --regenerate-all         # update the copy of the devices file in the initramfs
   reboot                             # must reach the login prompt without emergency mode
   ```
4. **On balthazar:**
   ```bash
   systemctl --failed                 # empty
   lsblk -o NAME,SIZE,MODEL,SERIAL    # only the new SSD
   systemctl is-active k3s
   ```

If balthazar does not boot from the new SSD, check the boot order in the firmware. On UEFI, the boot entry points to the partition UUID, which the copy preserved, so the entry usually works unchanged. As a fallback, put the old SSD back: it was not modified.

### 2.5 Grow the filesystem (only if the partition was grown in 2.3)

**On balthazar:**

```bash
findmnt /
# LVM (source /dev/mapper/...):
pvresize /dev/sda3                                    # the LVM PV; needed even if the partition is already grown
lvextend -r -l +100%FREE /dev/almalinux_balthazar/root   # -r grows XFS too; root holds /var/lib/longhorn
# plain partition (source /dev/sdaN):
xfs_growfs /
df -h /
```

Longhorn sees the larger disk at its next disk check.

### 2.6 Finish

**On balthazar:**

```bash
fstrim -av                       # dd wrote every block: tell the SSD which ones are free
systemctl restart smartd         # forget the removed 1TB disks
```

Then from the laptop:

```bash
kubectl uncordon balthazar.fferrando.homelab
kubectl get nodes                                          # balthazar Ready
kubectl -n longhorn-system get volumes.longhorn.io \
  -o custom-columns=NAME:.metadata.name,ROBUST:.status.robustness,STATE:.status.state
kubectl cnpg status homelab-db -n database                 # 3 instances ready
```

Replicas on balthazar resync the writes they missed while the node was off. Wait until every volume is `healthy` and CNPG reports 3 ready instances before phase 3. Otherwise the casper shutdown takes down data that has only one up-to-date copy left.

---

## 3. Power off casper

### 3.1 Checks

**On casper:**

```bash
cat /proc/mdstat
mdadm --detail /dev/mdX                 # X from /proc/mdstat: the RAID 5 with three 1TB members
for s in WD-WCAW33653945 WD-WCC3F4RTFHV4 WD-WCC3F4AADLEZ; do
  d=$(ls /dev/disk/by-id/ata-*"$s"); echo "$s -> $(readlink -f "$d")"
  smartctl -d sat -l selftest "$d" | sed -n '/^Num/,+1p'
done
blockdev --getsize64 $(readlink -f /dev/disk/by-id/ata-*WD-WCAW33653945)
```

Continue only if all of the following hold:

- **Array:** `State : clean`, all three members `active sync`.
- **Long tests:** the latest test on each member is `Extended offline  Completed without error`. A RAID 5 rebuild reads every sector of the two remaining disks, and the long test confirms they can be read.

Also note two things for phase 5:

- **Members:** whether they are whole disks (`/dev/sda`) or partitions (`/dev/sda1`), from the `mdadm --detail` member list.
- **Size:** the old disk's size in bytes. The new disk (`WCC6Y5HK6HRA`) must be at least as large. Both are listed as 931.5G.

**Take a fresh backup** of what lives on the array. **On magi**, as the `magi` user, run `/usr/local/bin/borg-backup.sh`. Check the result in Grafana (dashboard `homelab-backups`) or from the script's exit code.

### 3.2 CNPG primary off casper

```bash
kubectl get cluster homelab-db -n database -o jsonpath='{.status.currentPrimary}'; echo
# only if it prints homelab-db-1 (the instance on casper):
kubectl cnpg promote homelab-db homelab-db-2 -n database
```

### 3.3 Remove the old disk from the array

Remove it now, with the machine up, so the removal is recorded in the superblocks of the two remaining members. At boot, the array then assembles degraded without asking. **On casper:**

```bash
MD=/dev/mdX                      # from 3.1
OLD=/dev/sdX                     # the member that maps to WD-WCAW33653945 (or its partition, e.g. /dev/sda1)
mdadm "$MD" --fail "$OLD"
mdadm "$MD" --remove "$OLD"
cat /proc/mdstat                 # [3/2], e.g. [_UU]
```

From this point the array has no redundancy until the rebuild in phase 5 finishes.

### 3.4 Drain and shut down

```bash
kubectl cordon casper.fferrando.homelab
kubectl drain casper.fferrando.homelab --ignore-daemonsets --delete-emptydir-data --timeout=20m
```

What to expect while casper is off:

- **NFS:** pods with NFS volumes hang on I/O (hard mounts). They resume when casper is back.
- **Longhorn:** volumes with their only replica on casper are unavailable. At the time of writing that includes Prometheus, Alertmanager and `homelab-db-1`. Their pods error or stay Pending until casper is back, and `auto-salvage` reattaches them.
- **Monitoring:** Prometheus is down, so there are no metrics or alerts for this window.

**On casper:** `systemctl poweroff`

---

## 4. Substitute the disk

1. Find the old disk by the serial on its label, `WD-WCAW33653945`, and remove it.
2. Install `WCC6Y5HK6HRA` in its place, on the same SATA port and power connector.
3. Reseat or replace the SATA cable of `WD-WCC3F4AADLEZ`, the member with UDMA CRC errors. If that cable fails during the rebuild, a second member drops out and the array is lost.
4. Label the old disk as retired. Keep it until the rebuild has finished and been verified.

---

## 5. Power on casper

### 5.0 If casper does not boot (`Insert valid media`)

casper boots in UEFI mode from the SSD (`SATA3 240GB SSD`: `sdb1` ESP, `sdb2` `/boot`, `sdb3` LVM `almalinux_casper`). Nothing needed for booting is on the RAID disks. After a disk or cable change, the firmware (ASRock H87M, BIOS P2.10) can fall back to a legacy boot from a hard disk, which fails with `Insert valid media`.

- **Quick test:** at power-on, press F11 and pick `AlmaLinux (SATA3 240GB SSD)` or `UEFI: SATA3 240GB SSD`, not the entry without `UEFI:`.
- **Permanent fix:** in the setup (F2 or Del, F6 for Advanced), go to the Boot tab:
  - Fast Boot: Disabled.
  - Boot Option #1: the AlmaLinux or `UEFI:` SSD entry.
  - CSM: Enabled. Under CSM, set Launch Storage OpROM Policy to UEFI only.
- **If no UEFI entry for the SSD exists:** boot an AlmaLinux ISO from its `UEFI:` entry. Choose Troubleshooting, then Rescue. Bind-mount `/dev`, `/proc`, `/sys` and `/run` into `/mnt/sysroot`, then `chroot`. Mount `/boot` and `/boot/efi`, then recreate the entry: `efibootmgr -c -d /dev/<ssd> -p 1 -L AlmaLinux -l '\EFI\almalinux\shimx64.efi'`.

Do not install GRUB for BIOS (`grub2-install --target=i386-pc`): the system does not boot that way.

### 5.1 Check the degraded array

**On casper:**

```bash
cat /proc/mdstat                 # the RAID 5 is active, [3/2]
mdadm --detail /dev/mdX          # State: clean, degraded
findmnt | grep -E 'md|vault|media'
systemctl is-active nfs-server
NEW=$(readlink -f /dev/disk/by-id/ata-*WCC6Y5HK6HRA); echo "$NEW"
blockdev --getsize64 "$NEW"      # at least the old disk's size from 3.1
```

If the array is not started (`inactive` in `/proc/mdstat`), start it degraded with `mdadm --run /dev/mdX`, then mount it with `mount -a`.

### 5.2 Add the new disk

**If the members are whole disks:**

```bash
mdadm /dev/mdX --add "$NEW"
```

**If the members are partitions,** copy the partition table from a healthy member first, then add the matching partition:

```bash
SRC=/dev/sdY                     # a healthy member disk, e.g. the one holding WD-WCC3F4RTFHV4
# GPT:
sgdisk "$SRC" -R "$NEW" && sgdisk -G "$NEW"
# MBR (fdisk -l shows "Disklabel type: dos"):
# sfdisk -d "$SRC" | sfdisk "$NEW"
partprobe "$NEW"
mdadm /dev/mdX --add "${NEW}1"   # use the partition number the other members use
```

### 5.3 Back into the cluster, right away

Uncordon as soon as the disk is added, without waiting for the rebuild. While casper is cordoned, Longhorn does not start its instance-manager pod there, so every replica on casper stays stopped. Single-replica volumes on casper stay `faulted`, including CNPG instances that run on other nodes but keep their replica on casper.

```bash
kubectl uncordon casper.fferrando.homelab
kubectl get nodes
kubectl -n longhorn-system get volumes.longhorn.io \
  -o custom-columns=NAME:.metadata.name,ROBUST:.status.robustness,STATE:.status.state
kubectl cnpg status homelab-db -n database
kubectl get pods -A | grep -vE 'Running|Completed'
```

If a pod still hangs on an NFS or Longhorn volume after casper is back, delete it so it is recreated: `kubectl delete pod <pod> -n <ns>`.

### 5.4 Watch the rebuild

```bash
watch cat /proc/mdstat           # recovery = x% ... finish=...min
```

It takes about 2 to 3 hours for 1TB. Do not reboot casper until it finishes.

### 5.5 After the rebuild

**On casper:**

```bash
mdadm --detail /dev/mdX          # State: clean, 3 members active sync
systemctl restart smartd         # monitor the new disk (DEVICESCAN runs at startup)
smartctl -d sat -t short "$NEW"
```

The new disk appears on the `Disk S.M.A.R.T.` dashboard at the next exporter rescan (10 minutes).

---

## 6. Cleanup

```bash
kubectl -n kube-system annotate ds kured weave.works/kured-node-lock-
kubectl get nodes
kubectl -n longhorn-system get volumes.longhorn.io       # all healthy
```

- **Starting state:** compare with what you recorded in phase 0.
- **Spares:** store the three spare disks (`WCC6Y0LJAHLU`, `WCC6Y3TEJKL2`, `WCC6Y5DFKATE`) labelled, as cold spares for casper's RAID 5.
- **Old casper disk:** once the array is verified, retire `WD-WCAW33653945` or keep it as a last-resort spare.
- **Old balthazar SSD and image:** keep both until balthazar has run on the new SSD for a few days. Then delete `~/balthazar-ssd.img.zst` from the laptop, or keep it as a disk backup.
- **etcd snapshot:** delete `pre-disk-swap` on magi once the cluster is stable: `k3s etcd-snapshot delete <name>`, using the full name from `k3s etcd-snapshot ls`.
