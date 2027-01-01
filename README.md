# Docker Container Monitoring System

A beginner-friendly DevOps monitoring stack built with **Docker Compose**, **Nginx**, **cAdvisor**, **Prometheus**, and **Grafana**. It monitors Docker containers in real time, stores time-series metrics persistently, and automatically provisions both the Grafana data source and dashboard as code.

---

## Features & Technologies Used

### Key Features
- **Containerized monitoring stack** orchestrated with a single `docker-compose.yml` file.
- **Minimal port exposure** — cAdvisor stays strictly on the internal Docker network (`expose: ["8080"]`) and is not published to your host.
- **Automatic scraping** every `15s` for both Prometheus itself and cAdvisor.
- **Grafana provisioning as code** — the Prometheus data source and dashboard load automatically on startup from YAML and JSON files.
- **Persistent storage** via Docker named volumes (`prometheus_data` and `grafana_data`).
- **Automatic recovery** using `restart: unless-stopped` on all four services.
- **Private networking** via a custom `monitoring` bridge network so services communicate by name.

### Technology Stack
| Tool | Image | Role |
| :--- | :--- | :--- |
| **Nginx** | `nginx:1.27-alpine` | Sample web application to monitor |
| **cAdvisor** | `gcr.io/cadvisor/cadvisor:v0.55.1` | Collects container CPU, memory, disk, and network metrics |
| **Prometheus** | `prom/prometheus:v2.53.0` | Scrapes and stores time-series metrics |
| **Grafana** | `grafana/grafana:11.2.0` | Visualizes metrics through interactive dashboards |
| **Docker Compose** | Compose V2 | Defines and manages services, volumes, and networking |

---

## Architecture

```mermaid
flowchart LR
    User["You (Browser)"]
    subgraph DockerNet["Docker Bridge Network: monitoring"]
        Nginx["Nginx\nmonitoring-nginx\n:80"]
        cAdvisor["cAdvisor\nmonitoring-cadvisor\n:8080 (internal only)"]
        Prometheus["Prometheus\nmonitoring-prometheus\n:9090"]
        Grafana["Grafana\nmonitoring-grafana\n:3000"]
    end

    User -->|http://localhost:8080| Nginx
    User -->|http://localhost:9090| Prometheus
    User -->|http://localhost:3000| Grafana

    Prometheus -->|scrapes /metrics every 15s| cAdvisor
    Prometheus -->|scrapes self every 15s| Prometheus
    Grafana -->|queries http://prometheus:9090| Prometheus
```

---

## Project Structure

```text
docker-container-monitoring/
├── docker-compose.yml                              # Defines all services, network, volumes, and mounts
├── README.md                                       # Project documentation
├── prometheus/
│   └── prometheus.yml                              # Prometheus scrape targets and intervals
└── grafana/
    ├── provisioning/
    │   ├── datasources/
    │   │   └── prometheus.yml                      # Auto-configures Prometheus (Provisioned) data source
    │   └── dashboards/
    │       └── dashboards.yml                      # Tells Grafana where to load dashboard JSON files
    └── dashboards/
        └── docker-container-monitoring.json        # Provisioned dashboard with 3 container panels
```

---

## Services Explained

### 1. Nginx (`monitoring-nginx`)
- Runs `nginx:1.27-alpine` as a lightweight sample application.
- Exposes port `80` on host port `8080` so you can confirm it responds at `http://localhost:8080`.
- Gives you a real workload container to observe alongside the monitoring services.

### 2. cAdvisor (`monitoring-cadvisor`)
- Runs `gcr.io/cadvisor/cadvisor:v0.55.1` to collect live resource metrics (CPU, memory, disk, and network) for every running container.
- Mounts host paths read-only (`:ro`): `/:/rootfs:ro`, `/var/run:/var/run:ro`, `/sys:/sys:ro`, `/var/lib/docker/:/var/lib/docker:ro`, and `/dev/disk/:/dev/disk:ro`.
- Uses `expose: ["8080"]` instead of `ports:`, so only containers on the `monitoring` network (specifically Prometheus) can reach it at `http://cadvisor:8080`.
- Version `v0.55.1` is used specifically for compatibility with Docker Desktop's **containerd snapshotter** (`io.containerd.snapshotter.v1`).

### 3. Prometheus (`monitoring-prometheus`)
- Runs `prom/prometheus:v2.53.0` as the metrics database.
- Loads `./prometheus/prometheus.yml` (mounted read-only at `/etc/prometheus/prometheus.yml`).
- Uses a global `scrape_interval: 15s` and `evaluation_interval: 15s` with two jobs:
  - `prometheus`: scrapes itself at `localhost:9090`.
  - `cadvisor`: scrapes cAdvisor over Docker DNS at `cadvisor:8080`.
- Stores its TSDB data in the `prometheus_data` volume at `/prometheus`.
- Starts after `cadvisor` via `depends_on`.

### 4. Grafana (`monitoring-grafana`)
- Runs `grafana/grafana:11.2.0` to display metrics in interactive dashboards.
- Disables public self-registration with `GF_USERS_ALLOW_SIGN_UP=false`.
- Persists state (users, settings, manually created dashboards) in the `grafana_data` volume at `/var/lib/grafana`.
- Mounts provisioning configs and dashboard JSON files read-only so the stack starts ready to use.
- Starts after `prometheus` via `depends_on`.

---

## Local URLs & Ports

| Service | Local URL | Host Port | Container Port | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **Nginx** | http://localhost:8080 | `8080` | `80` | Sample application welcome page |
| **cAdvisor** | *Not exposed to host* | — | `8080` | Internal only (`http://cadvisor:8080` inside Docker) |
| **Prometheus** | http://localhost:9090 | `9090` | `9090` | Web UI, PromQL explorer, and targets page (`/targets`) |
| **Grafana** | http://localhost:3000 | `3000` | `3000` | Default login: `admin` / `admin` (change on first login) |

---

## Prerequisites & Setup

### Prerequisites
- **Docker Desktop for Windows** installed and running (with the **WSL 2** backend recommended).
- PowerShell or any terminal with `docker compose` (Compose V2) available.

### First-Time Setup
1. Open a terminal in the project folder:
   ```powershell
   cd C:\projects\docker-container-monitoring
   ```
2. Validate the Compose file before starting:
   ```powershell
   docker compose config
   ```
3. Start all four services in detached (background) mode:
   ```powershell
   docker compose up -d
   ```
4. Check that all containers are running:
   ```powershell
   docker compose ps
   ```
5. Verify both scrape targets show **`UP`** at http://localhost:9090/targets.
6. Open Grafana at http://localhost:3000, sign in with `admin` / `admin` (you will be prompted to set a new password), and navigate to **Dashboards → Docker Monitoring → Docker Container Monitoring (Provisioned)**.

---

## Useful Docker Commands

### Start & Stop
```powershell
# Start all services in the background
docker compose up -d

# Recreate only a specific service (for example, Grafana) without restarting others
docker compose up -d --no-deps grafana

# Stop all services (keeps named volumes and data intact)
docker compose down

# Stop and restart a single service
docker compose restart prometheus
```

> **Caution:** Running `docker compose down -v` will delete the `prometheus_data` and `grafana_data` volumes and erase stored metrics, users, and any manually created dashboards.

### Inspect & Debug
```powershell
# List container status, health, and ports
docker compose ps

# Validate and display the resolved docker-compose.yml configuration
docker compose config

# View recent logs for all services
docker compose logs --tail 50

# Follow logs for a single service in real time (Ctrl+C to stop)
docker compose logs -f cadvisor
docker compose logs -f grafana
```

---

## Prometheus Metrics & Grafana Dashboard

The provisioned dashboard (**`Docker Container Monitoring (Provisioned)`**, UID `docker-container-monitoring-provisioned`) lives inside the **`Docker Monitoring`** folder. It auto-refreshes every `15s`, defaults to the last 30 minutes (`now-30m` to `now`), and queries the **`Prometheus (Provisioned)`** data source (`uid: prometheus-provisioned`).

| Panel Title | Visualization | PromQL Query | Unit / Legend |
| :--- | :--- | :--- | :--- |
| **Running Containers** | Stat | `count(container_last_seen{name!=""})` | `short` / `Containers` |
| **Container CPU Usage (%)** | Time series | `rate(container_cpu_usage_seconds_total{name!=""}[1m]) * 100` | `percent` / `{{name}}` |
| **Container Memory Usage** | Time series | `container_memory_usage_bytes{name!=""}` | `bytes` / `{{name}}` |

### Why `{name!=""}` Is Used
cAdvisor reports metrics for both aggregate system cgroups (like `/`, `/docker`) and individual containers. Filtering with `{name!=""}` keeps only named Docker containers (`monitoring-nginx`, `monitoring-cadvisor`, `monitoring-prometheus`, `monitoring-grafana`).

---

## Automatic Grafana Provisioning

Instead of manually clicking through Grafana's UI after every fresh deployment, this project defines the data source and dashboard as code:

1. **Data Source (`grafana/provisioning/datasources/prometheus.yml`)**
   - Mounted read-only to `/etc/grafana/provisioning/datasources`.
   - Creates **`Prometheus (Provisioned)`** (`uid: prometheus-provisioned`) pointing to `http://prometheus:9090` with `access: proxy`, `isDefault: true`, `editable: false`, and `timeInterval: 15s`.
   - Uses a unique name so it does not collide with any manually created `Prometheus` data source in `grafana_data`.

2. **Dashboard Provider (`grafana/provisioning/dashboards/dashboards.yml`)**
   - Mounted read-only to `/etc/grafana/provisioning/dashboards`.
   - Tells Grafana to load JSON files from `/etc/grafana/dashboards` into the **`Docker Monitoring`** folder (`orgId: 1`).
   - Checks for updated JSON files every `30` seconds (`updateIntervalSeconds: 30`), sets `disableDeletion: true` to prevent accidental UI deletion, and allows UI experimentation with `allowUiUpdates: true`.

3. **Dashboard Definition (`grafana/dashboards/docker-container-monitoring.json`)**
   - Mounted read-only to `/etc/grafana/dashboards` (kept separate from `/var/lib/grafana` so it never overlaps the `grafana_data` volume).
   - Stores all three panels, PromQL queries, layout positions, units, and thresholds (`schemaVersion: 39`).

---

## Persistent Storage

This project uses two Docker-managed named volumes defined in `docker-compose.yml`:

| Volume Name | Mounted Path | What It Persists |
| :--- | :--- | :--- |
| `prometheus_data` | `/prometheus` | Collected time-series metrics (TSDB) across container restarts and recreations |
| `grafana_data` | `/var/lib/grafana` | Grafana database, users/passwords, settings, and any manually created dashboards or data sources |

Read-only (`:ro`) bind mounts are used for all configuration files (`prometheus/prometheus.yml`, `grafana/provisioning/...`, and `grafana/dashboards`) so containers can read your configs without modifying them on your host.

---

## Troubleshooting

### 1. Cannot connect to the Docker API (`dockerDesktopLinuxEngine`)
- **Cause:** Docker Desktop is not running yet.
- **Fix:** Start Docker Desktop, wait until the engine status shows **Engine running**, and re-run `docker compose up -d`.

### 2. Only aggregate cgroups (`/`, `/docker`) appear in Prometheus — no named containers
- **Cause:** Older cAdvisor versions (`v0.49.1`–`v0.53.x`) log `open /rootfs/var/lib/docker/image/overlayfs/layerdb/mounts/.../mount-id: no such file or directory` when Docker Desktop uses the `io.containerd.snapshotter.v1` image store.
- **Fix:** This project already uses `gcr.io/cadvisor/cadvisor:v0.55.1`, which supports the containerd overlayfs snapshotter. You can confirm your storage driver with:
  ```powershell
  docker info --format "StorageDriver={{.Driver}} DriverStatus={{.DriverStatus}}"
  ```

### 3. Normal cAdvisor warnings on Windows / Docker Desktop (WSL 2)
- Messages about `podman` socket not found, `crio` socket not found, or `open /dev/kmsg: no such file or directory` (OOM event detection) are expected inside WSL 2 and do not prevent CPU, memory, or `container_last_seen` metrics from working.

### 4. Grafana logs `plugin xychart is already registered`
- This is a harmless built-in startup message in `grafana/grafana:11.2.0` and does not affect provisioning or dashboards.

### 5. Provisioned dashboard or data source didn't update
- Check Grafana logs for provisioning messages:
  ```powershell
  docker compose logs grafana | Select-String -Pattern "provisioning"
  ```
- Remember that `updateIntervalSeconds: 30` applies to dashboard JSON edits, while changes to `datasources/prometheus.yml` or `docker-compose.yml` mounts require recreating Grafana:
  ```powershell
  docker compose up -d --no-deps grafana
  ```

### 6. Prometheus target shows `DOWN`
- Verify the target URL inside Prometheus is `http://cadvisor:8080/metrics` (not `localhost:8080`).
- Confirm both `monitoring-prometheus` and `monitoring-cadvisor` are up with `docker compose ps` and check `docker compose logs cadvisor`.
