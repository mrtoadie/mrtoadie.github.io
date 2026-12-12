# mrtoadie.github.io

[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Site status](https://img.shields.io/website?url=https%3A%2F%2Fmrtoadie.github.io&label=site&logo=github&logoColor=white&style=flat-square)](https://mrtoadie.github.io)
[![Last feed push](https://img.shields.io/github/last-commit/mrtoadie/mrtoadie.github.io/main?label=last%20feed%20push&style=flat-square)](https://github.com/mrtoadie/mrtoadie.github.io/commits/main)
[![Repo size](https://img.shields.io/github/repo-size/mrtoadie/mrtoadie.github.io?style=flat-square)](https://github.com/mrtoadie/mrtoadie.github.io)
[![Cluster data](https://img.shields.io/badge/data-live%20JSON-blue?style=flat-square)](data/cluster.json)
[![Stars](https://img.shields.io/github/stars/mrtoadie/mrtoadie.github.io?label=Stars&style=flat-square)](https://github.com/mrtoadie/mrtoadie.github.io)

# k3s on Raspberry Pi · self-hosted, self-broken, self-fixed

A personal portfolio and **live homelab dashboard**, served as a fully static site on GitHub Pages — no backend, no database, no framework. Real cluster metrics from a 4-node k3s cluster are collected on-site, pushed to this repository, and rendered client-side.

![k3s](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/mrtoadie/mrtoadie.github.io/main/data/badge.json&style=for-the-badge&logo=k3s)
![pods](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/mrtoadie/mrtoadie.github.io/main/data/badge-pods.json&style=for-the-badge&logo=kubernetes&labelColor=10263e)
![telemetry](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/mrtoadie/mrtoadie.github.io/main/data/badge-telemetry.json&style=for-the-badge&logo=raspberrypi&labelColor=0d2f18)

**→ [View the live site](https://mrtoadie.github.io)**

---

## What makes this more than a homepage

Most portfolio sites are static. This one is static _and_ live: the k3s cluster section shows real, near-real-time metrics for every node — CPU, RAM, disk, temperature, pod counts and uptime — updated every 5 minutes without a single server in the middle.

The trick is a **push-based data pipeline**:

```mermaid
flowchart LR
    C["k3s cluster<br/>winterfell + workers"]
    F["JSON feed<br/>data/cluster.json"]
    G["GitHub repo<br/>Pages = free CDN"]
    B["browser"]

    C -- "collect.sh<br/>kubectl · jq · /sys/thermal" --> F
    F -- "git push<br/>via GitHub API" --> G
    G -- "fetch every 5 min" --> B
```

1. A collector script runs on the control-plane node (`collect.sh` + systemd timer, every 5 minutes). It queries the Kubernetes API, parses node specs, resource usage and pod counts with `jq`, and writes `data/cluster.json`.
2. The feed is pushed to this repository via the GitHub API — no runner, no webhook, no inbound traffic.
3. The static page fetches the JSON client-side and renders gauges, node cards and cluster stats — pure HTML, CSS and vanilla JavaScript.
4. A dedicated **watcher device** (Raspberry Pi Zero 2W, fittingly named _watcher_) sits outside the cluster. It checks the API server's reachability every 15 minutes and publishes cluster-state changes (error / recovery) to `data/cluster.json`; it also pushes its own heartbeat (`data/watcher.json`) every 15 minutes, so the dashboard can tell whether the cluster is down or the collector itself.

### Graceful degradation by design

The dashboard never lies to its visitors. When the cluster goes down, the external watcher detects it and writes the failure reason into the feed — and the frontend reacts accordingly. The three states below are real: all of them have occurred in production, and the dashboard handled each one exactly as designed.

#### 1. Live — all nodes healthy

[![Live: all 4 nodes healthy](assets/img/live-full.webp)](assets/img/live-full.webp)

_Live mode, green pulsing badge: data comes straight from the cluster. All 4 nodes reporting, gauges filled, nothing degrades. This is the default state._

#### 2. Live, degraded — two workers down

[![Degraded: two workers offline](assets/img/live-degraded.webp)](assets/img/live-degraded.webp)

_Still live, still honest: two workers went dark, but the remaining nodes keep pushing real data. The dashboard reflects the reduced cluster instead of pretending everything is fine._

#### 3. Demo mode — cluster unreachable

[![Demo mode: cluster offline](assets/img/demo-mode.webp)](assets/img/demo-mode.webp)

_Cluster fully offline, the watcher reports `collector_error` in the feed: the amber **DEMO DATA** badge takes over, bundled sample data keeps the page complete, and the banner says why and for how long — e.g. `no live data since 10 h`._

---

The watcher heartbeat follows the same philosophy: older than 30 minutes (two missed beats) → watcher counts as offline. The site stays fully functional even when the whole lab is powered off. That is deliberate: a portfolio dashboard that breaks whenever the Raspberry Pi does would not be much of a portfolio.

---

## Tech stack

| Layer      | Choice                                                                                   |
| ---------- | ---------------------------------------------------------------------------------------- |
| Hosting    | GitHub Pages (static)                                                                    |
| Frontend   | Vanilla HTML / CSS / JavaScript, GitHub-dark inspired theme                              |
| Diagrams   | Mermaid.js (data flow, rendered client-side)                                             |
| Data       | Plain JSON files in `data/`                                                              |
| Collection | `collect.sh` — kubectl + jq + shell, systemd timers                                      |
| Transport  | GitHub REST API commits (token auth)                                                     |
| Cluster    | k3s on 4× Raspberry Pi 4 (`winterfell` + 3 workers), control-plane data on USB-SSD (XFS) |
| Watcher    | Raspberry Pi Zero 2W, independent reachability check + heartbeat                         |
| Icons      | Iconify (self-hosted, no third-party font CDN)                                           |

No PHP, no database, no npm build step. If it can be done with a shell script and a static file, it is done with a shell script and a static file.

---

## Repository structure

```
mrtoadie.github.io/
├── index.html        # homelab dashboard (live cluster data)
├── projects.html     # selected projects
├── skills.html       # tech stack & experience
├── incidents.html    # incident log
├── data/
│   ├── cluster.json  # node specs, resource usage, pod counts (pushed by collect.sh)
│   └── watcher.json  # watcher heartbeat (host, timestamp, uptime)
└── assets/           # icons, styles, images, javascript
```

## Related projects

- [`go-check-cert`](https://github.com/mrtoadie/go-check-cert) — Go tool for certificate validation
- [`kvm-configurator`](https://github.com/mrtoadie/kvm-configurator) — KVM setup automation
- [`go-velero-manager`](https://github.com/mrtoadie/go-velero-manager) — interactive Velero backup manager (Go + Charm Huh)

## Run it locally

```bash
git clone https://github.com/mrtoadie/mrtoadie.github.io.git
cd mrtoadie.github.io
python3 -m http.server 8080
# → http://localhost:8080
```

Any static file server works. Without a live feed present, the page automatically renders in demo mode.

---

_Curious minds who open the console are greeted properly. You know who you are._ 🐸
