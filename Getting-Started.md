## 1. Getting Started

### System Requirements

- **Server**: Debian 12 or 13, or Ubuntu 24.04 or later, on x86-64 (a processor with AVX2). A container works too; see [LXC](#lxc-containers-proxmox).
- **Memory and disk**: the number of BGP routes decides, more than the number of routers. Without BGP the five services use a few hundred megabytes. With full internet tables, plan 16 GB of memory for up to four BMP sessions without full history, 32 GB for up to eight sessions with it, and 64 GB for twenty or more. The traffic history is the largest part of the database in most networks: about 5.6 kB per port per day. By default Osprey keeps 30 days and removes whole months, so up to 61 days are stored.
- **Browser**: a current one. Osprey is tested in Chrome.
- **Network**: from Osprey to the routers UDP 161 (SNMP), IP protocol 47 (GRE) where you use tunnels, and TCP 22 for the terminal; from the routers to Osprey TCP 11019 (BMP) and, for GRE, protocol 47; from your browser TCP 443. A direct BGP-LS peer needs TCP 179 from Osprey to the router.

### Installation

#### Debian Package (recommended for production)

The package has a hard dependency on `nats-server`. On Debian 13 (Trixie), `apt` resolves it automatically from the distribution repository. On Debian 12 (Bookworm) and Ubuntu releases where that package is not available in the configured repositories, install a compatible `nats-server` package manually **before** installing Osprey, then verify it:

```bash
command -v nats-server
```

Then install Osprey:

```bash
sudo apt install ./osprey_<version>_amd64.deb
```

After all package dependencies are available, the installer:

- Installs PostgreSQL, nginx, and the other declared dependencies
- Creates the `osprey` system user and database
- Generates a random database password, JWT secret, and encryption key (stored in `/etc/osprey/osprey.env`)
- Creates a self-signed TLS certificate (valid for 10 years, stored in `/etc/osprey/certs/`)
- Runs all database migrations
- Enables the nginx site and removes the default site to avoid port conflicts
- Starts all five Osprey services via systemd (`osprey-engine`, `osprey-api`, `osprey-collector-manager`, `osprey-snmp-poller`, `osprey-bmp-server`) under `osprey.target`

After installation you will see a summary:

```
Osprey installed successfully.
  Web UI:  https://localhost/
  Login:   admin / admin
  Config:  /etc/osprey/osprey.yaml
  Secrets: /etc/osprey/osprey.env
  Status:  systemctl status osprey.target
```

The `Login:` line is shown only on a first install, when the default `admin / admin`
credentials are still in effect. On upgrades — or any time the admin password has already
been changed — it instead reads `use your existing admin credentials`, so the summary never
advertises a password that no longer works.

> **Tip**: The `.deb` package works on Debian 12 (Bookworm), Debian 13 (Trixie), and Ubuntu 24.04+.

#### LXC Containers (Proxmox)

Osprey runs in both privileged and unprivileged LXC containers.

**Privileged LXC** — no special configuration needed. Install the `.deb` package as on bare metal.

**Unprivileged LXC** — requires `nesting` for systemd. Add to `/etc/pve/lxc/<CTID>.conf`:

```
features: nesting=1
```

GRE recorders create tunnel interfaces via netlink and capture packets with raw sockets. On kernel 6.x, `CAP_NET_ADMIN` and `CAP_NET_RAW` within the container's user namespace are sufficient — both are kept by default in Proxmox unprivileged containers. If GRE tunnel creation fails with a permission error, AppArmor may be blocking netlink operations. Resolve by adding:

```
lxc.apparmor.profile: unconfined
```

SNMP-only deployments (no GRE tunnels) work in unprivileged containers without any extra configuration beyond `nesting=1`.

#### Upgrading

When upgrading Osprey (installing a newer `.deb` package):

1. The postinst script automatically runs database migrations.
2. All five services are restarted.
3. Existing configuration in `/etc/osprey/osprey.yaml` and `/etc/osprey/osprey.env` is preserved (these are conffiles).
4. If a migration fails, the package install continues, but the summary says that the database was not updated and gives the commands to run once the cause is solved. Until then **System Health** shows the database as **Needs attention** with the reason, because answers can be wrong.

An upgrade does not change how an existing IS-IS recorder works. Only a multi-level recorder with
**Bootstrap strict per-area recorders** checked is split into a recorder per area; new multi-level
recorders have it checked, older ones do not. The switch for the whole installation is
`snmp.isis_bootstrap_enabled` in `osprey.yaml`, which is on in the shipped file and off when the key
is missing.

An upgrade replaces `osprey.yaml` when you never changed it. For a changed file, dpkg asks which
version to keep; its default keeps yours. For an unattended upgrade, pass
`--force-confdef --force-confold` so that dpkg takes that default without asking.

Before you downgrade after such a split, follow the rollback procedure in
[IS-IS bootstrap to strict per-area recorders](Setting-Up-Topology-Discovery#is-is-bootstrap-to-strict-per-area-recorders).

An older release kept the recorders made by a split read-only. An upgrade makes them ordinary recorders, after a check of each group. A change to a recorder can wait a moment while that runs: if a request times out, look at the result before you send it again. A group that does not pass the check stays **Managed**; the collector-manager log says why, and Prometheus has `osprey_manager_isis_bootstrap_ownership_pending`.

```bash
# Upgrade
sudo apt install ./osprey_<new-version>_amd64.deb

# Verify the target and all five services after upgrade
systemctl status osprey.target 'osprey-*.service'

# If migrations failed: solve the cause, then
sudo osprey migrate
sudo systemctl restart osprey.target
```

### Using Your Own Certificate

The installer makes a self-signed certificate, for which every browser warns. To use your own:

1. Put the certificate, followed by any intermediate certificates, in `/etc/osprey/certs/osprey.crt` and the private key in `/etc/osprey/certs/osprey.key`. Keep a copy of the old files.
2. Protect the key: `sudo chown root:osprey /etc/osprey/certs/osprey.key && sudo chmod 0640 /etc/osprey/certs/osprey.key`
3. Check and load it: `sudo nginx -t && sudo systemctl reload nginx`

An upgrade does not replace these files. Osprey does not renew a certificate: when yours comes from a service that does, let it reload nginx afterwards.

### Removing Osprey

`sudo apt remove osprey` stops the services and leaves the configuration, the secrets and the database in place; installing the package again continues with them.

`sudo apt purge osprey` also deletes `/etc/osprey`, with the encryption key and the TLS certificate. The database stays, but the stored credentials in it cannot be read without that key. Save `/etc/osprey/osprey.env` first if you want to use the database again. To delete the database as well:

```bash
sudo -u postgres dropdb osprey
sudo -u postgres dropuser osprey
```

### First Login

Open your browser to `https://your-server/` (port 443). Accept the self-signed certificate warning. Log in with the default credentials:

| Field | Value |
|-------|-------|
| Username | `admin` |
| Password | `admin` |

![The Osprey sign-in screen: username and password fields above a Sign In button](images/ug-01-login.webp)

On first login, you must change the default password before continuing. Enter `admin` as the current password and choose a new one. The default policy requires at least 8 characters, an uppercase letter, a number, and a special character.

A yellow banner also appears while you use the default `admin` username. Its **Change Password** form lets you change the password again. Dismissing the banner hides it for the current session. Administrators can also manage passwords under **Admin > Users & Security > Users**.

### Account Security panel

Click the **shield icon** in the top-right header to open **Account Security**. It shows who you are signed in as (role and sign-in method) and offers two self-service actions for local accounts:

- **Change password** — enter your current password and a new one. The security policy (minimum length, character requirements) is enforced server-side. After a successful change, **every other session is signed out**; the session you changed it from stays signed in. Accounts that sign in through SSO or LDAP change their password at the identity provider instead.
- **Two-factor authentication** — see below.

#### Two-Factor Authentication (TOTP)

Password-based sign-in can use a time-based one-time code (TOTP) as a second factor. In the **Account Security** panel (shield icon), click **Enable**: scan the QR code with an authenticator app (or type the key manually), enter the 6-digit code to confirm, and **save the recovery codes** shown once — each works a single time if you lose your device. At the next sign-in, after your password you'll be asked for the code (or a recovery code).

- MFA can be made **mandatory for chosen roles** in **Admin > System Settings > Authentication** (`auth.mfa.required_roles`); users in those roles set up an authenticator at their next sign-in.
- **Admins** can clear a user's second factor (lost device) with **Reset MFA** in User Management; the user re-enrolls at next sign-in.
- Single sign-on accounts do their second factor at the identity provider, not in Osprey.

### Your First Working Topology

Use this route after installing Osprey and changing the initial password. Creating a network and adding recorders requires an administrator or engineer account.

1. [Create a network and protocol instance](Setting-Up-Topology-Discovery#creating-the-hierarchy). For example, create a network called **Production** and an instance for your existing OSPF process.
2. [Choose a discovery method](Setting-Up-Topology-Discovery#3-setting-up-topology-discovery). Use SNMP if the router exposes the required database through SNMP, or GRE if you can configure a monitoring adjacency. Follow that method's setup instructions and router example.
3. Open the area's recorder card and [check its status](Setting-Up-Topology-Discovery#collector-status). Confirm that data is arriving and that the recorder covers the intended area. A green process indicator alone is not enough.
4. [Select the area](Topology-Canvas#selecting-an-area) in the sidebar. Locate a known router and one of its expected neighbors. Click them to inspect their identities and links.
5. [Enable SNMP traffic monitoring](Setting-Up-Topology-Discovery#snmp-traffic-monitoring) if you also want interface rates and utilization. This is separate from receiving the topology.
6. Open a [link's traffic graph](Device-and-Link-Inspection#traffic-graphs-mrtg-style). Check its latest sample and direction. Allow a polling interval for new counters to arrive.

You should now have a topology you can compare with your routers, plus traffic measurements where SNMP access is available. Continue with [common tasks](#common-tasks), or use [No Topology Data](Troubleshooting#no-topology-data) if the first area stays empty.

### Mobile and Touch

On phones and small tablets, open the main menu with the **hamburger button**. The sidebar slides in from the left; tap outside it or press **Escape** to close it. Panels fill the screen. Minimize them to the bar at the bottom to switch between panels.

On the topology canvas, drag to pan and pinch to zoom. **Tap** a device or link for details. **Long-press** or tap with two fingers to open its context menu. Time Travel and Simulation also support touch; drag their time slider to move through history. Wide tables scroll sideways.

The mobile layout applies below 1024 pixels wide. The terminal and administrative forms work on a phone, but are easier to use on a larger screen.

### Help Menu

The **Help** menu provides:

- **User Guide**: Opens this user guide in a new tab.
- **Keyboard Shortcuts**: Opens the shortcut reference (also accessible via `?`).
- **About Osprey**: Shows version and build information.

### Understanding the Hierarchy

Osprey organizes network data in a hierarchy:

```
Network → Autonomous System → Routing Domain → Protocol Instance → Area → Devices/Links
```

- **Network**: Top-level organizational boundary (e.g., "Production", "Lab").
- **Autonomous System**: BGP AS number (auto-created; not a level of its own in the sidebar).
- **Routing Domain**: Global routing table, VRF, or L3VPN (a "default" domain is auto-created with each network).
- **Protocol Instance**: A routing process. For OSPF: `router ospf 1` (shown as "OSPF 1" or "OSPFv3 1"; an OSPFv3 instance carrying IPv4 adds "(v4)"). For IS-IS: `router isis CORE` (shown as "IS-IS CORE"). Supports OSPFv2, OSPFv3 (with IPv6 or IPv4 address family), IS-IS (ISO 10589), EIGRP, and BGP.
- **Area**: An OSPF area (e.g., `0.0.0.0` for the backbone) or an IS-IS level (Level 1 or Level 2).

In practice, the Autonomous System and default Routing Domain are created automatically when you add a network. The sidebar has no AS level of its own (a network that carries BGP shows its AS number beside its name), so the typical workflow is:

1. **Create a Network** (e.g., "Production") -- this auto-creates a default AS (65000) and a default Routing Domain ("default", type global) behind the scenes.
2. **Add a Protocol Instance** under the network (e.g., OSPF process 1 or IS-IS instance "CORE").
3. **Add an Area** (OSPF area or IS-IS level) with a recorder to start discovering topology (see [Section 3](Setting-Up-Topology-Discovery#3-setting-up-topology-discovery)).

The sidebar shows the result: a network, the protocol instances underneath it, and each instance's areas with a badge per discovery method.

![Hierarchy sidebar: a network with its AS number and a BGP group of BMP sources, then an OSPF instance listing its areas with GRE and SNMP badges, and an OSPFv3 instance below it](images/ug-02-hierarchy.webp)

You only need to create additional Routing Domains manually if you have VRFs or L3VPNs. Use the **+ icon** on a network and select "Add Routing Domain" for this.

![The + menu on a network row, offering Add Protocol Instance and Add Routing Domain](images/ug-03-add-menu.webp)

> **Tip**: Admin and engineer users see small action icons (add, edit, delete) when hovering over hierarchy items in the sidebar. Operator-role users can browse the hierarchy and view topology but cannot modify it.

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

### Understanding Data Quality

Before interpreting a map, report, or path, check **what is selected**, **where its data came from**, and **when it was observed**. A working recorder can still cover only part of your network.

#### Scope and Sources

The checked areas in the sidebar determine the visible topology. Some panels also have their own network, AS, protocol, or address-family selector. Check both selections when two views seem to disagree.

| Source | What it contributes | What else you may need |
|---|---|---|
| GRE recorder | OSPF or IS-IS link-state data received through an adjacency | SNMP for interface counters and device details |
| SNMP recorder | Routing information exposed by the router's MIBs | Additional router access where the MIB or selected seed gives only partial coverage |
| BGP-LS source | Router-exported nodes, links, and prefixes | GRE for original LSA/LSP headers; SNMP for traffic counters |
| BMP target | BGP peers and routes exported by the monitored sessions | A history mode that records the detail you want to replay |
| SNMP enrichment | Interface rates, hardware details, LLDP/CDP neighbors, and supported service information | The relevant per-network discovery settings and router MIB support |

Device details label the source as **LSDB read**, **MIB reported**, or **Router exported**. These labels explain how the information was obtained. See the [glossary](#glossary) for the terms used throughout the guide.

#### Freshness and Missing Values

| What you see | How to read it | What to check next |
|---|---|---|
| Recorder **running** | Its process is active | Last received data and area verification on the recorder card |
| **Stale**, **partial**, or **incomplete** | Some information is old or missing | The panel's source, timestamp, and stated reason |
| A blank rate or unavailable utilization | No usable measurement is shown | SNMP target, sample time, interface mapping, and live/historical mode |
| A measured rate of zero | The displayed sample records no traffic for that interval | Whether that interval and direction match your question |
| An empty report | No rows are available for the current selection and filters | Scope, filters, source support, and collection status |
| An unchanged topology | No change is visible | Recorder freshness; a stable network does not need to change to remain healthy |

A missing value is not evidence of a healthy or idle network. Conversely, missing coverage does not prove a network fault. Follow the reason shown by the panel before changing router configuration.

#### Paths, Overlays, and History

A path can be calculated from topology or assembled from recorded routing decisions. Read its explanation and any incomplete segments before using it to assess reachability. [Path interpretation](Device-and-Link-Inspection#what-the-drawn-path-means) describes the differences. A service overlay shows VPN membership or tunnel endpoints; it does not necessarily trace the links carrying packets.

In [Time Travel](Tools#time-travel), check the selected time and the coverage notes in the panel. Topology, traffic, BGP, and EIGRP history are recorded separately. One can be available while another is missing. Simulation results describe the model at the selected time; they are not measurements of a change applied to routers.

### Common Tasks

These procedures connect the panels used for everyday investigation and maintenance. Check the [scope, source, and freshness of the data](#understanding-data-quality) before drawing a conclusion.

#### Investigating an Outage

1. Open **Alerts > Active Alerts** and note the affected device or link and the event time. If you acknowledge an alert, that records attention; it does not repair the fault.
2. Find the related [incident](Alerts-and-Incidents#incident-correlation) in the dashboard or Activity Tray. Expand it to see the grouped symptoms and proposed root cause.
3. Open the affected [device](Device-and-Link-Inspection#node-detail-panel) or [link](Device-and-Link-Inspection#link-detail-panel). Compare neighbor states, protocol states, and traffic. Check whether the source itself has lost contact.
4. Use [Time Travel](Tools#time-travel) to compare the topology before and after the event. Confirm historical coverage for the devices involved.
5. Use [Topology Diff](Reports#topology-diff) to list changes, and inspect a [path](Device-and-Link-Inspection#spf-path-visualization) between affected endpoints. Read any missing-data explanation before concluding that traffic was unreachable.
6. Export the relevant report or topology for your incident record. Click **Go Live** when finished and check the current state.

Incident correlation is a starting point for investigation. A monitoring outage can remove visibility without proving a device or circuit failed.

#### Preparing Network Maintenance

Administrators and engineers can manage maintenance windows. Simulation itself evaluates the discovered model and does not apply router changes.

1. Select the affected areas and confirm that the devices, links, and traffic samples are current.
2. Open **Tools > Simulation** and check the protocol instance selector.
3. Add the planned link, node, or peer failures. For a shared failure such as several circuits in one duct, use an [SRLG](Tools#simulation-mutations-tab) containing those links.
4. Inspect [Impact](Tools#simulation-impact-tab) for isolated devices and estimated utilization. Read the traffic estimate's available data and limitations. If the tab reports that the scenario was not evaluated, or only in part, resolve that first: an empty result then says nothing about the planned change.
5. Inspect [Paths](Tools#simulation-paths-tab) for changed or broken routes. Check important source/destination pairs as well as the summary.
6. Save the changes in [Scenarios](Tools#simulation-scenarios-tab) so the same case can be reviewed again. A saved scenario stores the simulated changes; later results depend on the topology used when it is loaded.
7. If appropriate, create a [maintenance window](Alerts-and-Incidents#maintenance-windows) with the intended scope and times. This suppresses matching alerts; it does not perform the maintenance.
8. Return to live mode before checking the actual change. Compare the observed result with the simulation and investigate any differences.

#### Explaining a Route Change

For BGP, this workflow requires recorded history covering the time and prefix in question. Enabling history now does not reconstruct earlier changes.

1. Open **Reports > Routing > BGP Routes**. Select the relevant AS and routing domain, then find the prefix.
2. Check the selected route's peer, next hop, and AS path. Use [Route Explanation](Device-and-Link-Inspection#route-explanation) when investigating how the route contributes to an end-to-end path.
3. Open the row's **↺ replay** action to view [BGP Change Replay](Reports#bgp-change-replay).
4. Step through the events around the reported change. Compare the old and new next hop and AS path, and look for a peer-state change or withdrawal.
5. Use **Compare** to compare two times. If the target recorded **full** history, inspect **Candidate paths** to see the alternatives that were recorded.
6. Check other affected prefixes in [BGP AS Flow](Reports#bgp-as-flow) when you need the broader AS view.

For OSPF, IS-IS, or EIGRP, start with the device's routing table and path explanation, then compare the available history in Time Travel. The available detail depends on the protocol and recording method.
