## 2. Dashboard

When you first log in (or when no hierarchy item is selected in the sidebar), you see the **Dashboard** -- a six-card overview of your entire network. The dashboard is the default landing page.

![The dashboard's six cards: Network Health, Active Alerts, Recent Events, Active Incidents, Network at a Glance and Top Utilized Links](images/ug-04-dashboard.webp)

### Network Health

Shows system status and counts of key resources.

- **Status indicator**: A colored dot and label showing one of:
  - **Healthy** (green) -- all infrastructure (DB, NATS) is reachable, no service is down, all enabled recorders and SNMP targets answer, every BGP source that is switched on is connected, and no areas are stale.
  - **Degraded** (yellow) -- infrastructure is up but a service is down, some recorders have issues, some SNMP targets are failing, a BMP target or BGP-LS peer is not connected, or one or more areas are stale (not receiving updates). What a lost source reported last stays on the map and in the answers.
  - **Unhealthy** (red) -- the API, database, or NATS is unreachable.
  - **Checking** (gray, pulsing) -- initial health check in progress, or a new recorder still has to reach its router for the first time.
- **Counters**: Networks, Areas, Devices, Links, Collectors (running/total), SNMP Targets (active/total), and BGP sources (BMP targets and BGP-LS peers, connected/switched on).

Click the status indicator in the bottom bar to open the **System Health** popover, which shows the status of all 8 services:

| Service | What it checks |
|---------|---------------|
| **API Server** | Whether the health endpoint itself is reachable |
| **Engine** | NATS heartbeat (published every 15s) — shows freshness like "Healthy · 12s ago". **Degraded** with a reason when it runs but cannot read the alert rules: alerts are missing or follow the old rules until it can |
| **Collector Manager** | NATS heartbeat — shows freshness |
| **SNMP Poller** | NATS heartbeat — combined with SNMP target count |
| **BMP Server** | NATS heartbeat — *Stopped* while no BMP target or BGP-LS source is enabled, and how many of them are connected when some are not |
| **Database** | PostgreSQL ping with latency, and whether the database has the version this Osprey needs. **Needs attention** comes with the reason: a migration did not run or failed, or its clock is more than a minute off |
| **Message Bus** | NATS connection status |
| **Live Updates** | WebSocket connection to the API |

Heartbeat-based services (Engine, Collector Manager, SNMP Poller, BMP Server) show three states:

- **Healthy** (green) -- last heartbeat received within 45 seconds
- **No heartbeat** (yellow, pulsing) -- last heartbeat 45–120 seconds ago
- **Down / Not responding** (red, pulsing) -- no heartbeat received for over 120 seconds, or never seen

### Active Alerts

Displays severity badges (critical, warning, info) for the active alerts — firing or acknowledged, never resolved ones — and lists the top 5 with colored severity dots. If there are no active alerts, the card shows "No active alerts."

### Recent Events

A 24-bar sparkline histogram shows event frequency over the last 24 hours (one bar per hour). Below it, the 8 most recent topology events are listed with color-coded type badges (green for additions, red for removals, amber for changes) and relative timestamps (e.g., "5m ago", "2h ago").

### Active Incidents

Shows the total correlated incident count with severity badges and summaries of the top 3 active incidents. Each incident displays its event count and time since last event. Incidents group related events (e.g., multiple link failures caused by a single device going down).

A card that cannot be refreshed says so and keeps the last values. A dash (—) means that a number is not known, not that it is zero.

### Network at a Glance

A clickable list of all networks with per-network statistics (areas, devices, links). Clicking a network loads its full topology on the canvas and opens the sidebar for navigation. Before there is a network, administrators and engineers get a link here that opens the sidebar to make the first one.

> **Tip**: This is the fastest way to jump into a specific network's topology from the dashboard.

### Top Utilized Links

Lists the 5 most utilized links across all networks with color-coded utilization bars:

- Green: below 80%
- Yellow: 80% to 94%
- Red: 95% and above

Parallel links between the same device pair are deduplicated (only the highest-utilized link is shown). This card requires SNMP traffic monitoring to be configured (see [SNMP Traffic Monitoring](Setting-Up-Topology-Discovery#snmp-traffic-monitoring)). If no utilization data is available, the card shows "No utilization data."

The dashboard auto-refreshes every 30 seconds.
