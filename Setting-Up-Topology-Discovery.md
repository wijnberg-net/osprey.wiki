## 3. Setting Up Topology Discovery

Choose a discovery method based on the access your routers provide:

| Method | Router setup | What Osprey receives | Update timing |
|---|---|---|---|
| **GRE recorder** | Configure a GRE tunnel and an OSPF or IS-IS adjacency | Link-state database, including protocol headers | As the router floods changes |
| **SNMP recorder** | Enable SNMP and allow access from Osprey | OSPF or IS-IS database contents exposed by the router's MIB | At the recorder's poll interval |
| **BGP-LS source** | Export link-state data through BMP or a direct BGP peering | Router-exported nodes, links, and prefixes | As the router exports changes |

GRE and SNMP can cover the same area. BGP-LS can supply topology where neither is available; see [BGP-LS setup](#bgp-ls-topology-export-two-ways-in) for source selection and limits. Available detail depends on what the router exposes.

**EIGRP** uses SNMP to read each router's neighbors and forwarding information. It has no shared link-state database. **BGP routes and history** use BMP. **Layer 2 neighbors** use LLDP/CDP through SNMP. Their setup is described below.

An EIGRP path can contain a known candidate that the router is not known to
use. Osprey warns when the stored routing-table evidence does not confirm a
followed next hop. If that uncertainty affects the chosen network exit, its
domain and the following domains show **inferred** with an explanation. The
route drawing remains available, but it is not a confirmed forwarding path.
Reaching an attached network in the model does not prove packet delivery.

For supported IPv6 EIGRP routers, a full route refresh also records which next
hops the router installed. Osprey uses those neighbors when the previously
recorded candidate was not installed. Older history and routers that do not
provide sufficient information keep the uncertainty warning. A failed refresh
may leave an older observation available; it is not proof of current forwarding.


The **LSDB Browser** shows live LSA header fields only where a GRE recorder received them. SNMP can supply the database contents, but Osprey does not display polled header values as live data. BGP-LS does not carry LSA/LSP headers. With partial GRE coverage, the browser shows how many displayed LSAs have headers.

### Creating the Hierarchy

Before adding recorders, create the network hierarchy in the sidebar.

**Step 1 -- Create a Network:**

1. Open the sidebar by clicking the toggle tab on the left edge of the screen (or via **View > Sidebar**).
2. Click the **+ icon** next to the "Networks" heading at the top.
3. Enter a name (e.g., "Production") and an optional description.
4. Click **Create**.

This automatically creates a hidden Autonomous System (ASN 65000) and a default Routing Domain ("default", type global) behind the scenes. You do not need to create these manually.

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

Areas (OSPF areas or IS-IS levels) are created together with their first recorder through the **Tunnel Quick-Add** dialog. Hover over the Protocol Instance, click **+**, and select **Add Area**. This opens a dialog where you can specify the area ID (or IS-IS level), area type, and recorder configuration all at once. See Method 1 or Method 2 below.

Alternatively, if you need additional routing domains (for VRFs or L3VPNs), hover over the network, click **+**, and select **Add Routing Domain**.

> **Tip**: You can also add recorders to existing areas. Hover over an area in the sidebar, click the **+** icon, and choose **Add Recorder** (for GRE) or **Add Recorder (SNMP)**. An area can have both a GRE recorder and an SNMP recorder simultaneously.

### Editing or Deleting the Hierarchy

Admins and engineers can edit or delete hierarchy entries using the buttons that appear when hovering over a sidebar row. Use **Edit** to change an existing entry; deleting and recreating it is not a rename.

Deletion permanently removes the selected entry and its children. Read the confirmation carefully, especially when deleting a network or protocol instance. If a recorder assigned elsewhere still discovers this scope, disable or rescope that recorder first; Osprey refuses the deletion while that conflict remains.

Where offered, **Also delete topology history** removes the associated historical data too. Leave it unchecked to retain history, but do not expect discovery to reconnect it later: rediscovered entries receive new identities, and old identity-bound history and alert scopes are not automatically reattached. Retained history for deleted areas can be purged later through the administrator API, not from a recreated sidebar entry.

### Method 1: GRE Tunnel Discovery

GRE tunnels form a real IGP adjacency with your network. Osprey receives the full link-state database and tracks changes in real time. OSPFv2, OSPFv3, and IS-IS are all supported -- the Tunnel Quick-Add dialog adapts based on the parent protocol instance.

1. Open the Tunnel Quick-Add dialog by either:
   - Hovering over a **Protocol Instance** in the sidebar, clicking **+**, and selecting **Add Area** (creates both the area and the recorder).
   - Hovering over an existing **Area** in the sidebar, clicking **+**, and selecting **Add Recorder** (adds a GRE recorder to an existing area).
2. Select **GRE** as the discovery mode (this is the default).
3. Fill in the required fields:
   - **GRE Remote**: The router address used as the GRE tunnel endpoint. It must be reachable from Osprey.
   - **GRE Local**: The IP on your Osprey server that faces the remote router.
   - **Tunnel IP**: The /30 or /31 point-to-point address for the tunnel interface (e.g., `10.254.0.1/30` for OSPFv2, or `fe80::1/64` for OSPFv3). For IS-IS this field is called **Local Address (CIDR)** and lives in the IS-IS Configuration section; the peer address is derived from the subnet.
   - **Tunnel Peer**: The remote end's tunnel IP (e.g., `10.254.0.2`). Not asked for IS-IS (derived).
4. Optionally expand the **Advanced** section to configure:
   - **Router ID**: Osprey's OSPF router ID. Router IDs are always 32-bit dotted-decimal, even for OSPFv3. For OSPFv2 it defaults to the tunnel-local IP when left blank; for OSPFv3 there is no IPv4 address to derive it from, so the field is required (it appears in the P2P Addressing section, not under Advanced). For IS-IS, this field is replaced by **NET** (Network Entity Title, e.g., `49.0001.0192.0168.0001.00`).
   - **Hello/Dead intervals**: Timer values (OSPF defaults: 10s hello, 40s dead; IS-IS defaults: 10s hello, 30s hold).
   - **Cost, Priority, MTU, TTL**: Fine-tuning parameters. IS-IS uses wide metrics by default (range 1--16777215).
   - **Authentication**: None, simple password, or MD5/SHA-HMAC with key ID. (OSPFv3 uses IPsec for authentication external to the protocol, so in-protocol authentication is hidden for v3 recorders. IS-IS supports HMAC-MD5 (RFC 5304) and HMAC-SHA-256 (RFC 5310, with key ID), configured directly in the IS-IS Configuration section; the recorder signs its Hellos, SNPs, and its own LSP, and logs — but never drops — incoming PDUs that fail verification.)
5. If creating a new area:
   - **OSPF**: Enter the **Area ID** (e.g., `0.0.0.0` for backbone; you can also use integer notation like `0` which auto-converts to dotted-decimal) and **Area Type** (normal, stub, or NSSA). The recorder uses this type for its OSPF Hello option bits — stub/NSSA neighbors reject Hellos with mismatched options (RFC 2328) — and a recorder added to an existing area inherits that area's type automatically.
   - **IS-IS**: Select the **Level** (Level 1, Level 2, or Level 1/2) from the dropdown.
6. Click **Create**. The collector-manager detects the new config within 10 seconds, creates the GRE tunnel, and starts adjacency formation.

An IS-IS GRE recorder waits for the initial link-state database exchange before publishing
topology. An **Up** adjacency alone does not mean that exchange has finished. After a
restart, partial incoming data does not create a series of apparent removals. If the
exchange remains incomplete, topology freshness does not advance; check the recorder
logs for the initial database synchronization completion message.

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

In the Tunnel Quick-Add form, set **Tunnel IP** = `10.254.0.1/30`, **Tunnel Peer** = `10.254.0.2`, and **MTU** = `1476` under **Advanced**.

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

For OSPFv3, the outer GRE tunnel can use IPv4 or IPv6. Enter **GRE Remote** and **GRE Local** addresses from the same family. On Cisco IOS, use `tunnel mode gre ip` for IPv4 or `tunnel mode gre ipv6` for IPv6.

The addresses inside the tunnel remain IPv6: set **Tunnel IP** to `fe80::1/64` and **Tunnel Peer** to `fe80::2`. Also enter a 32-bit **Router ID**, such as `10.254.0.1`. For the IPv4 GRE example, use **MTU** = `1476` in Osprey.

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

For this example, enter IPv6 **GRE Remote** and **GRE Local** addresses in Osprey and use **MTU** = `1448`. Keep the same inner tunnel addresses and Router ID as above. The smaller MTU accounts for the IPv6 outer header and Linux's encapsulation-limit option.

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

Create the protocol instance as **OSPFv3** with address family **IPv4**. The recorder then joins the IPv4 unicast instance with Instance ID 64, the value Cisco IOS uses for `address-family ipv4 unicast`. OSPFv3 still runs over IPv6 link-local addresses, so enter the same inner tunnel addresses and MTU as in the OSPFv3 over IPv4 GRE example, with a Router ID of its own, such as `10.254.0.5`. The tunnel's IPv4 address (any unused subnet) is what the router advertises for this link in the IPv4 instance; Osprey does not use it. Two GRE tunnels cannot share the same pair of outer addresses: if the router already has an IPv4 GRE recorder toward Osprey, use another router address, such as a loopback, as the tunnel source and **GRE Remote**.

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

1. Open the Tunnel Quick-Add dialog by either:
   - Hovering over a **Protocol Instance** in the sidebar, clicking **+**, and selecting **Add Area**.
   - Hovering over an existing **Area**, clicking **+**, and selecting **Add Recorder (SNMP)** (pre-selects SNMP mode).
2. Select **SNMP** as the discovery mode.
3. Enter the **Target IP** (the router's management IP address).
4. Select a **Credential Profile** (the dropdown appears when profiles exist; the profile dictates both the SNMP version and the credentials), or pick the **SNMP version** and enter inline credentials:
   - **v2c**: Community string (e.g., `public`)
   - **v3**: Username, auth protocol (MD5/SHA), auth password, privacy protocol (DES/AES), privacy password
5. Optionally configure:
   - **Poll Interval**: How often to poll (in seconds).
   - **Crawl ABRs/L1L2**: Follow IGP neighbors to discover additional areas and build the full topology from a single seed device. An OSPF crawl creates a scoped child for each discovered area and then turns the parent into a single-area recorder. For IS-IS, a new multi-level crawl hands off to strict per-area recorders by default through the bootstrap lifecycle below.
   - **Bootstrap strict per-area recorders** (IS-IS only, shown after enabling multi-level crawl; checked by default for a new recorder): persistently opts this parent into the controlled handoff described below. Clear it to keep a permanent multi-level crawler. The server-side switch must also be enabled, as it is in the shipped configuration. Editing an existing recorder never checks this option for you.
6. If creating a new area, enter the area ID. (No area type is asked here — SNMP discovery forms no adjacency, so the area type does not affect it.)
7. Click **Create**.

For an IS-IS recorder with **Crawl ABRs/L1L2 disabled**, the selected area is a hard
boundary. A Level 2 recorder reads and publishes only the shared Level 2 database. A
Level 1 recorder reads only Level 1 and verifies that the router's advertised area address
matches the selected area exactly; a mismatch leaves the last complete topology in place
and marks the recorder source degraded. A crawler remains the explicit multi-area mode.

#### IS-IS bootstrap to strict per-area recorders

IS-IS bootstrap replaces one multi-level SNMP crawler with a separate recorder for each Level 1 area. The original recorder continues as the Level 2 source. This makes each area's polling and health visible independently.

The original recorder is called the **parent**. The Level 1 recorders it creates are its **children**. A **strict** recorder reads only its assigned area or level. GRE and BGP-LS sources remain separate and do not satisfy the bootstrap's requirement for a working SNMP child.

Bootstrap requires both controls. For a new multi-level IS-IS recorder both are on by
default, matching the OSPF crawl:

1. The global `snmp.isis_bootstrap_enabled` switch in `/etc/osprey/osprey.yaml` is `true`
   in the shipped configuration. It is read once at process start. Set it to `false` and
   restart `osprey-collector-manager` to stop all new provisioning and handoffs (kill
   switch); a missing key also leaves it off.
2. **Bootstrap strict per-area recorders** on the parent is checked by default when you
   create a Level 2 SNMP recorder with **Crawl multi-level**, and API clients get the same
   default unless they send `snmp.bootstrap_recorders: false`. To convert an existing
   crawler, edit it and check the option. Existing recorders without this opt-in never
   change behavior during an upgrade.

The parent card shows progress:

| Phase | Meaning |
|---|---|
| **Discovering areas** | Finding the Level 1 areas and a reachable SNMP target for each. Areas without a usable target remain listed as blockers. |
| **Provisioning recorders** | Reusing a matching strict recorder or creating a child with the parent's credentials. |
| **Awaiting snapshots** | Waiting for each child's complete area snapshot to be stored. The card shows completed/expected counts and the areas still waiting. The parent continues its multi-level crawl. |
| **Complete** | Every required snapshot is stored. The parent becomes Level 2-only and the children become available for normal management. The handoff is recorded in the audit log. |

Before handoff, child cards show **Managed**. Their configuration is read-only while the parent controls setup. **Diagnostics** identifies the owner as **IS-IS bootstrap (read-only)**.

After handoff, the badge changes to **Auto-created** and normal edit, pause, and delete controls appear. You can change the target, credentials, polling interval, and description. The recorder's generated name, assigned area, protocol placement, strict scope, and creation history remain fixed.

A recorder's tunnel link reflects its observed status. When all observations
are Down, the graph shows Down; a retained recorder object does not prove an
active connection. Duplicate observations use an observed Up link if available.
Withdrawn objects remain subject to the normal retention policy.

Each SNMP-LSDB recorder card presents process state and effective freshness on one line,
then area verification independently on the next line:

- **Verified** -- the source most recently supplied a complete baseline, or a stable SPF
  check proved that baseline still current.
- **Pending** -- a new or changed source has not supplied a complete baseline yet.
- **Unreachable** -- the source cannot currently be polled.
- **Incomplete LSDB** -- a walk ended but failed the summary/TLV integrity checks. The
  partial result is rejected and cannot remove topology.

The verification line uses human labels such as **Complete snapshot** and **SPF unchanged**.
Its count is protocol-specific: OSPF reports **LSAs**, while IS-IS reports **LSPs**; those
figures are not directly comparable. The compact card also combines SNMP version, poll
cadence, and evidence. Expand **Diagnostics** for the generated recorder name, separate
data and verification timestamps, the stable backend reason code, and protocol details.
When there is only one diagnostic line, it is shown directly without an expander.
A verified recorder's freshness uses its latest successful data update or verification. An unchanged topology can therefore remain fresh. **Pending**, **Unreachable**, or **Incomplete LSDB** takes precedence over the freshness timestamp.

Prometheus exposes the same facts on the collector-manager endpoint (port 9091):
`osprey_snmp_isis_area_verification` is a one-hot current verdict per recorder and area,
and `osprey_snmp_isis_bootstrap_areas` reports the active parent's desired and acknowledged
counts. The latter returns to zero after handoff; durable completion remains on the parent
card and in the audit log.

If a source becomes unreachable or returns an incomplete database, Osprey keeps its last complete topology while the enabled recorder continues to retain it. **Last verified** stops advancing. Retained data is available for inspection, but does not mean the source is healthy.

An enabled recorder also continues to take precedence over BGP-LS during a polling failure. To use a covering BGP-LS source, restore polling or deliberately disable the recorder after handoff. Osprey does not switch sources automatically when verification fails.

To cancel **before** handoff, clear the parent's bootstrap checkbox, or turn off the global
switch and restart `osprey-collector-manager`. The parent remains broad. Children already
created remain enabled and read-only for inspection; no topology, history, or layout is
deleted.

To roll back **after** handoff on the same binary:

1. Turn off the global switch and restart `osprey-collector-manager` so another handoff
   cannot race the rollback.
2. Edit the original parent and enable multi-level crawl again. Record the UTC start time.
3. Wait for one complete parent crawl and verify fresh parent snapshot coverage for every
   expected Level 1 area and Level 2. Do not infer this from a green process dot; verify
   the area coverage timestamps are later than the rollback start.
4. Disable the **Auto-created** L1 recorders through their normal pause controls. Leave the
   hierarchy and topology tables untouched.
5. Confirm every L1 child is stopped and the broad parent remains verified across all
   scopes.

The manager stops the children within its normal update interval. Keep them if the
rollback may be temporary, so their configuration and creation history remain available.
The parent keeps its bootstrap opt-in. To keep it broad permanently, also clear its
bootstrap checkbox; otherwise the next manager start with the switch on begins a new
generation.

To return to per-area recorders, re-enable the **Auto-created** L1 recorders first, then
turn the global switch back on and restart `osprey-collector-manager`. The new generation
adopts the existing recorders without changing them. A disabled auto-created recorder is
never re-enabled for you: it blocks the handoff until you enable, repair, or delete it. An
unchanged recorder acknowledges with its next full snapshot, which it publishes at least
hourly, so this handoff can take up to about an hour. Until then the parent keeps
publishing every area, and each Level 1 area has two SNMP sources.

Never downgrade to a binary from before strict IS-IS scoping while L1 children are
enabled. An old L1L2 child can publish Level 2 again and create duplicate ownership. The
same rollback sequence is a hard downgrade precondition: broad parent healthy first,
L1 children disabled second, package downgrade last. Take a database backup and
retain the original encryption key before any rollback or downgrade.

> **Tip**: Credential Profiles let you save named SNMP credential templates for reuse across multiple recorders and SNMP targets. Create them under **Admin > Monitoring > Credential Profiles**.

#### EIGRP recording

EIGRP discovery uses read-only SNMP access to Cisco's `CISCO-EIGRP-MIB`. Osprey does not form an EIGRP adjacency.

**Create or edit a recorder:**

1. Choose **EIGRP** in the recorder form.
2. Under **Recording**, select one EIGRP AS or **All EIGRP ASes**, and enter seed device addresses, one per line.
3. Under **SNMP access**, select a credential profile or enter credentials.
4. Under **Route history**, review the route-table walk interval. A new recorder starts at the recommended **60 minutes**. Clear the field if it should inherit the network's discovery interval instead.
5. Save the recorder. It records both IPv4 and IPv6, creating a separate protocol instance for each discovered AS and address family.

**Seeds and recording scope.** Seeds help Osprey discover the first devices. Recording then covers eligible devices throughout the recorder's network, including devices outside the seed list. **All EIGRP ASes** also applies throughout that network. Deleting a device removes its seed address, although a live device can still be discovered again through LLDP/CDP.

**Route history interval.** Sixty minutes is the default for a new recorder and provides two hours and ten minutes of historical coverage after a successful complete walk. A shorter interval records changes sooner and increases SNMP load. The minimum is five minutes. Clearing the field preserves the older inheritance behaviour and uses the network's discovery interval, which is often six hours. The form always shows the effective choice. Historical coverage lasts **twice the interval plus ten minutes**. Adjacency polling has its own faster schedule.

Changing the interval requests an immediate walk. **Discover now** also rereads the tables. Route recording continues when traffic-counter collection is switched off.

Use a field's **help icon** to read more about seeds, AS selection, or history coverage. Enter or Space opens help; Escape closes it while the button has focus. Input errors and empty-seed warnings stay visible without opening help.

**Reading the result:**

- The sidebar uses **Topology** because EIGRP has no areas. Link details identify each instance by AS and family, such as **AS 100 (v4)**.
- The device's **EIGRP** tab lists neighbors, enabled interfaces, and reported timers. Known endpoints appear as links on the canvas. Links sharing an interface with another protocol can merge into one edge.
- The routing table shows **D** for internal and **D EX** for external routes. The metric is the router's reported distance; administrative distances default to 90 and 170. Change the model's distances under **Admin > System Settings > Routing**.
- EIGRP links have no individual SPF cost. Use the observed path view to follow the routers' recorded forwarding choices.

**Recorder status.** Manage the recorder from its owning card. A **Shared recorder** card points to the same recorder from another AS/family view; it does not represent a second process.

**Last IPv4 observation** or **Last IPv6 observation** reports the last poll that observed that card's AS and family. It does not confirm a complete route-table walk or coverage of every device. Route history has separate timestamps and coverage. An absent timestamp means freshness is unavailable.

### BGP-LS Topology Export (two ways in)

BGP-LS lets a router export nodes, links, and prefixes from its IGP database. Use it when you can obtain a link-state export but cannot deploy a GRE or SNMP recorder. Osprey labels this data **Router exported**. BGP-LS does not include the original LSA/LSP headers.

**Choose how to receive it:**

| Source | Setup in Osprey | Setup on the router |
|---|---|---|
| **BMP** | Enable **Ingest BGP-LS from this target** on a BMP target. | Mirror a BGP-LS session through BMP. |
| **Direct BGP-LS peer** | Use **+** on the BGP instance, or open **Reports > Routing > BGP-LS...**, then **Sources**, and add a peer. | Configure a neighbor for Osprey and enable link-state export for it. |

For direct peering, Osprey initiates the connection to the router's TCP port 179. It does not listen for inbound BGP connections or advertise routes. Set the peer's AS, routing domain, addresses, hold time, and object budget in the form. A hold time of 0 disables keepalives. Engineers and administrators can manage peers.

**Waiting for the initial database.** Osprey waits until the initial export finishes before using the new topology. It keeps the previous view while the dump is arriving.

- If the source sends **End-of-RIB**, Osprey records observed completion.
- If the source omits it, Osprey can infer completion after a quiet interval. The source shows **completion inferred from quiet**. Objects absent from that dump are not deleted merely because they were missing.
- Enable **Require observed End-of-RIB** on the source to wait for an actual marker. The previous view remains until one arrives.

Some exporters omit End-of-RIB. BMP Loc-RIB does not define such a completion marker. Inferred completion records that distinction; it does not by itself indicate lost data.

**Incomplete or rejected input.** Each source has an object budget (`max_bgpls_nlri`). Exceeding it makes Osprey refuse that source's scope rather than draw an incomplete topology. Lost batches, a full ingest queue, message-bus failures, and invalid advertisements can also cause a refusal. The **BGP-LS panel** identifies the source and reason. Affected projected areas can become empty.

Check the stated cause before reconnecting. Recovery needs a fresh session and a complete export within the budget; malformed advertisements also require correcting the exporter.

**Using the topology:**

- Areas appear in the sidebar with a **BGP-LS** badge. The **Sources** tab identifies the feeding source.
- Devices, links, and prefixes are available to the canvas, paths, simulation, and reports. Path explanations identify BGP-LS areas and reconstructed interface or designated-router identities.
- The **LSDB Browser** is unavailable for BGP-LS-only areas because the export contains no LSA headers. Stub/NSSA area types must be declared in the area's settings; BGP-LS does not supply them.
- Osprey selects management-address candidates for SNMP and DNS enrichment. The displayed source distinguishes an observed address from an unverified router-ID fallback.
- Exported segment-routing details, including SRGB/SRLB, node MSD, and prefix/adjacency SIDs, populate the SR inventory when supplied.

**Source precedence.** An enabled GRE or SNMP recorder takes precedence in its area. Disable it to let BGP-LS supply that area; re-enable it to return to the recorder. A polling failure alone does not trigger this switch.

BGP-LS recorder rows are read-only and appear as **BGP-LS ·** followed by the target or peer name. Change settings on the source itself. Deleting the source removes its projection and recorder row.

BGP-LS devices count toward the license node limit. A large export can exceed the 32-node evaluation allowance, which has no grace period and refuses the excess at discovery; see [License](Administration#license-section) for admission behavior.

### Collector Status

Each area shows one aggregated status dot. Click its right-aligned acquisition-method label
(**GRE**, **SNMP**, or **BGP-LS**) to open the management block and see every recorder:

- **Green (running)**: The recorder is running. Also check its data freshness and area verification.
- **Blue pulsing (discovering)**: SNMP recorder is actively crawling/discovering neighbors.
- **Yellow pulsing (starting)**: Initializing GRE tunnel or SNMP session.
- **Gray pulsing (pending)**: Configuration saved but not yet picked up by the collector-manager.
- **Gray solid (stopped)**: Disabled by user.
- **Red (error)**: Failed -- open the management block to see the recorder and full error.
- **Yellow (unreachable/incomplete)**: The process may still be running, but this area's
  source verification failed. The card distinguishes an unreachable source from an
  incomplete LSDB; its Diagnostics section preserves the stable backend reason code.

For operator-managed recorders, administrators and engineers use the actions in the expanded management block:

- **Edit** (pencil icon): Modify the recorder configuration. Saving restarts the recorder with the new settings.
- **Toggle** (pause/play icon): Enable or disable the recorder. The collector-manager handles start/stop within 10 seconds.
- **Delete** (trash icon): Remove the recorder after confirmation.

Active, pre-handoff IS-IS bootstrap children show no actions. Completed Auto-created
children are operator-managed and show the normal actions. A covering recorder homed in
another area is informational/read-only here; manage it from its home area.

To retire an auto-created IS-IS Level 1 recorder, pause it and verify that it stops. A covering BGP-LS source can then take over. Pausing preserves the area, history, and layouts. Deleting a recorder removes its configuration; deleting the area is a separate action. Follow [Stopping or Replacing a Recorder](#stopping-or-replacing-a-recorder) before removing a source.

> **Tip**: When multiple recorders exist on the same area (for example GRE plus SNMP),
> the area dot summarizes them while the expanded block preserves each source's exact
> state and evidence.

### Stopping or Replacing a Recorder

Use these steps for a recorder whose management actions are available. You need an administrator or engineer account. Check all sources covering the area before stopping one: another recorder may continue updating the same topology.

1. Expand the area's **GRE**, **SNMP**, or **BGP-LS** label and identify the source you intend to replace. A recorder shown as covering another area must be managed from its home area.
2. Note its protocol, area or level, endpoints, and credentials. Follow the relevant [discovery procedure](#3-setting-up-topology-discovery) for the replacement. A replacement GRE recorder must have a valid tunnel endpoint combination; do not assume duplicate tunnels can run together.
3. When the two sources can coexist, verify the replacement's data before pausing the old recorder. Otherwise, plan for the collection gap during the switch.
4. Pause the old recorder and confirm its status becomes **stopped**. Check that the intended replacement supplies current data for the area.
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
- **Advanced**: PDU timeout, retries, auto-disable threshold, counter poll interval, L2 stale retention, include-routers-in-crawl, and **L2 crawler operations** (run a crawl cycle now, reset this network's crawler queue — admin only).

The LLDP/CDP and crawling ON/OFF toggles are also available inline in the network edit form in the sidebar. See [Per-Network L2 Configuration](#per-network-l2-configuration).

### SNMP Traffic Monitoring

Separately from topology discovery, Osprey polls device interfaces for traffic statistics (utilization, errors, discards). This is handled by the SNMP Poller service, which is independent of the topology recorders.

Set up SNMP targets under **Admin > Monitoring > SNMP Targets**:

1. Click **Add Target**.
2. Enter the device management IP and SNMP credentials (or select a credential profile).
3. The SNMP poller begins collecting interface counters at the configured interval (default 5 minutes). Open the network's **Enrichment** panel from its sidebar row, then use **Advanced > Counter poll interval**.

![The SNMP Targets manager listing each polled device with its IP, SNMP version, interval, last poll and enable toggle](images/ug-05-snmp-targets.webp)

Targets that fail 10 consecutive polls are automatically disabled to prevent wasted resources. You can re-enable them manually after fixing the underlying issue.

**Pausing the SNMP Poller**: Use **Stop/Start SNMP Poller** in the SNMP Targets manager to pause regular discovery and counter polling across targets. On-demand traffic boost can still run, and topology SNMP recorders managed by the collector-manager are separate. The pause is therefore not a complete stop of all SNMP traffic. Click the button again to resume regular polling.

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
| Crawl Interval (hours) | 6 | How often the L2 crawler runs |
| Max Crawl Depth | 3 | Maximum number of neighbor hops from a router seed |
| Neighbor Expiry (hours) | 72 | Hours before unseen neighbors are pruned (3 days) |

**Operations** (admin): the Enrichment panel's Advanced section has an **L2 crawler** row to run an immediate crawl cycle or reset the network's discovered-neighbor queue.

**Device identity resolution:**

Osprey automatically resolves L2 neighbors to existing devices in the topology by checking these identifiers in order:

1. **Chassis ID** -- matches the remote chassis ID against known device chassis IDs
2. **SNMP target management IP** -- matches the remote management IP against configured SNMP targets
3. **Router ID** -- matches the remote management IP against device router IDs
4. **Interface IP** -- matches the remote management IP against known interface IPs
5. **Hostname** -- case-insensitive match of the remote system name against device hostnames

Resolution runs at poll time (per-device) and via a background sweep every 5 minutes.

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
2. Click the **+** icon and select **Add Target**.
3. Enter a name, the router's management IP, and select a RIB mode:
   - `loc_rib` -- Router-selected paths, when the exporter supports Loc-RIB
   - `adj_rib_in_pre` -- Routes offered before import policy; Osprey infers a selection
   - `adj_rib_in_post` -- Routes received after import policy; Osprey infers a selection
   - `adj_rib_out` -- Outgoing advertisements: sessions/statistics only; routes are not stored or selected
   - `none` -- Accept BMP session but skip RIB processing
4. Click **Create**.

BMP targets can also be managed via the REST API:

- **Create**: `POST /api/v1/bgp/targets`
- **List targets**: `GET /api/v1/bgp/targets?pi_id=...`
- **Update**: `PUT /api/v1/bgp/targets/{id}`
- **Toggle enable/disable**: `PUT /api/v1/bgp/targets/{id}/toggle`
- **Delete**: `DELETE /api/v1/bgp/targets/{id}`

**Choose history recording** in the target form:

| History mode | Records |
|---|---|
| **Best-path + peer sessions** (default) | Best-path changes and peer session history. |
| **Best-path only** | Best-path changes. |
| **Full — per-peer RIB** | Candidate paths as well as best paths and sessions. Needed for historical alternatives and peer-failure analysis. |
| **Off** | No BGP history for this target. |

The target row and peer counts name the configured view. Outgoing counts are
labelled **Advertised**, with **routes not stored**; pre-policy input is labelled
as offered routes with inferred selection. Target ingestion warnings remain
visible even while the transport is connected.

A view change on an existing target requires a coordinated engine/BMP restart
and a complete replacement dump. Current sessions cache their admission mode;
live metadata changes alone do not reconcile the previous in-memory view.

RIB mode must match the view exported by the router. Peer Up never changes it.
Messages from other views are ignored and the target reports a mismatch while
remaining connected. `adj_rib_out` counts post-policy outgoing advertisements
without storing routes; `none` skips Route Monitoring. History mode chooses what
Osprey retains for later analysis.

**Step 3 -- Verify connectivity:**

The target's status indicator in the sidebar changes:

- **Pending** (grey) -- Waiting for the router to connect
- **Connected** (green) -- BMP session established, receiving data
- **Disconnected** -- No session right now: the router closed it, or Osprey's BMP service restarted and the router has not reconnected yet. This also holds after an unclean stop of the service: the next start records the outage as a monitoring gap from the last moment Osprey saw the session open. Routers reconnect on their own retry schedule, which can take minutes
- **Error** (red) -- Connection failed (check router config, firewall, port 11019)

Once connected, BGP peers appear within seconds and routes populate as Route Monitoring messages arrive. An End-of-RIB marker is available only for source/RIB-mode combinations that define and export one; do not treat its absence as proof that no routes were received. Right-click a BMP target in the sidebar to view its peers or routes directly.

**Step 4 -- View BGP data:**

- **BGP Peers**: Reports > Routing > BGP Peers (or right-click a BMP target > Show Peers)
- **BGP Routes**: Reports > Routing > BGP Routes (or right-click a BMP target > Show Routes)
- **Live updates**: Peer state changes (up/down) and route count changes are pushed to the browser via WebSocket -- no page refresh needed.

> **Route reflectors**: A reflector can provide a broad view of the AS, but its Loc-RIB contains its own selected routes. Visibility still depends on export policy, address families, and the routes the reflector receives. It is not every client's complete set of alternatives.

#### BMP Targets

BMP targets are managed directly from the sidebar. Create a BGP protocol instance (see [Setting Up BGP Monitoring](#setting-up-bgp-monitoring-bmp)), then expand it in the sidebar to manage targets. Targets can also be managed via the REST API (`/api/v1/bgp/targets`).

**Sidebar management:**

1. Hover over a BGP protocol instance in the sidebar and click **+** > **Add Target**.
2. Enter a name, router IP, and RIB mode in the quick-add dialog.
3. The target appears under the protocol instance with a status indicator.
4. Right-click a target for **Show Peers**, **Show Routes**, or **Copy Router IP**.
5. Hover over its row to edit, enable/disable, or delete the target.

**RIB modes:**

| Mode | What Osprey receives and shows |
|---|---|
| `loc_rib` | Routes selected by the reporting router; this does not prove forwarding-plane installation. |
| `adj_rib_in_pre` | Routes offered by neighbors before import policy; Osprey's selection is inferred. |
| `adj_rib_in_post` | Received routes after import policy; Osprey's selection is still inferred. |
| `adj_rib_out` | Outgoing advertisements: sessions, statistics and counts only; no stored routes. |
| `none` | Peer monitoring only. |

Both Adj-RIB-In modes omit routes that the monitored router originates itself
through `network`, aggregation or redistribution. Even with no import policy,
Osprey can therefore select a neighbor while the router prefers its own route.
`only_path` means one eligible observed candidate, not that the router has no
other candidate. Use an exporter with Loc-RIB support when you need the router's
reported BGP selection; changing the target mode alone cannot add missing data.

**Status indicators**: Pending (awaiting connection), Connected (green, active session), Disconnected, Error (red).

When a target is deleted, all associated BGP peers and RIB data are automatically removed.

> **Note**: The BMP server listens on TCP port 11019 by default. Configure this in `osprey.yaml` under `bmp.listen_address`. The `bmp.allowed_cidrs` setting restricts which IPs can connect.

#### EVPN Visibility (automatic)

If your fabric runs EVPN (RFC 7432 -- EVPN-VXLAN or MPLS-based E-LAN / EVPN-VPWS), Osprey picks it up from the same BMP feed with **no extra Osprey configuration**: the moment BMP messages carry the EVPN address family (AFI 25 / SAFI 70), EVPN instances are discovered and a **Reports > Routing > EVPN** entry appears automatically.

The only requirement is on the router side: the BMP-exporting router must actually *carry* the EVPN routes. Make sure the EVPN address family is active on the sessions BMP monitors -- typically a route reflector that participates in the EVPN mesh. On a router that should see all EVPN routes regardless of its own route-target imports (a dedicated monitoring peer), disable RT filtering (e.g. `no bgp default route-target filter` on IOS-XE).

Each BMP target has an EVPN route budget (`max_evpn_routes`, API-configurable per target). If a target exceeds it, additional routes are dropped (withdrawals still process) and the EVPN panel shows the instance data as **truncated** -- never silently incomplete.

### MPLS Discovery (TE Tunnels, L3VPNs & L2VPN Pseudowires)

Osprey discovers MPLS state from the routers over SNMP, inside the normal poll cycle — no extra service and no router configuration beyond SNMP access:

- **MPLS-TE tunnels** (RFC 3812, `MPLS-TE-STD-MIB`): every tunnel with its role (head / transit / tail), admin/oper status, and signalling protocol.
- **L3VPNs** (RFC 4364 / RFC 4382, `MPLS-L3VPN-STD-MIB`): per-PE VRFs with their route-targets, rolled up server-side into L3VPNs (a route-target equivalence class), classified **full-mesh** or **hub-and-spoke** with per-site hub/spoke roles.
- **L2VPN pseudowires** (RFC 3985 / RFC 5601, `PW-STD-MIB` — with automatic fallback to the pre-standard `CISCO-IETF-PW-MIB` that IOS/IOS-XE actually implement): every pseudowire with its peer, attachment-circuit name, and per-end status, rolled up server-side into **VPWS wires** (point-to-point, both ends mutually paired) and **VPLS instances** (multipoint, classified from mesh evidence — never guessed).

**Discovery switch** — the **MPLS Discovery** card in the network's **Enrichment panel** (open it from the network row in the sidebar) controls discovery:

| Setting | Behavior |
|---------|----------|
| **On** | A cheap capability probe runs on every SNMP target; only devices that answer the MPLS MIBs are walked |
| **Off** (default for new networks) | MPLS discovery is disabled for this network |

There is no force-walk mode. Older networks that used the former `Auto` mode were migrated to `On`, preserving their probe-gated behavior.

**Viewing the results:** Open the report for the discovered service: [MPLS-TE Tunnels](Reports#mpls-te-tunnels), [L3VPNs](Reports#l3vpns), [VPWS Wires](Reports#vpws-wires), or [VPLS Instances](Reports#vpls-instances). These entries appear when the corresponding data is available. Each report explains its status labels and canvas overlay.

A tunnel reroute/drop, a VRF going down, or a pseudowire going down feeds incident correlation as a **symptom** attached to the co-incident link/PE failure — never as a root cause. A pseudowire symptom carries **both** endpoint routers, so it attaches to an incident at either end of the wire.
