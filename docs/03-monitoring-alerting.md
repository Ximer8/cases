# 03 — Monitoring that tells you something useful

[← Overview](../README.md) · [Live page section](https://cases.xmr-sec.lol/#monitoring)

| | |
|---|---|
| Environment | Docker Compose on a lab host; the MikroTik router from [case 02](02-network-segmentation.md) |
| Tools | Prometheus, Grafana, node_exporter, a RouterOS API exporter, Grafana alerting, Telegram |
| Result | Host and router dashboards; alerts delivered end-to-end (**lab result**) |

## Problem

Monitoring usually fails in one of two ways: nothing is watched, or everything is watched
and the alert channel is muted within a week. Either way, nobody learns about a problem
from the monitoring.

## Design

- **Stack.** Prometheus and Grafana in Docker Compose, with datasources and dashboards
  provisioned from files so the stack can be rebuilt instead of clicked together.
- **Host metrics.** node_exporter, scraped by Prometheus.
- **Network metrics.** Collected from the router over the RouterOS API (not SNMP) with a
  dedicated `monitor` account that has read rights only and may log in only from the
  management subnet. A monitoring system holds credentials to everything, which makes it a
  target; it should be able to observe the infrastructure but not change it.
- **Alerts.** Grafana alerting to Telegram. Each message states what fired, where, the
  severity, since when, and links to the dashboard and to a pre-filled silence.

What is watched, and why:

| Signal | Why it matters |
|---|---|
| Filesystem usage and its trend | A disk at 60 % that has grown for three days matters more than one stable at 85 % |
| Memory behaviour — committed memory against the limit, slab growth, swapping | Explains why a service was killed; the "used" figure alone does not |
| Disk latency and queue depth | Slow storage shows up here before anyone reports a slow system |
| Throughput and errors per interface and VLAN | A network problem gets a location instead of one aggregate number |
| Firewall rule hits | Shows segmentation working — or being probed |

## Implementation

What the screenshots show:

- **Host dashboard** — the community *Node Exporter Full* dashboard (Prometheus datasource,
  job `node`, instance `node-exporter:9100`): pressure, CPU, load, RAM, swap and root
  filesystem usage, plus the memory and storage panels below.
- **Router dashboard** — *MikroTik office-gw — segmented network*: uptime, CPU, memory,
  active connections, routes, a pending RouterOS update, traffic received and transmitted
  per segment, firewall rule hits, and interface errors and drops.
- **Exporter account** — `monitor` in its own `monitoring` group, allowed only from
  `10.10.10.0/24` (see the user list in [case 02](02-network-segmentation.md#router-services-and-accounts)).
- **Alerts in Telegram** — a test notification and the alert *Blocked traffic towards
  management*.

## Validation

- A test notification (*TestAlert*) was delivered to Telegram.
- The alert *Blocked traffic towards management* fired in the lab: "Firewall dropped 412
  packets addressed to 10.10.10.0/24 in the last 5 minutes. Source is inside the office
  network, not from the internet." The message includes the router, severity, start time,
  a dashboard link and a silence link.

## Result (lab)

- Host and router metrics are visible on dashboards, including per-segment traffic and
  firewall rule hits from the segmented router in case 02.
- Alerts travel end-to-end from Grafana to Telegram with enough context to act on.
- The root filesystem gauge on the lab host shows 82 % in amber — the kind of finding the
  dashboard is meant to surface before it becomes an incident.

## Rollback and operational considerations

- **Read-only exporter.** The `monitor` account's group is read-only: a compromised
  monitoring host can read router state through these credentials but not change it. Rotate
  them like any other secret.
- **Alert hygiene.** Every rule needs a severity label — the test alert shows an empty one.
  The "Started" time is rendered in UTC while Telegram shows local time; the template should
  state the time zone.
- **Container namespaces.** node_exporter runs in its own network namespace: the network
  panels show the container's `eth0` and `lo` only. Host-level network metrics need
  `network_mode: host` and `pid: host`, with the host root filesystem mounted read-only, as
  recommended by the node_exporter documentation.
- **Rebuild over repair.** Because datasources and dashboards are provisioned from files, a
  broken Grafana instance can be replaced rather than repaired by hand.

## Evidence

![Node Exporter Full: CPU, memory, swap and filesystem overview](../assets/img/03-grafana-system.jpeg)

*System — CPU, memory, swap and filesystem at a glance; root filesystem at 82 % is flagged.*

![Node Exporter Full: memory panels — committed memory, writeback and dirty, slab, shared and mapped](../assets/img/03-grafana-network.jpeg)

*Memory — committed memory against the commit limit, writeback, slab, shared and mapped
memory.*

![Node Exporter Full: storage panels — IOPS, throughput, wait time and queue size per device](../assets/img/03-grafana-memory.jpeg)

*Storage — IOPS, throughput, average wait time and queue size per device.*

![Grafana dashboard for the MikroTik router: traffic per segment, firewall rule hits, interface errors](../assets/img/03-readonly-account.png)

*Network — the router dashboard: traffic per segment, firewall rule hits, interface errors.*

![Router accounts: monitor in the monitoring group, allowed from the management subnet](../assets/img/02-after-users.png)

*Access — the exporter's `monitor` account in its own group, permitted only from the
management subnet (the same screenshot as in case 02).*

![Telegram alerts from Grafana: a test alert and blocked traffic towards management](../assets/img/03-telegram-alert.png)

*Alerting — what fired, on which router, since when, with links to the dashboard and to a
silence.*

> [!NOTE]
> Some screenshot file names predate the current captions: `03-grafana-network.jpeg` shows
> the memory panels, `03-grafana-memory.jpeg` the storage panels, and
> `03-readonly-account.png` the router dashboard. The files keep their names so that
> existing links continue to work.

## Not published here

- The Docker Compose stack, Prometheus configuration, alert rules and dashboard JSON.
- Part of the lab but not shown in the screenshots: Loki log collection,
  e-mail alert delivery, and the rights of the `monitoring` group (the screenshots show the
  account, its group and its allowed address, not the group's policy).

## Future improvements

- Publish the Compose stack with provisioning files, alert rules as code and dashboard JSON,
  with secrets removed.
- Express the disk-trend alert explicitly, for example
  `predict_linear(node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"}[6h], 24 * 3600) < 0`.
- Run node_exporter in the host namespaces so host interfaces are monitored.
- Use API-SSL for the RouterOS exporter.
- Add log evidence once Loki is part of the published stack.
- An alternative delivery channel is available in
  [Grafana-allert-in-whatsapp](https://github.com/Ximer8/Grafana-allert-in-whatsapp).
