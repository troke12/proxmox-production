# RAID Controller: JBOD Mode (LSI/Avago SAS3108 / SAS3008)

Goal: expose each physical disk directly to the OS (for ZFS, which wants to
manage redundancy itself) instead of building hardware RAID virtual drives.
This also makes individual disks hot-swappable/replaceable without touching
a RAID array config.

Applies to Huawei's SR430C (SAS3108 chip) and SR130 (SAS3008 chip) RAID
cards, and generally to any LSI/Avago MegaRAID controller of this
generation — the boot-time config utility is the same family.

## Entering the config utility

At POST, press **Ctrl+R** to enter the **MegaRAID BIOS Configuration
Utility** (title bar shows e.g. `SAS3108 BIOS Configuration Utility`).

Tabs: `VD Mgmt` (virtual drives / RAID arrays), `PD Mgmt` (physical disks),
`Ctrl Mgmt` (controller-wide settings), `Properties` (firmware/status info).

## Enabling JBOD

1. **VD Mgmt** tab — confirm `No Configuration Present!` (no existing
   virtual drive). If a VD *does* exist and you don't need the data on it,
   you'll need to delete it first (`VD Mgmt` → select VD → **F2** →
   `Delete Virtual Drive`) — **this destroys the data on it**. If you do
   need that data, back it up before proceeding; there is no non-destructive
   path from an existing RAID VD to JBOD.
2. **Ctrl Mgmt** tab — find the checkbox **`Enable JBOD`**, check it, move
   to **Apply**, confirm/save (footer usually shows `Ctrl-S = Save`).
3. **PD Mgmt** tab — for each physical disk, select it, press **F2**
   (Operations), choose **Make JBOD** (converts from `Unconfigured Good` /
   `UG` state to `JBOD` state). Repeat for every disk you want passed
   through.
4. Exit the utility (`Esc` repeatedly, confirm save), let the server
   continue booting.

Once all target disks show `State: JBOD` in `PD Mgmt`, they'll appear to
the OS/installer as raw individual block devices — no Virtual Drive needed
at all. (VDs are only for when you actually want the *controller* to do
RAID — that's the path you're explicitly avoiding here.)

## Important caveat: new/replacement disks default to UG, not JBOD

Any new disk (factory-fresh, or pulled from another system) comes up in
`Unconfigured Good` state, **not** JBOD, even on a controller that already
has `Enable JBOD` turned on globally. Every time you add or replace a disk,
you must explicitly set that specific disk to JBOD before ZFS/the OS can
use it. Two ways to do this:

- Reboot into the Ctrl+R utility and do it manually (`PD Mgmt` → F2 → Make
  JBOD), as above.
- Or, without rebooting: use Broadcom/LSI's `storcli64` CLI tool from
  within the running OS. Since the chip is a standard LSI SAS3108/3008,
  the generic (non-Huawei-branded) `storcli64` binary works fine.

## Note: JBOD vs true HBA/IT-mode

JBOD-through-a-RAID-controller is not the same as a genuine HBA (IT-mode)
card — disks still go through the RAID controller's firmware/driver layer
(`megaraid_sas` on Linux), just passed through individually. Practical
effect: SMART data isn't directly readable with plain `smartctl`; you need
to tell it to go through the controller:

```bash
smartctl -d megaraid,<N> /dev/sdX
```

Where `<N>` is the physical disk's index behind the controller.
