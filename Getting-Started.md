## 1. Getting Started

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

### First Login

Open your browser to `https://your-server/` (port 443). Accept the self-signed certificate warning. Log in with the default credentials:

| Field | Value |
|-------|-------|
| Username | `admin` |
| Password | `admin` |

![The Osprey sign-in screen: username and password fields above a Sign In button](images/ug-01-login.webp)

On first login, you must change the default password before continuing. Enter `admin` as the current password and choose a new one. The default policy requires at least 8 characters, an uppercase letter, a number, and a special character.

A yellow banner also appears while you use the default `admin` username. Its **Change Password** form lets you change the password again. Dismissing the banner hides it for the current session. Administrators can also manage passwords under **Admin > Users & Security > Users**.

### Your First Working Topology

Use this route after installing Osprey and changing the initial password. Creating a network and adding recorders requires an administrator or engineer account.

1. [Create a network and protocol instance](Setting-Up-Topology-Discovery#creating-the-hierarchy). For example, create a network called **Production** and an instance for your existing OSPF process.
2. [Choose a discovery method](Setting-Up-Topology-Discovery#3-setting-up-topology-discovery). Use SNMP if the router exposes the required database through SNMP, or GRE if you can configure a monitoring adjacency. Follow that method's setup instructions and router example.
3. Open the area's recorder card and [check its status](Setting-Up-Topology-Discovery#collector-status). Confirm that data is arriving and that the recorder covers the intended area. A green process indicator alone is not enough.
4. [Select the area](Topology-Canvas#selecting-an-area) in the sidebar. Locate a known router and one of its expected neighbors. Click them to inspect their identities and links.
5. [Enable SNMP traffic monitoring](Setting-Up-Topology-Discovery#snmp-traffic-monitoring) if you also want interface rates and utilization. This is separate from receiving the topology.
6. Open a [link's traffic graph](Device-and-Link-Inspection#traffic-graphs-mrtg-style). Check its latest sample and direction. Allow a polling interval for new counters to arrive.

You should now have a topology you can compare with your routers, plus traffic measurements where SNMP access is available. Continue with [common tasks](Tools#common-tasks), or use [No Topology Data](Troubleshooting#no-topology-data) if the first area stays empty.

### Mobile and Touch

On phones and small tablets, open the main menu with the **hamburger button**. The sidebar slides in from the left; tap outside it or press **Escape** to close it. Panels fill the screen. Minimize them to the bar at the bottom to switch between panels.

On the topology canvas, drag to pan and pinch to zoom. **Tap** a device or link for details. **Long-press** or tap with two fingers to open its context menu. Time Travel and Simulation also support touch; drag their time slider to move through history. Wide tables scroll sideways.

The mobile layout applies below 1024 pixels wide. The terminal and administrative forms work on a phone, but are easier to use on a larger screen.

### Understanding the Hierarchy

Osprey organizes network data in a hierarchy:

```
Network → Autonomous System → Routing Domain → Protocol Instance → Area → Devices/Links
```

- **Network**: Top-level organizational boundary (e.g., "Production", "Lab").
- **Autonomous System**: BGP AS number (auto-created, hidden in the UI).
- **Routing Domain**: Global routing table, VRF, or L3VPN (a "default" domain is auto-created with each network).
- **Protocol Instance**: A routing process. For OSPF: `router ospf 1` (shown as "OSPF 1" or "OSPFv3 1 (v6)"). For IS-IS: `router isis CORE` (shown as "IS-IS CORE"). Supports OSPFv2, OSPFv3 (with IPv6 or IPv4 address family), IS-IS (ISO 10589), EIGRP, and BGP.
- **Area**: An OSPF area (e.g., `0.0.0.0` for the backbone) or an IS-IS level (Level 1 or Level 2).

In practice, the Autonomous System and default Routing Domain are created automatically when you add a network. The sidebar hides the AS level entirely, so the typical workflow is:

1. **Create a Network** (e.g., "Production") -- this auto-creates a default AS (65000) and a default Routing Domain ("default", type global) behind the scenes.
2. **Add a Protocol Instance** under the network (e.g., OSPF process 1 or IS-IS instance "CORE").
3. **Add an Area** (OSPF area or IS-IS level) with a recorder to start discovering topology (see [Section 3](Setting-Up-Topology-Discovery#3-setting-up-topology-discovery)).

The sidebar shows the result: a network, the protocol instances underneath it, and each instance's areas with a badge per discovery method.

![Hierarchy sidebar: a network containing an OSPF and an OSPFv3 instance, each listing its areas with GRE and SNMP badges](images/ug-02-hierarchy.webp)

You only need to create additional Routing Domains manually if you have VRFs or L3VPNs. Use the **+ icon** on a network and select "Add Routing Domain" for this.

![The + menu on a network row, offering Add Protocol Instance and Add Routing Domain](images/ug-03-add-menu.webp)

> **Tip**: Admin and engineer users see small action icons (add, edit, delete) when hovering over hierarchy items in the sidebar. Operator-role users can browse the hierarchy and view topology but cannot modify it.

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

Device details label the source as **LSDB read**, **MIB reported**, or **Router exported**. These labels explain how the information was obtained. See the [glossary](Configuration-Reference#glossary) for the terms used throughout the guide.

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
