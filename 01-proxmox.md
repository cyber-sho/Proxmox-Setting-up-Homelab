[Project overview](README.md) · [Next: OPNsense](02-opnsense.md)

# 1. Proxmox networking and storage

## Fit the lab to the host

My Proxmox VE 9.1.1 host has an Intel Core i5-8500, six cores and 15.40 GiB of usable RAM. I set an initial 12 GiB budget for running guests. OPNsense and Windows together use 7 GiB of configured memory, leaving 5 GiB within that budget. I plan to run heavier monitoring workloads in separate sessions.

## Create the internal bridges

1. In **pve → System → Network**, I identified the existing management bridge and left its uplink unchanged.
2. I created three Linux bridges with **Autostart** enabled. I left the bridge ports, IPv4 address and gateway fields empty. Each segment has its own bridge, so I used no VLAN tags.
3. I applied the configuration and checked that all four bridges showed **Active** and **Autostart**.

Only `vmbr0` has a physical port. The firewall VM provides the gateway for each internal network.

## Prepare the second SSD

The original VM pool held 140.87 GiB. My first three planned disks totalled 104 GiB, leaving just 36.87 GiB for additional workloads. I kept the 256 GB NVMe system disk intact and inspected the 512 GB Kingston SSD.

I used these read-only checks on my host. Device names vary across systems.

```bash
lsblk -f
mount -t ntfs -o ro /dev/sda2 /mnt/inspect
findmnt /mnt/inspect
ls -lah /mnt/inspect
df -h /mnt/inspect
umount /mnt/inspect
lsblk
```

The initial ntfs-3g mount failed because that filesystem type was unavailable. The ntfs driver worked, and findmnt showed the read-only flag. The top-level listing alone could not establish whether the disk held valuable data.

> **Destructive step:** I confirmed that I could discard the contents, verified the partition was unmounted and matched the device path, model and capacity before using **Wipe Disk**. Always verify your own target and backups first.

In **Disks → LVM-Thin**, I created the pool on the secondary SSD. The resulting volume group, thin pool and Proxmox storage entry were named `LAB-Storage`. I checked the saved result with `pvesm status`, `lvs` and `vgs`.

![LVM logical volumes showing both thin pools](images/storage.png)

| Pool | Capacity | Planned use |
| --- | ---: | --- |
| local-lvm | 140.87 GiB | Firewall, Windows and Ubuntu |
| LAB-Storage | 467.28 GiB | Monitoring and sandbox guests |
| **Total** | **608.15 GiB** | Before guest allocations |

The 124 MiB shown as free in the new volume group was space outside the thin pool. I used the pool size and utilization to assess guest capacity.
