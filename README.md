# Proxmox Production Notes

Personal notes and runbook from setting up a refurbished Huawei RH2288H V3 rack
server (Intel Xeon E5-2600 v3/v4, LSI/Avago SAS3108 RAID controller) as a
Proxmox VE production host. Written up so future-me (and anyone else in the
same situation) doesn't have to re-discover all of this from scratch.

All IP addresses below are examples (`10.20.30.0/24` range) — replace with
your own. No real credentials are included anywhere in this repo; treat every
password/key placeholder as "generate your own."

## Contents

1. [iBMC Remote Console Troubleshooting](docs/01-ibmc-remote-console.md) —
   fixing a black-screen KVM console on old Huawei iBMC firmware (SOL
   fallback, legacy Java/browser setup, expired code-signing cert, custom
   SSL certificate).
2. [RAID Controller: JBOD Mode](docs/02-raid-jbod-setup.md) — configuring an
   LSI/Avago SAS3108 (or SAS3008) controller for per-disk pass-through
   instead of hardware RAID, so ZFS gets direct disk access.
3. [Proxmox VE Installation with ZFS](docs/03-proxmox-installation.md) —
   installing onto a mirrored subset of disks and reserving the rest for a
   second pool.
4. [ZFS Storage Pools](docs/04-zfs-storage-pools.md) — creating a second
   pool for VM storage, registering it with Proxmox, and the disk
   replace/expand procedures for when (not if) a disk fails.
5. [VM Templates with Cloud-Init](docs/05-vm-templates-cloudinit.md) —
   building a reusable cloud-init template so new VMs are a one-line
   `qm clone` instead of a manual OS install, plus a display-config gotcha
   that causes a silently-blank console.
6. [Production Networking](docs/06-production-networking.md) — segmenting
   host + VM traffic when you only have a single physical uplink.

## Hardware reference

- Server: Huawei RH2288H V3 (2U, LGA2011-3 / Grantley platform)
- CPU: Intel Xeon E5-2680 v4 (14C, works with any E5 v3/v4 LGA2011-3 board)
- RAID card: LSI/Avago SAS3108 (Huawei OEM: SR430C) — SAS3008 (SR130) is
  the same family, notes mostly apply to both
- iBMC firmware: old/unlicensed, no vendor account entitlement — most fixes
  here are workarounds for that, not the "correct" vendor-supported path
