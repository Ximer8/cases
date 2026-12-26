# 02 — Flat network rebuilt into isolated segments

[← Overview](../README.md) · [Live page section](https://cases.xmr-sec.lol/#network)

| | |
|---|---|
| Environment | MikroTik RouterOS v7 lab instance; the WAN address `10.0.2.15` is a hypervisor NAT lease |
| Tools | VLANs, interface lists, address lists, firewall filter and NAT, WireGuard, WinBox |
| Result | 6 VLAN segments, out-of-band management, WireGuard; 59 filter rules (**lab result**) |

Rule numbers below refer to the firewall screenshots in [Evidence](#evidence), so each
statement can be checked against the configuration.

## Problem

Before the change (screenshots):

- A single IP address on `ether1`; no internal segmentation.
- The factory firewall: the router protects itself, but traffic between internal hosts is
  not filtered.
- All management services enabled — API, API-SSL, FTP, SSH, Telnet, WinBox, WWW — with no
  source restriction.
- One account, `admin`.

In a flat network a compromised device — for example an IP camera with old firmware — can
reach every workstation and server, and the router's management plane is reachable from
every device.

## Design

### Segments

| VLAN | Interface | Subnet | Purpose |
|---|---|---|---|
| — | `ether2` | `10.10.10.0/24` | Out-of-band management (admin workstations) |
| 15 | `vlan15-mgmt` | `10.10.15.0/24` | Managed infrastructure: switches, access points, IPMI |
| 20 | `vlan20-users` | `10.10.20.0/24` | Workstations |
| 30 | `vlan30-guest` | `10.10.30.0/24` | Guest |
| 40 | `vlan40-iot` | `10.10.40.0/24` | Printers and cameras |
| 50 | `vlan50-mobile` | `10.10.50.0/24` | Mobile devices |
| 60 | `vlan60-servers` | `10.10.60.0/24` | Protected servers |
| — | `wg-remote` | `10.10.99.0/24` | WireGuard remote access |

All six VLANs are tagged on one trunk port (`ether3`); `ether1` is the WAN.

### Firewall model

1. Base chains accept established and related traffic, drop invalid packets, classify the
   rest by interface list (`MGMT`, `LAN`, `WAN`) or VLAN interface, and jump to a named chain.
2. Each named chain holds one segment's policy and ends with an explicit drop.
3. Base chains end with a default deny, so nothing is allowed by omission.
4. Hosts are referenced through address lists (`ADMIN_HOSTS`, `INTERNAL_NETS`,
   `IOT_PRINTERS`, `IOT_CAMERAS`, `SRV_WEB`, `SRV_FILE`, `SRV_NVR`), so adding a device does
   not require a rule change.

### Decisions

- **IoT devices may answer, never initiate.** Printers are reachable on printing ports only;
  cameras are reachable only by the video recorder. A compromised camera has nowhere to go
  and nothing to call home to.
- **Management is one-way.** Admin workstations reach every segment; no segment can open a
  connection towards management. Return traffic still works.
- **Guests cannot send outbound SMTP**, so an infected laptop on guest Wi-Fi cannot get the
  office's public address blacklisted.
- **All DNS is answered by the router.** Clients with a hard-coded resolver are redirected.

## Implementation

### Access to the router (input chain)

| Rules | Comment as configured | Action |
|---|---|---|
| 1–2 | Established, related / Invalid | accept / drop |
| 3–5 | Management segment / internet-facing / internal segments policy | jump by in-interface list `MGMT`, `WAN`, `LAN` |
| 6 | Default deny | drop |
| 7 | [MGMT] Admin workstations: full router access (`ADMIN_HOSTS`) | accept |
| 8–9 | [MGMT] DNS, DHCP | accept |
| 10 | [MGMT] Being inside the management VLAN is not enough | drop |
| 11–14 | [LAN] DNS (UDP and TCP 53), DHCP, ICMP rate-limited | accept |
| 15 | [LAN] No other router services exposed internally | drop |
| 16 | [WAN] WireGuard listener | accept |
| 17 | [WAN] Temporarily authorised admin (`ADMIN_REMOTE`) | accept |
| 18–19 | [KNOCK] Stage 1 (TCP 1101), stage 2 (TCP 1202, only from `KNOCK_1`) grants 15 minutes | add source to address list |
| 20 | [WAN] Router is closed from the internet | drop |

### Forwarding between segments

| Rules | Comment as configured | Action |
|---|---|---|
| 21–23 | FastTrack, followed by two uncommented rules | fasttrack / accept / drop |
| 24–25 | Anything heading into / leaving the management segment | jump |
| 26–28 | Traffic from IoT / to IoT / to protected servers | jump |
| 29–31 | Guest network / mobile devices / workstations | jump |
| 32 | Default deny | drop |

### Per-segment policy chains

| Segment | Allowed | Denied |
|---|---|---|
| Management (33–36) | Admin workstations (`ADMIN_HOSTS`) to every segment; managed devices to the internet for updates and NTP | Any connection into management from other networks; managed devices to user segments |
| IoT (37–42) | Printing on `IOT_PRINTERS` (RAW 9100, IPP 631, LPD 515) and SNMP status polling (UDP 161); RTSP to `IOT_CAMERAS` from `SRV_NVR` only; admin maintenance from `ADMIN_HOSTS` | Any connection initiated by an IoT device; everything else to or from IoT |
| Servers (43–47) | Admins: full access; HTTPS to `SRV_WEB`; SMB to `SRV_FILE` and the video archive on `SRV_NVR` from workstations only | All other access |
| Guest (48–52) | Internet | Internal networks; outbound SMTP; SMB and RDP towards the internet |
| Mobile (53–55) | Internet | Internal networks |
| Workstations (56–59) | Internet | Other internal networks (lateral movement); DNS to external resolvers |

### NAT

| Rules | Comment as configured |
|---|---|
| 0–1 | [DNS] All DNS queries are answered by the router, not by external resolvers (redirect UDP and TCP 53 from `LAN`) |
| 2 | [NAT] Published web application (dst-nat TCP 443 from `WAN`) |
| 3 | [NAT] Hairpin: internal users reach the public name of their own service (workstations to `10.10.60.10:443`) |
| 4 | [NAT] Masquerade to WAN |

### Router services and accounts

| Service | Port | Available from | State |
|---|---|---|---|
| SSH | 2200 | `10.10.10.0/24` | enabled |
| WinBox | 8291 | `10.10.10.0/24` | enabled |
| API | 8728 | `10.10.10.0/24` | enabled (used by the metrics exporter in case 03) |
| API-SSL | 8729 | — | disabled |
| Telnet | 23 | — | disabled |
| WWW, WWW-SSL | 80, 443 | — | disabled |
| FTP | 21 | — | inactive (greyed out) |

| Account | Group | Allowed address | Notes |
|---|---|---|---|
| `admin` | full | — | default account, disabled |
| `netadmin` | full | `10.10.10.0/24` | administrator account used instead of `admin` |
| `helpdesk` | noc | `10.10.10.0/24` | password marked expired (flag `E`): must be changed at first login |
| `monitor` | monitoring | `10.10.10.0/24` | metrics exporter account |

## Validation

- The configuration state before and after the change is captured in the screenshots below.
- In case 03, the alert *Blocked traffic towards management* reports 412 packets addressed to
  `10.10.10.0/24` dropped within five minutes — the management boundary was exercised in the
  lab and the drop was visible in monitoring.
- A reproducible connectivity test matrix is not published yet; see
  [Future improvements](#future-improvements).

## Result (lab)

- Six VLAN segments on one trunk, an out-of-band management network and a WireGuard network.
- 59 filter rules (57 of them commented): classification in the base chains, policy in
  named chains, an explicit drop at the end of each.
- IoT devices cannot initiate connections to other networks or the internet.
- Router services and accounts are limited to the out-of-band management subnet; the default
  `admin` account is disabled.
- **Known gap.** The forward jumps for traffic to IoT (27) and to protected servers (28) come
  before the guest (29) and mobile (30) jumps, and the printing, SNMP and HTTPS rules in
  those chains (38, 39 and 44) do not restrict the source. As configured, guest and mobile
  devices can reach the printers (TCP 9100, 631 and 515, UDP 161) and `SRV_WEB` on TCP 443,
  although their own policy chains deny internal networks. The fix is listed under
  [Future improvements](#future-improvements).

## Rollback and operational considerations

- **Safe Mode for remote changes.** RouterOS reverts changes made in Safe Mode if the session
  is lost — essential when editing input rules remotely. Take a `/system backup` and an
  `/export` before each change window and keep them off the router.
- **Jump order is policy.** Traffic is handled by the first matching jump rule. Adding a
  segment means adding a classifier rule in the right position and a policy chain — and then
  re-running the connectivity tests.
- **Port knocking is not authentication.** It is an emergency path that hides the router
  from casual scans; the sequence is visible to anyone who can observe the traffic. The knock
  ports and the SSH port in this lab are examples only.
- **Exporter access.** API 8728 is plaintext. API-SSL with a certificate, and an allowed
  address narrowed to the monitoring host, would reduce exposure of the `monitor` credentials.

## Evidence

### Before

![Single IP address on ether1 before segmentation](../assets/img/02-before-addresses.png)

*Before — a single address; no internal segmentation.*

![Factory default firewall rules](../assets/img/02-before-firewall.png)

*Before — factory firewall: the router is protected, internal traffic is not filtered.*

![All router services enabled](../assets/img/02-before-services.png)

*Before — Telnet, FTP, HTTP and the API open to the whole network.*

![Single admin account](../assets/img/02-before-users.png)

*Before — one shared account, reachable from anywhere.*

### After

![Input chain and forward classification rules 0–26](../assets/img/02-after-firewall-input.png)

*Router access (rules 1–20) and the start of forward classification (21–26).*

![Forward classification and per-segment policy rules 27–52](../assets/img/02-after-firewall-policy.png)

*Forward classification (27–32) and policy chains for management, IoT, servers and guests.*

![Policy rules 53–59 for mobile devices and workstations](../assets/img/02-after-firewall-segments.png)

*Policy chains for mobile devices and workstations (53–59).*

![Six VLAN interfaces on trunk port ether3](../assets/img/02-after-vlan.png)

*Six VLANs on one trunk port.*

![Addressing plan](../assets/img/02-after-addresses.png)

*Addressing plan: out-of-band and in-band management, user segments, servers, WireGuard.*

![Firewall address lists](../assets/img/02-after-address-lists.png)

*Address lists used by the rules instead of hard-coded addresses.*

![NAT rules](../assets/img/02-after-nat.png)

*DNS redirect, published service, hairpin and masquerade.*

![Restricted router services](../assets/img/02-after-services.png)

*Services limited to the management subnet; unused services disabled.*

![Router accounts bound to the management subnet](../assets/img/02-after-users.png)

*One account per role, each bound to the management subnet; default `admin` disabled.*

## Not published here

- The RouterOS configuration export and the network diagram listed as deliverables on the
  live page.
- Part of the lab but not shown in the screenshots: DNS-over-HTTPS for upstream
  resolution, scanner detection in the raw table, and the use of Safe Mode.

## Future improvements

- Close the guest and mobile gap described under [Result (lab)](#result-lab): limit rules
  38–39 to the workstation VLAN, as rules 45–46 already are, and decide whether `SRV_WEB`
  should be reachable from guest and mobile devices directly; then re-test from each segment
  and replace the screenshots.
- Publish a sanitised `/export` and a network diagram.
- Add a connectivity test matrix: from each segment, attempt connections to every other
  segment, to the router and to the internet (for example with `nc -zv` or `nmap`), and
  record expected versus actual results.
- Move the exporter to API-SSL and narrow the `monitor` account to the monitoring host.
- Add comments to the two uncommented forward rules (22–23).
