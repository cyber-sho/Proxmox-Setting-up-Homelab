# Phase 4 · Testing LAN firewall rules in OPNsense

[Project overview](README.md) · [Earlier steps · DHCP and local DNS](04-opnsense-dns.md)

**27 December 2026 · Updated through step 4.8.23**

After reconnecting WAN, I verified web access from Windows 11. Direct UDP queries to two external resolvers timed out while OPNsense answered the same query. Live View showed exactly which rule handled each request.

[Current LAN rule order](#lan-rules-in-order-after-the-change) · [WAN setup](#connecting-the-wan-with-limited-web-access) · [DNS and web tests](#tracing-dns-and-web-access-from-windows) · [Default-deny test](#default-deny-test) · [Backup inventory](#backup-inventory)

## Firewall aliases and the existing LAN policy

### 4.6.1–4.6.3 · Verify the active tables

I created two aliases under Firewall → Aliases, applied the changes and checked each entry under Firewall → Diagnostics → Aliases. WIN11_CLIENT refers to the reserved address 10.0.10.10. The alias identifies an IP address, so it cannot authenticate a device or user.

I grouped 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16 in RFC1918_NETWORKS. All three lab gateway addresses fall inside the first range. A later block using this alias will need explicit exceptions for essential services.

### 4.7.1–4.7.2 · Review the starting policy

I found broad LAN pass rules for IPv4 and IPv6. The automatic rules included DHCP, ICMPv6, WAN source filters and LAN web access on TCP 80 and 443. I kept both broad passes enabled for the initial tests and left WAN disconnected.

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

## Private network restrictions

### 4.7.20–4.7.21 · Check the action before applying

The description said `BLOCK - LAN to Private Networks`, but the action was still set to **Pass**. I changed it to **Block** before applying the rule. I enabled Quick and logging for inbound IPv4 traffic from `LAN network` to `RFC1918_NETWORKS` on any protocol and port.

The alias includes my LAN gateway. I placed the block below the four custom rules so that DNS, authorized HTTPS and gateway ping would still work. I put it above the broad IPv4 pass so it would see private destinations first.

### 4.7.22–4.7.23 · Compare Windows results with Live View

From `WIN11-CLIENT` I repeated the same three tests before and after applying the block.

```powershell
ping -4 10.0.10.1
ping -4 10.0.20.1
ping -4 10.0.30.1
```

| Firewall address | Before | After | Live View label observed during testing |
| --- | --- | --- | --- |
| LAN · `10.0.10.1` | Replied | 4/4 replies | ALLOW - LAN ICMP to Gateway |
| MONITORING · `10.0.20.1` | Replied | 0/4 replies | BLOCK - LAN to Private Networks |
| SANDBOX · `10.0.30.1` | Replied | 0/4 replies | BLOCK - LAN to Private Networks |

In **Firewall → Log Files → Live View**, I filtered by source `10.0.10.10` and protocol name `ICMP`. Both blocked destinations appeared under the private network rule. All three addresses belong to OPNsense. Testing traffic between guests on different bridges remains a separate task.

## LAN rule order before WAN access

### 4.7.24–4.7.27 · Remove broad permissions in stages

I reviewed the seven LAN interface rules, disabled the IPv6 pass and retested IPv4 services. I then disabled the IPv4 pass. I kept both rules available for rollback. Automatic rules, including DHCP exceptions, remain separate.

| Order | Action | Source | Destination | Traffic |
| --- | --- | --- | --- | --- |
| 1 | Pass | LAN network | LAN address | IPv4 TCP/UDP 53 |
| 2 | Pass | WIN11_CLIENT | LAN address | IPv4 TCP 443 |
| 3 | Block | LAN network | This Firewall | IPv4 TCP 443 |
| 4 | Pass | LAN network | LAN address | IPv4 ICMP Echo Request |
| 5 | Block | LAN network | RFC1918_NETWORKS | All IPv4 |
| 6 | Pass (disabled) | LAN network | Any | All IPv4 |
| 7 | Pass (disabled) | LAN network | Any | All IPv6 |

### 4.7.28 · Retest services with both broad passes disabled

```powershell
Test-NetConnection 10.0.10.1 -Port 443
ping -4 10.0.10.1
ipconfig /flushdns
nslookup WIN11-CLIENT.internal 10.0.10.1
nslookup 10.0.10.10 10.0.10.1
ping -4 10.0.20.1
ping -4 10.0.30.1
ipconfig /renew
ipconfig /all
```

| Check | Result |
| --- | --- |
| Management port | TCP 443 connected from `10.0.10.10` to `10.0.10.1` |
| ICMP | LAN returned four replies. MONITORING and SANDBOX each timed out four times. |
| DNS | Forward and reverse lookups agreed on `WIN11-CLIENT.internal` and `10.0.10.10`. |
| DHCP | Windows renewed its lease and retained `10.0.10.10/24`, suffix `internal` and gateway, DHCP and DNS server `10.0.10.1`. |

## Default-deny test

### 4.7.29 · Identify the rule behind a timeout

I chose `192.0.2.1` from the TEST-NET-1 documentation range because it falls outside my private network alias. I left WAN disconnected and filtered Live View for source `10.0.10.10` and destination `192.0.2.1`.

```powershell
ping -4 192.0.2.1
Test-NetConnection 192.0.2.1 -Port 443
```

All four pings timed out and PowerShell returned `TcpTestSucceeded: False`. With WAN disconnected, the Windows output alone could not establish the cause. Live View recorded inbound LAN **block** entries for both ICMP and TCP under **Default deny / state violation rule**. The earlier private-address tests had matched the named RFC 1918 block instead.

### 4.7.30 · Save the post-hardening configuration

I saved the 97 KB post-hardening export while WAN was disconnected.

## Connecting the WAN with limited web access

### 4.8.1–4.8.12 · Review the WAN and translation rules

The upstream router uses private IPv4 addresses. On WAN I cleared Block private networks, kept Block bogon networks enabled and retained DHCP for IPv4. I set the IPv6 configuration type to None. I found no custom WAN or floating passes, destination NAT entries or one-to-one mappings. Automatic source NAT translated outbound IPv4 traffic to the WAN address.

### 4.8.13–4.8.16 · Correct the destination before applying

I created WEB_PORTS with ports 80 and 443. The first draft selected RFC1918_NETWORKS as the destination. That would match the same private ranges already blocked above it. I checked Invert Destination and verified the exclamation mark in the saved rule.

I added a logged Quick pass for inbound LAN IPv4 TCP from WIN11_CLIENT, any source port, to ! RFC1918_NETWORKS on WEB_PORTS. This permits TCP on those ports outside the alias. It does not identify the application using them.

### LAN rules in order after the change

| Order | Action | Source | Destination | Traffic |
| --- | --- | --- | --- | --- |
| 1 | Pass | LAN network | LAN address | IPv4 TCP/UDP 53 |
| 2 | Pass | WIN11_CLIENT | LAN address | IPv4 TCP 443 |
| 3 | Block | LAN network | This Firewall | IPv4 TCP 443 |
| 4 | Pass | LAN network | LAN address | IPv4 ICMP Echo Request |
| 5 | Block | LAN network | RFC1918_NETWORKS | All IPv4 |
| 6 | Pass | WIN11_CLIENT | `! RFC1918_NETWORKS` | IPv4 TCP WEB_PORTS (80, 443) |
| 7 | Pass (disabled) | LAN network | Any | All IPv4 |
| 8 | Pass (disabled) | LAN network | Any | All IPv6 |

### 4.8.17–4.8.18C · Explain two active gateways

After saving the pre-internet export, I reconnected VM 100’s net0 on vmbr0. System → Routes → Status showed one default per address family on vtnet0. WAN_DHCP served IPv4 and WAN_GW served IPv6. I left both gateway entries unchanged.

Under Interfaces → Settings I selected Turn off IPv6. I confirmed the generated IPv6 block under Floating rules. I still need to test IPv6 traffic between hosts.

## Tracing DNS and web access from Windows

### 4.8.19 · Verify the resolver and client address

```powershell
ipconfig /all
nslookup google.com
nslookup google.com 10.0.10.1
```

Windows retained 10.0.10.10/24 with 10.0.10.1 as gateway, DHCP server and DNS server. Both queries returned the same A and AAAA records. Receiving an AAAA record over IPv4 tells me nothing about IPv6 reachability.

In Firewall → Log Files → Live View I combined LAN, source 10.0.10.10 and destination port 53. UDP requests to 10.0.10.1 matched ALLOW - LAN to OPNsense DNS.

### 4.8.20 · Match the connection tests to the web rule

```powershell
Test-NetConnection google.com -Port 80
Test-NetConnection google.com -Port 443
```

Both TCP tests succeeded. Google and Microsoft loaded over HTTPS in Edge. I repeated both tests against the IPv4 address returned during this session and filtered Live View by that destination and the Windows source.

Live View showed two TCP passes labelled `ALLOW - WIN11 CLIENT to Internet Web Services`. The port values were truncated in the log capture. PowerShell confirmed each port separately.

### 4.8.21 · Retest HTTPS management after reconnection

```powershell
Test-NetConnection 10.0.10.1 -Port 443
Test-NetConnection 10.0.20.1 -Port 443
Test-NetConnection 10.0.30.1 -Port 443
```

Only the LAN address accepted the connection. Live View showed ALLOW - WIN11 CLIENT to OPNsense HTTPS for LAN and BLOCK - Unauthorized LAN HTTPS Management for both MONITORING and SANDBOX. The earlier management rule handled these attempts before the general private network block.

## Which rule caused each timeout?

### 4.8.21A · Compare ICMP with HTTPS

I replaced the port filter with protoname is ICMP. Four pings to 10.0.10.1 returned four replies under ALLOW - LAN ICMP to Gateway. All four requests to each of the other two firewall addresses timed out.

| OPNsense address | Ping replies | ICMP rule label |
| --- | ---: | --- |
| LAN · `10.0.10.1` | 4/4 | ALLOW - LAN ICMP to Gateway |
| MONITORING · `10.0.20.1` | 0/4 | BLOCK - LAN to Private Networks |
| SANDBOX · `10.0.30.1` | 0/4 | BLOCK - LAN to Private Networks |

### 4.8.22 · Compare direct DNS with the local resolver

```powershell
nslookup google.com 8.8.8.8
nslookup google.com 1.1.1.1
nslookup google.com 10.0.10.1
```

Both external queries timed out. The local resolver returned an answer. Filtering LAN traffic from 10.0.10.10 by destination port 53 showed why.

| Resolver | UDP 53 | Live View label |
| --- | --- | --- |
| `8.8.8.8` and `1.1.1.1` | Block | Default deny / state violation rule |
| `10.0.10.1` | Pass | ALLOW - LAN to OPNsense DNS |

## Backup inventory

### 4.8.23 · Save the configuration after testing

| Private export | Date | Size |
| --- | --- | ---: |
| `OPNsense_Phase4_PreConfig_Backup.xml` | 22 Dec 2026 | 81 KB |
| `OPNsense_Phase4_PreHardening_Backup.xml` | 23 Dec 2026 | 90 KB |
| `OPNsense_Phase4_PostHardening_Backup.xml` | 23 Dec 2026 | 97 KB |
| `OPNsense_Phase4_PreInternet_Backup.xml` | 27 Dec 2026 | 101 KB |
| `OPNsense_Phase4_PostInternet_Backup.xml` | 27 Dec 2026 | 101 KB |

I kept the five XML exports and passwords private. The inventory confirms the downloads. Encryption and restoration remain unverified.

## Remaining checks

- Confirm a fresh administrative login and test management denial from a second LAN client.
- Test known services on guests behind MONITORING and SANDBOX. The tests above target OPNsense itself. Check the home network and Proxmox management separately.
- Verify IPv6 enforcement with live traffic. Test TCP DNS and encrypted DNS separately from UDP 53.
- Verify backup encryption and test restoration in an isolated environment.
