[Overview](README.md) · [Previous: Proxmox](01-proxmox.md) · [Next: Windows](03-windows.md)

# 2. OPNsense firewall and interface mapping

I created VM 100 with two host CPU cores, 3 GiB of fixed memory, SeaBIOS, i440fx and a 20 GiB VirtIO SCSI disk on local-lvm. I mounted the OPNsense 26.7 AMD64 DVD and attached four VirtIO adapters. In Proxmox I checked **Disconnect** on net0 to keep the upstream link down.

## Install on the virtual disk

1. Boot the DVD and open the installer.
2. Choose **Install (UFS)** and identify the target by type and size. On this VM, cd0 was the DVD and da0 was the 20 GB virtual hard disk.
3. Verify that the destructive confirmation lists only the intended disk. Complete installation and use the console to inspect interface roles.

## Diagnose the reversed interfaces

The initial console assigned LAN to vtnet0 and WAN to vtnet1. In my bridge design, that would place LAN on the home network if I reconnected net0. I kept it disconnected and selected **8) Shell**.

```sh
ifconfig -a | grep -E '^(vtnet|[[:space:]]+ether)'
```

I matched the Ethernet addresses to the Proxmox **Hardware** tab. I returned to **1) Assign interfaces**, entered the verified names below, left the next optional interface blank and reviewed the summary before confirming.

| Role | Guest | VM adapter | Bridge | Address plan |
| --- | --- | --- | --- | --- |
| WAN | vtnet0 | net0 | vmbr0 | DHCP when connected |
| LAN | vtnet1 | net1 | vmbr1 | 10.0.10.1/24 |
| OPT1 | vtnet2 | net2 | vmbr2 | 10.0.20.1/24 |
| OPT2 | vtnet3 | net3 | vmbr3 | 10.0.30.1/24 |

## Configure the internal gateways

I used **2) Set interface IP address** for the three internal interfaces. Each used a /24 prefix. I planned a LAN DHCP range from 10.0.10.100 through 10.0.10.200, with static addressing for monitoring and sandbox guests. I kept management on HTTPS.

The Windows client later obtained a lease and reached the gateway. Those checks establish LAN connectivity. Testing traffic between segments requires additional clients and firewall rule verification.
