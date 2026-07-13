# VM Templates with Cloud-Init

Goal: turn "install an OS manually every time" into a one-line `qm clone`.

## Picking a cloud image version

Prefer a mature LTS/stable release over the newest one — a release that's
only a few months old hasn't had time for the wider ecosystem (Docker
images, config-management modules, monitoring agents, third-party repos) to
catch up. Ubuntu LTS or Debian stable (matching whatever Proxmox itself is
based on) are both reasonable choices; check
[endoflife.date](https://endoflife.date/) for current support windows
before picking one.

Official Ubuntu cloud images: https://cloud-images.ubuntu.com/releases/
— grab `ubuntu-<version>-server-cloudimg-amd64.img` (this is a qcow2 image
despite the `.img` extension).

## Building the template

```bash
# 1. Import the downloaded image as a new VM's disk
qm create 9000 --name ubuntu-template --memory 2048 --cores 2 \
  --net0 virtio,bridge=vmbr0
qm importdisk 9000 /path/to/ubuntu-*-server-cloudimg-amd64.img vm-storage

# 2. Attach the disk, add a cloud-init drive
qm set 9000 --scsihw virtio-scsi-pci --scsi0 vm-storage:vm-9000-disk-0
qm set 9000 --ide2 vm-storage:cloudinit
qm set 9000 --boot c --bootdisk scsi0
qm set 9000 --agent enabled=1

# 3. Display: see the gotcha below before choosing vga here

# 4. Freeze it as a template (can no longer be started directly; clones
#    of it can)
qm template 9000
```

## Gotcha: `vga: serial0` can leave you with a genuinely blank console

It's common advice to set `--serial0 socket --vga serial0` for cloud
images, since cloud providers typically only expose a serial console. In
practice, **this depends entirely on the guest's GRUB/kernel actually being
configured to output to `ttyS0`** — if it isn't (varies by image/distro
build), you get a console that is stuck forever on "Starting serial
terminal on interface serial0" in *every* viewer (noVNC, xterm.js, and even
attaching directly via `qm terminal <vmid>` from the CLI), while the VM is
actually booting completely normally underneath.

How to tell the difference between "actually hung" and "just no serial
output":

```bash
# Temporarily give it a real VGA framebuffer and grab a screenshot
# directly from the QEMU monitor, bypassing the WebUI entirely
qm stop <vmid>
qm set <vmid> --vga std
qm start <vmid>
sleep 20
echo "screendump /tmp/vmshot.png" | qm monitor <vmid>
```

Note: `screendump` actually writes a raw **PPM** file regardless of the
`.png` extension you give it (check with `file` — header starts `P6`).
Convert before viewing:

```python
from PIL import Image
Image.open("/tmp/vmshot.png").save("/tmp/vmshot-real.png", "PNG")
```

If the screenshot shows a normal boot sequence / login prompt, the VM is
fine — the issue is purely that nothing is being sent to the serial port.
Simplest fix: just use `--vga std` (standard VGA/noVNC) instead of
`serial0` for templates built from images you haven't specifically
verified have working serial console output. Remember to fix this on the
**template** itself, not just on VMs already cloned from it, or every
future clone repeats the same dead end.

## Cloning

```bash
qm clone 9000 101 --name my-vm --full
qm resize 101 scsi0 +20G   # base cloud image disk is tiny (a few GB)
qm set 101 --ciuser admin --sshkeys ~/.ssh/id_rsa.pub --ipconfig0 ip=dhcp
qm start 101
```

## Authentication: prefer SSH keys, skip cloud-init passwords entirely

Modern cloud images ship
`/etc/ssh/sshd_config.d/60-cloudimg-settings.conf` with
`PasswordAuthentication no` by default. This means even if you set a
password via `--cipassword`, it only works for **local console** login
(useful as a break-glass fallback), never over SSH — SSH always requires a
key regardless.

Given that, for anything reachable over SSH there's no reason to bother
generating/storing a cloud-init password at all — `--sshkeys` alone is
sufficient, and skipping the password removes an entire class of "where do
I safely store all these generated passwords" problem. Only bother with a
random per-VM `--cipassword` if you specifically want emergency local
console access as a fallback path.
