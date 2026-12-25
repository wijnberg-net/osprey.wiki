## 3. Setting Up Topology Discovery

Choose a discovery method based on the access your routers provide:

| Method | Router setup | What Osprey receives | Update timing |
|---|---|---|---|
| **GRE recorder** | Configure a GRE tunnel and an OSPF or IS-IS adjacency | Link-state database, including protocol headers | As the router floods changes |
| **SNMP recorder** | Enable SNMP and allow access from Osprey | OSPF or IS-IS database contents exposed by the router's MIB | At the recorder's poll interval; a change of only a summary or external route within about three minutes, and up to 15 minutes in a very large database |
| **BGP-LS source** | Export link-state data through BMP or a direct BGP peering | Router-exported nodes, links, and prefixes | As the router exports changes |

GRE and SNMP can cover the same area, and read the same contents from it. For a backbone or another area that matters, use GRE for its speed and keep an SNMP recorder on a different router beside it: when one of the two loses its router, the other keeps the area current. When none is left, the area keeps its last known state and is shown as stale; create an [alert rule](Alerts-and-Incidents#creating-an-alert-rule) on `area_stale` to be told. For many small areas, SNMP alone is less work, since it needs no tunnel on the routers. Replacing SNMP by GRE saves little SNMP load: it removes the database read on one router per area, while interface counters, BGP and EIGRP are still read over SNMP on every device.

BGP-LS can supply topology where neither is available; see [BGP-LS setup](#bgp-ls-topology-export-two-ways-in) for source selection and limits. Available detail depends on what the router exposes.

**EIGRP** uses SNMP to read each router's neighbors and forwarding information. It has no shared link-state database. **BGP routes and history** use BMP. **Layer 2 neighbors** use LLDP/CDP through SNMP. Their setup is described below.

An EIGRP path can contain a next hop of which Osprey does not know that the
router uses it. Osprey then gives a warning. If this affects the exit from the
network, that domain and the ones after it are marked **inferred**. The path is
still drawn, but it is not confirmed. That the path reaches the network of the
destination does not prove that packets arrive.

For IPv6 EIGRP routers that support it, a full read of the routes also records
which next hops the router installed, and Osprey follows those. Older history,
and routers that do not give this information, keep the warning. When a read
fails, the last one stays in use.


The **LSDB Browser** shows the header of an LSA: its age, sequence number and checksum. A GRE recorder has it the moment the LSA changes, an SNMP recorder when it next reads the database. BGP-LS does not carry LSA/LSP headers. Where only a part has one, the browser shows how many.

### Creating the Hierarchy

Before adding recorders, create the network hierarchy in the sidebar.

**Step 1 -- Create a Network:**

1. Open the sidebar by clicking the toggle tab on the left edge of the screen (or via **View > Sidebar**).
2. Click the **+ icon** next to the "Networks" heading at the top.
3. Enter a name (e.g., "Production"; letters, digits, hyphens and underscores, no spaces), the number of your autonomous system (e.g., `65000`) and an optional description. A 4-byte AS number is written as one number: `65636`, not `1.100`.
4. Click **Create**.

This also creates the Autonomous System with that number and a default Routing Domain ("default", type global) behind the scenes. You do not need to create these manually.

> **Networks may overlap.** Router IDs, IS-IS system IDs and IP addresses belong to the network they are seen in. The router `1.1.1.1` of one customer and that of another stay two routers, each with its own names, links and alerts. A router at the border of two networks is therefore shown once in each. Within one network every router needs its own router ID.

**Step 2 -- Add a Protocol Instance:**

1. Hover over the network name in the sidebar and click the **+** icon that appears.
2. Select **Add Protocol Instance**.
3. Choose the protocol (**OSPFv2**, **OSPFv3**, **IS-IS**, **EIGRP**, or **BGP**) and enter an identifier:
   - **OSPF**: Enter a process ID (e.g., `1` for `router ospf 1`). When OSPFv3 is selected, an address family selector appears (IPv6 default, IPv4 for RFC 5838 AF extensions).
   - **IS-IS**: Enter an instance tag (e.g., `CORE` for `router isis CORE`). Shown in the sidebar as "IS-IS CORE".
   - **EIGRP**: Enter the EIGRP AS number and select IPv4 or IPv6 for the initial instance. The recorder discovers both families; see [EIGRP recording](#eigrp-recording).
   - **BGP**: Enter the local ASN (e.g., `65000`). Only one BGP protocol instance is allowed per routing domain. BGP instances do not have areas -- instead, you add BMP targets under them (see [Setting Up BGP Monitoring](#setting-up-bgp-monitoring-bmp)).
   - Optionally add a description.
4. Click **Create**.

**Step 3 -- Add an Area with a Collector:**

Areas (OSPF areas or IS-IS levels) are created together with their first recorder through the **Add Area + Recorder** dialog. Hover over the Protocol Instance, click **+**, and select **Add Area + Recorder**. This opens a dialog where you can specify the area ID (or IS-IS level), area type, and recorder configuration all at once. See Method 1 or Method 2 below.

Alternatively, if you need additional routing domains (for VRFs or L3VPNs), hover over the network, click **+**, and select **Add Routing Domain**.

> **Tip**: You can also add recorders to existing areas. Hover over an area in the sidebar, click the **+** icon, and choose **Add GRE Recorder** or **Add SNMP Recorder**. An area can have both a GRE recorder and an SNMP recorder simultaneously.

### Editing or Deleting the Hierarchy

Admins and engineers can edit or delete hierarchy entries using the buttons that appear when hovering over a sidebar row. Use **Edit** to change an existing entry; deleting and recreating it is not a rename.

Deletion permanently removes the selected entry and its children. Read the confirmation carefully, especially when deleting a network or protocol instance. If a recorder assigned elsewhere still discovers this scope, disable or rescope that recorder first; Osprey refuses the deletion while that conflict remains.

Where offered, **Also delete topology history** removes the associated historical data too. Leave it unchecked to retain history, but do not expect discovery to reconnect it later: rediscovered entries receive new identities, and old identity-bound history and alert scopes are not automatically reattached. Retained history for deleted areas can be purged later through the administrator API, not from a recreated sidebar entry.

### Method 1: GRE Tunnel Discovery

GRE tunnels form a real IGP adjacency with your network. Osprey receives the full link-state database and tracks changes in real time. OSPFv2, OSPFv3, and IS-IS are all supported -- the dialog adapts based on the parent protocol instance.

1. Open the recorder dialog by either:
   - Hovering over a **Protocol Instance** in the sidebar, clicking **+**, and selecting **Add Area + Recorder** (creates both the area and the recorder).
   - Hovering over an existing **Area** in the sidebar, clicking **+**, and selecting **Add GRE Recorder** (adds one to an existing area).
2. Select **GRE** as the discovery mode (this is the default).
3. Fill in the required fields:
   - **Remote IP**: The router address used as the GRE tunnel endpoint. It must be reachable from Osprey.
   - **Local IP**: The IP on your Osprey server that faces the remote router.
   - **Local Address (CIDR)**: Osprey's own address inside the tunnel, with a /30 or /31 (e.g., `10.254.0.1/30` for OSPFv2, or `fe80::1/64` for OSPFv3). For IS-IS it is in the IS-IS Configuration section, and the peer address is derived from the subnet.
   - **Peer Address**: The router's address inside the tunnel (e.g., `10.254.0.2`). Not asked for IS-IS (derived).
4. Optionally expand the **Advanced** section to configure:
   - **Router ID**: Osprey's OSPF router ID. Router IDs are always 32-bit dotted-decimal, even for OSPFv3. For OSPFv2 it defaults to the tunnel-local IP when left blank; for OSPFv3 there is no IPv4 address to derive it from, so the field is required (it appears in the P2P Addressing section, not under Advanced). For IS-IS, this field is replaced by **NET** (Network Entity Title, e.g., `49.0001.0192.0168.0001.00`).
   - **Hello/Dead intervals**: Timer values (OSPF defaults: 10s hello, 40s dead; IS-IS defaults: 10s hello, 30s hold).
   - **Cost, Priority, MTU, TTL**: Fine-tuning parameters. IS-IS uses wide metrics by default (range 1--16777215).
   - **Authentication** (a section of its own): None, a simple password of up to 8 characters, or MD5 or HMAC-SHA-256/384/512 (RFC 5709) with a key ID from 1 to 255. (OSPFv3 uses IPsec for authentication external to the protocol, so in-protocol authentication is hidden for v3 recorders. IS-IS supports HMAC-MD5 (RFC 5304) and HMAC-SHA-256 (RFC 5310, with key ID), configured directly in the IS-IS Configuration section; the recorder signs its Hellos, SNPs, and its own LSP, and logs — but never drops — incoming PDUs that fail verification.)
5. If creating a new area:
   - **OSPF**: Enter the **Area ID** (e.g., `0.0.0.0` for backbone; you can also use integer notation like `0` which auto-converts to dotted-decimal) and **Area Type** (normal, stub, or NSSA). The recorder uses this type for its OSPF Hello option bits — stub/NSSA neighbors reject Hellos with mismatched options (RFC 2328) — and a recorder added to an existing area inherits that area's type automatically.
   - **IS-IS**: Select the **Level** of the area (Level 1 or Level 2). The level of the tunnel's adjacency, which can also be Level 1-2, is in the IS-IS Configuration section.
6. Click **Create**. The collector-manager detects the new config within 10 seconds, creates the GRE tunnel, and starts adjacency formation.

An IS-IS GRE recorder waits for the initial link-state database exchange before publishing
topology. An **Up** adjacency alone does not mean that exchange has finished. After a
restart, partial incoming data does not create a series of apparent removals. If the
exchange does not complete, the topology of the area is not updated: look in the recorder
logs for the message that the initial database synchronization is complete.

**Requirements**: The Osprey server needs IP connectivity to the remote router. The collector-manager runs as root (GRE tunnels require `NET_ADMIN` and `NET_RAW` capabilities).

**On the router side**, configure a GRE tunnel back to Osprey and add it to the IGP. The Cisco IOS examples below include the MTU explicitly. The OSPF examples assume a 1500-byte underlay without extra encapsulation such as IPsec. If your path needs a smaller MTU, set the same lower value on the router and in Osprey's recorder form.

Example (Cisco IOS, **OSPFv2**):

```
interface Tunnel100
 ip address 10.254.0.2 255.255.255.252
 ip mtu 1476
 ip ospf 1 area 0
 ip ospf cost 1000
 ip ospf priority 0
 tunnel source <router-wan-ip>
 tunnel destination <osprey-server-ip>
 tunnel mode gre ip
```

In the recorder dialog, set **Local Address (CIDR)** = `10.254.0.1/30`, **Peer Address** = `10.254.0.2`, and **MTU** = `1476` under **Advanced**.

Example (Cisco IOS, **OSPFv3 over IPv4 GRE**):

```
interface Tunnel100
 ipv6 enable
 ipv6 address fe80::2 link-local
 ipv6 mtu 1476
 ospfv3 1 ipv6 area 0
 ospfv3 cost 1000
 tunnel source <router-wan-ip>
 tunnel destination <osprey-server-ip>
 tunnel mode gre ip
```

For OSPFv3, the outer GRE tunnel can use IPv4 or IPv6. Enter a **Remote IP** and **Local IP** from the same family. On Cisco IOS, use `tunnel mode gre ip` for IPv4 or `tunnel mode gre ipv6` for IPv6.

The addresses inside the tunnel remain IPv6: set **Local Address (CIDR)** to `fe80::1/64` and **Peer Address** to `fe80::2`. Also enter a 32-bit **Router ID**, such as `10.254.0.1`. For the IPv4 GRE example, use **MTU** = `1476` in Osprey.

Example (Cisco IOS, **OSPFv3 over IPv6 GRE**):

```
interface Tunnel100
 ipv6 enable
 ipv6 address fe80::2 link-local
 ipv6 mtu 1448
 ospfv3 1 ipv6 area 0
 ospfv3 cost 1000
 tunnel source <router-ipv6-address>
 tunnel destination <osprey-server-ipv6-address>
 tunnel mode gre ipv6
```

For this example, enter an IPv6 **Remote IP** and **Local IP** in Osprey and use **MTU** = `1448`. Keep the same inner tunnel addresses and Router ID as above. The smaller MTU accounts for the IPv6 outer header and Linux's encapsulation-limit option.

Example (Cisco IOS, **OSPFv3 IPv4 address family**, RFC 5838):

```
router ospfv3 2
 address-family ipv4 unicast
 exit-address-family
!
interface Tunnel101
 ip address 10.254.0.6 255.255.255.252
 ipv6 enable
 ipv6 address fe80::2 link-local
 ipv6 mtu 1476
 ospfv3 2 ipv4 area 0
 ospfv3 2 ipv4 cost 1000
 tunnel source <router-wan-ip>
 tunnel destination <osprey-server-ip>
 tunnel mode gre ip
```

Create the protocol instance as **OSPFv3** with address family **IPv4**. The recorder then joins the IPv4 unicast instance with Instance ID 64, the value Cisco IOS uses for `address-family ipv4 unicast`. OSPFv3 still runs over IPv6 link-local addresses, so enter the same inner tunnel addresses and MTU as in the OSPFv3 over IPv4 GRE example, with a Router ID of its own, such as `10.254.0.5`. The tunnel's IPv4 address (any unused subnet) is what the router advertises for this link in the IPv4 instance; Osprey does not use it. Two GRE tunnels cannot share the same pair of outer addresses: if the router already has an IPv4 GRE recorder toward Osprey, use another router address, such as a loopback, as the tunnel source and **Remote IP**.

SNMP discovery reads OSPFv3 through the OSPFv3 MIB. On Cisco IOS 15.4 that MIB lists only the default IPv6 instance, so record an IPv4 address-family instance with a GRE recorder. An SNMP recorder set to the IPv4 address family stays in **discovering** and logs that it cannot read the instance (visible under **Logs**); it publishes nothing rather than show the IPv6 topology under the IPv4 instance.

A router can host an OSPFv2 recorder over IPv4 GRE and an OSPFv3 recorder over IPv6 GRE without an endpoint collision. OSPFv2 and IS-IS recorders use IPv4 GRE.

Example (Cisco IOS, **IS-IS over IPv4 GRE**, Ethernet MTU **1500**):

The following example is based on a working Cisco IOS recorder connection. It uses a 1500-byte Ethernet underlay and an effective tunnel MTU of **1476 bytes**. Addresses and the IS-IS process name have been replaced with example values. The existing IS-IS process uses wide metrics.

```
interface Tunnel100
 ip address 10.254.0.2 255.255.255.252
 ip mtu 1476
 ip router isis CORE
 isis circuit-type level-2-only
 isis metric 16777214
 tunnel source <router-wan-ip>
 tunnel destination <osprey-server-ip>
 tunnel mode gre ip
```

**IS-IS MTU**: The verified IOS configuration uses `ip mtu 1476` and has no explicit `clns mtu` or process-level `lsp-mtu` override. `show clns interface` reports an effective CLNS MTU of **1476**, and the recorder adjacency is **Up**.

Check your router with `show clns interface Tunnel100` and `show clns neighbors`. Use the reported CLNS MTU to assess IS-IS; the IP MTU alone is not sufficient across platforms. The 1476-byte tunnel payload plus 20 bytes IPv4 and 4 bytes GRE fits the 1500-byte underlay. Larger IS-IS packets can require outer IPv4 fragmentation, which Osprey supports receiving and reassembling. Any firewall on that path must allow those fragments through.

If another router platform rejects the adjacency because its LSP size exceeds the tunnel MTU, check that platform's requirements before changing `lsp-mtu`. That setting affects the routing process, and changing only the tunnel router does not reduce LSPs generated elsewhere. See Cisco's [CLNS and LSP MTU reference](https://www.cisco.com/c/en/us/td/docs/ios/isoclns/command/reference/iso_book/iso_a1.html). Osprey's IS-IS form has no MTU field; **Advanced > MTU** belongs to OSPF recorders.

The verified example uses no authentication. If the network requires MD5, add these interface commands and configure the same key in Osprey:

```
 isis authentication mode md5
 isis authentication key-chain OSPREY-ISIS
```

Define `key chain OSPREY-ISIS`, `key 1`, and `key-string <key>` globally on the router.

**Check OSPF MTU**: Use `show ip interface Tunnel100` for OSPFv2 or `show ipv6 interface Tunnel100` for OSPFv3. Compare the reported IP MTU with the recorder's **Advanced > MTU** value. A mismatch can leave the adjacency stuck in **ExStart**.

> **Timers and authentication**: Match OSPF hello/dead timers at both ends; Osprey defaults to 10/40 seconds. IS-IS defaults to a 10-second hello and 30-second hold time. Match the configured authentication mode and key on the router and recorder. Use a high IS-IS metric for the monitoring tunnel; the verified example uses `16777214`.

### Method 2: SNMP Discovery

SNMP discovery polls routers via SNMPv2c or v3 to walk the link-state database MIB. No tunnel configuration needed on the router -- just ensure SNMP is enabled and reachable from the Osprey server. Supported MIBs: OSPFv2 (RFC 1850), OSPFv3 (RFC 5643), and ISIS-MIB (RFC 4444). For IS-IS, Osprey auto-detects Cisco proprietary ISIS-MIB OIDs and falls back to them when the standard MIB is unavailable.

Osprey polls each discovered router at a **reachable management address** (a probe-confirmed loopback), not at its OSPF router-id — so discovery and the multi-area crawl also work on fabrics whose management plane is **IPv6-only**, where the IPv4-looking router-id is not routable. When OSPFv2 and OSPFv3 both run on a dual-stack network, you can point an OSPFv2 **and** an OSPFv3 recorder at the **same** seed address; they are tracked as distinct recorders and each reuses whichever address family is actually reachable.

For EIGRP, follow [EIGRP recording](#eigrp-recording) below. The following steps configure OSPF or IS-IS discovery.

1. Open the recorder dialog by either:
   - Hovering over a **Protocol Instance** in the sidebar, clicking **+**, and selecting **Add Area + Recorder**.
   - Hovering over an existing **Area**, clicking **+**, and selecting **Add SNMP Recorder** (pre-selects SNMP mode).
2. Select **SNMP** as the discovery mode.
3. Enter the **Target IP** (the router's management IP address).
4. Select a **Credential Profile** (the dropdown appears when profiles exist; the profile dictates both the SNMP version and the credentials), or pick the **SNMP version** and enter inline credentials:
   - **v2c**: Community string (e.g., `public`)
   - **v3**: Username, auth protocol (MD5, SHA to SHA-512), auth password, privacy protocol (DES, AES to AES-256), privacy password
5. Optionally configure:
   - **Poll Interval**: How often to poll (in seconds).
   - **Crawl multi-area** (OSPF) or **Crawl multi-level** (IS-IS): Follow IGP neighbors to discover additional areas and build the full topology from a single seed device. An OSPF crawl creates a scoped child for each discovered area and then turns the parent into a single-area recorder. For IS-IS, a new multi-level crawl hands off to strict per-area recorders by default through the bootstrap lifecycle below.
   - **Bootstrap strict per-area recorders** (IS-IS only, shown after enabling multi-level crawl; checked by default for a new recorder): persistently opts this parent into the controlled handoff described below. Clear it to keep a permanent multi-level crawler. The server-side switch must also be enabled, as it is in the shipped configuration. Editing an existing recorder never checks this option for you.
6. If creating a new area, enter the area ID. (No area type is asked here — SNMP discovery forms no adjacency, so the area type does not affect it.)
7. Click **Create**.

With **Crawl multi-level** off, an IS-IS recorder reads the chosen area and nothing else. A
Level 2 recorder reads the Level 2 database only. A Level 1 recorder reads Level 1 only, and
checks that the area address the router advertises is the chosen area. If it is not, the last
complete topology stays and the recorder is shown as degraded.

#### IS-IS bootstrap to strict per-area recorders

IS-IS bootstrap replaces one multi-level SNMP crawler with a separate recorder for each Level 1 area. The original recorder continues as the Level 2 source. This makes each area's polling and health visible independently.

The original recorder is called the **parent**. The Level 1 recorders it creates are its **children**. A **strict** recorder reads only its assigned area or level. GRE and BGP-LS sources remain separate and do not satisfy the bootstrap's requirement for a working SNMP child.

Two settings must be on. For a new multi-level IS-IS recorder both are on by default:

1. `snmp.isis_bootstrap_enabled` in `/etc/osprey/osprey.yaml`, for the whole installation. It
   is read when the process starts. To stop all new splits, set it to `false` and restart
   `osprey-collector-manager`; a missing key also means off.
2. **Bootstrap strict per-area recorders** on the recorder itself. It is checked when you create
   a Level 2 SNMP recorder with **Crawl multi-level**, also through the API unless the client
   sends `snmp.bootstrap_recorders: false`. To split an existing recorder, edit it and check the
   option.

The parent card shows progress:

| Phase | Meaning |
|---|---|
| **Discovering areas** | Finding the Level 1 areas and a reachable SNMP target for each. Areas without a usable target remain listed as blockers. |
| **Provisioning recorders** | Reusing a matching strict recorder or creating a child with the parent's credentials. |
| **Awaiting snapshots** | Waiting for each child's complete area snapshot to be stored. The card shows completed/expected counts and the areas still waiting. The parent continues its multi-level crawl. |
| **Complete** | Every required snapshot is stored. The parent becomes Level 2-only and the children become available for normal management. The handoff is recorded in the audit log. |

Before handoff, child cards show **Managed**. Their configuration is read-only while the parent controls setup. **Diagnostics** identifies the owner as **IS-IS bootstrap (read-only)**.

After handoff, the badge changes to **Auto-created** and normal edit, pause, and delete controls appear. You can change the target, credentials, polling interval, and description. The recorder's generated name, assigned area, protocol placement, strict scope, and creation history remain fixed.

The tunnel of a recorder has the state that is observed: up when one source sees it up, down when
all see it down. A withdrawn link stays on the map for the normal retention time.

The card of an SNMP recorder shows on one line whether it runs and how fresh its data is, and on
the next line whether the area was read completely:

- **Verified** -- the last reading was complete, or a check of the SPF counters showed that
  nothing changed since.
- **Pending** -- a new or changed source was not read completely yet.
- **Unreachable** -- the router does not answer.
- **Incomplete LSDB** -- the reading ended but misses a part of the database. Osprey does not
  use it, so it cannot remove anything from the topology.

The count behind it is in **LSAs** for OSPF and in **LSPs** for IS-IS; the two cannot be
compared. Expand **Diagnostics** for the name of the recorder, the times of the last data and
the last check, the reason code and protocol details. An unchanged topology stays fresh as long
as the check succeeds. **Pending**, **Unreachable** and **Incomplete LSDB** are shown whatever
the age of the data.

Prometheus has the same on the collector-manager (port 9091):
`osprey_snmp_isis_area_verification` gives the present state per recorder and area, and
`osprey_snmp_isis_bootstrap_areas` how many areas a running split needs and how many are ready.
The last one returns to zero when the split is done.

If a source stops answering or returns an incomplete database, Osprey keeps its last complete topology as long as the recorder is enabled. **Last verified** then stops moving: what you see can be out of date.

An enabled recorder also keeps precedence over BGP-LS while its polling fails. To let a BGP-LS source take over, disable the recorder; Osprey does not switch by itself.

To cancel **before** the handoff, clear the checkbox on the parent, or turn off the switch for
the installation and restart `osprey-collector-manager`. The parent goes on reading all levels.
Children that were already made stay enabled and read-only; no topology, history or layout is
deleted.

To roll back **after** the handoff, on the same version:

1. Turn off the switch for the installation and restart `osprey-collector-manager`, so that no
   new split starts meanwhile.
2. Edit the parent and check multi-level crawl again. Note the time (UTC).
3. Wait until the parent has read every Level 1 area and Level 2 completely once. Check that the
   times of the areas are later than the time you noted; a green dot alone does not show it.
4. Pause the **Auto-created** Level 1 recorders. Leave the hierarchy and the topology as they are.
5. Check that they have stopped and that the parent is **Verified** for all levels.

Keep the paused recorders if the rollback may be temporary. The parent keeps its bootstrap
checkbox. Clear it if the parent must go on reading all levels: otherwise the next start with the
switch on begins a new split.

To return to recorders per area, first enable the **Auto-created** Level 1 recorders, then turn
the switch on and restart `osprey-collector-manager`. The existing recorders are used again,
unchanged. Osprey never enables a recorder that you disabled: it waits until you enable, repair
or delete it. A recorder publishes a complete area at least once an hour, so this can take about
an hour. Until then the parent also reads every area, and each Level 1 area has two SNMP sources.

Do not downgrade to a version from before these per-area recorders while they are enabled: the
older version would read Level 2 with them as well. Do the rollback first, with a healthy parent
and the Level 1 recorders paused, and downgrade the package last. Make a backup of the database
and keep the original encryption key.

> **Tip**: Credential Profiles let you save named SNMP credential templates for reuse across multiple recorders and SNMP targets. Create them under **Admin > Monitoring > Credential Profiles**.

#### EIGRP recording

EIGRP discovery uses read-only SNMP access to Cisco's `CISCO-EIGRP-MIB`. Osprey does not form an EIGRP adjacency.

**Create or edit a recorder:**

1. Choose **EIGRP** in the recorder form.
2. Under **Recording**, select one EIGRP AS or **All EIGRP ASes**, and enter seed device addresses, one per line.
3. Under **SNMP access**, select a credential profile or enter credentials.
4. Under **Route history**, review the route-table walk interval. A new recorder starts at the recommended **60 minutes**. Clear the field if it should inherit the network's discovery interval instead.
5. Save the recorder. It records both IPv4 and IPv6, creating a separate protocol instance for each discovered AS and address family.

**Seeds and recording scope.** Seeds help Osprey discover the first devices. From there Osprey follows the CDP and LLDP neighbors of every router that runs EIGRP, about one ring of routers a minute, so one seed is enough for a network whose routers see each other. A new router is asked with the credential profile of the network, or with the credentials of the recorder when the network has none. Recording then covers eligible devices throughout the recorder's network, including devices outside the seed list. **All EIGRP ASes** also applies throughout that network. Deleting a device removes its seed address, although a live device can still be discovered again through LLDP/CDP.

**Route history interval.** Sixty minutes is the default for a new recorder and provides two hours and ten minutes of historical coverage after a successful complete walk. A shorter interval records changes sooner and increases SNMP load. The minimum is five minutes. Clearing the field preserves the older inheritance behavior and uses the network's discovery interval, which is often six hours. The form always shows the effective choice. Historical coverage lasts **twice the interval plus ten minutes**. Adjacency polling has its own faster schedule.

Changing the interval requests an immediate walk. **Discover now** also rereads the tables. Route recording continues when traffic-counter collection is switched off.

Use a field's **help icon** to read more about seeds, AS selection, or history coverage. Enter or Space opens help; Escape closes it while the button has focus. Input errors and empty-seed warnings stay visible without opening help.

**Reading the result:**

- The sidebar uses **Topology** because EIGRP has no areas. Link details identify each instance by AS and family, such as **AS 100 (v4)**.
- The device's **EIGRP** tab lists neighbors, enabled interfaces, and reported timers. Known endpoints appear as links on the canvas. Links sharing an interface with another protocol can merge into one edge.
- The routing table shows **D** for internal and **D EX** for external routes. The metric is the router's reported distance; administrative distances default to 90 and 170. Change the model's distances under **Admin > System Settings > Routing**.
- EIGRP links have no individual SPF cost. Use the observed path view to follow the routers' recorded forwarding choices.

**Recorder status.** Manage the recorder from the card where it was created. A **Shared recorder** card shows the same recorder under another AS or address family; it is not a second one.

**Last IPv4 observation** and **Last IPv6 observation** give the time at which that AS and family were last seen. They do not say that every router was reached or that the route tables were read; those have times of their own.

**When the router of a recorder fails.** Every router of an OSPF area or IS-IS level holds the same database of it. When the router that a recorder reads stops answering, the recorder goes on with another router of the area, so that the failure itself is recorded: the lost links, the lost router, and their alerts. The same holds for a router that still answers and lost all its neighbors in the area: nothing new reaches its database, and what it knew of the others ages out. Hover over the recorder to see which router it reads meanwhile. It returns to its own router once that works again. This needs at least one other router in the area that Osprey polls over SNMP. While a crawl is under way there is no replacement.

### BGP-LS Topology Export (two ways in)

BGP-LS lets a router export nodes, links, and prefixes from its IGP database. Use it when you can obtain a link-state export but cannot deploy a GRE or SNMP recorder. Osprey labels this data **Router exported**. BGP-LS does not include the original LSA/LSP headers.

**Choose how to receive it:**

| Source | Setup in Osprey | Setup on the router |
|---|---|---|
| **BMP** | Enable **Read BGP-LS from this router** on a BMP target. | Export a BGP-LS session over BMP. |
| **Direct BGP-LS peer** | Use **+** on the BGP instance, or open **Reports > Routing > BGP-LS...**, then **Sources**, and add a peer. | Configure a neighbor for Osprey and enable link-state export for it. |

For direct peering, Osprey initiates the connection to the router's TCP port 179. It does not listen for inbound BGP connections or advertise routes. Set the peer's AS, routing domain, addresses, hold time, and maximum number of objects in the form. A hold time of 0 disables keepalives. Engineers and administrators can manage peers.

**Waiting for the initial database.** Osprey waits until the initial export finishes before using the new topology. It keeps the previous view while the dump is arriving.

- If the source sends **End-of-RIB**, the transfer is complete.
- If it does not, Osprey takes the transfer as complete once no more updates come, and says so at the source. Objects that were missing from such a transfer are not deleted for that reason alone.
- Enable **Wait for End-of-RIB** on the source to use only a transfer that ends with the marker. The previous view stays until then.

Some routers never send End-of-RIB, and Loc-RIB over BMP has no such marker. A transfer without it does not mean that data was lost.

**Incomplete or rejected input.** Each source has a maximum number of objects (`max_bgpls_nlri`). When a source sends more, Osprey does not draw its topology, because it would be incomplete. The same happens when updates were lost or invalid. The **BGP-LS panel** names the source and the reason. The areas that depend on it can become empty.

Check the stated cause before reconnecting. Recovery needs a fresh session and a complete export within that maximum; malformed advertisements also require correcting the exporter.

**Using the topology:**

- Areas appear in the sidebar with a **BGP-LS** badge. The **Sources** tab says which source they come from.
- Devices, links, and prefixes are used on the canvas and in paths, simulation, and reports. The explanation of a path says where it uses BGP-LS, and which interfaces or designated routers Osprey had to derive.
- The **LSDB Browser** has nothing for an area that comes from BGP-LS alone, because BGP-LS carries no LSA headers. It does not carry the stub or NSSA type either: set that in the area's settings.
- For SNMP and DNS, Osprey chooses an address from what the router exported. The device shows whether that address was seen or is only the router ID.
- Segment-routing details are listed when the router exports them: SRGB/SRLB, node MSD, and prefix and adjacency SIDs.

**Source precedence.** An enabled GRE or SNMP recorder takes precedence in its area. Disable it to let BGP-LS supply that area; re-enable it to return to the recorder. A polling failure alone does not trigger this switch.

BGP-LS rows in the sidebar are read-only and appear as **BGP-LS ·** followed by the name of the target or peer. Change settings on the source itself. When you delete the source or switch it off, what it reported leaves the map and its row disappears. The event list then says that the source no longer reports those routers and links; that is no failure and gives no alert. Its links stay on the map as down until the retention removes them, unless another source reports them.

BGP-LS devices count toward the license node limit. A large export can exceed the 64-node evaluation allowance, which has no grace period and refuses the excess at discovery; see [License](Administration#license-section) for admission behavior.

### Collector Status

Each area shows one aggregated status dot. Click its right-aligned acquisition-method label
(**GRE**, **SNMP**, or **BGP-LS**) to open the management block and see every recorder:

- **Green (running)**: The recorder is running. Also check its data freshness and area verification.
- **Blue pulsing (discovering)**: SNMP recorder is actively crawling/discovering neighbors.
- **Yellow pulsing (starting)**: Initializing GRE tunnel or SNMP session.
- **Gray pulsing (pending)**: Configuration saved but not yet picked up by the collector-manager.
- **Gray solid (stopped)**: Disabled by user.
- **Yellow (no data)**: The recorder runs and gets nothing from its router: it does not answer over SNMP, has nothing of this area, or forms no adjacency over the tunnel. The management block and the health popup in the status bar say which.
- **Red (error)**: Failed -- open the management block to see the recorder and full error.
- **Yellow (unreachable/incomplete)**: The recorder can still be running, but this area could not
  be read, or not completely. The card says which of the two; **Diagnostics** has the reason code.

Administrators and engineers use the buttons in the expanded block:

- **Edit** (pencil icon): Modify the recorder configuration. Saving restarts the recorder with the new settings.
- **Toggle** (pause/play icon): Enable or disable the recorder. The collector-manager handles start/stop within 10 seconds.
- **Delete** (trash icon): Remove the recorder after confirmation.

The recorders that an IS-IS bootstrap is still setting up have no buttons; once it is done they
have. A recorder that belongs to another area is shown for information: manage it from its own
area.

To retire an auto-created IS-IS Level 1 recorder, pause it and check that it stops. A BGP-LS source of the same area can then take over. Pausing keeps the area, history, and layouts. Deleting a recorder removes its configuration; deleting the area is a separate action. Follow [Stopping or Replacing a Recorder](#stopping-or-replacing-a-recorder) before removing a source.

> **Tip**: When an area has several recorders, such as GRE and SNMP, the dot of the area
> summarizes them. The expanded block shows the state of each.

### Stopping or Replacing a Recorder

Use these steps for a recorder whose management actions are available. You need an administrator or engineer account. Check all sources covering the area before stopping one: another recorder may continue updating the same topology.

1. Expand the area's **GRE**, **SNMP**, or **BGP-LS** label and identify the source you intend to replace. A recorder shown as covering another area must be managed from its home area.
2. Note its protocol, area or level, endpoints, and credentials. Follow the relevant [discovery procedure](#3-setting-up-topology-discovery) for the replacement. A replacement GRE recorder must have a valid tunnel endpoint combination; do not assume duplicate tunnels can run together.
3. When the two sources can coexist, verify the replacement's data before pausing the old recorder. Otherwise, plan for the collection gap during the switch.
4. Pause the old recorder and confirm its status becomes **stopped**. Check that the intended replacement supplies current data for the area. What the old recorder reported last passes to the replacement within about two minutes, if that one reads the same routers.
5. Keep the paused configuration while validating the replacement. Delete it when it is no longer needed. Removing that configuration is separate from deleting the area or its topology.

Pausing a topology recorder does not pause [SNMP enrichment and traffic polling](#snmp-traffic-monitoring). Pausing regular SNMP polling also does not stop every on-demand request. Historical data remains subject to its configured retention.

If a recorder has no management actions, check the [IS-IS bootstrap ownership rules](#is-is-bootstrap-to-strict-per-area-recorders). If area deletion is blocked, follow the named source dependency instead of repeatedly trying to delete it.

### Network Enrichment

Open **Enrichment** from a network's sidebar row to check its SNMP capabilities and coverage. Each card shows whether a capability is enabled and the health of its observations. Expand a card for its interval and settings; enabled does not necessarily mean that data has been received.

For SNMP discovery, click the uncovered-device count when offered to see which devices lack coverage. Check their targets and credentials before changing discovery settings. **Run discovery now** requests an immediate interface-discovery pass; it does not reset the network or create a GRE recorder.

Administrators can use the SNMP section's **Enabled / Paused** button to pause or resume polling for this network. Existing observations remain visible when polling is paused, so check their age before using them. Capability and credential changes also require an administrator.

See [L2 configuration](#per-network-l2-configuration) for neighbor discovery and [MPLS discovery](#mpls-discovery-te-tunnels-l3vpns--l2vpn-pseudowires) for service-specific requirements.

#### SNMP Settings (per network)

Open the network's **Enrichment panel** from the sidebar to configure SNMP and L2 discovery for that network:

- **Capability cards** with per-capability toggles and intervals: interface discovery/enrichment, traffic counters, L2 enrichment (LLDP/CDP), and L2 switch crawling. Each card shows live health (last run, queue size, neighbor counts).
- **Pause polling**: Pauses regular enrichment and counter collection for the network. On-demand boost and separate topology recorders can still run.
- **Credential profiles**: primary and fallback profile selectors (fallback is tried automatically when primary credentials fail).
- **Advanced**: PDU timeout, retries, auto-disable threshold, L2 stale retention, include-routers-in-crawl, and **L2 crawler operations** (run a crawl cycle now, reset this network's crawler queue — admin only).

The LLDP/CDP and crawling ON/OFF toggles are also available inline in the network edit form in the sidebar. See [Per-Network L2 Configuration](#per-network-l2-configuration).

### SNMP Traffic Monitoring

Separately from topology discovery, Osprey polls device interfaces for traffic statistics (utilization, errors, discards). This is handled by the SNMP Poller service, which is independent of the topology recorders.

Set up SNMP targets under **Admin > Monitoring > SNMP Targets**:

1. Click **Add Target**.
2. Enter the device management IP and SNMP credentials (or select a credential profile).
3. The SNMP poller begins collecting interface counters at the configured interval (default 5 minutes). Open the network's **Enrichment** panel from its sidebar row, then set **Interval** on the **Interface Statistics** card.

![The SNMP Targets manager listing each polled device with its IP, SNMP version, interval, last poll and enable toggle](images/ug-05-snmp-targets.webp)

Targets that fail 10 consecutive polls are automatically disabled to prevent wasted resources. You can re-enable them manually after fixing the underlying issue.

**Pausing SNMP polling**: Polling is paused per network. Open the network's **Enrichment** panel from its sidebar row and click the **Enabled** badge beside *SNMP*; it then reads **Paused**, and a second click resumes. The SNMP Targets manager names the networks that are paused. On-demand traffic boost can still run, and topology SNMP recorders managed by the collector-manager are separate. The pause is therefore not a complete stop of all SNMP traffic.

Traffic data enables:

- Utilization coloring on the topology canvas (**View > Color > By Utilization**)
- Link Detail Panel traffic charts (with automatic 10-second boost polling while the panel is open)
- Congestion alerts, when configured using the 80% warning and 95% critical templates
- Top Utilized Links card on the dashboard
- Congestion Trend diagnostic report (**Reports > Diagnostics > Congestion Trend**)
- MTU mismatch detection (**Reports > Diagnostics > MTU Mismatch**) — detects interface MTU mismatches across link endpoints via SNMP IF-MIB

### L2 Neighbor Discovery (LLDP/CDP)

Osprey discovers Layer 2 adjacencies via SNMP walks of the LLDP-MIB (IEEE 802.1AB) and CDP-MIB tables. This runs automatically alongside IGP topology discovery (OSPF or IS-IS) when enabled.

**How it works:**

- The SNMP poller walks LLDP-MIB on each target device. If LLDP data is unavailable (e.g., older IOS devices), it falls back to CDP-MIB per device.
- Discovered L2 neighbors are stored with chassis ID, port ID, system name, management addresses, and platform description.
- Osprey keeps neighbors that advertise bridge or router capability. Other endpoints are excluded.
- Platform-based filtering automatically excludes wireless access points (Cisco AIR-/Aironet/C91xx, Aruba, Meraki, Ubiquiti, Ruckus) and Cisco UCS Fabric Interconnects (identified by "U: Uplink" / "S: Server" port descriptions) even when they advertise bridge capability.
- Stale neighbors (not seen within the configured expiry window) are automatically cleaned up.

**Configuration:**

L2 discovery is configured per network in the network's **Enrichment panel** (and via the ON/OFF toggles in the network edit form -- see [Per-Network L2 Configuration](#per-network-l2-configuration) below):

| Setting | Default | Description |
|---------|---------|-------------|
| L2 Discovery | on | Master toggle for LLDP/CDP neighbor discovery on monitored routers |
| Switch Crawling | off | Follow neighbor connections to discover switches via LLDP/CDP. Phones, APs, and endpoints are excluded. |
| Switch Crawling, interval | 6 hours | How often this network is crawled |
| Switch Crawling, depth limit | 3 | Maximum number of neighbor hops from a router seed |
| Advanced, L2 stale retention | 72 hours | A neighbor that was not seen for this long is removed, checked every hour. Matters for a device that no longer answers: of one that does, a neighbor that is gone is removed at the next reading. While the poller of the network is paused nothing is removed |

**Operations** (admin): the Enrichment panel's Advanced section has an **L2 crawler** row to run an immediate crawl cycle or reset the network's discovered-neighbor queue.

**Device identity resolution:**

Osprey automatically resolves L2 neighbors to existing devices in the topology by checking these identifiers in order:

1. **Chassis ID** -- matches the remote chassis ID against known device chassis IDs
2. **SNMP target management IP** -- matches the remote management IP against configured SNMP targets
3. **Router ID** -- matches the remote management IP against device router IDs
4. **Interface IP** -- matches the remote management IP against known interface IPs
5. **Hostname** -- case-insensitive match of the remote system name against device hostnames

The name a neighbor advertises has the last word. If the device found carries another name, and exactly one device in the network carries the advertised name, the neighbor belongs to that device. A match with a device in another network is dropped when the names differ. This keeps rebuilt routers and cloned virtual routers apart.

Resolution runs at poll time (per-device) and via a background sweep every 5 minutes.
Both also correct earlier matches.

**Interpreting L2 links -- physical vs. dot1Q subinterface:**

LLDP/CDP describes neighbor connections. It does not prove which VLANs or traffic paths use a connection.

Some routers advertise both a physical port and its dot1Q subinterface. You might therefore see `Et0/1 → Et0/1` and `Et0/1 → Et0/1.100` for the same cable. Osprey combines these advertisements for display and keeps the original observations.

An `Et0/1 ↔ Et0/1.100` observation does not mean tagged and untagged traffic share a broadcast domain. Use the protocol's area view to inspect Layer 3 separation. If the extra advertisement is unwanted, check whether your router supports disabling LLDP on that subinterface.

**L2 canvas overlay:**

When L2 data is available, click the **L2** toggle button in the toolbar to display Layer 2 switches and links on the canvas alongside the IGP topology. See [L2 Topology Overlay](Topology-Canvas#l2-topology-overlay).

> **Note**: L2 neighbor discovery requires SNMP targets to be configured. It runs during the regular SNMP discovery interval (default 6 hours).

### Per-Network L2 Configuration

L2 discovery is configured directly per network. This lets different networks use different SNMP credentials and discovery behavior without a global L2 setting.

**Configuring a network:**

1. Open the network's **Enrichment panel** from its row in the sidebar.
2. Use the **L2 Discovery** and **Switch Crawling** cards to enable or disable each capability and set its interval. These are direct **ON/OFF** settings. In a network with EIGRP, **L2 Discovery** is locked on because EIGRP discovery depends on it.
3. Select the primary and optional fallback credential profile. Administrative changes require the `admin` role.

**Available per-network settings:**

| Setting | Description |
|---------|-------------|
| L2 Discovery | Enable or disable LLDP/CDP enrichment for this network |
| Switch Crawling | Enable or disable breadth-first L2 switch crawling for this network |
| Primary Credential | SNMP credential profile used for this network |
| Fallback Credential | Optional profile tried when the primary credentials fail |

Create and manage profiles under **Admin > Monitoring > Credential Profiles**. The selectors offer **None** and the named profiles; **None** means no credential profile is selected for that slot.

**L2 data management:**

These actions require an administrator:

- **Clear L2 Data** — hover over the network's sidebar row to find this button. It deletes the network's L2 neighbor and discovered-neighbor data; enabled discovery can populate it again.
- **Reset queue** — open the network's **Enrichment > Advanced** section. It clears the switch crawler's discovered-target records so targets can be reconsidered, without deleting existing L2 neighbor data.

### Setting Up BGP Monitoring (BMP)

Osprey receives BGP routing data via BMP (BGP Monitoring Protocol, RFC 7854). Your routers push BMP messages to Osprey's BMP server -- no polling required. This gives you visibility into BGP peers, routing tables, and AS path analysis.

**Prerequisites:**

- The network hierarchy (Network, AS, Routing Domain) must already exist -- see above.
- Your router must support BMP and be configured to send BMP to Osprey's IP on port 11019 (TCP).

**Step 1 -- Configure BMP on the router:**

On Cisco IOS and IOS XE:
```
router bgp 65000
 bmp server 1
  address 198.51.100.10 port-number 11019
  initial-delay 1
  failure-retry-delay 40
  flapping-delay 120
  stats-reporting-period 60
  activate
 exit-bmp-server-mode
 neighbor 10.1.0.1 bmp-activate server 1
```

The two delays decide how soon the router comes back after Osprey was restarted.
Without them the IOS routers we measured wait 10 minutes after a failed attempt,
and 30 minutes when the connection was lost more than once. Until then Osprey
shows the last known BGP routes and says so.

On Cisco IOS-XR:
```
bmp server 1
 host 198.51.100.10 port 11019
 flapping-delay 60
!
router bgp 65000
 bmp server 1
  route-monitoring policy post inbound
```

On Arista EOS:
```
router bgp 65000
 neighbor 10.1.0.1
  bmp activate
!
management api bmp
 host 198.51.100.10 port 11019
```

**Step 2 -- Create a BMP target in Osprey:**

First, create a BGP protocol instance in the sidebar:

1. Hover over a network and click **+** > **Add Protocol Instance**.
2. Select **BGP** as the protocol.
3. Click **Create**.

Then add a BMP target:

1. Expand the BGP protocol instance in the sidebar.
2. Click the **+** icon and select **Add BMP Target**.
3. Enter a name, the router's management IP, and select a RIB mode:
   - `loc_rib` -- the routes the router chose, if it supports Loc-RIB over BMP
   - `adj_rib_in_pre` -- the received routes before import policy; Osprey computes the best path
   - `adj_rib_in_post` -- the received routes after import policy; Osprey computes the best path
   - `adj_rib_out` -- what the router advertises: sessions and statistics only, no routes
   - `none` -- the BMP session only, no routes
4. Click **Create**.

BMP targets can also be managed via the REST API:

- **Create**: `POST /api/v1/bgp/targets`
- **List targets**: `GET /api/v1/bgp/targets?pi_id=...`
- **Update**: `PUT /api/v1/bgp/targets/{id}`
- **Toggle enable/disable**: `POST /api/v1/bgp/targets/{id}/toggle`
- **Delete**: `DELETE /api/v1/bgp/targets/{id}`

**Choose history recording** in the target form:

| History mode | Records |
|---|---|
| **Best paths and peer sessions** (default) | Changes of the best paths and of the peer sessions. |
| **Best paths only** | Changes of the best paths. |
| **Full** | Every path of every peer, besides best paths and sessions. Needed to see alternatives in the past and to simulate a peer failure there. |
| **Off** | No BGP history for this target. |

**Limits of a target**, in the same form:

| Field | Meaning |
|---|---|
| **History Prefix Filter** | Records history for these prefixes only, one per line, at most 1024. Recommended for a full internet table. |
| **Max Prefixes** | The most prefixes Osprey accepts from this router. Empty: 2,000,000. |
| **EoR Timeout** | How long Osprey waits for the end of the first transfer, in seconds. Empty: 300. |
| **Maximum objects** | With BGP-LS enabled: the most link-state objects it accepts. Empty: 100,000. |

A change takes effect at once. The history starts with the routes and sessions
the router has at that moment; a time before it, or after recording was switched
off, has no answer.

The row of the target and the lists of peers name the chosen view. Counts of outgoing routes are
labeled **Advertised**, with **routes not stored**; pre-policy routes are labeled as offered.
A warning about the feed stays visible, also while the router is connected.

You can change the RIB mode of an existing target at any time, without a
restart. Osprey closes the session, the router connects again and sends its
routes, and at the end of that first dump the routes of the earlier view are
gone. Until then you still see them. When the router does not send the chosen
view, they stay, and the target says which view it does send.

The RIB mode must be the view that the router exports. Osprey ignores the messages of another
view: the target stays connected and says that the views differ. `adj_rib_out` counts what the
router advertises after its policy and stores no routes; `none` skips all routes. History mode
decides what Osprey keeps for later.

**Step 3 -- Verify connectivity:**

The target's status indicator in the sidebar changes:

- **Pending** (gray) -- Waiting for the router to connect
- **Connected** (green) -- BMP session established, receiving data
- **Disconnected** -- No session right now, with how long it has been gone beside the row: the router closed it, or Osprey's BMP service restarted and the router has not reconnected yet. This also holds after an unclean stop of the service: the next start records the outage as a monitoring gap from the last moment Osprey saw the session open. Routers reconnect on their own retry schedule, which can take minutes
- **Error** (red) -- The router reports another AS than the one the target is in; the message names both. A router that cannot connect gives no error: its target stays pending or disconnected (check the router's configuration, a firewall, and port 11019)

Once connected, BGP peers appear within seconds and routes follow as the router sends them. Not every router and RIB mode ends the first transfer with End-of-RIB, so its absence does not mean that no routes came. Right-click a BMP target in the sidebar to view its peers or routes directly.

**Step 4 -- View BGP data:**

- **BGP Peers**: Reports > Routing > BGP Peers (or right-click a BMP target > Show Peers)
- **BGP Routes**: Reports > Routing > BGP Routes (or right-click a BMP target > Show Routes)
- **Live updates**: Peer state changes (up/down) and route count changes are pushed to the browser via WebSocket -- no page refresh needed.

> **Route reflectors**: A route reflector shows a large part of the AS, but its Loc-RIB holds the routes it chose itself, not every alternative its clients have. What you see also depends on the export policy, the address families, and the routes the reflector receives.

#### BMP Targets

BMP targets are managed directly from the sidebar. Create a BGP protocol instance (see [Setting Up BGP Monitoring](#setting-up-bgp-monitoring-bmp)), then expand it in the sidebar to manage targets. Targets can also be managed via the REST API (`/api/v1/bgp/targets`).

Switching a target off or deleting it closes the connection of its router at once. A changed limit or RIB mode does the same, after which the router connects again with the new setting. A router waits a while before it does: count on a few minutes without news of its sessions.

**Sidebar management:**

1. Hover over a BGP protocol instance in the sidebar and click **+** > **Add BMP Target**.
2. Enter a name, router IP, and RIB mode in the quick-add dialog.
3. The target appears under the protocol instance with a status indicator.
4. Right-click a target for **Show Peers**, **Show Routes**, or **Copy Router IP**.
5. Hover over its row to edit, enable/disable, or delete the target.

**RIB modes:**

| Mode | What Osprey receives and shows |
|---|---|
| `loc_rib` | The routes the router itself chose. That a route is in the forwarding table is not checked. |
| `adj_rib_in_pre` | The routes that neighbors offer, before import policy. Osprey computes the best path. A route-map, prefix-list or weight on the router can refuse a route or choose another one, and Osprey cannot see that: use this mode only when the router offers no other view. |
| `adj_rib_in_post` | The received routes after import policy. Osprey computes the best path; a weight on the router stays unseen. |
| `adj_rib_out` | What the router advertises: sessions, statistics and counts, no routes. |
| `none` | Peer monitoring only. |

Neither Adj-RIB-In mode shows the prefixes that the router originates itself through `network`,
aggregation or redistribution. Osprey can therefore choose a neighbor where the router prefers
its own route, also without any import policy. `only_path` means that Osprey knows one path, not
that the router has no other. To see what the router really chose, use a router that supports
Loc-RIB over BMP; another mode on the target alone does not add what the router does not send.

**Status indicators**: Pending (awaiting connection), Connected (green, active session), Disconnected, Error (red).

When a target is deleted, all associated BGP peers and RIB data are automatically removed.

> **Note**: The BMP server listens on TCP port 11019 by default. Configure this in `osprey.yaml` under `bmp.listen_address`. The `bmp.allowed_cidrs` setting restricts which IPs can connect.

#### EVPN Visibility (automatic)

If your fabric runs EVPN (RFC 7432 -- EVPN-VXLAN or MPLS-based E-LAN / EVPN-VPWS), Osprey picks it up from the same BMP feed with **no extra Osprey configuration**: the moment BMP messages carry the EVPN address family (AFI 25 / SAFI 70), EVPN instances are discovered and a **Reports > Routing > EVPN** entry appears automatically.

The only requirement is on the router side: the BMP-exporting router must actually *carry* the EVPN routes. Make sure the EVPN address family is active on the sessions BMP monitors -- typically a route reflector that participates in the EVPN mesh. On a router that should see all EVPN routes regardless of its own route-target imports (a dedicated monitoring peer), disable RT filtering (e.g. `no bgp default route-target filter` on IOS-XE).

Each BMP target has a maximum number of EVPN routes (`max_evpn_routes`, set through the API). Above it, new routes are dropped, withdrawals are still processed, and the EVPN panel marks the instance as **truncated**.

### MPLS Discovery (TE Tunnels, L3VPNs & L2VPN Pseudowires)

Osprey discovers MPLS state from the routers over SNMP, inside the normal poll cycle — no extra service and no router configuration beyond SNMP access:

- **MPLS-TE tunnels** (RFC 3812, `MPLS-TE-STD-MIB`, or the draft of it that classic Cisco IOS serves): every tunnel with its role (head / transit / tail), admin/oper status, and signalling protocol.
- **L3VPNs** (RFC 4364 / RFC 4382, `MPLS-L3VPN-STD-MIB`): the VRFs of each PE with their route targets. VRFs that share route targets are shown as one L3VPN, **full-mesh** or **hub-and-spoke**, with the role of each site.
- **L2VPN pseudowires** (RFC 3985 / RFC 5601, `PW-STD-MIB`, or the older `CISCO-IETF-PW-MIB` that IOS and IOS-XE have): every pseudowire with its peer, attachment circuit, and the status at each end. Two ends that point at each other are shown as a **VPWS wire** (point-to-point); pseudowires that form a mesh as a **VPLS instance** (multipoint).

**Discovery switch** — the **MPLS Discovery** card in the network's **Enrichment panel** (open it from the network row in the sidebar) controls discovery:

| Setting | Behavior |
|---------|----------|
| **On** (default for new networks) | A cheap capability probe runs on every SNMP target; only devices that answer the MPLS MIBs are walked |
| **Off** | MPLS discovery is disabled for this network, and the tunnels, VRFs and pseudowires found before are removed: nothing would notice any more that one went down |

There is no force-walk mode. An upgrade leaves the setting of a network as it is: one created before 1.6 may still be on **Off**, and then an empty list of tunnels or VPNs says nothing.

**Viewing the results:** Open the report for the discovered service: [MPLS-TE Tunnels](Reports#mpls-te-tunnels), [L3VPNs](Reports#l3vpns), [VPWS Wires](Reports#vpws-wires), or [VPLS Instances](Reports#vpls-instances). These entries appear when the corresponding data is available. Each report explains its status labels and canvas overlay.

A tunnel reroute/drop, a VRF going down, or a pseudowire going down feeds incident correlation as a **symptom** attached to the co-incident link/PE failure — never as a root cause. A pseudowire symptom carries **both** endpoint routers, so it attaches to an incident at either end of the wire.
