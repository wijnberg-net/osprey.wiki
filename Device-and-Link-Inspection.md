## 6. Device & Link Inspection

### Hover Tooltips

Hover over a device or a link on the canvas for a compact at-a-glance card (no click needed). After a brief delay the tooltip shows:

- **Node**: name + health dot + role badge (ABR/ASBR/Collector), the other identifier (router ID / system ID) and vendor/platform, area memberships, link count (with how many are down), and device type.
- **Single link**: endpoints and interface pair, protocol and area, cost (forward/reverse when asymmetric), link type and speed.
- **Multi-protocol (merged) link**: one aligned row per protocol with its area, cost, and up/down state.

Click the device or link to open its full detail panel.

Picking up a node closes hover cards immediately. No node, link or area cards
appear while you drag. After releasing the node, move away and hover again to
show a card.

### SRv6 and Local Repair

The **SRv6** tab appears for an IS-IS device that advertises SRv6 capabilities,
locators or adjacency SIDs. It lists them per area, with the maximum SID depths
and the End and End.X SIDs. SRv6 has no history: in Time Travel the tab says so.

**Calculate local repair** shows how the router can route around a failure. Choose
a destination router and a failed local link or neighbor. Osprey computes with the
ordinary metrics of one IS-IS area and looks at every equal-cost path. The result
shows the path after the failure, the outgoing circuit, the neighbors that are a
plain LFA, and the extra node or adjacency segments that are needed before the
destination.

Osprey also looks up which advertised End or End.X SID fits each segment, in
topology 0 and algorithm 0. When there is none, or more than one, it says why. The
depth table compares what the repair needs with the MSD the routers advertise.
Osprey does not know the limits of single links or the segment list of the original
packet. The result shows what is possible, not that TI-LFA is configured. When you
change an input, the old result disappears; when data is missing, you get an error
instead of a result.

### Multi-Protocol Devices

The same physical device can run both OSPF and IS-IS simultaneously. Osprey automatically correlates devices across protocols using TE Router ID (IS-IS TLV 134) and SNMP sysName matching. Each protocol is managed under its own protocol instance in the sidebar.

The canvas can show checked areas from multiple protocol instances together. When SNMP identifies a shared physical interface, Osprey merges its protocol links into one edge. Open the link details to compare protocols. A path query or simulation still uses its selected protocol instance.

### Node Detail Panel

Click any device on the canvas to open the **Node Detail Panel** -- a floating, draggable, resizable panel managed by the Panel Manager. It appears over the canvas and can be repositioned, minimized to the pill bar, or resized via dual-edge handles (see [Panel Management](View-Controls#panel-management)).

Read about the [Overview](#device-overview-tab), [Interfaces](#device-interfaces-tab), [Neighbors](#device-neighbors-tab), and [Traffic](#device-traffic-tab) tabs, or the shared [alerts and actions](#device-alerts-and-actions).

![Node Detail Panel showing a router's identity, the protocols and areas it participates in, and its hardware and software details](images/ug-11-device-details.webp)

**Title bar**: Shows the device name, state, and protocol/role badges. Drag it to move the panel. Use the buttons to minimize or close it; **Escape** minimizes and **Shift+Escape** closes.

#### Device Overview Tab

- **Identity**: Router ID, IS-IS System ID/NET where applicable, management address, and DNS name. The management-address label explains how the address was selected.
- **Protocols & Areas**: Each routing process and its areas or levels, with its role badges. EIGRP shows its AS and address family. *Not on the map* names the areas the router also has and that you have not opened; the **Routers** report names them too.
- **Hardware**: Device type, vendor, model, platform, software, and available protocol capabilities.
- **Evidence**: How Osprey obtained the information of the last report: **LSDB read**, **MIB reported**, or **Router exported**. Where a GRE and an SNMP recorder cover the same area, it changes between the two.

#### Device Interfaces Tab

Lists interface names and addresses, including IPv4 and IPv6 where available, and discovered LLDP/CDP neighbors. The label before an address names the protocol that uses it, or, for a loopback, the protocol that announces it. **No IGP** marks an address that the device reports on the port while no routing protocol has a neighbor there for that address family.

A badge shows the status of the port: **Up**, **Shut down** when it is disabled in the configuration, or **Down** or another state when it is enabled and not working. The status comes from the router over SNMP, with every counter poll and interface discovery; hover the badge for the full answer and the time of the reading. A router that no longer answers keeps the last status that was read. In Time Travel no port status is shown.

#### Device Neighbors Tab

Lists connected devices with their protocols, areas or levels, state, and costs. A neighbor reached through multiple protocols appears once with a badge for each protocol. Click a neighbor to open its details.

#### Device Traffic Tab

When SNMP data is available, shows interface rates, utilization, and errors, ordered by utilization. A dash means that there is no rate yet: it takes two readings. **Load unknown** means that the router reports no speed for the port, as some do for a tunnel. Loopbacks are excluded from the traffic totals. Opening the tab activates 10-second boost polling. Click an interface for its utilization history and choose **24h**, **7d**, or **30d**.

#### Device Alerts and Actions

Collapsible **Alerts** and **Events** sections remain available across tabs. The alerts are every active one, then the 25 newest resolved ones; each line says which it is. The events are the 10 most recent of the device and its links, with what came, went or changed. Hover a relative timestamp for the full UTC time.

A red **CRITICAL — Device Down** banner means all of the device's links are down in the displayed topology. In Time Travel, it reflects the selected historical state. Additional protocol tabs, such as **EIGRP**, appear when data is available.

**Quick action buttons** (pinned at the bottom of the panel):

- **SSH**: Open an SSH terminal session to this device. Shown only to administrators and engineers in live mode when the SSH proxy is enabled and the router ID is IPv4; operators never receive terminal access.
- **Route Src**: Set this device as the SPF path source
- **Route Dst**: Set this device as the SPF path destination

> **Note**: Additional actions (Show events, Show routing table, Show neighbors) are available via the right-click context menu, not from the panel footer.

### Link Detail Panel

Click any link on the canvas to open the **Link Detail Panel** -- a floating, draggable, resizable panel managed by the Panel Manager (same behavior as the Node Detail Panel).

![Link Detail Panel for a wire carrying both OSPFv2 and OSPFv3: a tab per protocol, each protocol's own area and cost, both endpoints with their interfaces and dual-stack addressing, and live traffic graphs](images/ug-12-link-details.webp)

**Header (drag handle)**: Shows the link state (green/red dot), source and target hostnames connected by an arrow, and router IDs beneath if hostnames are available. Drag the header bar to reposition the panel anywhere on screen.

**Critical state banner**: When the link state is down, a red "CRITICAL -- Link Down" banner appears below the header. This is derived from live topology state, not from alert rules, and also works during time-travel playback.

**Link metrics**: Link type (P2P, broadcast, etc.) and IGP cost (OSPF cost or IS-IS metric). Asymmetric costs are displayed with both forward and reverse values plus an "asym" warning badge.

#### Link Protocol Tabs

**Multi-protocol tabs** (merged edges only): When a link carries multiple protocols (e.g., OSPFv2 + OSPFv3 + IS-IS on the same wire), a tab bar appears below the header with a **Physical** tab and one tab per protocol. Each protocol tab shows a state dot (green/red). Single-protocol links display the standard layout without tabs.

- **Physical tab** (default): Protocol comparison table showing each protocol's area, cost, and state. Endpoint identities (A/Z with hostname and router ID). Shared physical metadata: DNS, MTU, first seen.
- **Per-protocol tabs** (e.g., "OSPFv2", "IS-IS"): Protocol-specific addressing (dual-stack IPv4/IPv6 for OSPF; IPv4/IPv6 plus the system ID for IS-IS), cost, link type, and auth type. Timer mismatches are shown as inline warnings only when the two sides disagree — no timer section when everything matches. Detail is lazy-loaded per tab.

#### Link Endpoints and Timers

**Endpoints (A/Z)** (single-protocol links): Each endpoint is displayed in a compact card showing:

- Endpoint label (A or Z), device hostname (clickable -- navigates to the Node Detail Panel), and router ID
- Interface name, IP address with CIDR mask, and interface alias/description if available
- The status of the port (**Up**, **Shut down**, **Down** or another state), as the router last reported it over SNMP. The state of the link itself follows the routing protocol: a link can be down while both ports are up
- Interface speed displayed on the right

**IGP Timers** (single-protocol links): A side-by-side comparison table of timer settings for both endpoints. For OSPF: hello and dead interval, authentication, network type, MTU, cost and speed. For IS-IS: hello interval, hold time, circuit type, level, DIS priority (on a LAN), MTU, metric and speed. Mismatches are highlighted in amber with a warning icon. Requires the SNMP poller to have walked the OSPF-MIB or ISIS-MIB interface table. OSPF settings are read again with every counter poll; the line under the table says when. After a lost adjacency, compare the timers only when they were read after the loss.

#### Link Traffic and Errors

**Traffic section** (when SNMP is configured):

- Bidirectional display: A-to-Z direction (source device's outbound) and Z-to-A direction (target device's outbound)
- Each direction shows: device names with a directional arrow, real-time rate in bps, a sparkline chart with historical data points, and PPS count
- Combined utilization bar showing the maximum utilization of both endpoints
- When one device has no counters of its own, both directions come from the device at the other end, and a line below the bar says so
- Traffic data is updated via REST polling and WebSocket push, with automatic 10-second SNMP boost while the panel is open
- **Utilization History**: A period-selectable chart (24h, 7d, 30d) showing utilization trends for both endpoints. Color-coded area chart with threshold and average markers.

**Error counters of the routers** (shown only when a router has counted errors or discards):

- Per-endpoint error and discard counters: In Errors, Out Errors (with rate per second), In Discards, Out Discards
- These are the running totals of the router, so they include errors of long ago. Red means that errors were added at the last poll; otherwise the section says that none were.

#### Link Alerts and Actions

**Alerts section** (collapsible, lazy-loaded):

- Shows the alerts of this link and its interfaces: every active one, then the 25 newest resolved ones. Each line says **active** or **resolved**
- Click to expand; the list is read while the section is open

**Events section** (collapsible, lazy-loaded):

- Click to expand; the list is read while the section is open
- Shows the 10 most recent events of this link in every protocol and area it carries, newest first, with what changed

**Quick action buttons** (pinned at the bottom):

- **Inspect [source name]**: Open the source device's Node Detail Panel
- **Inspect [target name]**: Open the target device's Node Detail Panel

**Resize**: Drag any edge or corner handle to resize the panel.

Close with the X button or press Shift+Escape. Press Escape to minimize to the pill bar.

### Traffic Graphs (MRTG-Style)

Per-interface historical traffic charts provide classic MRTG-style visualization of bandwidth usage over time. Access them from:

- **Edge context menu**: Right-click a link and select **Traffic: \<interface-name\>** -- one menu item appears per endpoint interface.
- **Link Detail Panel**: Click **Traffic** with the name of the interface, at the bottom of the panel.

The chart renders as an inline SVG with the classic MRTG dual-area layout:

- **Green area** (above baseline): Inbound traffic rate.
- **Blue area** (mirrored below baseline): Outbound traffic rate.
- **Period**: Choose **Daily** (24 hours), **Weekly** (7 days), **Monthly** (30 days) or **Yearly**. How far back the graph goes depends on the retention of interface statistics (default 30 days).

Below the chart, for each direction:

| Metric | Description |
|--------|-------------|
| Hour of … | Average rate of the last measured hour, with its time |
| Average | Average over the measured hours |
| Maximum | Highest reading in the period |

Move the pointer over the chart to read one hour, with the error counters of the router when they are not zero.

Traffic history comes from hourly SNMP summaries. Each reading counts for the time it covers, and an idle hour is a zero, not a gap. An hour without a reading stays empty in the graph, and a line above it says how many there are.

> **Tip**: Traffic graphs require SNMP targets to be configured and the SNMP poller to have collected at least one discovery+counter cycle. If no historical data is available, the chart area displays a "No data" message.

### Device and Link Timelines

Right-click a device or link and choose **View timeline** to inspect its recorded changes. The default window is **24h**; choose **1h**, **6h**, **7d**, or **30d** for another period. Device timelines include related events, and the panel loads up to 200 events per query.

Use the timeline to find when something changed, then use [Time Travel](Tools#time-travel) to see the topology of that moment. An empty timeline means that no event was recorded in that period; something can have happened while Osprey was not watching.

### SPF Path Visualization

To visualize the shortest path between two devices:

1. Right-click the source device and select **Set as route source** (or click the **Route Src** button in the Node Detail Panel).
2. Right-click the destination and select **Set as route destination** (or click the **Route Dst** button).
3. The path is highlighted on the canvas. A **Route Path** overlay appears in the top-left corner of the canvas showing:
   - Source device (green dot) and destination device (red dot)
   - Forward path total cost and hop count (orange)
   - Reverse path total cost and hop count (blue)
   - How the way back compares. **Asymmetric routing** is a warning: the costs differ, or the way back takes other routers. A quieter line says that both directions take the same path, the same routers over different links, or the same set of equal-cost paths, of which a flow and its reply can take different ones
   - A **Clear** button to remove the path visualization

A path does not run through a router that asks not to be used for transit: one with the IS-IS overload bit set, or an OSPFv3 router with its R-bit cleared. A path can still start or end at the IS-IS router; at the OSPFv3 router it can start, not end. In an IS-IS area that is recorded over SNMP alone, Osprey reads the overload state about every five minutes.

You can set source and destination independently -- the path is computed automatically once both are set. Both directions are computed separately, so a genuinely asymmetric path shows as one.

![A computed path highlighted across the canvas, with the Route Path overlay showing source, destination, and the forward and reverse cost and hop count](images/ug-16-path.webp)

Expanding **Details** turns the overlay into a hop-by-hop table -- per hop the ingress and egress interface, the route type the router installed, and its own metric -- and **Explain** adds the reasoning underneath.

![The Route Path hop table: one row per router with its ingress and egress interfaces, installed route type and metric](images/ug-17-path-details.webp)

#### EIGRP paths to a network

**Which protocol wins.** A network that is directly connected to the source always
comes before a BGP exit that Osprey inferred, for IPv4 and IPv6. This is also said
when the panel cannot draw a local path. If the recorded EIGRP and BGP routes of a
time in the past cannot be compared, the answer says so and names no winner.

**A path that stops.** Osprey can know a BGP route without knowing the path to its
next hop. The panel then shows the route and the source router alone, as
**Forward: partial path**. For live IPv4 paths on an EIGRP router, the routing table
that was last read can show that the router uses EIGRP and not the inferred BGP
route. A warning says when this was used, because the table can be out of date.
For IPv6 Osprey cannot tell whether a route is installed.

**IPv4 or IPv6.** With areas of both families selected, the family of the
destination network decides. You do not have to choose a source address. An address
of the other family is refused. An IPv6 address may be written in any valid form.

**PATH TO NETWORK** means that the routes lead to the network you asked for. It does
not say that a certain address in it answers. Open **Explain** for the details: the
alternatives can have different metrics, and a warning says when Osprey does not
know whether every next hop is installed. When route data is missing, Osprey can
fail to find a path that the router does have. For a time in the past this result
is not available yet.

**A source outside the selection.** The panel says when the source router is not in
the selected areas, or is there without the family you asked for. That does not
mean that the router is missing. In the past, the areas of that time count.

**An EIGRP route that cannot be followed.** The answer of another protocol then
carries a warning, but only where the EIGRP route could have won. A route table that
could not be read counts as unknown, not as empty.

#### Equal-Cost Paths (ECMP)

When a direction has more than one equal-cost path, an **equal-cost strip** appears in the overlay for that direction (orange for forward, blue for reverse): a count ("8 equal-cost paths"), an **All** button, and one numbered button per path. **All** — the default — draws every branch at once; clicking a number isolates that single variant on the canvas, and hovering one previews it without committing. The strip is labeled **per-flow hash** as a reminder of what ECMP means on the wire: which member a real flow rides is decided by each router's per-flow hash, so no single drawn branch is "the" path.

Osprey combines independent branch points and shows up to **8 distinct paths**. For example, three successive two-way choices can produce eight variants. If more exist, the panel states that only the first eight are shown. A **×N** badge in a hop table indicates the size of that hop's equal-cost next-hop set.

#### What the drawn path means

Read the path's explanation before treating a highlighted line as a forwarding result. Osprey uses different models depending on the protocol and available data.

| Path model | What the result means |
|---|---|
| **OSPF hop-by-hop** | Osprey computes the choice of each router on the way from the link-state database, when the database holds enough. |
| **Shortest-path projection** | The shortest path as the source router sees it. A router on the way can choose otherwise. Used for IS-IS, and for OSPF when hop-by-hop is not possible. |
| **EIGRP observed path** | Follows the next hops that the routers reported over SNMP. When data of a router is missing, the path can be incomplete. |

**An OSPF prefix in another area.** When you also give a destination address, Osprey
can compute the choice of each router on the way, if the data of the areas agrees.
The metric stays that of the source router. The path ends at a router connected to
the network, and a warning says that this does not prove that the address answers.

If that is not possible, the path ends at the router that advertises the summary.
The metric is still right for the source, but the way beyond that router is not
known. The explanation then calls it a source projection.

EIGRP has separate neighbors and routes for IPv4 and IPv6, and a path follows
those of the family you ask for. An IPv6 path goes toward the destination address
you selected or the device's own IPv6 address; for a device without a known one,
Osprey shows no IPv6 path and says why. The path may end at a router connected to
the destination subnet instead of at the device itself. The explanation then names the
last router, and a warning says that the last step was not checked. An observed path
does not prove that packets arrive or that every next hop is in use.

**OSPFv2 cost and hop details:**

- **Total cost** is the source router's route metric, including the destination loopback cost. It can differ from the sum of the traversed link costs. The panel explains the difference when this occurs.
- The **Route** column shows the route type and metric of each router. A router on the way can choose another path than the source expects, above all across an area border.
- **✓ proven** marks a next hop that follows from the rules of OSPF. With several equal next hops it does not say which one a flow takes.
- **↑** marks a metric that is higher than at the router before. That happens when area border routers choose differently, and is not an error in itself.
- An incomplete path names why it stops: no route, an unknown next hop, a loop, an area that is not monitored, or something Osprey does not support.

**In Simulation**, an OSPF path goes router by router as well: Osprey derives what the border routers would announce after the change. It does so only when the same derivation without the change matches what they announce now. Otherwise, and for IS-IS, it shows a shortest-path projection and says so. EIGRP can retain a recorded primary or installed ECMP branch after a simulated failure. If no installed branch survives, or a change could attract an unrecorded route, the affected segment is **unknown**. Osprey does not simulate a new DUAL computation.

The path panel says how much of the scenario its path rests on. **Path with part of the scenario** means that some changes could not be applied to the path computation; they are listed with the reason. **Path without the scenario** means that none could be applied, for example a scenario that holds only BGP peer failures, or only a cost change in an EIGRP area: the panel then shows the ordinary path and says why. While a path is recomputed after a change to the scenario, the panel states that the path shown is the previous result.

#### Protocol Toggle (Multi-Protocol Networks)

In networks running both OSPF and IS-IS, the Route Path panel includes a protocol toggle (`[OSPF] [IS-IS]`). The toggle auto-detects which protocols the source device participates in and disables unavailable options (grayed out with a tooltip explaining why). When you change the source device, the toggle automatically switches to a protocol the device supports. Path computation uses only areas belonging to the selected protocol.

OSPFv2 carries IPv4 only. OSPFv3 carries IPv6 in its default instance and IPv4 in an RFC 5838 IPv4 address-family instance. When you pick an address whose family the selected protocol cannot carry, the toggle switches: an IPv6 address under OSPFv2 switches to OSPFv3, and an IPv4 address under OSPFv3 switches to OSPFv2 unless the source device runs an OSPFv3 IPv4 instance. With OSPFv3 selected, the path follows the instance of the picked address's family. Without an address it follows the IPv6 instance, or the IPv4 instance when the two devices share no IPv6 one. If you choose OSPFv3 in the toggle and the selection holds no OSPFv3 instance of the requested family, the panel says so instead of answering in the other family.

#### IS-IS Address Family Selector

When the selected protocol is IS-IS, the Route Path panel replaces the protocol toggle with an address family selector: **[CLNS] [IPv4] [IPv6]**. The buttons are dynamic -- each is visible only if the IS-IS instance advertises that protocol capability (TLV 129), and enabled only if actual route data exists in the database for that AF.

- **CLNS** (default for IS-IS): Displays System IDs and full NET addresses per hop instead of Router IDs and interface IPs. The hop table shows: Hop, System ID, Level, Circuit, Cost. The prefix input is hidden (CLNS routing is purely topology-based). When all hops share the same level, the Level column is hidden and a summary line shows the level instead.
- **IPv4**: Standard traceroute with IPv4 interface addresses, same as OSPF.
- **IPv6**: Traceroute with IPv6 interface addresses from TLV 236 prefixes.

L1/L2 transition annotations appear at boundary hops when the path crosses between IS-IS levels.

The endpoint selector adapts to the selected AF: in CLNS mode, the interface IP picker is hidden (devices are identified by System ID only). In IPv4/IPv6 mode, the picker shows the relevant address family's interfaces.

#### SR-MPLS Label Stack

When viewing an IS-IS IPv4 or IPv6 path to a specific prefix, and the network has SR-MPLS data (Prefix SID, SRGB from TLV 242), the hop table shows an additional **Label** column. Each hop displays the computed MPLS label for that segment:

- **Index mode**: label = SRGB base + SID index (most common deployment)
- **Absolute label**: used directly when the V-flag is set on the Prefix SID

The Label column auto-hides when no SR-MPLS data is available for the path. SR-MPLS data is extracted from IS-IS TLV 242 (Router Capability), sub-TLV 3 (Prefix SID on TLV 135/236), and sub-TLV 31 (Adjacency SID on TLV 22).

#### Failed Path Diagnostics

When no path can be found between two devices, the Route Path panel displays a step-by-step explanation of why the path failed instead of just "No path found". The diagnosis covers:

- **Shared area analysis** — whether source and destination share any areas
- **Backbone reachability** — whether both devices can reach the backbone (area 0.0.0.0 or Level 2)
- **Entry/exit ABR analysis** — which ABRs connect each device's areas to the backbone
- **Area membership mismatches** — when devices exist in completely separate areas with no inter-area path

When you ask for a host address, or add a destination address, Osprey uses the longest match, as a router does. If no route has exactly that prefix, it shows the path for the most specific route that contains the address, marked **longest match**. The first **Explain** step says so. A router with a more specific route that Osprey does not observe would forward differently. For EIGRP sources Osprey keeps answering the exact network only. If you ask for a network without an address that no route carries exactly, but a less specific route contains it, the explanation says **No exact prefix route** and names that covering network instead of claiming that no route exists.

When the selected scope spans multiple protocol instances (e.g. two tenants' OSPF processes, or OSPFv2 and OSPFv3 side by side), the diagnosis counts each instance's backbone separately and tags ABRs with their instance — several healthy, unrelated backbones are never summed into one "disconnected" count.

Forward path failures are shown in orange; reverse path failures in blue.

#### Cross-Domain Verdict

When source and destination live in **different routing domains** — a different autonomous system, tenant network, or VRF — no IGP path can exist by design, and the panel says so explicitly instead of walking the ABR checklist. A banner shows both endpoints with their AS and tenant badges, and when Osprey's BGP data (BMP) knows a chain between the two ASes, the banner shows it: `65100 → 65000 → 65200 — see the AS-Flow view`.

Two devices in the same routing domain but in different protocol instances (for example one with OSPFv2 only and one with OSPFv3 only) can still be connected through a device that runs both. Such a path has a **caveat**: it works only if that device redistributes between the two, and Osprey cannot see that.

#### Multi-Domain Paths (BGP-Stitched)

When Osprey has BGP data (BMP), a path across domains goes further: it joins the IGP path inside each domain with the BGP routes between them, under the badge **MULTI-DOMAIN**. Each domain has its own cost; costs of different domains are not added up. A label says how sure each part is:

- **resolved** — a BGP route confirms the border router and its next hop into the next domain.
- **inferred** — there is a BGP session toward the next AS, but the route itself is not visible.
- **opaque** — Osprey knows nothing of this domain. It is drawn as a cloud with a note, for example "exit toward AS 65200 unknown — no session data".

You do not have to select the networks in between. Osprey adds the areas the path goes through, including those of the border routers. An AS number that several networks in Osprey use is not guessed: select the areas of the one you mean.

BGP routes come from the routers over BMP. When Osprey has lost that connection, the path uses the last routes it saw, and a note names the router and since when.

An active MPLS-TE headend adds the note **IGP shortest path; TE steering may differ**. Tunnel state is live-only, so that annotation is unavailable in Time Travel.

Other live paths, also those with equal-cost alternatives, get the note **IGP-derived
path; TE steering may differ** when a router on the way is the head of an active TE
tunnel. The traffic may then take the tunnel. If the tunnels could not be read, the
explanation says so. Without a note there can still be a tunnel that Osprey did not
discover. A simulated path carries the same note: a failure can move the tunnel in a
way the simulation does not show.

A path across domains in the past uses the BGP history, topology snapshots, and EIGRP samples of that time. Where EIGRP data is missing, the domain is opaque. The explanation names what else is missing, such as SNMP sessions and L2 ports.

Where LLDP/CDP data is available, the transition explains the connection between border routers:

| Detail | Interpretation |
|---|---|
| A single port pair | One visible physical connection between the borders. |
| **Parallel L2 links** | Several cables are possible; the session's cable is undetermined. |
| **Shared L2 fabric** | Both borders attach to a known switch. That alone does not prove the traffic crosses it. |
| **L2 ambiguous** | Both direct and switched connections are possible. |
| **ip-bound** | The devices' IP-MIB data ties the session addresses to specific ports. A confirmed switch transit can appear as a hop. |
| **via route server** | The deciding route was reported through a route server. The explanation states any uncertainty about its forwarding role. |

L2 observations older than six hours carry their age. After thirteen hours they are omitted from the transition detail.

Hops outside the selected canvas scope appear as translucent, dashed **ghost placeholders**. They keep the path visible through other networks. They disappear when you clear the path, become normal nodes when included in the selected scope, and are not saved in layouts.

The comparison of the two directions is left out when a direction is incomplete, or when it has more equal-cost paths than the eight that are shown.

#### Endpoint Address Selection

Each endpoint (source and destination) in the Route Path panel has a chevron button. Click it to expand an interface address picker showing the device's interfaces grouped into **Loopback** and **Transit / P2P** sections. Select a specific interface IP to compute the path to/from that address, or choose **Any (device)** to use the device itself. When a source address is IPv4, the destination picker filters out IPv6 addresses (and vice versa).

**External OSPF routes with a forwarding address.** For a live OSPFv2 path to a prefix,
Osprey counts the cost to the forwarding address of the external route, not to the
router that advertises it. That can change which route is preferred. The explanation
shows the cost.

Read the warning beside the result. Osprey uses the topology it last received, so a
network that was withdrawn can count a little longer. When no network that holds the
forwarding address is known, Osprey computes the old way and says so. When two external
routes compete, the choice can be uncertain, also if the winner has no forwarding address.

Paths in the past are computed without this correction and can differ from the live
answer. The routing table and the list of hops do not use it either. BGP-LS does not
always say whether there is a forwarding address; Osprey then assumes that there is none
and gives a warning, unless another source of the area names it.

#### Route Explanation

Each direction (forward and reverse) in the Route Path panel includes an **Explain** button. Clicking it expands a numbered explanation of the routing decision:

- **OSPF Intra-area (O)**: Identifies the shared area and SPF cost.
- **OSPF Inter-area (O IA)**: Shows the backbone transit path and ABR transitions with per-segment costs.
- **OSPF External (E1/E2)**: Explains the LSA type, ASBR, external metric, and forwarding address if applicable.
- **IS-IS L1 (I L1)**: Intra-level route within Level 1. Uses I L1 badge and IS-IS hostnames in explanation.
- **IS-IS L2 (I L2)**: Intra-level route within Level 2. Uses I L2 badge. Explanation references "level-2 backbone".
- **IS-IS inter-level (I L2 across two levels)**: A path that leaves a level-1 area and crosses the level-2 backbone is still labeled **I L2** — the level, not the crossing, names the route. The explanation shows the L1/L2 transition and the per-level costs.
- **IS-IS leaked (I IA)**: A prefix leaked down into a level-1 area with the up/down bit set (Cisco prints `i ia`). It gets its own wording — a leaked prefix is not reachable by SPF inside that level, so the explanation names the leak instead of calling it an intra-level route.
- **ECMP note**: When multiple equal-cost paths exist, the explanation notes the count.

![The per-router routing table: route counts per type, then one row per prefix with its type badge, metric, next hop, area and advertising router](images/ug-14-rib.webp)

The **routing table** (right-click > Show routing table) also explains its routes: click a row with a triangle to see how the metric was computed. An IS-IS Level-1/Level-2 router advertises the prefixes of its level-1 area again in level 2. When that area is not selected, such a row shows no next hop and says why: it is what the router advertises, not a route it uses.

### SPF Tree

Right-click any device and select **SPF tree from here** to view the Dijkstra shortest-path tree rooted at that device within its selected OSPF area or IS-IS level.

- **Single-area devices**: Clicking the menu item opens the tree directly.
- **ABR / multi-area / L1L2 devices**: A submenu appears listing each area or level the device belongs to. Select which area's SPF tree to view. In mixed OSPFv2+v3 deployments where the same dotted-quad area exists in both protocols, a suffix disambiguates: "Area 0.0.0.0 (v2)" vs "Area 0.0.0.0 (v3)". For IS-IS L1/L2 routers, the submenu shows "Level 1" and "Level 2".
- **When viewing a single area** in the sidebar: Always opens directly (the area is already determined).

The SPF Tree panel shows:

| Element | Description |
|---------|-------------|
| **Header** | "SPF Tree" with area label badge, root device name, node count, and max cost |
| **Expand/Collapse** | "Expand all" and "Collapse all" controls |
| **Tree rows** | Indented tree with CSS connector lines. Each row shows: device name (hostname or router ID), ABR badge (blue), ASBR badge (amber), and collapsed child count hint |
| **Cost columns** | Link cost (+N for each hop), total cumulative cost, and a proportional cost bar |

Click any device in the tree to highlight it on the canvas. The tree is time-travel aware -- when viewing historical topology, the SPF tree is computed from the historical snapshot.
