[Overview](README.md) · [Previous: OPNsense](02-opnsense.md)

# 3. Windows 11 deployment and troubleshooting

I created VM 101, **WIN11-CLIENT**, on the endpoint bridge. My goal was to verify the path from Windows to the firewall before adding security software.

| Proxmox setting | Value |
| --- | --- |
| CPU and memory | 1 socket, 2 host cores, 4096 MiB, ballooning disabled |
| Firmware | q35, OVMF, pre-enrolled EFI keys, TPM 2.0 |
| Disk | 64 GiB on local-lvm, VirtIO SCSI single, discard, I/O thread and SSD emulation |
| Installation media | Windows 11 x64 on ide2 and virtio-win-0.1.285.iso on ide0 |
| Network | VirtIO on vmbr1, no VLAN tag |

## Windows Setup could not see the disk

I selected Windows 11 Pro. Setup showed an empty disk list even though the VM had a SCSI disk.

I chose **Load Driver** and selected `D:\vioscsi\w11\amd64` on the VirtIO CD. With incompatible drivers hidden, I installed **Red Hat VirtIO SCSI pass-through controller**.

![The matching vioscsi.inf driver](images/scsi-driver.png)

Disk 0 appeared with 64.0 GB of unallocated space. I selected that disk and continued the clean installation.

## The adapter was present but the client had no lease

During Windows setup I selected `NetKVM\w11\amd64` on the VirtIO CD. The network page still displayed a driver warning. I opened Command Prompt with Shift + F10 and ran `ipconfig /all`.

- **First check:** Windows identified the Red Hat VirtIO Ethernet Adapter. DHCP was enabled, but the client had a self-assigned 169.254.x.x address and no gateway.
- **Next check:** With OPNsense available, I checked the lease again. Windows showed a leased address ending in .143, a /24 mask, a gateway and an internal DNS server. I left the client on DHCP.

## Validate the LAN independently of the internet

Using the LAN address from the project plan, I checked the gateway and the web service from Windows Command Prompt.

```cmd
ping 10.0.10.1
curl -kI https://10.0.10.1/
curl -k -s -o NUL -w "%{http_code}" https://10.0.10.1/
```

![Four replies and zero packet loss](images/ping.png)

All four replies took less than 1 ms. The HTTP HEAD request returned 403, so I tried GET before considering a firewall change. GET returned 200. The diagnostic used -k to skip certificate verification. It established service reachability without verifying certificate trust or an authenticated login.

![HTTPS GET returned 200](images/https.png)

## Verify the guest and capture a baseline

I completed offline setup with a local account and ran `virtio-win-guest-tools.exe`. In Device Manager, the VirtIO Ethernet and SCSI devices had no visible warnings. In `services.msc`, QEMU Guest Agent showed Running with automatic startup.

![QEMU Guest Agent running in Windows](images/agent.png)

I renamed Windows, restarted it and verified that `hostname` returned `WIN11-CLIENT`. After shutting down the VM, I set both CD/DVD drives to **Do not use any media**.

In **Snapshots → Take Snapshot**, I recorded the clean installation and excluded RAM.

![Baseline snapshot description](images/snapshot-settings.png)

The snapshot tree confirms creation. Recovery testing and an independent backup remain outstanding.

[Next · OPNsense DHCP and local DNS](04-opnsense-dns.md)
