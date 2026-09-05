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

GRE collectors create tunnel interfaces via netlink and capture packets with raw sockets. On kernel 6.x, `CAP_NET_ADMIN` and `CAP_NET_RAW` within the container's user namespace are sufficient — both are kept by default in Proxmox unprivileged containers. If GRE tunnel creation fails with a permission error, AppArmor may be blocking netlink operations. Resolve by adding:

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
3. **Add an Area** (OSPF area or IS-IS level) with a collector to start discovering topology (see [Section 3](Setting-Up-Topology-Discovery#3-setting-up-topology-discovery)).

The sidebar shows the result: a network, the protocol instances underneath it, and each instance's areas with a badge per discovery method.

![Hierarchy sidebar: a network containing an OSPF and an OSPFv3 instance, each listing its areas with GRE and SNMP badges](images/ug-02-hierarchy.webp)

You only need to create additional Routing Domains manually if you have VRFs or L3VPNs. Use the **+ icon** on a network and select "Add Routing Domain" for this.

![The + menu on a network row, offering Add Protocol Instance and Add Routing Domain](images/ug-03-add-menu.webp)

> **Tip**: Admin and engineer users see small action icons (add, edit, delete) when hovering over hierarchy items in the sidebar. Operator-role users can browse the hierarchy and view topology but cannot modify it.
