# Phase 4 · Testing LAN firewall rules in OPNsense

[Project overview](README.md) · [Earlier steps · DHCP and local DNS](04-opnsense-dns.md)

**23 December 2026 · Verified through step 4.7.19**

## Firewall aliases and the existing LAN policy

### 4.6.1–4.6.3 · Verify the active tables

I created two aliases under Firewall → Aliases, applied the changes and checked each entry under Firewall → Diagnostics → Aliases. WIN11_CLIENT refers to the reserved address 10.0.10.10. The alias identifies an IP address, so it cannot authenticate a device or user.

I grouped 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16 in RFC1918_NETWORKS. All three lab gateway addresses fall inside the first range. A later block using this alias will need explicit exceptions for essential services.

### 4.7.1–4.7.2 · Review the starting policy

I found broad LAN pass rules for IPv4 and IPv6. The automatic rules included DHCP, ICMPv6, WAN source filters and LAN web access on TCP 80 and 443. I kept both broad passes enabled during testing and left WAN disconnected.

## Which rule allowed the connection?

### 4.7.3–4.7.5 · Check DNS against the rule label

I added a logged Quick pass on LAN for IPv4 TCP/UDP from LAN network to LAN address on port 53. I moved it above the broad IPv4 pass so the specific rule would match first. Live View confirmed UDP port 53 matched `ALLOW - LAN to OPNsense DNS`. TCP DNS remains untested. Windows still resolved its own name, its reverse record and the firewall hostname.

```powershell
nslookup WIN11-CLIENT.internal 10.0.10.1
nslookup 10.0.10.10 10.0.10.1
nslookup FW-OPNsense.internal 10.0.10.1
```

### 4.7.6–4.7.8 · Investigate a successful HTTPS test

I placed a logged IPv4 TCP pass from WIN11_CLIENT to LAN address on port 443 below DNS and above the broad passes. PowerShell reported success and the login page opened. I filtered Live View by source 10.0.10.10 and destination port 443 to see which rule allowed it.

```powershell
Test-NetConnection -ComputerName 10.0.10.1 -Port 443
```

The log showed `anti-lockout rule`. The first test established reachability, but I still needed to verify the custom rule.

## Testing the HTTPS management policy

### 4.7.9–4.7.13 · Preserve access and repeat the test

I opened the OPNsense console for VM 100 in Proxmox and located option 13, Restore a backup. I downloaded a separate 90 KB pre-hardening configuration. I kept both exports private. I have yet to test a restore.

With console access available, I checked Disable administration anti-lockout rule under Firewall → Settings → Advanced. I repeated the TCP test from 10.0.10.10. It succeeded again, and the log now identified the custom rule.

### 4.7.14–4.7.16 · Check allowed and blocked destinations

Below that exception, I added a logged Quick block from LAN network to This Firewall on IPv4 TCP 443. I kept it above the broad IPv4 pass. I tested the addresses separately because the firewall hostname resolves to all three.

```powershell
Test-NetConnection 10.0.10.1 -Port 443
Test-NetConnection 10.0.20.1 -Port 443
Test-NetConnection 10.0.30.1 -Port 443
```

The LAN address accepted TCP 443. MONITORING and SANDBOX both answered ping but failed the TCP test. Local DNS still returned 10.0.10.10 for WIN11-CLIENT.internal.

## Checking the block and preserving gateway ping

Live View showed `ALLOW - WIN11 CLIENT to OPNsense HTTPS` for LAN and `BLOCK - Unauthorized LAN HTTPS Management` for SANDBOX. I could verify the MONITORING failure from Windows alone.

These tests targeted the firewall’s own addresses from one Windows VM. To verify that other LAN clients cannot reach the management page, I still need to test 10.0.10.1 from a second LAN address.

### 4.7.17–4.7.19 · Preserve gateway diagnostics

I added a logged Quick pass for IPv4 ICMP Echo Request from LAN network to LAN address. I placed it below the HTTPS block and above the broad IPv4 pass. In Live View I filtered by source 10.0.10.10, destination 10.0.10.1 and protocol name ICMP.

```powershell
ping -4 10.0.10.1
```

Windows received all four replies with 0% loss and a maximum round-trip time of 2 ms. Live View showed `ALLOW - LAN ICMP to Gateway`.

### 4.7.20 · Planned private network restriction

I plan to place a logged IPv4 block from LAN network to RFC1918_NETWORKS after the four custom rules and before the broad IPv4 pass. I have yet to apply or test this block. IPv6 policy, traffic between guests on different networks and home network protection remain separate tests. WAN stays disconnected.
