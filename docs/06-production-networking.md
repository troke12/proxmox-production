# Production Networking with a Single Uplink

Common constraint in a colo/DC: you're provisioned exactly one physical LAN
drop for host + VM traffic (with out-of-band/BMC management on its own
separate, dedicated port — keep it that way, never share it with
production traffic). Everything below is about getting real segmentation
and security out of that single uplink, in software.

## Ask the DC/ISP first: can that one drop be an 802.1Q trunk?

This is the single highest-leverage thing to arrange, and it's a
conversation with the provider, not a Proxmox setting: if the one physical
port can carry multiple tagged VLANs, you get real L2 segmentation
(management / public-facing / internal-backend, etc.) over one cable.

## Proxmox bridge layout

- **`vmbr0`** — bound to the physical NIC, set **VLAN aware: Yes**. VMs
  that need direct/tagged connectivity get a VLAN tag set directly on
  their network device config — no need for one bridge per VLAN.
- **`vmbr1`** — a second bridge with **no physical NIC attached at all**
  (pure internal/virtual). Backend VMs (databases, internal-only services)
  attach only here — they have no path to the outside except through
  whatever VM you deliberately give two NICs (one on `vmbr0`, one on
  `vmbr1`) to act as the gateway/reverse-proxy. This gets you real
  isolation for backend systems without needing any additional physical
  ports.

## Proxmox Firewall

Enable it at all three levels — Datacenter, Node, and per-VM — with a
default-deny inbound posture, then explicitly allow only the ports each VM
actually needs. This matters more than usual here specifically *because*
everything shares one physical uplink: there's no physical separation
backing up the logical one.

Lock down management access specifically: restrict port `8006` (WebUI) and
SSH (`22`) to the host to known management source IPs/VPN only — never
leave hypervisor management reachable from the same broad network your
public-facing VMs sit on.

## VM-level

- VirtIO NIC (not the emulated e1000/rtl8139) for both performance and
  because it's already the template default.
- Assign VLAN tags per-VM according to role.
- Don't rely on the Proxmox firewall alone — defense in depth inside the
  guest too (ufw/nftables, fail2ban on anything internet-facing).

## Known limitation, not a gap in the design

With only one physical uplink, NIC bonding/LACP for redundancy isn't
possible from the customer side — if the DC's delivery to you is a single
cable, that's a hard physical constraint, not something to fix in Proxmox
config.

## Sharing an ad-hoc internet connection during local testing

If you're bench-testing before shipping to a DC and only have "PC with
Wi-Fi internet, one Ethernet cable to the server," Windows **Internet
Connection Sharing (ICS)** is the simplest option — no extra software:

1. `ncpa.cpl` → right-click the adapter *with* internet (Wi-Fi) →
   Properties → **Sharing** tab → enable sharing, select the Ethernet
   adapter connected to the server.
2. Windows fixes the shared adapter to `192.168.137.1/24` and runs a DHCP
   server on it (non-configurable via the GUI) — configure the Proxmox
   host's `vmbr0` (and any VM that needs internet) to match: either DHCP,
   or a static IP in that same `/24` with gateway `192.168.137.1`.

If you only have one physical LAN port on the server and it's currently
plugged into the BMC's dedicated management port, you'll need to physically
move the cable to do this — unplugging it doesn't affect the running
Proxmox host or VMs at all, it only drops reachability to the BMC's own
management interface until you plug it back in. A cheap unmanaged switch
avoids this cable-shuffling entirely if you have one spare.
