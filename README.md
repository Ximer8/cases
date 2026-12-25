# Infrastructure & Security Case Studies

Three lab case studies — Linux server hardening, MikroTik network segmentation, and
Prometheus/Grafana monitoring — each documented from the starting state to verified evidence.

**Live portfolio:** <https://cases.xmr-sec.lol/> — served by GitHub Pages from `index.html`
in this repository.

## About

I am Yevhenii, a DevSecOps engineer working on Linux infrastructure and networks. My
production work lives in private repositories for confidentiality and security reasons, so
none of it is shown here. These case studies are independent demonstration labs, built from
scratch to show the same approach on infrastructure that can be published: measure the
starting state, change what reduces risk, and keep evidence of the result.

> [!NOTE]
> **All results are lab results.** Screenshots come from isolated lab machines. Addresses are
> private lab ranges (RFC 1918 and a hypervisor NAT network). No client, employer or
> production data is included.

## Case studies

| # | Case | Objective | Key engineering decisions | Lab result | Write-up |
|---|------|-----------|---------------------------|------------|----------|
| 01 | Linux server hardening | Take a default Ubuntu Server installation to a measured baseline | Key-only SSH; default-deny firewall; audit and file-integrity monitoring; re-audit after the change | Lynis hardening index **59 → 84** | [docs/01-linux-hardening.md](docs/01-linux-hardening.md) |
| 02 | Network segmentation (MikroTik RouterOS) | Replace a flat network with isolated segments and lock down the router | Six VLANs on one trunk; traffic classified once, then handled by a per-segment policy chain ending in an explicit drop; IoT may answer but never initiate; management reachable one way only | 6 VLAN segments, out-of-band management, WireGuard; 59 filter rules | [docs/02-network-segmentation.md](docs/02-network-segmentation.md) |
| 03 | Monitoring and alerting | Metrics and alerts that point at a cause, with enough context to act | Prometheus and Grafana in Docker Compose; router metrics over the RouterOS API with a dedicated restricted account; alerts carry context and a dashboard link | Host and router dashboards; alerts delivered to Telegram | [docs/03-monitoring-alerting.md](docs/03-monitoring-alerting.md) |

Each write-up follows the same structure — problem → design → implementation → validation →
result → rollback and operational considerations — and ends with what is not published and
what would be improved next.

## 01 — Linux server hardening

- **Problem:** a fresh Ubuntu Server installation scored 59 on the Lynis hardening index
  (255 tests). SSH listened on all addresses; there was no host firewall, audit trail or
  file-integrity checking.
- **Design:** one baseline covering remote access, network exposure, patching, kernel
  parameters, accountability and integrity.
- **Implementation:** key-only SSH with root login disabled; default-deny nftables firewall;
  fail2ban; verified unattended upgrades; sysctl hardening; auditd rules for identity and SSH
  files; AIDE; password policy; restricted cron and compilers.
- **Validation:** Lynis re-run; listening sockets reviewed with `ss`.
- **Result (lab):** hardening index 59 → 84. SSH is the only service listening on a
  non-loopback address. The number of tests changed (255 → 267), so the index is a
  direction indicator rather than a like-for-like score.
- **Rollback / operations:** each change is documented with how to roll it back; SSH and
  firewall changes need an open session and console access as a fallback against lock-out.

Evidence: [before](assets/img/01-hardening-before.png) ·
[after](assets/img/01-hardening-services.png) · [write-up](docs/01-linux-hardening.md)

## 02 — Network segmentation on MikroTik RouterOS

- **Problem:** one network, the factory firewall, every router service enabled for every
  host, and a single shared `admin` account.
- **Design:** six VLANs (management, workstations, guest, IoT, mobile, servers) on one trunk,
  plus an out-of-band management port and a WireGuard network. Base chains classify traffic;
  named chains hold each segment's policy and end in an explicit drop.
- **Implementation:** 59 filter rules using interface and address lists; DNS forced to the
  router; router services restricted to the management subnet; SSH moved to a non-standard
  port; Telnet and web interfaces disabled; one account per role, each bound to the
  management subnet; default `admin` disabled; two-stage port knock for emergency access.
- **Validation:** configuration state captured before and after; a lab alert in case 03
  shows traffic towards the management segment being dropped.
- **Result (lab):** IoT devices cannot initiate connections to other networks or the
  internet; the management segment cannot be reached from other networks; router services
  and accounts are limited to the out-of-band management subnet.
- **Rollback / operations:** remote changes are made in Safe Mode, which RouterOS reverts if
  the session is lost; jump order is part of the policy, so a new segment needs both a
  classifier rule and a policy chain.

Evidence: [before](assets/img/02-before-firewall.png) ·
[policy chains](assets/img/02-after-firewall-policy.png) ·
[VLANs](assets/img/02-after-vlan.png) · [write-up](docs/02-network-segmentation.md)

## 03 — Monitoring and alerting

- **Problem:** monitoring is either absent or so noisy that alerts are muted.
- **Design:** Prometheus and Grafana in Docker Compose; node_exporter for the host; router
  metrics over the RouterOS API using a dedicated account with no write access; alert
  messages that state what fired, where, since when, and link to the dashboard.
- **Implementation:** host dashboard (CPU, memory, storage), router dashboard (traffic per
  segment, firewall rule hits, interface errors, pending updates), Grafana alerting to
  Telegram.
- **Validation:** a test notification and a lab alert for blocked traffic towards the
  management segment (412 packets in five minutes) were delivered to Telegram.
- **Result (lab):** host and router metrics on dashboards; end-to-end alert delivery.
- **Rollback / operations:** the exporter account is read-only, so monitoring can observe the
  router but not change it; its credentials still need rotating like any other secret;
  alert rules need severity labels and an explicit time zone.

Evidence: [system](assets/img/03-grafana-system.jpeg) ·
[router dashboard](assets/img/03-readonly-account.png) ·
[alert](assets/img/03-telegram-alert.png) · [write-up](docs/03-monitoring-alerting.md)

## Not included in this repository

The live page refers to artefacts that are not published here. They are listed so that
nothing is implied:

- Case 01: the hardening script and configuration files, and full Lynis reports.
- Case 02: the RouterOS configuration export and the network diagram.
- Case 03: the Docker Compose stack, Prometheus configuration, alert rules and dashboard JSON.
- Part of the lab but not shown in the published screenshots: DNS-over-HTTPS
  upstream, raw-table scanner detection, use of Safe Mode, Loki log collection, e-mail
  alert delivery, and the read-only policy of the exporter's user group.

Planned improvements are listed at the end of each write-up.

## Related projects

- [Grafana-allert-in-whatsapp](https://github.com/Ximer8/Grafana-allert-in-whatsapp) —
  a small bridge that forwards Grafana alerts to WhatsApp, with tests that use mocked
  delivery.
- [linux-permissions](https://github.com/Ximer8/linux-permissions) — an educational
  `chmod` permission calculator
  ([live page](https://ximer8.github.io/linux-permissions/)).

## Repository layout

```text
index.html        Case-study page published with GitHub Pages
assets/img/       Screenshots used as evidence (lab environment only)
docs/             One write-up per case, with the evidence embedded
CNAME             Custom domain for GitHub Pages
.nojekyll         Serve files as-is, without Jekyll processing
```

To view the page locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Confidentiality

Everything here was built for publication. Lab-specific values visible in screenshots — such
as port-knocking ports and the non-standard SSH port — are examples and must not be reused
in a real environment.

## License

[MIT](LICENSE)
