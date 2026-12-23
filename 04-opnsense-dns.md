# Phase 4 · OPNsense DHCP and local DNS

[Project overview](README.md) · [Previous phase](03-windows.md)

**22 December 2026 · Through step 4.5.15**

Windows received the address I reserved, but DNS failed in both directions. I queried Dnsmasq and Unbound separately on the firewall. Dnsmasq answered correctly, so I kept the reservation and changed how Unbound handled the two local zones.

## 4.1–4.4 · Prepare the firewall

I signed in to OPNsense over HTTPS from Windows 11 and downloaded an encrypted configuration backup without RRD statistics. I confirmed the 81 KB download and kept the XML and password private. A restore test is still pending.

I checked the firewall name (`FW-OPNsense.internal`), time zone (`America/Edmonton`) and local DNS settings. I kept WAN disconnected. External time synchronization remains unverified.

| Interface | Device | Bridge | Role |
| --- | --- | --- | --- |
| wan | vtnet0 | vmbr0 | WAN, disconnected |
| lan | vtnet1 | vmbr1 | LAN |
| opt1 | vtnet2 | vmbr2 | Renamed MONITORING |
| opt2 | vtnet3 | vmbr3 | Renamed SANDBOX |

## 4.5.1–4.5.5 · Reserve the Windows address

In **Services → Dnsmasq DNS & DHCP → Hosts**, I matched the Windows VirtIO adapter’s MAC address to `WIN11-CLIENT.internal` and reserved `10.0.10.10`. The LAN pool runs from `10.0.10.100` to `10.0.10.200`.

After renewing the lease, I checked `ipconfig /all`. Windows had DHCP enabled, a 24-hour lease for the reserved address, the suffix `internal` and the same gateway, DHCP server and DNS server at `10.0.10.1`.

## 4.5.6–4.5.9 · Isolate the failure

I tried both lookups from Windows. The forward query returned SERVFAIL and the reverse query returned NXDOMAIN. Specifying port 53053 from Windows produced the same errors. To check each service directly, I ran these commands on OPNsense.

```sh
sockstat -4 -l -p 53,53053
drill -p 53053 WIN11-CLIENT.internal @127.0.0.1 A
drill -p 53053 10.10.0.10.in-addr.arpa @127.0.0.1 PTR
drill -p 53 WIN11-CLIENT.internal @127.0.0.1 A
drill -p 53 10.10.0.10.in-addr.arpa @127.0.0.1 PTR
```

Both services were listening on TCP and UDP. Using loopback kept the client network path out of the comparison.

| Local listener | Forward (A) | Reverse (PTR) |
| --- | --- | --- |
| Dnsmasq, port 53053 | 10.0.10.10 | WIN11-CLIENT.internal |
| Unbound, port 53 before change | SERVFAIL | NXDOMAIN |
| Unbound, port 53 after change | 10.0.10.10 | WIN11-CLIENT.internal |

## 4.5.10–4.5.14 · Forward the local zones

The custom forwarding table in **Services → Unbound DNS → Query Forwarding** was empty. I added and enabled two entries, left **Forward first** and **Use System Nameservers** unchecked, then saved and applied the changes.

| Domain | Server IP | Port | Purpose |
| --- | --- | --- | --- |
| `internal` | 127.0.0.1 | 53053 | Resolve local hostnames |
| `10.0.10.in-addr.arpa` | 127.0.0.1 | 53053 | Resolve addresses on the LAN /24 |

![Two enabled zone forwarding entries in Unbound](images/dns-forwarding.png)

I repeated both port 53 commands on the firewall. Each returned `NOERROR` with one correct answer.

## 4.5.15 · Verify from Windows

```bat
ipconfig /flushdns
nslookup WIN11-CLIENT.internal 10.0.10.1
nslookup 10.0.10.10 10.0.10.1
ping -4 FW-OPNsense.internal
```

The Windows client resolved its name to `10.0.10.10` and that address back to `WIN11-CLIENT.internal` through Unbound on the standard DNS port.

![Windows forward and reverse lookups after the change](images/dns-validation.png)

The firewall replied to all four pings by hostname with 0% packet loss and a maximum round-trip time of 1 ms.

![Four successful replies from the firewall](images/firewall-ping.png)

I did not retest direct Windows queries to port 53053. The normal client path through port 53 works. My next step is to define firewall aliases, configure access rules and test network isolation before connecting WAN.
