# 🔗 Hermes Cost Links (InfluxDB + Grafana Drill-Down)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Hermes Desktop Plugin](https://img.shields.io/badge/Hermes-Desktop%20Plugin-4ade80)](https://hermes-agent.nousresearch.com)
[![Grafana Dashboards Included](https://img.shields.io/badge/Grafana-2%20Dashboards%20Included-f59e0b)](#grafana-dashboard-setup)

**Turn every sidebar cost pill in Hermes Desktop into a live, clickable Grafana drill-down.**

Pairs with **[`hermes-cost-visibility`](https://github.com/zaqhack/hermes-cost-visibility)** (Plugin #1) and **[`hermes-cost-shipper`](https://github.com/zaqhack/hermes-cost-shipper)** (Plugin #2) to upgrade sidebar pills with settled InfluxDB totals, add a 24h fleet spend summary, and open per-session Grafana charts **right inside Hermes Desktop's Preview Pane**.

<p align="center">
  <img src="assets/sidebar-pills.png" alt="Hermes Desktop Chats sidebar with green settled clickable cost pills" width="460" />
</p>

---

## What it adds

- **Settled Fleet Totals:** Queries InfluxDB v2 in a single batched Flux `reduce()` call, upgrading Plugin #1's sidebar pills to green settled spend with exact API call counts on hover.
- **Zero Window-Drift Deep Links:** Captures each session's exact `first` and `last` API-call timestamps and opens Grafana bounded to `from = first - 5m` → `to = last + 5m` with `var-session=<id>` (uid-only `/d/<uid>` paths — never breaks behind subpath proxies).
- **Opens Inside Desktop:** Clicking any green pill opens Grafana straight inside Hermes Desktop's **Preview Pane** without switching your active chat (`Ctrl+Click` / `⌘+Click` opens in your external browser, or flip the default in Settings).
- **24h Fleet Spend Chip & Settings Page:** Live status-bar chip + full breakdown by agent + one-click **Fleet Grafana** launcher under **Settings › Plugins → InfluxDB & Grafana Spend**.
- **2 Ready-to-Import Grafana Dashboards Included** in [`dashboards/`](dashboards/)!

---

## Install

### 1. Install the plugin in Hermes Desktop
Open **Hermes Market / Plugins → Install from Git** and paste:

```text
zaqhack/hermes-cost-links
```

*(Make sure **[`zaqhack/hermes-cost-visibility`](https://github.com/zaqhack/hermes-cost-visibility)** is installed for the sidebar pills, and **[`zaqhack/hermes-cost-shipper`](https://github.com/zaqhack/hermes-cost-shipper)** is shipping points to InfluxDB v2.)*

### 2. Configure InfluxDB & Grafana in Settings
Open **Settings › Plugins → InfluxDB & Grafana Spend** (or click the bottom-right **influx setup** chip) and fill in:
- **InfluxDB URL**, **Organization**, **Bucket** (`system_metrics`), and **API Read Token**
- **Grafana Base URL** (e.g. `http://your-grafana-host:3000`, or include subpath if proxied)
- **Session Dashboard UID:** `ai-usage-tracking`
- **Fleet Aggregate Dashboard UID:** `ai-fleet-aggregate`

Click **Save & Reconnect** — settled pills turn green immediately. Click any pill to open Grafana in the Preview Pane!

---

## Grafana Dashboard Setup

Two production-tested Grafana dashboards are included right in [`dashboards/`](dashboards/) with parameterized `${DS_INFLUXDB}` datasources so they import cleanly onto any Grafana instance:

| File | Dashboard UID | Panels | What it shows |
|---|---|---|---|
| [`dashboards/ai-usage-tracking.json`](dashboards/ai-usage-tracking.json) | `ai-usage-tracking` | 11 | Per-session cost, API calls, token mix, cache hit %, latency, tool durations — filtered by `$session` |
| [`dashboards/ai-fleet-aggregate.json`](dashboards/ai-fleet-aggregate.json) | `ai-fleet-aggregate` | 21 | Fleet-wide spend by agent, model, provider, hourly burn rate, and cache efficiency |

### Import in 60 seconds
1. In Grafana, add an **InfluxDB** datasource with **Query Language: Flux** pointing at your InfluxDB v2 instance (`org`, `bucket: system_metrics`, read token).
2. Go to **Dashboards → New → Import** and upload `dashboards/ai-usage-tracking.json`.
3. Select your InfluxDB Flux datasource when prompted for `${DS_INFLUXDB}` and click **Import**.
4. Repeat for `dashboards/ai-fleet-aggregate.json`.
5. *(Tip for Desktop Preview Pane)*: Sign into Grafana once inside the Preview Pane — Electron persists your login cookie across clicks and restarts. If you want zero-login LAN viewing, Grafana supports `GF_AUTH_ANONYMOUS_ENABLED=true` with `Viewer` role on trusted private networks.

> **Using your own custom Grafana dashboards?** Just enter your dashboard UIDs in **Settings › Plugins → InfluxDB & Grafana Spend** and make sure your session dashboard accepts a `session` textbox variable (`var-session`).

---

## The 3-Plugin Cost Stack

| # | Repo | What it does | Requires |
|---|---|---|---|
| **1** | **[`zaqhack/hermes-cost-visibility`](https://github.com/zaqhack/hermes-cost-visibility)** | Sidebar cost pills + local reconciliation (UI only) | Nothing |
| **2** | **[`zaqhack/hermes-cost-shipper`](https://github.com/zaqhack/hermes-cost-shipper)** | Real-time agent hook plugin shipping reconciled costs & tool metrics to InfluxDB v2 | InfluxDB v2 |
| **3** | **[`zaqhack/hermes-cost-links`](https://github.com/zaqhack/hermes-cost-links)** *(this repo)* | Upgrades #1's pills with settled InfluxDB totals + clickable Grafana Preview Pane links + ready-to-import dashboards | #1 + #2 + Grafana |

---

## License

[MIT](LICENSE)
