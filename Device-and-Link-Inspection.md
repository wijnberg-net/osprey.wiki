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

The **SRv6** tab appears on live IS-IS devices with advertised SRv6 capabilities,
locators or adjacency SIDs. It groups capabilities, named maximum SID depths,
locators and End/End.X SIDs by area. The area UUID remains available on hover. These are live observations;
historical views explain that this information is unavailable at the selected time.

Within a live SRv6 observation, **Calculate local repair** lets you select a
destination router and a failed local link or neighbor. The calculation uses
one IS-IS area's ordinary metrics and checks all equal-cost branches. It shows
the post-failure path, outgoing circuit, ordinary LFA neighbors and any logical
node/adjacency instructions needed before the original destination segment.
The result also attempts to bind each instruction to an advertised End/End.X
SID in topology 0, algorithm 0. Missing, ambiguous or unsupported evidence has
an explanation. A destination End candidate is separate from the unobserved
original packet destination. The depth table compares minimum requirements
with node MSD advertisements; link overrides and the original packet's complete
segment list remain unverified. A match is not an installed TI-LFA verdict.
Changing an input clears the old result. Missing or truncated inputs are shown
as errors, not protection verdicts.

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
- **Protocols & Areas**: Each routing process and its areas or levels, with its role badges. EIGRP shows its AS and address family.
- **Hardware**: Device type, vendor, model, platform, software, and available protocol capabilities.
- **Evidence**: How Osprey obtained the information: **LSDB read**, **MIB reported**, or **Router exported**.

#### Device Interfaces Tab

Lists interface names and addresses, including IPv4 and IPv6 where available, and discovered LLDP/CDP neighbors.

#### Device Neighbors Tab

Lists connected devices with their protocols, areas or levels, state, and costs. A neighbor reached through multiple protocols appears once with a badge for each protocol. Click a neighbor to open its details.

#### Device Traffic Tab

When SNMP data is available, shows interface rates, utilization, and errors, ordered by utilization. Loopbacks are excluded from the traffic totals. Opening the tab activates 10-second boost polling. Click an interface for its utilization history and choose **24h**, **7d**, or **30d**.

#### Device Alerts and Actions

Collapsible **Alerts** and **Events** sections remain available across tabs. They show up to 25 unresolved alerts and 10 recent events. Hover a relative timestamp for the full UTC time.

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
- Interface speed displayed on the right

**IGP Timers** (single-protocol links): A side-by-side comparison table of timer settings for both endpoints. For OSPF: Hello Interval, Dead Interval, Auth Type, Network Type, Cost, and Speed. For IS-IS: Hello Interval, Hold Time, Metric, Circuit Type, and Speed. Mismatches are highlighted in amber with a warning icon. Requires the SNMP poller to have walked the OSPF-MIB or ISIS-MIB interface table.

#### Link Traffic and Errors

**Traffic section** (when SNMP is configured):

- Bidirectional display: A-to-Z direction (source device's outbound) and Z-to-A direction (target device's outbound)
- Each direction shows: device names with a directional arrow, real-time rate in bps, a sparkline chart with historical data points, and PPS count
- Combined utilization bar showing the maximum utilization of both endpoints
- Traffic data is updated via REST polling and WebSocket push, with automatic 10-second SNMP boost while the panel is open
- **Utilization History**: A period-selectable chart (24h, 7d, 30d) showing utilization trends for both endpoints. Color-coded area chart with threshold and average markers.

**Errors section** (shown only when errors or discards are detected):

- Per-endpoint error and discard counters: In Errors, Out Errors (with rate per second), In Discards, Out Discards
- Highlighted with a red background and border for visibility

#### Link Alerts and Actions

**Alerts section** (collapsible, lazy-loaded):

- Shows non-resolved alerts (firing + acknowledged) for the link's endpoint devices, up to 25
- Click to expand; alerts are fetched on first expansion only

**Events section** (collapsible, lazy-loaded):

- Click to expand. Events are fetched from the API on first expansion only.
- Shows up to 10 recent events for both endpoint devices, deduplicated and sorted by time

**Quick action buttons** (pinned at the bottom):

- **Inspect [source name]**: Open the source device's Node Detail Panel
- **Inspect [target name]**: Open the target device's Node Detail Panel

**Resize**: Drag any edge or corner handle to resize the panel. Minimum size is 360x360 pixels; default is 504x624 pixels.

Close with the X button or press Shift+Escape. Press Escape to minimize to the pill bar.

### Traffic Graphs (MRTG-Style)

Per-interface historical traffic charts provide classic MRTG-style visualization of bandwidth usage over time. Access them from:

- **Edge context menu**: Right-click a link and select **Traffic: \<interface-name\>** -- one menu item appears per endpoint interface.
- **Link Detail Panel**: Click the **Traffic A** or **Traffic Z** buttons in the traffic section.

The chart renders as an inline SVG with the classic MRTG dual-area layout:

- **Green area** (above baseline): Inbound traffic rate.
- **Blue area** (mirrored below baseline): Outbound traffic rate.
- **Time window selector**: Choose from **24h**, **7d**, or **30d** to adjust the visible history.

Below the chart, summary statistics are displayed:

| Metric | Description |
|--------|-------------|
| Max In / Max Out | Peak inbound and outbound rates in the period |
| Avg In / Avg Out | Average inbound and outbound rates |
| Errors | Total in/out error count |
| Utilization | Peak utilization percentage |

Traffic history comes from hourly SNMP summaries. Longer time windows (7d, 30d) provide a broader trend view at hourly granularity.

> **Tip**: Traffic graphs require SNMP targets to be configured and the SNMP poller to have collected at least one discovery+counter cycle. If no historical data is available, the chart area displays a "No data" message.

### Device and Link Timelines

Right-click a device or link and choose **View timeline** to inspect its recorded changes. The default window is **24h**; choose **1h**, **6h**, **7d**, or **30d** for another period. Device timelines include related events, and the panel loads up to 200 events per query.

Use the timeline to find when a change was recorded, then use [Time Travel](Tools#time-travel) to inspect historical topology. Opening a timeline does not itself switch the canvas into the past. An empty result means no matching events were returned for that scope and window, not proof that nothing happened outside recording coverage.

### SPF Path Visualization

To visualize the shortest path between two devices:

1. Right-click the source device and select **Set as route source** (or click the **Route Src** button in the Node Detail Panel).
2. Right-click the destination and select **Set as route destination** (or click the **Route Dst** button).
3. The path is highlighted on the canvas. A **Route Path** overlay appears in the top-left corner of the canvas showing:
   - Source device (green dot) and destination device (red dot)
   - Forward path total cost and hop count (orange)
   - Reverse path total cost and hop count (blue)
   - An "Asymmetric routing detected" warning if forward and reverse costs differ *or* actually traverse different routers -- an ECMP tie can split the two directions across equal-cost branches with the same total cost, and the warning catches that case too, not just a cost difference
   - A **Clear** button to remove the path visualization

You can set source and destination independently -- the path is computed automatically once both are set. Both directions are computed separately, so a genuinely asymmetric path shows as one.

![A computed path highlighted across the canvas, with the Route Path overlay showing source, destination, and the forward and reverse cost and hop count](images/ug-16-path.webp)

Expanding **Details** turns the overlay into a hop-by-hop table -- per hop the ingress and egress interface, the route type the router installed, and its own metric -- and **Explain** adds the reasoning underneath.

![The Route Path hop table: one row per router with its ingress and egress interfaces, installed route type and metric](images/ug-17-path-details.webp)

#### EIGRP paths to a network

An exact directly connected source network takes precedence over an inferred
BGP exit, for both IPv4 and IPv6. Osprey retains the connected-network explanation
even where this view cannot draw a local delivery path. For historical questions,
if the recorded EIGRP/BGP choices cannot be compared, the answer states that
uncertainty instead of naming an administrative-distance winner.


A BGP route can be known even when Osprey cannot construct a path to its next
hop. In that case the answer retains the BGP route and shows only the source.
The path panel labels it **Forward: partial path** and explains that forwarding
beyond it is not established. For live IPv4 comparisons
on an EIGRP router, recorded routing-table next hops can support an EIGRP path
over an inferred BGP candidate. The warning states when this evidence is used;
it can survive failed polls and is not proof of the current forwarding table.
Where usable installation evidence is missing, installation remains unconfirmed.
This retained-RIB comparison is IPv4-only; IPv6 installation remains unconfirmed.


When both IPv4 and IPv6 areas are selected, the destination network determines
which family a prefix question uses; selecting a source address is optional.
A contradictory address or family selection is rejected. Equivalent IPv6
spellings are accepted. If the network is already connected to the source and
this view cannot draw a local path, the explanation states that explicitly.

A live EIGRP prefix result shows **PATH TO NETWORK** when the observed route
chain reaches the requested connected network. Open **Explain** for its limits:
this does not establish delivery to a particular address or device. Alternatives
may have different metrics; an installation warning means Osprey cannot confirm
that every displayed next hop was installed. Missing or inconsistent route data
can prevent reconstruction even when the router has a route. Historical prefix
requests do not yet use this connection.

For a network question with both address families selected, a source outside
those areas is reported as outside the selection. A source with only the other
address family is reported as lacking the requested family in that selection.
Neither message means that the device is missing. For a historical network question, this check uses the source’s area membership at the requested time. If an EIGRP route cannot be
reconstructed, another protocol's answer is warned only when the missing
EIGRP information could change which route wins. An unreadable source route
table is treated as unknown, not as proof that no EIGRP route exists.

#### Equal-Cost Paths (ECMP)

When a direction has more than one equal-cost path, an **equal-cost strip** appears in the overlay for that direction (orange for forward, blue for reverse): a count ("8 equal-cost paths"), an **All** button, and one numbered button per path. **All** — the default — draws every branch at once; clicking a number isolates that single variant on the canvas, and hovering one previews it without committing. The strip is labelled **per-flow hash** as a reminder of what ECMP means on the wire: which member a real flow rides is decided by each router's per-flow hash, so no single drawn branch is "the" path.

Osprey combines independent branch points and shows up to **8 distinct paths**. For example, three successive two-way choices can produce eight variants. If more exist, the panel states that only the first eight are shown. A **×N** badge in a hop table indicates the size of that hop's equal-cost next-hop set.

#### What the drawn path means

Read the path's explanation before treating a highlighted line as a forwarding result. Osprey uses different models depending on the protocol and available data.

| Path model | What the result means |
|---|---|
| **OSPF hop-by-hop** | Reconstructs each router's route choice toward the destination from the recorded link-state data, when the query meets the model's requirements. |
| **Shortest-path projection** | Shows a source-rooted SPF path. It does not establish every intermediate router's forwarding choice. Used for IS-IS and OSPF queries where hop-by-hop reconstruction is unavailable. |
| **EIGRP observed path** | Follows forwarding choices reported by the routers through SNMP. Missing router data can leave the chain incomplete. |

For a live OSPF inter-area prefix with an explicit destination address, Osprey
can reconstruct each intermediate router's choice when the available data
passes its consistency checks. The source's route metric and preference stay
the same. The path ends at a router connected to the destination network;
a warning makes clear that this does not prove delivery to the address itself.
Completed equal-cost alternatives are shown within the normal display limits.

When those checks cannot be met, the displayed summary path still ends at the
router advertising the summary. Its metric describes the source's route;
a correct metric alone does not establish the onward forwarding path.
The explanation identifies this fallback as a source projection.

For a live IPv6 path across networks, the final EIGRP section follows the
selected IPv6 address. It may end at a router connected to the destination
subnet rather than at the selected device itself. In that case the explanation
names the last router, and a warning says the final device hop is unverified.
This is not proof of packet delivery or of every recorded next hop being in use.

**OSPFv2 cost and hop details:**

- **Total cost** is the source router's route metric, including the destination loopback cost. It can differ from the sum of the traversed link costs. The panel explains the difference when this occurs.
- The **Route** column shows the route type and metric reconstructed for each hop. Intermediate routers can choose a different continuation from the one priced by the source, especially across area borders.
- **✓ proven** identifies a next hop justified by the model's routing rules. It establishes membership in the possible installed set, not that a particular flow takes that branch.
- **↑** marks a rise in the per-hop route metric. This can follow from different area-border decisions and is not necessarily a display error.
- An incomplete chain names the stopping reason: missing route, unknown next hop, loop, missing area coverage, or an unsupported construct.

**In Simulation**, link-state paths use shortest-path projections for both the baseline and changed topology, so the comparison uses the same model. EIGRP can retain a recorded primary or installed ECMP branch after a simulated failure. If no installed branch survives, or a change could attract an unrecorded route, the affected segment is **unknown**. Osprey does not simulate a new DUAL computation.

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

When you ask for a host address, or add a destination address, and no route carries that prefix exactly, Osprey follows the router's longest match: it shows the path for the most specific route it knows that contains the address, marks it **longest match** next to the prefix and explains this in the first **Explain** step. A router with a more specific route that Osprey does not observe would forward differently. For EIGRP sources Osprey keeps answering the exact network only. If you ask for a network without an address that no route carries exactly, but a less specific route contains it, the explanation says **No exact prefix route** and names that covering network instead of claiming that no route exists.

When the selected scope spans multiple protocol instances (e.g. two tenants' OSPF processes, or OSPFv2 and OSPFv3 side by side), the diagnosis counts each instance's backbone separately and tags ABRs with their instance — several healthy, unrelated backbones are never summed into one "disconnected" count.

Forward path failures are shown in orange; reverse path failures in blue.

#### Cross-Domain Verdict

When source and destination live in **different routing domains** — a different autonomous system, tenant network, or VRF — no IGP path can exist by design, and the panel says so explicitly instead of walking the ABR checklist. A banner shows both endpoints with their AS and tenant badges, and when Osprey's BGP data (BMP) knows a chain between the two ASes, the banner shows it: `65100 → 65000 → 65200 — see the AS-Flow view`.

Two devices that share a routing domain but no protocol instance (for example an OSPFv2-only and an OSPFv3-only device) can still be joined through a device that participates in both instances. Such a path is shown with a **caveat**: it crosses protocol instances via a shared device, which implies redistribution that the LSDBs cannot verify — treat it as a hypothesis, not a routed fact.

#### Multi-Domain Paths (BGP-Stitched)

When BGP monitoring (BMP) provides enough evidence, a cross-domain query goes one step further: Osprey combines the IGP segments inside each domain with the observed BGP transitions between them and shows it with a **MULTI-DOMAIN** badge. Each domain renders as a segment with its own IGP cost (costs are never summed across domains: different metric spaces) and a **confidence** chip:

- **resolved** — a BGP RIB entry confirms the border router and its next-hop into the next domain.
- **inferred** — only an established eBGP session points toward the next AS; the exact RIB decision is not visible.
- **opaque** — no usable evidence inside that domain: it renders as a cloud with a note (e.g. "exit toward AS 65200 unknown — no session data") instead of guessed hops.

An active MPLS-TE headend adds the note **IGP shortest path; TE steering may differ**. Tunnel state is live-only, so that annotation is unavailable in Time Travel.

Ordinary live device-to-device and prefix paths also check for known active TE
headends, including ECMP alternatives. Their explanation says **IGP-derived
path; TE steering may differ** and names a headend. This indicates possible
steering, not proof that traffic uses a tunnel. If the inventory lookup fails,
the explanation states that TE steering was not evaluated. No TE note does not
establish that a network has no tunnels; discovery coverage still applies.

Historical stitched paths use the BGP history, topology snapshots, and EIGRP samples available at the selected time. Missing EIGRP coverage makes the affected domain opaque. Explanations identify other missing historical evidence, such as SNMP session observations and L2 port details.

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

When forward and reverse costs are equal, the panel shows whether the routes are **congruent** (same links in both directions) or **different** (same cost but traversing different links, highlighted in yellow).

#### Endpoint Address Selection

Each endpoint (source and destination) in the Route Path panel has a chevron button. Click it to expand an interface address picker showing the device's interfaces grouped into **Loopback** and **Transit / P2P** sections. Select a specific interface IP to compute the path to/from that address, or choose **Any (device)** to use the device itself. When a source address is IPv4, the destination picker filters out IPv6 addresses (and vice versa).

For a live OSPFv2 IPv4 route to a prefix, Osprey can calculate the cost through
the network containing the forwarding address. The explanation includes the
cost of reaching that network, rather than just the router advertising the
external route. This can change which advertisement is preferred.

Read the warning beside the result: these calculations use retained topology
data. A withdrawn network can remain in the model until existing updates and
cleanup take effect. A matching network does not verify current forwarding.
When no usable covering network is available, Osprey keeps the existing route
assumption and warns about the uncertainty. This correction does not remove
such advertisements. A competing advertisement can also make the route choice
uncertain, even when the displayed winner has no forwarding address.

Historical requests keep their existing calculation and can differ from live
answers. The routing-table and hop-chain views are not changed by this prefix
cost correction. BGP-LS observations without forwarding-address evidence still
warn when the model assumes a zero forwarding address. Other observations in
the same area can supply an explicit address; those retain their evidence.

#### Route Explanation

Each direction (forward and reverse) in the Route Path panel includes an **Explain** button. Clicking it expands a numbered explanation of the routing decision:

- **OSPF Intra-area (O)**: Identifies the shared area and SPF cost.
- **OSPF Inter-area (O IA)**: Shows the backbone transit path and ABR transitions with per-segment costs.
- **OSPF External (E1/E2)**: Explains the LSA type, ASBR, external metric, and forwarding address if applicable.
- **IS-IS L1 (I L1)**: Intra-level route within Level 1. Uses I L1 badge and IS-IS hostnames in explanation.
- **IS-IS L2 (I L2)**: Intra-level route within Level 2. Uses I L2 badge. Explanation references "level-2 backbone".
- **IS-IS inter-level (I L2 across two levels)**: A path that leaves a level-1 area and crosses the level-2 backbone is still labelled **I L2** — the level, not the crossing, names the route. The explanation shows the L1/L2 transition and the per-level costs.
- **IS-IS leaked (I IA)**: A prefix leaked down into a level-1 area with the up/down bit set (Cisco prints `i ia`). It gets its own wording — a leaked prefix is not reachable by SPF inside that level, so the explanation names the leak instead of calling it an intra-level route.
- **ECMP note**: When multiple equal-cost paths exist, the explanation notes the count.

![The per-router routing table: route counts per type, then one row per prefix with its type badge, metric, next hop, area and advertising router](images/ug-14-rib.webp)

The **routing table** (right-click > Show routing table) also supports explanations: click any route row with a triangle indicator to expand inline derivation steps showing how the route's metric was computed. A row that this router advertises itself but is not attached to — an IS-IS Level-1/Level-2 router re-advertises its whole level-1 area in its level-2 LSP — shows no next hop and says so: the real next hop lies in an area outside the selected scope, so the row is the advertisement, not an installed forwarding entry.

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
