# Proxmox VE Installation with ZFS

Assumes disks are already in JBOD mode (see
[02-raid-jbod-setup.md](02-raid-jbod-setup.md)) and visible to the
installer as raw devices.

## Splitting disks: OS pool vs VM storage pool

If you have disks of different sizes/roles (e.g. two smaller fast disks +
two larger disks), don't lump them all into one pool. Recommended split:

- **Small disks → `rpool`** (the OS pool, created by the installer itself)
- **Large disks → a second pool** (`vm-storage` or similar), created
  *after* the OS install, dedicated to VM disks

Reasons: mixing disk sizes in one mirror wastes the larger disk down to the
smaller one's capacity; OS I/O patterns (logs, snapshots) are different
from VM storage I/O; and if you ever need to reinstall/reconfigure the
Proxmox OS, the VM data pool stays untouched and importable independently.

## Installer: Target Harddisk → Options

1. **Filesystem**: `zfs (RAID1)` (mirror — appropriate for a 2-disk pair;
   use RAID10 if you have 4+ disks you want mirrored+striped together).
2. **Disk Setup** tab: assign only the disks meant for the OS to
   `Harddisk 0` / `Harddisk 1`. Set any other harddisk slots (2, 3, ...) to
   **`-- do not use --`** — critical, otherwise the installer will consume
   disks you meant to reserve for the second pool.
3. **Advanced Options** tab: `ashift=12` (correct for basically all modern
   4K-sector drives), `compress=on`, `checksum=on`. `hdsize` should
   auto-match the smallest selected disk.

Proceed through the rest of the installer normally.

## Creating the second pool after install

From the Proxmox shell (WebUI → node → Shell, or SSH):

```bash
# 1. Identify disks by stable by-id path (NOT /dev/sdX, which can
#    reorder across reboots)
lsblk -d -o NAME,SIZE,MODEL,SERIAL
ls -l /dev/disk/by-id/ | grep -v part

# 2. Create the mirror pool
zpool create -o ashift=12 vm-storage mirror \
  /dev/disk/by-id/<id-1> /dev/disk/by-id/<id-2>

# 3. Verify
zpool status vm-storage

# 4. Register it as a Proxmox storage target so it shows up when
#    creating VM disks
pvesm add zfspool vm-storage --pool vm-storage --content images,rootdir
```

Confirm it's live: `pvesm status` should list `vm-storage` as `active`.
