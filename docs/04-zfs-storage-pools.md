# ZFS Storage Pools: Mirror vs Stripe, and Disk Operations

## Mirror vs stripe — pick redundancy over raw capacity

Given N disks of the same size, you can either mirror them (lose half the
capacity, survive a disk failure with zero downtime) or stripe/concat them
(get the full combined capacity, but **lose everything** if any one disk
fails).

A backup system (e.g. Proxmox Backup Server) does **not** make striping
safe for production. It changes the failure mode from "data loss" to
"downtime while restoring", which on a remote/unattended box, over a WAN
link, for however much data changed since the last backup job ran, can
still mean hours of an outage plus losing anything since the last backup
(RPO gap). Mirror gives you zero-downtime, zero-data-loss disk replacement;
backup is for the disasters mirroring *can't* cover (ransomware, accidental
deletion, whole-node loss) — the two are complementary, not substitutes.

Default recommendation: **mirror**, always, unless you have a specific,
consciously-accepted reason the workload can tolerate a full-pool loss and
restore-from-backup window.

## What actually happens when a mirror disk fails/is pulled

- Pool goes to `DEGRADED`, keeps serving reads/writes on the remaining
  disk. No VM downtime.
- **Capacity does not change** — a mirror's usable capacity was always
  based on one disk's size, not the sum, so losing a member doesn't free or
  cost any space.
- Read throughput may drop slightly (mirrors can read from both members in
  parallel; write throughput is basically unaffected, since every write
  already went to both).
- Verify with `zpool status` — degraded pool shows the missing device as
  `UNAVAIL`/`REMOVED`.

## Replacing a failed/pulled disk

```bash
# 1. Identify the bad device from zpool status (note its by-id/serial)
zpool status

# 2. Physically swap the disk (hot-swap bay)

# 3. New disk defaults to "Unconfigured Good" behind the RAID controller —
#    it must be set to JBOD before ZFS can see it as a raw device.
#    (See 02-raid-jbod-setup.md — via storcli64, or reboot into Ctrl+R.)

# 4. Bring it into the pool
zpool replace <pool> <old-device-or-id> <new-device-by-id>

# ZFS resilvers (rebuilds) onto the new disk automatically, pool stays
# online throughout.
```

Always reference disks via `/dev/disk/by-id/...`, not `/dev/sdX` — device
letters can shift across reboots.

## Expanding capacity (adding disks, not replacing)

Add disks in pairs to keep every vdev in the pool at the same redundancy
level — a single unmirrored disk added to an otherwise-all-mirror pool
becomes a single point of failure for the *entire* pool, not just itself.

```bash
zpool add <pool> mirror /dev/disk/by-id/<new-1> /dev/disk/by-id/<new-2>
```

This grows the pool online, no downtime; ZFS stripes data across the old
and new vdevs.

## Starting single-disk and adding redundancy later

If you start a pool with a single disk (no mirror) and want to add
redundancy afterward, that's a *different* ZFS operation than `replace`:

```bash
zpool attach <pool> <existing-disk> <new-disk>
```

This converts a single-disk vdev into a mirror (resilvers to sync). Don't
confuse this with `zpool replace` (swapping a failed disk within an
*already-redundant* mirror) — they solve different problems.

## Recommended validation before shipping a server anywhere remote

Before a server goes somewhere you can't easily get physical hands on it,
deliberately test the failure/replace procedure while it's still local:

1. Pull one disk from a mirror.
2. Confirm `zpool status` shows `DEGRADED` and VMs keep running.
3. Reinsert the disk, set it back to JBOD, `zpool replace`, confirm it
   resilvers back to `ONLINE`.

If this works locally, you know exactly what to expect (and how to fix it)
if a disk actually dies after the server is remote.
