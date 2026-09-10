## 14. Troubleshooting

Start with the panel's selection, mode, and data status. Then check the relevant source. Service logs are useful once you know which part of collection or display is failing.

| Symptom | Start here |
|---|---|
| An expected alert is missing | Check the rule's event, scope, threshold and cooldown, then maintenance windows and [Ignored Alerts](Alerts-and-Incidents#managing-alerts). |
| An alert exists but no notification arrived | Test its [notification channel](Alerts-and-Incidents#managing-alerts), then check that the rule uses that channel for the relevant firing or resolution action. |
| SSH will not connect | Check reachability, credentials, and the terminal's error. For a changed host key, follow [host-key verification](SSH-Terminal#host-key-verification); do not clear the key just to bypass the refusal. |
| No L2 neighbors appear | Check the [network's L2 configuration](Setting-Up-Topology-Discovery#per-network-l2-configuration), credentials, polling status, and whether the devices expose LLDP/CDP observations. |
| An MPLS or EVPN report is absent | Follow [Report Missing or Disabled](#report-missing-or-disabled) and the linked discovery requirements. |
| Backup or restore fails | Preserve the error and check [Backup & Restore](Administration#backup--restore), especially available disk space and encryption-key requirements, before retrying. |

### Report Missing or Disabled

1. Check the areas selected in the sidebar and the report's own network or protocol selector.
2. Read the disabled entry's explanation. Some reports require a particular protocol; the LSDB Browser also needs access to original protocol data that BGP-LS does not provide.
3. For MPLS and EVPN reports, confirm that the corresponding services have been discovered. These entries appear when matching data is available.
4. Check whether the action requires an engineer or administrator account. A role restriction differs from missing source data.

See [Reports](Reports#7-reports) for each report's requirements and [MPLS Discovery](Setting-Up-Topology-Discovery#mpls-discovery-te-tunnels-l3vpns--l2vpn-pseudowires) or [EVPN setup](Setting-Up-Topology-Discovery#evpn-visibility-automatic) for service discovery.

### Recorder Running but Topology Incomplete

1. Open the area's recorder cards and inspect the last received data, area verification, and any **incomplete** or **unreachable** reason.
2. Confirm the source covers the intended protocol instance and area or level. A source homed elsewhere can cover the area without being managed there.
3. Compare a known router and its neighbors with the map. Check that their areas are selected and that [node filters](View-Controls#hiding-nodes) are not hiding them.
4. Check the discovery method's limits: SNMP depends on the router's MIBs and reachable devices; BGP-LS depends on the export and its completion status.

Keep the distinction between collection failure and a network fault. Use [Collector Status](Setting-Up-Topology-Discovery#collector-status) to identify the source to investigate and [No Topology Data](#no-topology-data) for connection and service checks.

### Path Incomplete or Unavailable

1. Check source and destination, address family, routing domain, selected areas, and live/historical mode.
2. Read the path explanation's stopping reason. Missing next-hop information or area coverage can prevent a complete answer even when traffic is working.
3. Inspect the affected router's routing information. For paths crossing AS boundaries, also check the relevant BGP peers and routes.
4. In Time Travel, confirm historical coverage for the routers involved. A current route does not fill a gap in past observations.

Follow [Failed Path Diagnostics](Device-and-Link-Inspection#failed-path-diagnostics) for protocol-specific checks. A calculated path is not a packet test; use its [stated interpretation](Device-and-Link-Inspection#what-the-drawn-path-means) when assessing reachability.

### History Missing or Incomplete

1. Check the selected time and the panel's available history window. Data from before recording began cannot be recovered by enabling recording now.
2. Identify the missing history: topology, interface utilization, BGP routes, or EIGRP forwarding samples. They are collected separately.
3. For BGP Replay, check the BMP target's history mode and prefix filter. **Candidate paths** requires **full** history; a best-path history cannot reconstruct unrecorded alternatives.
4. For EIGRP, read the sample time and per-router coverage. A missing sample differs from an observed empty routing table.
5. Check [retention settings](Administration#retention-section). Utilization history is configured in the network's Enrichment panel. Longer retention preserves future data for longer; it does not restore records already removed.

Some information has no historical view. For example, MPLS overlays are hidden during Time Travel, utilization coloring switches off, and available LSA header metadata remains live. See [Time Travel](Tools#time-travel) for the detailed limits.

### Cannot Log In

- **First installation**: Use `admin` / `admin` only before the required password change. Afterwards, use your chosen password.
- **Account locked**: If login protection is enabled (Max Login Attempts > 0 in System Settings), wait for the lockout duration (default 15 minutes) or ask another admin to unlock the account. With the default settings, lockout triggers after 5 consecutive failures.
- **Browser cookies**: Ensure cookies are enabled. Osprey uses HTTP-only secure cookies for JWT auth. Third-party cookie blocking or privacy extensions can interfere.
- **HTTPS certificate**: Accept the self-signed certificate in your browser. Some browsers (especially Safari) block cookies on untrusted HTTPS origins.
- **Mixed content**: If you access Osprey over HTTP instead of HTTPS and `secure_cookies: true` is set in the config, the browser will reject the cookies. Either use HTTPS or set `secure_cookies: false` (not recommended for production).
- **Clock skew**: JWT tokens have a 15-minute lifetime by default. If the server clock is significantly ahead of the client, tokens may appear expired immediately. Ensure NTP is running on the server.

**Single sign-on problems:**

- **"Single sign-on failed / could not be verified"**: usually clock skew between Osprey and the IdP (id_token validation) — verify NTP on both — or a stale login attempt (the sign-in state expires after 10 minutes; just retry).
- **"Your account is not permitted to sign in (no matching role)"**: none of the user's IdP groups matches the provider's role mapping and the default role is *Deny access*. Fix the mapping (or the IdP group membership), not the user.
- **"An account with this email already exists"**: a local account uses this email as its username and email-linking is off (default). An admin can enable **Link SSO sign-ins to existing accounts by email** in System Settings > Authentication — after reading the warning — or rename/remove the local account.
- **The provider button is missing on the login page**: the provider is disabled, or **External URL** is not set (check the provider's **Test** results and System Settings > Authentication).
- **Redirect lands on an IdP error page**: the Redirect URI registered at the IdP does not match the one shown in the provider form (it changes when External URL changes).
- **Password form is gone**: the local-login policy is `admins_only` (click "Sign in with username") or `disabled` (administrators: browse to `/?local=1`). Recovery without any working admin: `osprey auth enable-local-login` on the Osprey host.

### No Topology Data

- **Check sources**: Expand the area's **GRE**, **SNMP**, or **BGP-LS** badge. Check both process status and data freshness. A running process alone does not prove current topology coverage.
- **GRE tunnels**: Ensure the remote router has a matching GRE tunnel configured and the IGP is enabled on the tunnel interface. For OSPF, check `show ip ospf neighbor`. For IS-IS, check `show clns neighbor` or `show isis adjacency`. Verify IP connectivity between the Osprey server and the router's GRE endpoint (`ping`).
- **SNMP discovery**: Verify SNMP is reachable from the Osprey server: `snmpwalk -v2c -c community target-ip 1.3.6.1.2.1.1.1`. Check firewall rules for UDP 161. For SNMPv3, verify that engine ID, username, auth, and privacy settings match exactly.
- **Collector manager logs**: `sudo journalctl -u osprey-collector-manager -f` -- look for "starting collector" or error messages.
- **Engine logs**: `sudo journalctl -u osprey-engine -f` -- look for snapshot processing messages ("processing snapshot for area...").
- **NATS connectivity**: Verify NATS is running: `sudo systemctl status nats-server`. Check that both the engine and collector-manager can connect (look for "connected to NATS" in their logs).
- **Hierarchy mismatch**: If you deleted and re-created hierarchy entities (networks, areas), inspect the recorder/status rows beneath the affected area in the hierarchy sidebar. Expand the area to find a recorder that still references the old scope, then edit, disable or delete it there.

### No Traffic Data

- **SNMP targets**: Check **Admin > Monitoring > SNMP Targets** for target status. Active targets show a green status.
- **Consecutive failures**: Targets auto-disable after 10 consecutive failures (configurable per network under **Enrichment > Advanced > Auto-disable after**). Re-enable them manually by clicking the enable toggle.
- **Credentials**: Verify SNMP credentials are correct. For v3, auth protocol, auth password, privacy protocol, and privacy password must all match the device configuration exactly.
- **Firewall**: Ensure UDP 161 is open from the Osprey server to the managed devices. Also verify that SNMP ACLs on the device permit the Osprey server IP.
- **Poller logs**: `sudo journalctl -u osprey-snmp-poller -f` -- look for poll success/failure messages and error details.
- **Utilization not showing on canvas**: Verify that View > Color > By Utilization is selected. Utilization data takes one poll interval (default 5 minutes) to appear after targets are added.

### No BGP Data

- **BMP target status**: Check the sidebar under the BGP protocol instance -- each target shows a status indicator (green = connected, grey = pending, red = error). Alternatively, check via `GET /api/v1/bgp/targets`. If `pending`, the router hasn't connected yet.
- **Router BMP config**: Verify the router is configured to send BMP to the correct IP and port (default TCP 11019). Check `show bmp server` or equivalent on the router.
- **Firewall**: Ensure TCP 11019 is open inbound to the Osprey server from the router's management IP.
- **Connection filtering**: The BMP server only accepts connections from IPs matching registered BMP targets (`bmp_target.router_ip`). The optional `bmp.allowed_cidrs` in `osprey.yaml` adds an additional CIDR allowlist filter on top of this. If `bmp.allow_nat_fallback` is enabled, connections from unknown IPs are accepted and correlated by BMP sysName instead.
- **RIB mode**: If the BMP target's RIB mode is set to `none`, peers are tracked but no routes are processed. Change to `loc_rib` or `adj_rib_in_post` to see route data.
- **BMP server logs**: `sudo journalctl -u osprey-bmp-server -f` -- look for "BMP Peer Up", Route Monitoring activity, End-of-RIB where the selected source/RIB mode defines it, or error messages.
- **Engine logs**: `sudo journalctl -u osprey-engine -f` -- look for persisted BGP best-path deltas and, for BGP-LS, observed or quiet-inferred initial-dump completion.
- **Peers show but no routes**: Initial dump time depends on the exporter and table size. Confirm that Route Monitoring messages are arriving and that the target's RIB mode is not `none`. Do not wait indefinitely for End-of-RIB: some exporters omit it, and Loc-RIB has no completion marker. BGP-LS can infer completion from a quiet window unless **Require observed End-of-RIB** is enabled. With `adj_rib_in_post`, routes appear only after the router sends Route Monitoring messages.

### Stale Devices Won't Disappear

Unreachable devices remain visible for the configured retention period (default 7 days). To change this:

- **Admin > System Settings > Topology > Stale Device Retention**: Reduce the hours (minimum 1 hour). Note that setting this below 24 hours risks removing devices during brief maintenance windows.
- **Manual deletion**: Right-click a stale or down device on the canvas and select **Delete device** (admin only). This permanently removes the device from the database.

### Stale Devices Reappearing After Deletion

A live source can rediscover a deleted device. Check the area's recorder cards and the network's discovery settings before deleting it again. For EIGRP, deleting a device also removes its seed address, but LLDP/CDP can still find it.

Deleting an area or higher hierarchy item removes its own recorder configuration. If an enabled recorder based elsewhere also feeds that scope, Osprey blocks deletion and identifies the dependency. Manage that recorder from its home area first.

### Engine / Collector Manager / SNMP Poller Shows "Down"

The System Health popover shows heartbeat-based liveness for backend services. If a service shows "Down" or "Not responding":

- Verify the service is running: `sudo systemctl status osprey-engine` (or `osprey-collector-manager`, `osprey-snmp-poller`).
- Check the service logs for errors: `sudo journalctl -u osprey-engine -n 50`.
- Verify NATS is running -- heartbeats are published via NATS, so a NATS outage will cause all three services to appear down.
- After restarting a stopped service, its status recovers to "Healthy" within ~15 seconds (the heartbeat interval).
- The engine is treated as critical -- if it is unhealthy, the overall system status degrades to "Degraded" in the status bar.

### WebSocket Disconnections

The bottom-right status bar shows WebSocket connection state. If it shows a red indicator:

- Check that nginx is properly proxying WebSocket upgrades. The default config includes `proxy_set_header Upgrade $http_upgrade` and `proxy_set_header Connection "upgrade"` with an 86400s read timeout.
- Verify the API service is running: `sudo systemctl status osprey-api`.
- If behind an external load balancer or reverse proxy, ensure it supports WebSocket upgrades and has a sufficiently long idle timeout (Osprey WebSocket connections are long-lived).
- Check for firewalls or corporate proxies that may be terminating long-lived connections.
- The UI automatically reconnects when the WebSocket drops. If you see frequent reconnections, check network stability between the browser and server.

### UI Crash Recovery

If a rendering error occurs in the topology canvas, activity tray, or panel stack, Osprey isolates the failure to the affected zone. A fallback panel appears with the error message and a **Retry** button. The rest of the UI continues functioning normally. Clicking Retry re-renders the failed zone. Switching areas or navigating away also resets the error state automatically.

### DNS Names Not Resolving

- **PTR records**: Osprey resolves reverse DNS (PTR) records for router IDs and interface IPs. Ensure PTR records exist in your DNS infrastructure for the relevant IP addresses.
- **Trigger refresh**: Use **Tools > Refresh DNS** to force re-resolution of all cached IPs. The engine clears its DNS cache and re-resolves asynchronously -- results appear within seconds.
- **Display mode**: Choose **DNS Hostname** under **View > Node Labels**, or set the system default to `dns` under **Admin > System Settings > Display > Device Name Format**. `hostname` uses the discovered hostname, not the PTR record.
- **DNS server configuration**: The Osprey engine uses the system resolver (`/etc/resolv.conf`). Verify the DNS servers configured there can resolve PTR records for your network IP ranges.

### Database Issues

```bash
# Check PostgreSQL is running
sudo systemctl status postgresql

# Check database exists
sudo -u postgres psql -l | grep osprey

# Check the database locally as the PostgreSQL administrator
sudo -u postgres psql -d osprey -c "SELECT 1;"

# Run migrations manually (use the password from /etc/osprey/osprey.env)
/usr/bin/osprey migrate --db-url "postgres://osprey:PASSWORD@localhost:5432/osprey?sslmode=disable"

# Check migration state
sudo -u postgres psql osprey -c "SELECT version, dirty FROM schema_migrations;"
```

**Dirty migration state** means a migration did not finish successfully. Do not clear the flag and retry without checking what ran: the recorded version and actual schema may differ.

1. Back up the database and read the service or installer error.
2. Check `SELECT version, dirty FROM schema_migrations;` as the PostgreSQL administrator.
3. Have the database administrator or Osprey support verify the schema against that migration and determine the correct recovery version.
4. Resume migrations only after the schema and recorded version agree.

**Disk space**: PostgreSQL requires free disk space for WAL (write-ahead log) and temporary files. If the disk is full, PostgreSQL may stop accepting writes. Free space and restart: `sudo systemctl restart postgresql`.

### Service Won't Start

```bash
# Check service logs for the specific error
sudo journalctl -u osprey-engine --no-pager -n 50
sudo journalctl -u osprey-api --no-pager -n 50
sudo journalctl -u osprey-collector-manager --no-pager -n 50
sudo journalctl -u osprey-snmp-poller --no-pager -n 50
sudo journalctl -u osprey-bmp-server --no-pager -n 50
```

Common error messages and solutions:

| Error | Cause | Solution |
|-------|-------|----------|
| `connection refused` (port 5432) | PostgreSQL not running | `sudo systemctl start postgresql` |
| `connection refused` (port 4222) | NATS not running | `sudo systemctl start nats-server` |
| `permission denied` | File permissions wrong | Check ownership: `ls -la /etc/osprey/`. The `.env` file should be `root:osprey 0640`. |
| `address already in use` | Another process on the port | Find it: `sudo ss -tlnp \| grep :8080` and stop the conflicting process. |
| `migration dirty` | A migration failed mid-way | See [Database Issues](#database-issues) above for dirty migration fix. |
| `YAML parse error` | Syntax error in config | Validate: `python3 -c "import yaml; yaml.safe_load(open('/etc/osprey/osprey.yaml'))"` |
| `invalid JWT secret` | Secret too short | Generate a new one: `openssl rand -base64 32` and update `/etc/osprey/osprey.env`. |
| `encryption_key not set` warning | No encryption key configured | Generate: `openssl rand -base64 32` and set `OSPREY_ENCRYPTION_KEY` in `/etc/osprey/osprey.env`. Restart services — existing plaintext credentials are encrypted automatically on startup. |

### NATS Issues

```bash
# Check NATS status
sudo systemctl status nats-server

# View NATS logs
sudo journalctl -u nats-server -f

# Verify NATS is listening
ss -tlnp | grep 4222

# Test NATS connectivity (if nats CLI is installed)
nats server ping
```

If NATS fails to start, check that the configuration file exists at `/etc/osprey/nats.conf` and that the JetStream data directory `/var/lib/nats/jetstream` exists and is writable.

### nginx Issues

```bash
# Test nginx configuration
sudo nginx -t

# Check nginx status
sudo systemctl status nginx

# View nginx error log
sudo tail -50 /var/log/nginx/error.log

# Verify the Osprey site is enabled
ls -la /etc/nginx/sites-enabled/osprey
```

Common issues:

- **502 Bad Gateway**: The API service is not running or not listening on port 8080. Check: `sudo systemctl status osprey-api`.
- **SSL certificate errors**: Regenerate the self-signed certificate: `sudo openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout /etc/osprey/certs/osprey.key -out /etc/osprey/certs/osprey.crt -subj "/CN=osprey"` then `sudo systemctl reload nginx`.
- **Port 80/443 conflict**: Another web server (Apache, etc.) may be using the ports. Check: `sudo ss -tlnp | grep -E ':80|:443'`.

### Performance

- **Large topologies**: Start with **Area Cloud Overview** or select fewer areas. Hide unnecessary labels and area boundaries. Use **Geometric** for grid placement if that makes the view easier to read; arranging many nodes can still be expensive.
- **SNMP polling**: For a non-critical network, open its **Enrichment** panel from the sidebar and increase **Advanced > Counter poll interval**. The default 5-minute interval works well for most deployments. Consider increasing the per-network PDU timeout for high-latency WAN devices.
- **Event and snapshot retention**: Reduce retention in System Settings if disk space is constrained. Events default to 90 days; snapshots default to 30 days.
- **Browser memory**: Close or minimize the Link Detail Panel when not actively monitoring traffic (it triggers 10-second boosted polling). Hide unnecessary columns in report panels. Minimized panels retain their state and pause active polling. For very large topologies, use filters (View > Filters) to reduce the number of rendered nodes.
- **Database growth**: The largest tables are typically `topology_event` and `topology_snapshot`. Monitor database size with: `sudo -u postgres psql osprey -c "SELECT pg_size_pretty(pg_database_size('osprey'));"`. The retention settings in System Settings control automatic purging.
- **SNMP poller concurrency**: One poller service handles targets concurrently and spreads their polling times. If polling cannot keep up, increase per-network intervals and tune PDU timeouts/retries. Do **not** start multiple poller instances: each instance would poll the same targets and duplicate collection.



### Inspect advertised SR policies

The **BGP-LS → SRv6 SIDs** tab lists explicit node SID advertisements, with the advertising node, topology, algorithm and behavior. Each row identifies whether it arrived via BMP or a direct BGP-LS peer. Stale means a monitoring gap; withheld attributes do not establish a usable behavior. Node, link and prefix rows show advertised capabilities/MSDs, End.X and locators. For projected IS-IS sources, the same evidence appears in the device’s SRv6 tab; an explicit SID can remain visible when its locator was not exported.

Open **BGP-LS → SR policies** to inspect candidate paths exported by routers.
The router must export SR-policy state into BGP-LS; ordinary topology export
alone may not include it. Osprey receives it through an enabled BGP-LS BMP
target or an existing receive-only BGP-LS peer.

Each card shows the headend, endpoint, color, advertised preference and ordered
encoded SID lists. Exporter and reporting peer are separate: a router may relay
another router's policy. Different sources can disagree and remain separate.
Use **Refresh** to read updates and withdrawals, and **Include stale** to inspect
observations retained after a monitoring gap. Stale does not mean withdrawn.

Advertised policy state does not verify hardware installation, traffic delivery
or fast repair activation. Encoding details flag the measured older Junos format;
encoded SID values and raw flags must not be read as proof of installation.


Choose **View in topology** on a policy to open its node associations.
Osprey marks the headend and numbers matched nodes in segment-list order.
Click a matched node name to open its details. Choose a segment list when
several were advertised; **Show associated nodes** toggles the highlights.

Matches use exact advertisements within the exporter’s configured routing
domain. Unknown or ambiguous SID owners are not selected automatically. Stale
source evidence is labeled separately. The open panel refreshes every 15 seconds;
closing, minimizing or entering historical mode removes the highlights.
These node associations do not show the actual traffic path or installed state.
