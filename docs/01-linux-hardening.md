# 01 — Linux server hardening with a measured result

[← Overview](../README.md) · [Live page section](https://cases.xmr-sec.lol/#hardening)

| | |
|---|---|
| Environment | Ubuntu Server virtual machine in an isolated lab |
| Tools | Lynis, nftables, fail2ban, auditd, AIDE, unattended-upgrades, sysctl |
| Result | Lynis hardening index 59 → 84 (**lab result**) |

## Problem

The starting point is what many hosting providers hand over after "deploy": password
authentication on SSH port 22, root login permitted, no firewall, automatic security updates
switched off, and no audit trail or file-integrity checks.

What the screenshots show for the lab machine before the change:

- Lynis hardening index **59**, 255 tests performed.
- `sshd` listening on all IPv4 and IPv6 addresses (`0.0.0.0:22`, `[::]:22`). The only other
  listeners are the `systemd-resolved` stub resolvers on loopback.

## Design

The baseline addresses the two failure modes behind most compromised servers — password
authentication on SSH and unpatched software — and then adds detection.

| Area | Control | Purpose |
|---|---|---|
| Remote access | Key-only SSH, root login disabled, limited authentication attempts, forwarding disabled | Removes password guessing; limits what a stolen session can reach |
| Network exposure | Default-deny firewall with an explicit allow list | Only intended services are reachable |
| Brute force | fail2ban on exposed services | Throttles and records repeated failures |
| Patching | Unattended security upgrades, verified to run | Known vulnerabilities are closed without manual work |
| Kernel | sysctl: ICMP redirects, source routing, ASLR, restricted kernel pointers | Disables legacy network behaviour; makes exploitation harder |
| Accountability | auditd rules on `passwd`, `shadow`, `sudoers`, `sshd_config` and root command execution | Records changes to identity and SSH configuration, and what root ran |
| Integrity | AIDE | Detects unexpected changes to system files |
| Local policy | Password policy, restricted cron and compilers | Limits what an unprivileged foothold can do |

## Implementation

The controls above were applied to the lab VM as a scripted baseline. The script and the
resulting configuration files are not published in this repository (see
[Not published here](#not-published-here)).

## Validation

- Lynis was run again after the baseline was applied.
- Listening sockets were reviewed with `ss` to confirm that only intended services listen on
  a network address.

The commands below re-check each control on a host with the baseline applied. They are
provided for reproducibility; their output is not part of this repository.

```bash
# SSH: effective configuration
sudo sshd -T | grep -Ei '^(passwordauthentication|permitrootlogin|maxauthtries|allowtcpforwarding|x11forwarding) '
# Firewall: default-deny policy and allow list
sudo nft list ruleset
# fail2ban: jail status
sudo fail2ban-client status sshd
# Updates: timers and a dry run
systemctl list-timers 'apt-daily*'
sudo unattended-upgrade --dry-run --debug
# Kernel parameters
sysctl net.ipv4.conf.all.accept_redirects net.ipv4.conf.all.send_redirects \
       net.ipv4.conf.all.accept_source_route kernel.randomize_va_space kernel.kptr_restrict
# auditd: loaded rules
sudo auditctl -l
# File integrity
sudo aide --check --config /etc/aide/aide.conf
# Exposure and re-audit
sudo ss -tulpn
sudo lynis audit system
```

## Result (lab)

| | Before | After |
|---|---|---|
| Lynis hardening index | 59 | **84** |
| Tests performed | 255 | 267 |
| Listening on a network address | `sshd` :22 (IPv4, IPv6) | `sshd` :22 (IPv4, IPv6) |
| Listening on loopback only | `systemd-resolved` :53 | `systemd-resolved` :53, Postfix :25 |

Lynis runs some tests only when the related software is present, so the second run
performed 12 more tests than the first. The index therefore shows direction and coverage; it
is not a like-for-like score and not a compliance result.

## Rollback and operational considerations

- **Lock-out risk.** Change SSH and firewall settings with an existing session kept open,
  validate with `sshd -t` (and `nft -c -f <file>` for nftables) before reloading, and keep
  console access (the hypervisor console in a lab) until a new key-based login works.
- **Per-item rollback.** The case-study page states that each change is delivered with what
  changed, why, and how to roll it back. Keeping changes in drop-in files
  (`/etc/ssh/sshd_config.d/`, `/etc/sysctl.d/`, `/etc/audit/rules.d/`) makes each item
  reversible by removing one file and reloading the service.
- **AIDE baseline.** Initialise the AIDE database after the baseline is applied and update
  it after planned changes; otherwise every patch looks like an integrity violation.
- **Automatic updates.** Decide on automatic reboots and a maintenance window, and verify
  with a dry run rather than assuming the package works.
- **Postfix.** The local MTA listens on loopback only; it should stay that way unless the
  host is meant to receive mail.

## Evidence

![Lynis on the default installation: hardening index 59, 255 tests; sshd listening on all addresses](../assets/img/01-hardening-before.png)

*Before — default installation: hardening index 59 (255 tests); `sshd` listening on
`0.0.0.0:22` and `[::]:22`.*

![Lynis after the baseline: hardening index 84, 267 tests; Postfix bound to loopback](../assets/img/01-hardening-services.png)

*After — hardening index 84 (267 tests); Postfix bound to loopback; `sshd` is the only
service listening on a network address.*

[`01-hardening-after.png`](../assets/img/01-hardening-after.png) is a cropped capture of the
same "after" output.

## Not published here

- The hardening script and configuration files.
- Full Lynis reports (`/var/log/lynis-report.dat`) for both runs.

## Future improvements

- Publish the baseline as code (for example an Ansible role or a shell script) with
  sanitised configuration files, and make it idempotent.
- Run both audits with the same Lynis version and profile and attach the full reports.
- Turn the validation commands above into automated checks (for example Goss or InSpec)
  that can run in CI against a disposable VM.
- Restrict SSH to a management interface or VPN instead of all addresses.
