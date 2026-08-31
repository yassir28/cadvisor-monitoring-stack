# Monitoring stack — acmealpha

A container-monitoring stack built around **cadvisor**. cadvisor runs on each host and exposes per-container resource metrics (CPU, memory, network, disk) at an HTTP `/metrics` endpoint; Prometheus scrapes those endpoints and stores the history, Alertmanager delivers alerts when a container misbehaves or disappears, and Grafana renders the dashboards. Here it watches containers on both **acmealpha** and **acmebeta**.

This directory is a local mirror of the actual live stack running on acmealpha (Portainer-managed, stack id 19) — see `docker-compose.yml` and `stack.env` for the exact deployed config.

- Prometheus / Alerts UI: `https://monitoring.example.com`
- Grafana: `http://10.0.0.10:3000` (no HTTPS domain currently — see "Future work" below)

---

## Directory layout

| Path | What it is |
|---|---|
| `prometheus/prometheus.yml` | Prometheus's **scrape config** — which endpoints to poll, how often, what labels get attached. Jobs: `cadvisor-acmealpha`, `cadvisor-acmebeta`, `gitlab*`, plus a block of stale/commented-out exporter jobs (see below). |
| `prometheus/alert.yml` | The **alerting rules** — 10 rules, referenced from `prometheus.yml` via `rule_files:`. Prometheus evaluates these against its own scraped data and pushes anything that fires to Alertmanager. |
| `alertmanager/alertmanager.yml` | **Routing + delivery** — which alert labels go to which receiver, SMTP settings, recipient lists (`default-group`, `group1`). Prometheus decides *if* something's wrong; this file decides *who* hears about it and *how* (email). |
| `docker-compose.yml` | The actual Portainer stack definition — `prometheus`, `grafana`, `alertmanager` services, network config. |
| `stack.env` | Env vars the compose file references (`${PROMETHEUS_PORT}`, `${GRAFANA_DIR}`, etc.). |

On the live server, `prometheus/data/` (the TSDB) and `grafana/data/grafana.db` (dashboards, users, datasource config) also exist under `/srv/portainer_data/volumes/monitoring/` but aren't mirrored here — they're runtime state, not config to version.

**Stale local files, not part of the live stack:** `prometheus/config/*` and `config/prometheus.yml` are leftovers from an earlier template/iteration of this project — not what's actually deployed. Safe to remove if you don't need them for reference.

---

## How the pieces relate

```
cadvisor (acmealpha)  ──┐
cadvisor (acmebeta)   ──┼──scraped by──▶  Prometheus  ──rules from alert.yml──▶  fires alert
gitlab exporters         ──┘                     │                                      │
                                          stores in data/                    sends to Alertmanager
                                                  │                                      │
                                          queried by Grafana              routes via alertmanager.yml
                                          (dashboards)                    sends email via SMTP
```

- **cadvisor** is the actual data source for container metrics — one instance per host, exposing `/metrics` on port 8080. Prometheus doesn't reach into containers itself; it only ever scrapes an HTTP endpoint that cadvisor already collected and exposed.
- **Prometheus** is the collector + rule evaluator. It pulls from `prometheus.yml`'s targets on a schedule (`scrape_interval: 60s`), stores everything in `data/`, and separately evaluates `alert.yml` against that same stored data.
- **Grafana** never talks to cadvisor directly — it only ever queries Prometheus's `/api/v1/query` (or `query_range`), which is why the dashboard's `datasource` field points at Prometheus, not cadvisor.
- **Alertmanager** doesn't evaluate any thresholds itself — Prometheus decides what's "wrong" (via `alert.yml`); Alertmanager only groups, dedupes, and routes what Prometheus tells it.

## Which file to touch for what

| I want to... | Edit this file |
|---|---|
| Add/remove a scrape target (new exporter, new host) | `prometheus.yml` |
| Change an alert threshold, add a new alert | `alert.yml` |
| Change who gets emailed, or split into groups | `alertmanager.yml` |
| Change what a dashboard panel shows | Not a file here — Grafana dashboards live in `grafana.db`, edited through the UI's JSON Model or panel editor |

---

## Current alert rules (10 total)

| Rule | Fires when |
|---|---|
| `ContainerDown` | Any container missing 2m+ (either host) |
| `CadvisorDown` | A cadvisor exporter itself unreachable 2m+ |
| `HighCPU_Alpha_Apps` / `HighMemory_Alpha_Apps` | Non-DB acmealpha container >250% CPU / >6 GiB for 5m |
| `HighCPU_Beta_Apps` / `HighMemory_Beta_Apps` | Non-DB acmebeta container >250% CPU / >6 GiB for 5m |
| `HighCPU_Alpha_DB` / `HighMemory_Alpha_DB` | `acme-test-postgresql-primary` or `acme-prod-elasticsearch` >400% CPU / >8 GiB for 5m |
| `HighCPU_Beta_DB` / `HighMemory_Beta_DB` | `acme-dev-` or `acme-prod-postgresql-primary` >400% CPU / >30 GiB for 5m |

The 8 `HighCPU_*`/`HighMemory_*` rules carry `category: resource`, routed to the `group1` receiver in Alertmanager; `ContainerDown`/`CadvisorDown` have no `category` label and fall through to `default-group`.

---

## Runbook: editing config files on the live server

### The core problem
`/srv/portainer_data/volumes/monitoring/` on acmealpha is owned by `svcuser:svcuser` (uid/gid 1005). Files edited via a root-inside-Docker container come out owned `root:root`. Granting `svcuser` an ACL fixes access *once*, but the ACL **mask** silently resets to `r--` on the next such edit — killing effective write access again even though the named ACL entry still shows `rwx`.

### The actual fix: don't create root-owned files in the first place
Write directly as the `svcuser` UID so ownership is correct from the start:

```bash
docker run --rm -u 1005:1005 \
  -v /srv/portainer_data/volumes/monitoring/prometheus:/p \
  -v /tmp/alert.yml.new:/new/alert.yml:ro \
  alpine sh -c "cp /p/alert.yml /p/alert.yml.bak-\$(date +%Y%m%d) && cp /new/alert.yml /p/alert.yml"
```
Only change from a plain root-run: `-u 1005:1005`. Files land owned `svcuser:svcuser`, editable via FTP/SFTP immediately, nothing to break on the next edit.

**If a file is already root-owned from a past edit**, one-time fix:
```bash
sudo setfacl -m mask::rwx /path/to/file
# or hand it back outright:
sudo chown svcuser:svcuser /path/to/file
```

### Standard edit workflow
1. **Backup first** — always, before touching the live file: `cp original original.bak-<date>-<what>`
2. **Write the new version** locally, `scp` it to the target host as a `.new` file
3. **Install it** via the `-u 1005:1005` docker pattern above (backup + copy in one step)
4. **Validate before reloading:**
   - Prometheus: `docker exec monitoring-prometheus-1 promtool check config /etc/prometheus/prometheus.yml`
   - Alertmanager: `docker exec monitoring-alertmanager-1 amtool check-config /config/alertmanager.yml`
5. **Apply it:**
   - Prometheus (`prometheus.yml`/`alert.yml`): live reload, no restart — `wget --post-data="" -qO- http://localhost:9090/-/reload` (works because `--web.enable-lifecycle` is set)
   - Alertmanager: **no live reload support** — needs `docker restart monitoring-alertmanager-1`. A plain restart doesn't touch the container definition, network alias, or Compose tracking, so it's safe.
6. **Verify it actually took effect** — check `/api/v1/rules` (Prometheus) or `/api/v2/status` (Alertmanager, shows the config it's *actually running*, not just what's on disk) before calling it done.

### Grafana: cadvisor dashboards for both hosts (import by ID)

The container dashboards weren't hand-built — they were imported from grafana.com by
dashboard ID and pointed at the Prometheus datasource. Everything lands in `grafana.db`,
so it's UI work, not a file in this repo.

1. **Grafana → Dashboards → New → Import.**
2. Enter the dashboard **ID** in "Import via grafana.com" and click **Load**:
   - `14282` — *Cadvisor exporter* (current one in use; per-container CPU/memory/network/disk)
   - `893` — *Docker and system monitoring* (kept as an alternate view)
3. On the import screen, set **Prometheus** as the datasource (there's only the one,
   created manually through the UI — `grafana/provisioning/datasources/` is empty).
4. **Covering both acmealpha and acmebeta:** cadvisor runs once per host and Prometheus
   scrapes each as a separate job (`cadvisor-acmealpha`, `cadvisor-acmebeta`), so both
   hosts' series are already in Prometheus. The imported dashboard exposes a template
   variable (`job` / `instance`, depending on the dashboard) at the top — switch hosts
   with that dropdown, or open the same dashboard twice and pin each copy to one host.
   If the variable only offers one host, edit it (Dashboard settings → Variables) so its
   query is `label_values(container_last_seen, job)` and it isn't filtered to a single value.
5. **Fix up the JSON Model.** The stock dashboard didn't work as-imported — it needed
   hand-edits via **Dashboard settings → JSON Model**: repointing hard-coded `datasource`
   references (old UID / `${DS_PROMETHEUS}` placeholders) to this Prometheus datasource,
   and adjusting the template-variable queries / panel exprs so the `job`/`instance` labels
   match what `cadvisor-acmealpha` and `cadvisor-acmebeta` actually emit here. Paste the
   corrected JSON back in the same dialog and apply.
6. **Save.** It's now persisted in `grafana.db`; re-importing the same ID later prompts to
   overwrite and loses these JSON edits, so bump the dashboard name/UID once it's customized.

### Hard rule
Never `docker rm -f` + `docker run` to patch a container that's managed by the Portainer Compose stack (Prometheus, Grafana, Alertmanager, cadvisor). It loses the Compose-derived network alias (broke Grafana→Prometheus DNS resolution once, mid-session), and the next Portainer redeploy hits a naming conflict and half-deploys the stack. Any change that needs a new container flag goes into the compose file's `command:`, followed by a Portainer redeploy — not a live `docker run`.

---

## Future work (deferred, not yet done)

- **19 stale-IP exporter jobs** (redis/postgres/mssql/laravel/apache2) are commented out in `prometheus.yml`, not fixed — only relevant if that data is wanted back; would just need repointing `10.0.9.92` → `10.0.0.10`.
- **Grafana has no HTTPS domain** of its own since `monitoring.example.com` moved to Prometheus — only matters if Grafana needs to be reachable via HTTPS again (would need a second NPM proxy host).
- **Prometheus API is public over HTTPS with zero auth** — deliberately deferred, flagging again since it's on a real internet-facing domain now, not just a LAN IP.
- **Query-level Postgres monitoring** (connection count, query latency via `pg_stat_statements`) isn't set up yet — cadvisor only sees the container from the outside (CPU/RAM/network), not what's happening inside Postgres.

---

# How the monitoring stack on acmealpha works

A short tour through the files and how the parts play together — so that next time you look inside `/srv/portainer_data/volumes/monitoring/` you immediately know where everything belongs. 🙂

## 📂 Directory layout — `/srv/portainer_data/volumes/monitoring/`

| Path | What it is |
|---|---|
| `prometheus/prometheus.yml` | Prometheus's scrape config — which endpoints get polled, how often, with which labels. This is where the jobs `cadvisor-acmealpha`, `cadvisor-acmebeta`, `gitlab*` live. |
| `prometheus/alert.yml` | The alert rules — 10 of them, wired in via `rule_files:` in `prometheus.yml`. Prometheus evaluates these against its own data and reports matches to Alertmanager. |
| `prometheus/data/` | The TSDB — Prometheus's actual metric history (~15 days retention). Never touch this by hand. |
| `alertmanager/alertmanager.yml` | Routing & delivery — which alert labels go to which receiver, SMTP settings, recipient lists (`default-group`, `group1`). Prometheus decides *whether* something is wrong; this file decides *who* hears about it and *how* (here: email). |
| `alertmanager/data/` | Alertmanager's own state (notification log, silences) — nothing to edit manually. |
| `grafana/provisioning/datasources/` | Location for automatic Grafana datasource provisioning via YAML at startup — currently empty, since the Prometheus datasource here was created manually through the UI. |
| `grafana/data/grafana.db` | Grafana's own SQLite database — dashboards, users, datasource config, everything. This is the actual source of truth for what you see in the UI, not some file on disk. |
| `dockerfiles/.env.docker.local` | Env file of the Portainer stack — the variables like `${PROMETHEUS_PORT}`, `${GRAFANA_DIR}` that the Compose file references. |

## 🔗 How the three services connect

```
cadvisor (acmealpha)  ──┐
cadvisor (acmebeta)   ──┼──scraped by──▶  Prometheus  ──rules from alert.yml──▶  alert fires
gitlab exporter          ──┘                     │                                     │
                                          stores in data/                    goes to Alertmanager
                                                 │                                     │
                                          queried by Grafana               routes via alertmanager.yml
                                          (dashboards)                      sends email via SMTP
```

- **cadvisor** is the actual data source for container metrics — one instance per host, each reachable at `/metrics` on port 8080. Prometheus doesn't reach into containers itself — it only ever polls an HTTP endpoint that cadvisor already collected and exposed.
- **Prometheus** is collector and rule evaluator at once. It pulls the targets from `prometheus.yml` at a fixed cadence (`scrape_interval: 60s`), stores everything in `data/`, and in parallel evaluates `alert.yml` against exactly that stored data.
- **Grafana** never talks to cadvisor directly — it queries only Prometheus's `/api/v1/query` (or `query_range`), which is why the `datasource` field in the dashboard JSON points at Prometheus, not cadvisor.
- **Alertmanager** doesn't evaluate any thresholds itself — Prometheus decides that (via `alert.yml`). Alertmanager only groups, deduplicates, and routes what Prometheus reports to it.

## 🛠️ Which file for what?

| I want to... | Edit this file |
|---|---|
| Add/remove a scrape target (new exporter, new host) | `prometheus.yml` |
| Change an alert threshold, build a new alert | `alert.yml` |
| Change who gets notified, or split into groups | `alertmanager.yml` |
| Change what a dashboard panel shows | No file here at all — Grafana dashboards live in `grafana.db`, edited via the JSON Model or the panel editor in the UI |
