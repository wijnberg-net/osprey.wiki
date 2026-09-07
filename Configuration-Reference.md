## 13. Configuration Reference

### Glossary

| Term | Meaning in Osprey |
|---|---|
| **Recorder** | A configured source that collects topology or routing information. For example, a GRE recorder receives an area's link-state data. Some status labels and service names use **collector** for the same role. |
| **SNMP target** | A device configured for SNMP polling, including interface counters and device details. A topology recorder and an SNMP target can contact the same router for different purposes. |
| **Enrichment** | Information added to the discovered topology, such as hardware details, interface counters, or LLDP/CDP neighbors. Configure it per network. |
| **Scope** | The network, areas, devices, or protocols selected for a view or operation. A report may also have its own scope selector. |
| **Coverage** | The part of the network or time range for which usable observations are available. A running source does not guarantee complete coverage. |
| **Freshness** | How recently the source observed or verified the information. Check the timestamp and any stale-data label. |
| **Routing domain** | A separate routing table context, such as the global table or a VRF. The same prefix can exist in different domains. |
| **Protocol instance** | A particular routing process, such as OSPF process 1 or an IS-IS process named CORE. |
| **Area / level** | The routing scope below an instance: an OSPF area or the relevant IS-IS area/level. |
| **Seed** | An initial router address used to start discovery. It does not necessarily identify every router that will be polled. |
| **LSDB** | Link-state database: the routing protocol's descriptions of routers, links, and advertised prefixes. |
| **BMP target** | A configured router exporter from which Osprey accepts BGP Monitoring Protocol data. Its export and history settings determine what BGP information is available. |
| **BGP-LS** | BGP Link-State: router-exported topology information. It carries nodes, links, and prefixes rather than original LSA/LSP headers. |
| **Snapshot** | Recorded state at a point in time. Topology snapshots and routing history have their own coverage and retention. |
| **Mutation / scenario** | A mutation is one simulated change, such as failing a link. A scenario is a saved set of those changes. Neither applies router configuration. |
| **SRLG** | Shared Risk Link Group: links exposed to the same failure, such as circuits sharing one duct. |
| **Overlay** | Additional information drawn on the map, such as VPN membership or tunnel endpoints. Its meaning depends on the selected feature. |

### Server Configuration (`/etc/osprey/osprey.yaml`)

This example uses the Debian package's BMP listener and connection limit. Without those overrides, the binary defaults to `127.0.0.1:11019` and 100 connections. Check the installed configuration when diagnosing reachability or capacity.

```yaml
database:
  host: localhost              # PostgreSQL host
  port: 5432                   # PostgreSQL port
  name: osprey                 # Database name
  user: osprey                 # Database user
  password: ${OSPREY_DB_PASSWORD}  # From environment
  max_connections: 40          # Per-service pool size (5 services x 40 = 200 total)
  ssl_mode: disable            # disable | require | verify-ca | verify-full
  synchronous_commit: "on"    # Keep commit durability; advanced PostgreSQL tuning

event_retention_days: 90      # Fallback when retention.events_days has no valid system setting

nats:
  url: ${OSPREY_NATS_URL}     # nats://localhost:4222
  token: ${OSPREY_NATS_TOKEN}  # Optional NATS auth token

api:
  listen: "127.0.0.1:8080"    # API listen address (nginx proxies from 443)
  ssh_recording: false         # Fallback for session recording; overridden by the ssh.session_recording system setting
  max_restore_size: 0 # Optional hard ceiling in bytes; 0 uses live disk capacity
  restore_staging_dir: "/var/lib/osprey/restore" # Private disk-backed staging; custom packaged paths also need a systemd ReadWritePaths drop-in
  restore_database_dir: "/var/lib/postgresql" # Local PostgreSQL capacity-check path
  restore_min_free_bytes: 5368709120 # Preserve at least 5 GiB
  restore_min_free_percent: 10 # Or 10% of the filesystem, whichever is larger
  topology_cache: "on"         # Set to "off" to bypass the per-area topology cache
  cors_origins:                # Allowed CORS origins
    - "https://your-domain.com"

auth:
  jwt_secret: ${OSPREY_JWT_SECRET}  # Must be 32+ bytes
  access_token_ttl: "15m"          # JWT token lifetime
  refresh_token_ttl: "168h"        # Refresh token lifetime (7 days)
  bcrypt_cost: 12                  # Password hashing cost
  secure_cookies: true             # HTTPS-only cookies

# Credential at-rest encryption (AES-256-GCM).
# Generate: openssl rand -base64 32
# If empty, credentials are stored in plaintext (backwards compatible).
encryption_key: ${OSPREY_ENCRYPTION_KEY:-}

# License file (Ed25519-signed). Upload via Admin UI or place a newly issued
# key here; Osprey promotes it atomically after comparing the durable DB key.
# If missing/empty, the evaluation allowance is 32 nodes; see License.
license_file: /etc/osprey/license.key

topology:
  stale_retention_hours: 168   # 7 days; overridable via Admin > System Settings

snmp:
  discovery_interval_seconds: 21600  # Startup fallback only; overridden by per-network discovery_interval_hours (default 6h)
  stats_retention_days: 30         # Days to keep interface stats
  isis_bootstrap_enabled: false    # Global kill switch; opted-in IS-IS parent also required

bmp:
  listen_address: "0.0.0.0:11019"    # Debian package default; accepts router connections
  # allowed_cidrs: []                # CIDR allowlist (empty = only bmp_target.router_ip allowed)
  max_connections: 50                # Debian package maximum concurrent BMP sessions
  max_connections_per_ip: 2          # Per-source-IP connection limit
  max_message_size: 65536            # Maximum BMP message size (64 KiB)
  allow_nat_fallback: false          # Match BMP sysName when source IP differs from target IP (NAT)
  metrics_listen: "127.0.0.1:9094"  # BMP Prometheus endpoint

bgp_history:
  enabled: true                      # Global BGP history recorder switch
  debounce_seconds: 30              # Coalesce rapid changes; 0 records immediately
  storm_ceiling_per_hour: 1000000   # Per-target safety ceiling
  rib_buffer_cap: 500000             # Full-history debounce buffer bound

metrics:
  enabled: true
  listen: ":9090"             # Prometheus metrics endpoint

logging:
  level: info                 # debug | info | warn | error
  format: text                # json | text
```

### Environment Variables (`/etc/osprey/osprey.env`)

| Variable | Required | Description |
|----------|----------|-------------|
| `OSPREY_DB_HOST` | Yes | PostgreSQL host (default: `localhost`) |
| `OSPREY_DB_PASSWORD` | Yes | PostgreSQL password (auto-generated on install) |
| `OSPREY_NATS_URL` | Yes | NATS server URL (default: `nats://127.0.0.1:4222`) |
| `OSPREY_NATS_TOKEN` | No | NATS authentication token (auto-generated on install if NATS is configured with token auth) |
| `OSPREY_JWT_SECRET` | Yes | JWT signing secret (auto-generated, 32+ bytes) |
| `OSPREY_ENCRYPTION_KEY` | Recommended | AES-256 key for SNMP credential at-rest encryption (auto-generated, base64-encoded 32 bytes). If unset, credentials are stored in plaintext. |
| `OSPREY_METRICS_LISTEN` | No | Override metrics listen address per service. Set in each service's systemd unit: engine `:9090`, collector-manager `:9091`, SNMP poller `:9092`, API `:9093`, BMP server `:9094`. |

The environment file is created at install time with `PLACEHOLDER` values that the postinst script replaces with randomly generated secrets. The file is owned by `root:osprey` with mode `0640` to protect credentials.

### Service Ports

| Service | Port | Purpose |
|---------|------|---------|
| API | 8080 | REST API + WebSocket |
| nginx | 443 (HTTPS), 80 (redirects to 443) | HTTPS frontend + API proxy |
| BMP Server | 11019 (TCP) | BGP Monitoring Protocol listener |
| Engine metrics | 9090 | Prometheus |
| Collector Manager metrics | 9091 | Prometheus |
| SNMP Poller metrics | 9092 | Prometheus |
| API metrics | 9093 | Prometheus |
| BMP Server metrics | 9094 | Prometheus |
| NATS | 4222 | Message bus |
| PostgreSQL | 5432 | Database |

### Systemd Services

Osprey runs as five systemd services grouped under `osprey.target`:

| Service | Unit Name | Runs As | Description |
|---------|-----------|---------|-------------|
| Engine | `osprey-engine` | `osprey` | Topology processing, event correlation, snapshot creation |
| API | `osprey-api` | `osprey` | REST API, WebSocket, SSH proxy |
| Collector Manager | `osprey-collector-manager` | `root` | GRE tunnel and SNMP discovery recorders (requires NET_ADMIN + NET_RAW) |
| SNMP Poller | `osprey-snmp-poller` | `osprey` | Interface statistics and device enrichment |
| BMP Server | `osprey-bmp-server` | `osprey` | BGP Monitoring Protocol listener (TCP 11019) |

All five services depend on PostgreSQL and NATS (`After=postgresql.service nats-server.service`). They automatically restart on failure (`Restart=on-failure`, `RestartSec=5`) and have a file descriptor limit of 65536 (`LimitNOFILE=65536`).

```bash
# Check the target and each Osprey service
systemctl status osprey.target 'osprey-*.service'

# Restart all services
sudo systemctl restart osprey.target

# Restart a single service
sudo systemctl restart osprey-api

# View logs for a specific service (follow mode)
sudo journalctl -u osprey-api -f
sudo journalctl -u osprey-engine -f
sudo journalctl -u osprey-collector-manager -f
sudo journalctl -u osprey-snmp-poller -f
sudo journalctl -u osprey-bmp-server -f

# View recent logs (last 100 lines, no pager)
sudo journalctl -u osprey-engine --no-pager -n 100

# View logs since last boot
sudo journalctl -u osprey-api -b

# Enable/disable a service
sudo systemctl enable osprey-api
sudo systemctl disable osprey-snmp-poller
```

### File Locations (Debian Package)

| Path | Contents |
|------|----------|
| `/usr/bin/osprey` | Main binary (all subcommands) |
| `/etc/osprey/osprey.yaml` | Server configuration |
| `/etc/osprey/osprey.env` | Environment secrets (0640 root:osprey) |
| `/etc/osprey/nats.conf` | NATS server configuration |
| `/etc/osprey/certs/` | TLS certificate and key |
| `/usr/share/osprey/web/` | Frontend static files (served by nginx) |
| `/etc/nginx/sites-available/osprey` | nginx site configuration |
| `/var/lib/osprey/` | Data directory (owned by osprey user) |
| `/var/lib/nats/jetstream/` | NATS JetStream data |

### nginx Configuration

The default nginx site (`/etc/nginx/sites-available/osprey`) provides:

- HTTP to HTTPS redirect (port 80 to 443)
- TLS termination with self-signed certificate
- API reverse proxy: `/api/` requests forwarded to `127.0.0.1:8080`
- WebSocket support: `Upgrade` and `Connection` headers proxied, with 86400s read timeout
- SPA fallback: all non-API, non-asset requests serve `index.html`
- Cache headers: hashed assets (`/assets/`) cached for 1 year with `immutable`; `index.html` is never cached
- Security headers: `X-Content-Type-Options`, `X-Frame-Options`, `Strict-Transport-Security`
