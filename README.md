# Proxmox- Setting up Homelab

I built a lab on a six-core desktop with 16 GB of RAM and one physical network connection. My first goal was to get a Windows 11 endpoint talking to an OPNsense firewall while keeping the lab's WAN disconnected. I used a separate virtual bridge for each network so I could add monitoring and sandbox machines later.

**Latest result · Phase 4, step 4.7.30**

I disabled both broad LAN pass rules and verified that DHCP renewal, local DNS, gateway ping and TCP 443 still worked from Windows. OPNsense logs distinguished my private network block from default deny. I saved a 97 KB post-hardening configuration backup and kept WAN disconnected.

[Read the latest firewall tests](04-firewall-rules.md) · [Word guide through 4.5.15](docs/Proxmox_Homelab_Phase_1_Complete.docx?raw=true) · [PDF through 4.5.15](docs/Proxmox_Homelab_Phase_1_Complete.pdf)

## Build log

| Phase | What I built | How I checked it |
| --- | --- | --- |
| [1 · Proxmox networking and storage](01-proxmox.md) | Three internal bridges and a second LVM-thin pool | Checked bridge status and reconciled pool capacity with LVM output |
| [2 · OPNsense firewall](02-opnsense.md) | A four-interface firewall with a disconnected WAN | Matched adapter addresses and corrected reversed LAN and WAN roles |
| [3 · Windows 11 endpoint](03-windows.md) | A Windows 11 Pro VM with VirtIO drivers and a baseline snapshot | Verified disk detection, DHCP, ICMP, HTTPS and the guest agent |
| [4 · OPNsense DHCP and DNS](04-opnsense-dns.md) | A DHCP reservation and two DNS forwarding rules | Compared both resolvers and verified forward and reverse lookups from Windows |
| [4 continued · LAN firewall rules](04-firewall-rules.md) | LAN exceptions and an RFC 1918 block | Matched Windows results to firewall logs and verified IPv4 default deny |

## Network layout

```mermaid
flowchart TD
    H[Home network] --- B[vmbr0]
    B --- P[Proxmox management]
    B -.- W[WAN link disconnected]
    W --- F[OPNsense VM 100]
    F --- L[vmbr1 · LAN]
    F --- M[vmbr2 · Monitoring]
    F --- S[vmbr3 · Sandbox]
    L --- C[Windows 11 VM 101]
```

The dotted line marks the disconnected uplink. Only the Windows client and firewall were deployed in these phases. The monitoring and sandbox bridges are ready for future guests.

## What remains to test

- Confirm a fresh login, test HTTPS denial from a second LAN client and verify IPv6 and inter-network isolation before connecting WAN.
- Test a restore from an independent backup and verify snapshot rollback separately.
- Collect a Windows event on a monitoring VM and trace it from the endpoint to the console.

I selected screenshots that show the test results without exposing session cookies, full MAC addresses or disk serial numbers.
