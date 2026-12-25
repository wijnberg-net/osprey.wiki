## 7. Reports

Access all reports from the **Reports** menu in the menu bar. The menu is organized into submenus: **Inventory**, **Routing**, and **Diagnostics**, plus top-level entries for **Change Summary**, **Topology Diff**, and more.

**Report availability** follows the areas selected in the sidebar. OSPF-specific reports are disabled for an IS-IS-only selection; focus or hover the menu item for the reason (on touch, hold it). The LSDB Browser also requires recorded database contents and is unavailable for a scope supplied only by BGP-LS. IS-IS neighbors and timers remain available in device and link details.

Most table-based report panels share these common features:

- **Search**: Real-time text filtering across all visible columns. Supports two modes:
  - **Text mode** (default): Case-insensitive substring match. Behaves like a standard search box.
  - **Regex mode**: Click the `.*` button next to the search input to toggle regex mode (the button highlights when active). Use regular expression patterns for advanced filtering:
    - `gw|cr` -- match rows containing "gw" OR "cr"
    - `^10\.` -- match rows starting with "10."
    - `\d{3}` -- match rows containing three consecutive digits
    - `0\.0\.0\.0` -- match literal IP address (dots escaped)
  - Invalid regex patterns (e.g., `[unclosed`) show a red border on the input and fall back to literal substring match, so typing is never broken. A pattern the browser accepts and the server does not know, such as a lookahead `(?!`, gives an error on a live list.
  - Live route reports support server-side text and regex search. The external-default preset supplies an exact filter and hides the search input.
- **Column configuration**: Click the gear icon to show/hide columns and drag-to-reorder.
- **Sorting**: Click any column header to sort ascending, click again for descending.
- **CSV export**: Download the current (filtered, sorted) view as CSV. A time that the screen shows as an age, such as *5m ago*, is a UTC time in the file.
- **Resizable panel**: Drag any edge or corner handle to resize. Minimize to the pill bar to temporarily dismiss without losing scroll position or column configuration.

Column visibility and order persist across sessions via user settings.

### Inventory Reports

#### Routers

**Reports > Inventory > Routers**

Lists all discovered routers (OSPF and IS-IS). When IS-IS areas are checked, an additional System ID column appears. CSV export filename: `routers.csv`.

| Column | Default Visible | Description |
|--------|:-:|-------------|
| Router ID | Yes | OSPF router ID or IS-IS system ID |
| System ID | Yes (IS-IS) | IS-IS system ID (XXXX.XXXX.XXXX); shown when IS-IS areas are included |
| Name | Yes | Display name (per system name mode) |
| Vendor | Yes | SNMP sysDescr-derived vendor |
| Model | Yes | Device model |
| Platform | Yes | Hardware platform |
| Version | Yes | Software version |
| Role | Yes | ABR, ASBR, and/or Collector badges |
| Areas | Yes | OSPF area or IS-IS level memberships |
| Device Type | Yes | Router, switch, firewall, etc. |
| TE Router ID | No | Address the router advertises for traffic engineering |
| First Seen | No | First discovery timestamp |
| Last Seen | No | Most recent update timestamp |

#### Links

**Reports > Inventory > Links**

Lists all IGP adjacencies (OSPF and IS-IS). When IS-IS areas are checked, additional System ID columns appear and link type shows "broadcast" instead of "transit". CSV export filename: `links.csv`.

| Column | Default Visible | Description |
|--------|:-:|-------------|
| Source | Yes | Source device display name |
| Target | Yes | Target device display name |
| Source IP | Yes | Source interface IP address |
| Target IP | Yes | Target interface IP address |
| Cost → | Yes | Forward IGP cost (OSPF cost or IS-IS metric) |
| Cost ← | Yes | Reverse IGP cost |
| State | Yes | Link state with color badge (green=up, red=down) |
| Source RID | No | Source router ID |
| Target RID | No | Target router ID |
| Source System ID | No (IS-IS) | Source IS-IS system ID; shown when IS-IS areas are included |
| Target System ID | No (IS-IS) | Target IS-IS system ID; shown when IS-IS areas are included |
| Source Interface | No | Source interface name |
| Target Interface | No | Target interface name |
| Speed | No | Link speed |
| Type | No | Link type (P2P, broadcast for IS-IS, transit for OSPF) |
| Protocol | No | Routing protocol of the adjacency |
| Area | No | OSPF area ID or IS-IS level |

#### Interfaces

**Reports > Inventory > Interfaces**

Lists all router interfaces. When IS-IS areas are checked, additional IS-IS timer columns appear. The search finds an interface by its name, address or description, or by the name of its router. The timer columns cannot be sorted. CSV exports every matching row, with the visible columns, as `interfaces.csv`.

| Column | Default Visible | Description |
|--------|:-:|-------------|
| Router | Yes | Router ID |
| Hostname | Yes | Device display name |
| Interface | Yes | Interface short name (e.g., `Gi0/0/1`) |
| IP Address | Yes | Interface IPv4 address; dual-stack interfaces stack the IPv6 address beneath it |
| DNS Name | No | Reverse DNS (PTR) for the interface IP |
| Mask | Yes | Subnet mask; dual-stack interfaces stack the IPv6 prefix length beneath it |
| Peer | Yes | Peer router ID |
| Area | Yes | The area or level of the row, or the AS of EIGRP. A port in IS-IS level 1 and level 2 has a row for each |
| Cost | Yes | OSPF cost or IS-IS metric of the interface; `-` when none is known, as with EIGRP |
| Type | Yes | Link type |
| Speed | Yes | Interface speed |
| Description | Yes | ifAlias description |
| Full Name | No | Full interface name (ifDescr) |
| MTU | No | Interface MTU |
| OSPF Hello | No | OSPF hello interval (seconds) |
| OSPF Dead Int. | No | OSPF dead interval (seconds) |
| OSPF Auth | No | OSPF authentication type |
| OSPF Net Type | No | OSPF network type |
| OSPF Read | No | When the router last answered for its OSPF settings |
| Port | Yes | Port status as the router last reported it over SNMP: Up, Shut down, Down or another state |
| Port Checked | No | When the router last answered for the port status |
| Port Changed | No | When a change of the port status was first read; empty when none was read |
| IS-IS Hello | No (IS-IS) | IS-IS hello interval; shown when IS-IS areas are included |
| IS-IS Hold | No (IS-IS) | IS-IS hold time; shown when IS-IS areas are included |
| IS-IS Metric | No (IS-IS) | IS-IS interface metric; shown when IS-IS areas are included |
| IS-IS Circuit | No (IS-IS) | IS-IS circuit type; shown when IS-IS areas are included |
| IS-IS Level | No (IS-IS) | IS-IS interface level; shown when IS-IS areas are included |
| First Seen | No | First discovery timestamp |
| Last Seen | No | Most recent update timestamp |

#### Software Versions

**Reports > Inventory > Software Versions**

A specialized report (not a standard table) that groups devices by software attribute for fleet-wide analysis.

- **Group-by selector**: Choose how to group: by Software Version, Vendor, Platform, or Vendor + Version combination.
- **Summary bar**: Shows the total device count, how many different versions are known and the number of groups. Devices whose version Osprey could not read are in the group **Not known**, which is no version and never the rarest.
- **Group rows**: Each row shows the group name, device count, and a percentage distribution bar. The group with the fewest devices is highlighted with a "rarest" badge.
- **Expandable rows**: Click any group to expand and see the individual devices in that group with their router ID, hostname, and additional details.
- **Search filter**: Filter groups by name.
- **CSV export**: Export the grouped data as `software-versions.csv`.

#### CDP/LLDP Neighbors

**Reports > Inventory > CDP/LLDP Neighbors**

Lists all LLDP and CDP neighbor adjacencies discovered via SNMP across every network your current selection touches — a selection spanning several networks shows all of them, each row labeled with its network. Endpoints without bridge or router capability are excluded.

- **Summary bar**: Total neighbor count, unique remote devices (counted per network — the same hostname in two networks is two devices), "spanning N networks" when the scope crosses network boundaries, LLDP count, CDP count, and the count of neighbors heard over both. The three add up to the total.
- **Columns**: Network, Local Device, Local Port, Remote Device, Remote Port, Mgmt IP, Protocol (LLDP/CDP/LLDP+CDP badge), Capabilities, Chassis ID, Platform, Software Version, First Seen, Last Seen.
- **Software Version**: Extracted from CDP (`cdpCacheVersion`) or LLDP (`lldpRemSysDesc`). Long version strings are truncated at "Technical Support:" for readability.
- **Protocol merging**: When both LLDP and CDP discover the same neighbor, the record shows "LLDP+CDP" and combines data from both protocols.
- **Column configuration**: Toggle column visibility, drag to reorder, resize. Settings are persisted in your user profile.
- **Search**: Free-text filter across all visible columns.
- **Sort**: Click any column header to sort ascending/descending.
- **CSV export**: Export every matching row, with the visible columns, as `l2-neighbors.csv`.
- **Exclude entries**: Each row ends in a crawl toggle. Switching it off hides the neighbor from the report and the L2 canvas overlay and excludes it from SNMP-driven L2 topology views — scoped to that row's own network. The flag persists across discovery cycles — new polls do not reset it. To see excluded entries, check the "Excluded (N)" checkbox in the toolbar and switch the toggle back on to restore them.

Enable **L2 Discovery** in each network's **Enrichment** panel to collect these observations.

### Routing Reports

#### LSDB Browser

**Reports > Routing > LSDB Browser**

A reconstructed view of the OSPF link-state database, in 6 tabs: Router (Type 1), Network (Type 2), Summary (Type 3), ASBR (Type 4), External (Type 5), NSSA (Type 7).

When the selection covers several areas, the **Area** column tells their LSAs apart. A border router has one Router-LSA in each of its areas, and OSPFv3 (marked **v3**) keeps its own database beside OSPFv2.

The browser reads the whole database, and the filter covers all of it. A very large one takes a few seconds to load.

![The LSDB Browser on its Router tab: one row per LSA with router ID, hostname, ABR and ASBR flags, link count, age, sequence number and checksum](images/ug-13-lsdb.webp)

The **External** and **NSSA** tabs also show advertisements that Osprey does not use for
routes, because the type of the area does not allow them. **Routing check** says why.
**Area (current)** is the area with its type of now, also in Time Travel. Totally stub and
totally NSSA are types that you set yourself. **Collector** is the recorder that last
reported the advertisement; others can have reported it too. **Unknown** means that Osprey
does not know the origin of the type or the recorder. An advertisement without a remark in
**Routing check** can still be unusable for another reason. When the browser says that the
list is cut off, select fewer areas.

The browser is **OSPF-only**. On an IS-IS-only selection the menu entry is disabled with the tooltip "OSPF only — IS-IS uses LSPs, not LSAs"; IS-IS state you would look for here lives elsewhere: overload/attached flags and per-level membership in the Node Detail Panel, adjacencies and timers in the link details. For automation, `GET /api/v1/isis-lsdb` returns raw IS-IS LSP *headers* (sequence number, remaining lifetime, overload/attached bits) — populated only where a GRE IS-IS recorder receives LSPs; it has no browser UI.

Common features:

- **Summary badges**: Each tab header shows a count badge with the number of LSAs of that type.
- **Expandable rows**: Click any LSA row to see its full decoded content.
- **Search filter**: Filter by advertising router, link ID, or content. When a tab shows only part of the LSAs, the filter covers that part: select fewer areas to search them all.
- **Auto-refresh toggle**: Enable to automatically refresh the LSDB view every 30 seconds when topology updates occur. A manual **Refresh** button is also available.

> **Note**: Age, Sequence Number and Checksum come from the header of the LSA, as a GRE recorder received it or an SNMP recorder last read it. The browser shows them as **Age / Seq# / Cksum** columns, with a count where only a part has one ("live LSA headers on X of Y shown"). A header that was not refreshed for an hour is left out: an LSA does not live longer without one. Where none exist, as with BGP-LS, the summary bar states "(LSAge, SeqNo, Checksum not available)" instead of rendering zeroes that would look like freshly flooded LSAs.

The browser follows the [Time Travel](Tools#time-travel) clock: at a historical time, topology and route LSAs reconstruct as of that moment, and the view refetches when you move the clock. Header metadata is not historized — a banner states that age/seq/checksum keep live values.

#### Neighbor Table

**Reports > Routing > Neighbor Table**

Shows OSPF adjacencies per device. Also open it from a device's **Show neighbors** context-menu action. For an IS-IS-only selection, use the **Neighbors** tab in the device details.

- **Device selector dropdown**: Choose a specific device to view its neighbors, or view all devices.
- **Summary bar**: Shows total neighbor count with up/down breakdown (e.g., "12 neighbors: 11 up, 1 down").
- **9 displayed columns**: Neighbor ID (with ABR/ASBR flag badges), Hostname, State (green/red dot with FULL/DOWN label), Address (local and remote IPs), Interface name, Cost (single value for symmetric, with forward/reverse arrows for asymmetric costs), Type (P2P, broadcast), Area, Last Seen.
- **CSV export**: Exports 14 columns (including additional fields) as `neighbors.csv`.

#### IGP Prefixes

**Reports > Routing > IGP Prefixes**

Lists stub networks from the IGP LSDB (OSPF connected subnets and IS-IS IP reachability prefixes). This report is IGP-only — for BGP prefixes/routes, use the **BGP Routes** report. The search finds a prefix by its address or by the name of its router. CSV exports every matching row as `prefixes.csv`.

Columns: Network, Cost, Router, Area, First Seen, Last Seen.

The header shows both the row count and the number of **unique prefixes** when they differ. A prefix can appear in several areas' databases. For example, an IS-IS Level 2 database can also carry prefixes learned from Level 1. Use the **Area** column to identify each observation's source.

#### Inter-Area Routes

**Reports > Routing > Inter-Area Routes**

Shows Type 3 LSA summary routes learned via ABRs. CSV exports every matching row as `inter-area-routes.csv`.

There is one row per network: Network, Routers, Min Metric, Max Metric, Areas, First Seen, Last Seen. Click a network for the advertisement of each router: Network, Advertising Router, Router, Metric, Area, First Seen, Last Seen. At a time in the past only the second list exists.

#### External Routes

**Reports > Routing > External Routes**

Shows the external routes of OSPF, grouped by process, prefix, metric type and LSA type.
Type 5 LSAs have E1 or E2, Type 7 LSAs N1 or N2. **Advertisers** is the number of routers
that advertise the group. **Process** names the network, AS, routing domain, protocol,
process and address family. An NSSA route and its translation can name different routers for
the same origin, so the number of advertisers is not the number of origins.

Click a prefix for all its types and processes in the selection, with one row per router and
area. **Record Since** is when Osprey first stored the row; it starts again when the route was
gone for a while. The list shows the earliest **Record Since** and the newest **Last Seen** of
each group, so not every row of it has to be current. The times are UTC and say nothing about
when a router was configured.

A line above the list says how many advertisements are left out because the type of their area
does not allow them, such as a Type 5 LSA in a stub area. It counts the whole selection, also
when you search. To see them, open **Reports > Routing > LSDB Browser > External** with the
same areas and time. In Time Travel the area type of now is used. The Dependency Impact report
says the same for isolated devices.

**Default routes.** Choose **View > External OSPF defaults** to see only `0.0.0.0/0` and `::/0`.
The default route that a border router gives a stub area, and the default of IS-IS, are not in
it. The list can be incomplete or out of date: Osprey does not store an advertisement of a
router it does not know, a change over SNMP can take up to an hour to appear, and an area whose
recorder was stopped keeps its last routes. This view has no history; Time Travel returns to
all external routes.

While a page loads, the rows of the last request stay, marked **Updating**. CSV exports every
matching row with the visible columns, as `external-routes.csv` or, for the defaults,
`external-ospf-defaults.csv`.

#### BGP Peers

**Reports > Routing > BGP Peers**

Lists BGP peers discovered from either BMP or SNMP BGP4-MIB walks. BMP targets can be configured from the BGP instance in the sidebar or through the API; see [Setting Up BGP Monitoring](Setting-Up-Topology-Discovery#setting-up-bgp-monitoring-bmp). SNMP-discovered peers provide session state and the fields exposed by the MIB, read about every five minutes while counter polling is on, but not their routes; for those you need BMP. While the BMP feed of a router is gone, its sessions show **UNKNOWN**: Osprey does not hear that router, and the sessions may well be up. A session that is **DOWN** says who closed it, as the router reported it over BMP: this router or the peer, with the reason when a NOTIFICATION gave one. It does not say why: a router also closes a session when it no longer hears the peer.

| Column | Description |
|--------|-------------|
| Peer IP | Remote BGP peer IP address |
| AS | Remote peer ASN |
| Type | Internal (iBGP) or external (eBGP) |
| AF | Address family (IPv4 / IPv6) |
| State | Peer state with colored dot (green = established, red = down) |
| Prefixes | Number of prefixes received from this peer |
| Rejected 24h | The router's own inbound-policy reject counter with a 24-hour trend sparkline. Comes from BMP Statistics Reports; a "—" means the router does not send them (on Cisco IOS, configure `stats-reporting-period` under the BMP server) — it never means "nothing rejected" |
| Path lifetime | How long a path from this peer stays the same: the median over the last 24 hours. Hover for the 90th percentile and the counts. Needs History Recording set to Full. |
| Main change | The most common kind of change to the paths of this peer in 24 hours, with its share. Hover for all kinds and the busiest prefixes. Needs History Recording set to Full. |
| Router ID | Peer's BGP router ID |
| Last Seen | Most recent update from this peer |

**Main change** is one of these:

- **Selection flips**: Attributes stayed the same but the selected path changed. With inferred selection, this describes Osprey's recomputation; with Loc-RIB, it reflects the router's choice.
- **Next-hop only**: The next hop changed while the AS path stayed the same.
- **Path hunting**: The AS path changed while the origin stayed the same.
- **Route flaps**: The route was withdrawn and came back unchanged within five minutes.
- **MED or communities**: Only those changed. Such a change can still affect the routing.
- **Announcements / withdrawals**: Candidate paths appeared or disappeared.

Changes that follow each other faster than Osprey records them count as one. When Osprey reads the whole table of a peer again, that does not count as new routes. **Busiest prefixes** are the prefixes with the most changes.

A dash in one of these columns has a reason, which you see when you hover over it. For a peer known through SNMP only, for example, there are no such figures. A dash is never a measured zero.

- **Search**: Free-text filter across all columns.
- **Pagination**: Server-side, with configurable page size.
- **Search and sort**: Apply to every session, not only to the page shown.
- **CSV export**: Download every session that matches the search as `bgp-peers.csv`.
- **What-if**: the ⋯ menu on a peer row estimates the effect of a peer failure — how many best paths are lost and on how many routers, how many of them would leave a prefix unreachable, and how many peers survive. The count covers every router of the AS that loses its best path, not only the router of the session: a router that held the path as an iBGP copy loses it too, and an iBGP session fails at both of its routers (the What-if names the router at the other end). When more than one router is affected it lists what each loses, and it names the sessions that still hold a path for prefixes shown as unreachable. Below the counts it says what they rest on, in the same sentences as the BGP card of a simulation ([Simulation Impact Tab](Tools#simulation-impact-tab)): prefixes that move to a path of another router, prefixes shown as unreachable that have a path elsewhere, sessions without routing-table visibility, and prefixes the router originates itself. For a session known through SNMP only it gives the reason instead of counts. As of a selected time, a session that was recorded without its session ID stays listed, but its What-if is unavailable — a peer failure names a session by that ID — and its tooltip says so. Closing the What-if or the report, opening another peer's What-if, or changing the scope or time cancels the computation. Deeper multi-mutation scenarios live in the Simulation panel.

#### BGP Routes

**Reports > Routing > BGP Routes**

Searches BGP best paths received through BMP. The **Source** column distinguishes the router's Loc-RIB from Osprey's inferred selection. Supports three prefix match modes for flexible route analysis.

**Inferred** means that Osprey computed the best path from the routes the router received. The
router can have chosen another one, because Osprey does not see the routes the router originates
itself, also not in post-policy mode. A neighbor as next hop, or `only_path`, does therefore not
prove that the router uses that path. This also affects paths and AS Flow. When it matters,
look at the BGP table of the router, or use a Loc-RIB feed.

**Local routes not observed** marks the routes, paths and AS Flow figures for which this holds.
It does not say that there is such a route. **Selection source unavailable** means that Osprey
does not know from which feed the choice came. In Time Travel these marks are those of that
time.


- **Match modes** (selector next to the search field):
  - **Exact**: Returns only the prefix that exactly matches your search (e.g., `10.0.0.0/24` returns only `10.0.0.0/24`).
  - **Longest match**: Returns the most specific (longest prefix length) matching entry, like a router's forwarding table lookup.
  - **Covered**: Returns all prefixes that fall within the searched prefix (e.g., `10.0.0.0/8` returns `10.0.0.0/24`, `10.1.0.0/16`, etc.).

| Column | Description |
|--------|-------------|
| Prefix | BGP route prefix (CIDR notation) |
| On router | The selecting router — every BMP-monitored router computes its own best path, so the same prefix appears once per router. Essential with redundant route reflectors, which can legitimately pick different winners |
| Next Hop | BGP next-hop IP address |
| AS Path | Full AS path string |
| Origin AS | Originating ASN |
| LOCAL_PREF | The local preference the selection used. A route that carries none, as over eBGP, counts as 100 |
| MED | Multi-Exit Discriminator; 0 also when the route carries none |
| Source | How the best path was determined: `loc_rib` (from router's own LocRIB via BMP) or `inferred` (engine-computed best-path selection) |
| ECMP | Equal-cost multipath count -- the number of next-hops that tied across all 6 best-path comparison steps |
| Updated | Timestamp of last best-path change |

- **Pagination**: Server-side, 100 routes a page. The server reads no deeper than 100,000 routes, to prevent slow queries on large RIBs, so the report pages as far as route 100,100; when more routes match, its last page says so. Narrow the prefix, community or address-family filter to see them.
- **CSV export**: Download every route that matches the filters as `bgp-routes.csv`, at most 100,000. A column header sorts the routes of the page shown.

> **ECMP**: A count above 1 means multiple next hops tie under Osprey's BGP comparison rules. It does not confirm that the router installed every tied path or that traffic is evenly balanced. Check the source and the router's multipath policy.

##### Per-Peer Received Paths

Expand **Show N paths** on a route to compare the paths that the router received for it. Each row identifies the peer, next hop, AS path, origin, LOCAL_PREF, MED, IGP metric, and communities. **BEST** marks the selected path.

If a **ROA set** has been imported, paths with a known origin also show:

| Badge | Meaning |
|---|---|
| **valid** | A covering authorization permits this origin and prefix length. |
| **invalid** | Covering authorizations exist, but none permits this origin and length. |
| **roa?** | No covering authorization was found. |

No badge is shown when no ROA set is loaded.

The expansion follows the time-travel clock. At a time in the past it shows the paths of that time. That needs a BMP target with History Recording set to **Full**; without it the count is 0 and the row cannot be expanded.

#### BGP Change Replay

Hover a route row and click the **↺ replay** button to open the change replay for that prefix — a focused view of how that one route changed over time. It requires BGP history recording (a BMP target with a history mode other than *off* — see the target's settings), and it works on the same timeline as [Time Travel](Tools#time-travel): there is no second clock. The window opens as a fixed span (±12 hours) around the moment you were looking at.

- **Event strip**: a density band across the window — announcements and attribute changes above the line, withdrawals below, with small ticks for peer session changes. A vertical line marks the current time; click anywhere on the strip to jump the whole app's clock to that instant.
- **Event table**: every change in time order, showing the old → new next-hop and AS-path side by side. The row for the current time is highlighted. Click a row (or use the **◀ / ▶** buttons) to step to that change. Entries that Osprey made itself when it read the table again after an interruption are labeled and can be hidden. When there are too many changes to show, choose a shorter period.
- **Monitored**: the line under the strip says for how much of the period the sessions were seen, and names the gaps. A period without changes and with a gap is not a quiet one.
- **On the map**: while the replay is open, the followed prefix's exit is drawn on the topology canvas as an animated dashed line from the router holding the route to its next-hop router, with everything else dimmed. Routers whose BGP session flaps at the cursor time pulse briefly.
- **Compare**: click **Compare** to pin the current time as *T1*, then scrub the timeline — the view lists exactly what changed between T1 and where you scrub to (paths added, removed, or with new attributes). Useful for confirming "what did this maintenance window actually change".
- **Candidate paths** (needs History Recording set to **Full**): every path of each peer at the chosen time, with the best one marked. This shows *why* the best path changed, for example because the peer of the old one withdrew it, or because a path with a higher local preference arrived. The **ROA badge** of a path follows the ROA set that was loaded when that path appeared; a later import does not change it.

##### Importing a ROA Set

 An administrator or engineer can import route-origin authorizations through the API. Use JSON with a `roas` array. Each entry has `asn`, `prefix`, and optional `maxLength` fields, for example `{"roas":[{"asn":64500,"prefix":"192.0.2.0/24","maxLength":24}]}`. Each `source` label identifies a separate snapshot; importing that source again replaces its previous contents.

```bash
curl --fail-with-body --cacert /path/to/osprey-ca.crt \
  -X POST -H "X-API-Key: <key>" \
  -H "Content-Type: application/json" \
  --data-binary @roa.json \
  "https://osprey.example.com/api/v1/bgp/roa/import?as_id=<uuid>&source=registry"
```

Use a trusted CA certificate for your installation; omit `--cacert` if your system already trusts it. The ROA summary is available at `GET /api/v1/bgp/roa/summary`.

No invalid candidates does not prove that all routes are valid. An upstream or route server may filter invalid routes before they reach the monitored session. Read the per-session coverage information alongside the badges.

#### BGP AS Flow

**Reports > Routing > BGP AS Flow**

AS Flow shows which autonomous systems appear in your observed BGP paths and how their shares change over time. It measures routing entries, not traffic volume. A large bubble means a large share of the selected paths passes through that AS.

**Start here:**

1. Select an AS with a BMP target that records history.
2. Choose **Best paths** or **All candidates** under **Paths**.
3. Choose **Columns** or **Radial** for the layout.
4. Click an AS for details, or move the timeline to inspect an earlier state.

##### AS Flow layouts and navigation

**Columns** arranges ASes from left to right by hop distance. **Radial** places your AS in the center, with one ring per hop; the outer ring groups distances of five or more hops.

Distance is the number of AS hops in the paths that your routers received. The graph draws each AS once, under the AS through which most of its routes come; dashed lines are its other connections. Two ASes that are next to each other in a path do not always have a BGP session with each other: a transparent route server can stand between them.

- **Zoom and pan**: Use the mouse wheel or **+/−** to zoom; drag to pan. Press **0**, click **Fit**, or double-click the background to fit the graph.
- **More detail**: Zooming in reveals labels and counts. In Radial, it also reveals folded origins when there is room.
- **Find**: Click **⌕ Find** and enter AS numbers to keep them visible regardless of ranking.
- **AS numbers**: Clear this checkbox to reduce label clutter. Your AS, the selected AS, and **other** keep their labels; hover another bubble for its identity.
- **Maximize**: Expand the panel to use the available canvas space.

Changing AS, layout, ranking, path source, fold threshold, or center resets the camera. Moving the timeline keeps the camera in place.

##### AS Flow path selection and ranking

| Control | Use it to |
|---|---|
| **Paths: Best paths** | Inspect the selected routes. Check whether selection comes from Loc-RIB or is inferred by Osprey. |
| **Paths: All candidates** | Inspect every offered path, including alternatives. Historical candidates require **full** history. |
| **Rank by: Origins** | Name the origins with the most routing entries. |
| **Rank by: Transit spine** | Highlight the ASes through which much of this feed is reached. Another observation point can produce a different spine. |
| **Rank by: Address space** | Rank indirectly reached origins by unique IPv4 address space. Overlapping prefixes count once. This measures address coverage, not whether a network is a suitable peering partner. |
| **Group beyond / Name top N** | Choose how many origins remain individually named; the default is 12. Other origins are grouped under **⬡ other**. Transit ASes remain visible. |

The header states the counting unit. Candidate entries count a prefix separately for each router and peer path, so their totals can exceed best-path totals. **this feed holds best paths only** means that there are no alternatives to show.

At the present time, **Best paths** leaves out an inferred exit when the prefix is directly connected to the router that chose it: that router then does not use the BGP route. Osprey knows this from the OSPF stub networks and EIGRP connected routes of that router itself. The header says **N inferred exits omitted: connected locally**, and its help names each router, prefix and exit AS. The BGP route is still shown under **All candidates**. In the past these exits stay, because Osprey does not record connected routes over time; the header then says **connected check: live only**. **Diff** compares the BGP routes of both times, so an exit that was left out never appears as a change.

In Radial, each branch can have its own amber **other** arc. Click it to inspect the anchor AS, then choose **⌖ AS flow from here** to explore that branch. Use **Back** to return. The graph then still shows the paths your routers received, not those of that AS.

Named origins are chosen at the start of the time window, so playback does not continually rename the graph. An origin can be in more than one group, so do not add up the figures of the groups.

##### AS Flow timeline and comparison

The timeline covers a window around the selected time. Announcements and changes appear above its baseline, withdrawals below, and session flaps as diamonds.

- **Play** animates changes and slows through busy periods. Step buttons move to the previous or next change.
- **+N/−N badges** identify affected ASes. Hover a badge for its counting unit; a summary below the graph describes the change.
- **Diff** pins the current time as T1. Move the cursor to compare T1 with T2. The comparison lists rerouted, announced, and withdrawn prefixes. Sample prefixes open [BGP Change Replay](#bgp-change-replay).
- In comparison mode, green flows gained share and red flows lost share.

In **Best paths** mode, a dashed strip along a line shows when that connection was in use during the period. A gap means that it was not in any recorded path then. Hover over it for the numbers. The other paths and the groups have no such strip.

Read the line under the timeline before you trust a quiet period. It says for how much of the time the sessions were monitored, when they were not, when the whole table was read again, and when recording was paused because there were too many changes.

##### AS Flow details

Click a bubble to open its **AS details**:

| Detail | Meaning |
|---|---|
| Share trend and churn | How this AS's share changed; routes gained, lost, or rerouted. |
| Dependence on this AS | The prefixes that have no other path than via this AS, and those for which it is a backup. Needs full history. |
| Path lifetime | How long a path to this AS stays the same: the median and the 90th percentile. While many paths are still present, the real value is higher. Needs full history. |
| Prefixes and exit routers | Open a prefix's replay or locate its exit on the topology canvas. |
| Session health | Available observations of your sessions to the AS. |
| Transit details | Observed upstreams, the AS's own origins, deaggregation, and transit reach. Unique IPv4 reach counts overlapping address space once. |

Click a flow line to see its two ASes, entry count, and each side's share. At the live time, the card also explains **why paths win here**: the step of the BGP selection that decided, and how large the difference was. **Only path offered** means there was no alternative. **Undetermined** means that Osprey computes another best path than the one recorded. For a time in the past this explanation is not available.

The **shape row** summarizes origins, named share, transit-spine coverage, paths outside the main tree, and paths at five or more hops. Use these figures to understand how much detail the visible graph groups together.

AS Flow requires a BMP target with history recording enabled. **All candidates** in the past, the dependence on an AS, and the path lifetime need History Recording set to **Full**.

#### BGP Security

**Reports > Routing > BGP Security**

This report checks the routes that peers offer on your monitored BGP sessions. Select an AS with an enabled BMP target. The panel shows live findings; the API can also check a time in the past when full history was recorded.

- **Multiple origins offered**: a prefix open with two or more distinct origin ASes across your sessions, each origin with the sessions that offered it. A prefix that your own AS announces to its other routers counts as an origin too. Anycast and a mistake look the same from here, so the report shows who offers what and does not judge.
- **More-specifics under another origin's cover**: a prefix that lies inside a larger prefix of *another* origin. Both traffic engineering and a hijack look like this. A default route is not counted as a covering prefix, and neither is one of your own prefixes inside the space of a provider.
- **Paths already containing your AS**: A peer offered an AS path containing your own ASN. Investigate the peer and the router's loop-prevention policy. The report does not show which policy the router applied. [RFC 4271, section 9.1.2](https://www.rfc-editor.org/rfc/rfc4271.html#section-9.1.2), describes the normal loop check and leaves configurations accepting their own ASN outside its scope.

Each finding identifies a path offered on a named session at a particular time. That does not mean that the router accepted it, or that someone means harm.

A router does not send the prefixes it originates itself. With one reporting router the report therefore knows none of your own prefixes and says so; the feed of a second router of the AS, which hears them over iBGP, solves that.

If Osprey has no received routes for the selection, the report says so. Nothing was checked then, so an empty list does not mean that all is well. When Osprey does not hear one of the routers over BMP, the report names it and says since when: its routes are then the last ones known. Lists also indicate when a display limit has truncated them.

#### BGP-LS Panel

**Reports > Routing > BGP-LS...**

Inspect the nodes, links, and prefixes received from BGP-LS exporters. Use the **Links**, **Nodes**, and **Prefixes** tabs to browse objects. The **Sources** tab lists BMP sources and direct peers; engineers and administrators can add, edit, pause, or delete direct peers there.

| Label | Meaning |
|---|---|
| Reporter | The routers that reported the object. An object that several routers report is one row. Routers pass on the same database, so equal reports do not confirm each other. |
| **withheld** | The object came without its BGP-LS attribute, so details such as the metric are not known. |
| **attr discarded** | The router sent an invalid attribute, which was discarded. Check its BGP-LS implementation. |
| **pseudonode** | Represents a broadcast segment, rather than a router. |
| **stale** | The session that reported it is down. The object itself was not withdrawn. |
| **refusal** | Osprey cannot safely use this source's topology. The panel names the reason, such as too many objects or lost updates. |

An empty panel distinguishes **no source configured** from **nothing received**. If a source is configured, check the router's link-state export and address family. For BMP sources, also check that BMP mirrors the BGP-LS session. See [BGP-LS setup](Setting-Up-Topology-Discovery#bgp-ls-topology-export-two-ways-in).

##### Inspect advertised SR policies

The **BGP-LS → SRv6 SIDs** tab lists the node SIDs that routers advertise, with topology,
algorithm and behavior, and whether they came over BMP or from a direct peer. **Stale** means
that the session is down. For an IS-IS area that comes from BGP-LS, the same data is in the
**SRv6** tab of the device. A SID can be listed without its locator, when the router did not
export that.

**BGP-LS → SR policies** shows the candidate paths of SR policies. The router must export
these into BGP-LS; the ordinary topology export often leaves them out. Osprey reads them from
a BMP target with BGP-LS enabled or from a direct BGP-LS peer.

Each card shows the headend, endpoint, color, preference and the SID lists in order. The
router that reports a policy is not always its headend. When two routers report different
things, both are shown. **Refresh** reads the changes; **Include stale** also shows policies
of which the session is down, which does not mean that they were withdrawn.

Osprey shows what routers advertise. It does not check that a policy is installed, carries
traffic or protects a path. A remark on the card marks the older encoding of Junos.

Choose **View in topology** to see the routers of a policy on the map. Osprey marks the headend
and numbers the routers in the order of the segment list. Click a name for the details of a
router. When there are several segment lists, choose one; **Show associated nodes** switches the
marks on and off. A SID that no router, or more than one, advertises is not placed. The panel
refreshes every 15 seconds. The marks disappear when you close or minimize it or go to
Time Travel. They show the routers in the policy, not the path that traffic takes.

#### MPLS-TE Tunnels

**Reports > Routing > MPLS-TE Tunnels**

Use this panel to inspect discovered traffic-engineering tunnels and locate their endpoints. It requires [MPLS discovery](Setting-Up-Topology-Discovery#mpls-discovery-te-tunnels-l3vpns--l2vpn-pseudowires) through SNMP. The menu entry appears when tunnels have been discovered.

1. Select the relevant network and areas in the sidebar.
2. Open the report and check each tunnel's head, transit, or tail role, administrative state, operational state, and signalling protocol.
3. Select a tunnel to draw its head-to-tail arc on the canvas. An active arc is animated; a down tunnel uses a broken red line.

The arc identifies the tunnel endpoints. It does not establish the complete hop-by-hop route through the core. If an endpoint is outside the visible topology, check the selected areas and the endpoint's discovery coverage. The overlay is available in live mode only.

#### L3VPNs

**Reports > Routing > L3VPNs**

Use this panel to find which provider-edge (PE) routers participate in a discovered Layer 3 VPN. It requires [MPLS discovery](Setting-Up-Topology-Discovery#mpls-discovery-te-tunnels-l3vpns--l2vpn-pseudowires) and router support for the VRF MIB tables.

Select a VPN to inspect its sites and highlight them on the canvas. Osprey groups VRFs by their route-target relationships. A full-mesh VPN draws membership connections between sites; a hub-and-spoke VPN draws them from the hub. Each site shows its router, route distinguisher and role.

A VRF without a route target exchanges no routes with other routers. It is listed below the VPNs as **local VRF** with the router it is on, and is not counted as an L3VPN. Several routers can have a local VRF of the same name, such as one for management.

These connections describe VPN membership, not the forwarding path through the core. A site marked **off-view** is outside the displayed topology; that label alone does not mean it is down. Per-VRF route counts are shown only when the router supplies its VRF performance table. A missing route total does not mean the VRF has no routes.

If no VPNs appear, check MPLS discovery, SNMP access to the PEs, and the MIBs those routers expose. The canvas overlay is live-only.

#### VPWS Wires

**Reports > Routing > VPWS Wires**

Use this panel to inspect point-to-point pseudowires. It requires [MPLS discovery](Setting-Up-Topology-Discovery#mpls-discovery-te-tunnels-l3vpns--l2vpn-pseudowires) and pseudowire information from the endpoint routers.

Each row names the routers at both ends. Select a wire to inspect its endpoint PEs, VC ID, attachment circuits, per-end status, and signalling label: **LDP**, **static**, or **EVPN**. When both endpoints can be placed, the canvas draws an arc between them.

A **half-wire** means Osprey has not identified the far-end PE. The known peer address remains visible, but there is no complete endpoint arc. Check discovery of that peer before treating the missing half as a failed service. A known endpoint outside the selected areas may also be marked **off-view**.

The arc describes the wire's endpoints and reported status; it does not trace its path through the provider network. The overlay is hidden in Time Travel.

#### VPLS Instances

**Reports > Routing > VPLS Instances**

Use this panel to inspect the members of a multipoint Layer 2 VPN. It requires [MPLS discovery](Setting-Up-Topology-Discovery#mpls-discovery-te-tunnels-l3vpns--l2vpn-pseudowires) and pseudowire information from the participating PEs.

Select an instance to see its member PEs, per-site pseudowire counts, and membership connections on the canvas. Read the mesh badge alongside the members:

| Badge | Meaning |
|---|---|
| **Full** | The observed pseudowires establish a complete mesh among the discovered members |
| **Partial** | The observed mesh is incomplete |
| **Membership unknown** | There is not enough information to establish mesh completeness |

Partial or unknown membership needs investigation of both service state and monitoring coverage. Check SNMP access to every expected PE and whether sites are outside the current view. Osprey does not infer a hub-and-spoke design from an incomplete mesh. Membership lines are live-only and do not trace packet forwarding.

#### EVPN Instances

**Reports > Routing > EVPN**

The EVPN browser groups observed routes into EVPN instances (EVIs) by their route-target relationships. Reports from redundant route reflectors are combined, and each PE is counted once per instance. Each row shows:

- **Service kind** -- E-LAN (multipoint, discovered from IMET routes) or EVPN-VPWS (point-to-point, from per-EVI Ethernet A-D routes)
- **Encapsulation** -- VXLAN or MPLS, from the route's tunnel-encapsulation attribute
- **Members and MACs** -- how many PEs participate, and the total MAC count across them

Click an EVI to see its member PEs, VTEP or PE addresses, VNIs or labels, and per-PE MAC/IP counts. The panel also shows multihomed Ethernet Segments and recent MAC-move or PE-loss events. It provides aggregate counts rather than a per-MAC table. **On-map** and **off-view** indicate whether a PE is in the current canvas scope.

Selecting an EVI highlights its visible PEs and draws membership connections. These connections show control-plane VPN membership from BGP routes; they do not trace packet forwarding through the fabric.

Two symptom events feed the incident system from this data:

- **`evpn_mac_move`** -- a host moved between PEs, detected via the RFC 7432 MAC-Mobility sequence. A MAC that several PEs advertise on the *same* Ethernet Segment (all-active multihoming) is not a move. Many moves of one MAC in a short time give one event, and each target has a maximum per hour.
- **`evpn_pe_lost`** -- a PE dropped out of an EVI, fired only when *no live BMP feed* still sees the membership. The loss of a BMP session does not count.

These events can be attached to a related device or link incident. They do not open an incident on their own, and correlation is not proof of the underlying cause.

If a BMP target disconnects, its EVPN observations are flagged **stale** and the panel says so until it is back.

#### EIGRP Topology

**Reports > Routing > EIGRP Topology** -- appears only on networks with a discovered EIGRP instance.

The EIGRP topology view combines neighbor observations from individual routers. Each resolved physical adjacency appears once. **Bidirectional** means both ends reported each other; **half** means only one side is known.

For one router's neighbors, right-click it and choose **EIGRP topology from here**. This replaces **SPF tree from here** for EIGRP, which uses DUAL rather than an SPF tree. The action is available in both scoped and global topology views.

### Diagnostic Reports

#### Topology Health

**Reports > Diagnostics > Topology Health**

Checks the topology on the map for issues: the areas that are loaded, and no others. With no area loaded it checks nothing, and says so. Results are grouped into 6 categories, each collapsible:

- **Down Links** (error severity): Links in a non-operational state.
- **Asymmetric Costs** (warning severity): Links where forward and reverse IGP costs differ. When several protocols run over a link, each is compared on its own.
- **Isolated Devices** (error severity): Routers with no active link on the map (excludes recorder nodes).
- **Single-Homed Routers** (info severity): Devices with only one active link on the map (potential SPOFs).
- **Border Routers in One Area** (info severity): Area border routers, and IS-IS routers of both levels, of which the map shows one area. The others are not loaded, or Osprey did not discover them. Load them to check these routers in full.
- **ABR Anomalies** (warning severity): Routers in several areas of one OSPF process that do not present themselves as border router.

A summary bar at the top shows error/warning/info counts. Each finding is clickable -- selecting it highlights the affected device or link on the canvas. Device names respect the system-wide **Device Name Format** setting (Admin > System Settings > Display) -- showing hostnames, DNS names, router IDs, or hostname+IP depending on your configuration. CSV export filename: `topology-diagnostics.csv`.

#### IP Conflicts

**Reports > Diagnostics > IP Conflicts**

Detects three categories of IP address conflicts, displayed in tabs. Only addresses in the same routing table are compared: another network or VRF in the selection can use the same ones.

- **Duplicate IPs**: Multiple interfaces on different devices with the same IP address.
- **Duplicate Prefixes**: The same stub network advertised by 3+ devices (normal for 2 on point-to-point links).
- **External Conflicts**: External routes for the same prefix with different metrics or types from different ASBRs.

Osprey knows a router by its router ID within its network, so two routers of one network with the same ID appear as one router whose data is mixed. That cannot be detected here: its links keep changing, so look for it in the Routing Stability report. Networks do not mix: the same ID in two networks is two routers. The tab **Dup Router IDs** lists the routers that another network has too, with the same ID and the same hostname. That is probably one router at the border of both.

Each tab shows severity badges (critical, warning). Click any finding to highlight it on the canvas. Device names respect the system-wide display name mode setting. CSV export filename: `ip-conflicts.csv`.

#### Dependency Impact

**Reports > Diagnostics > Dependency Impact**

Use this report to estimate how a peer, device, link group, or pair of devices affects reachability.

| Tab | What it shows |
|---|---|
| **Peer AS** | Prefixes and unique IPv4 address space reached through each peer AS, plus the share with no offered alternative. Overlapping address space counts once. Requires BMP data. |
| **Critical Pairs** | Link pairs whose simultaneous failure would partition the topology. Expand a pair to inspect the affected devices and links. On a large topology the tab lists the 1000 pairs of most impact, the largest isolated side first, and says how many were found; the count on the tab is the number found. |
| **SRLG / Devices** | The estimated effect of failing a shared risk link group or individual device. Filter by groups, devices, or both. |

Expand a row for its affected prefixes, alternatives, or disconnected segments.

**Which AS.** The Peer AS tab is about one autonomous system. When the selection holds more, the bar above the tabs names the one shown and lets you choose another.

**Peer AS history.** Choose a **Period** from 6 hours to 7 days; the default is 24 hours. These columns supplement the live reachability figures:

| Column | Meaning |
|---|---|
| **Flaps** | How often the router reported the session lost. |
| **Uptime** | The part of the time that Osprey saw the session in which it was up. |
| **Churn share** | The part of all path changes that came from this AS. Needs full history. |
| **Path lifetime** | How long a path via this AS stays the same: the median. **≥** means that the real median is higher, because many paths are still present. |

Hover a **dash** for the reason a value is unavailable. It is not a measured zero.

The **Sessions** block includes recorded sessions that are currently down. It shows their flaps, uptime, churn, and last table-dump duration and route count. A flap is a session its router reported as lost, and the uptime is taken over the time Osprey saw the session: when the BMP connection of the router is gone, neither is counted. The last line says when Osprey did not monitor the sessions or paused recording. Low figures in such a period say nothing.

#### Single Points of Failure

**Reports > Diagnostics > Single Points of Failure**

Identifies network reliability risks using graph theory, displayed in 2 tabs:

- **Articulation Points**: Devices whose failure would partition the network. Shows into how many parts what the device connects falls, and how many devices are then cut off from the largest part. Three or more parts is critical.
- **Bridge Links**: Links whose failure would partition the network. Two active links between the same pair of devices back each other up, so neither is listed. A link that runs in two IS-IS levels is one link, and is listed when nothing backs it up.

![The Single Points of Failure report: how many devices and links were analyzed, then the articulation points with the number of components each would leave behind](images/ug-15-spof.webp)

Severity levels: critical (red) for high-impact SPOFs affecting 3+ segments, warning (yellow) for lower impact (2 segments). Results are sorted by impact descending. Click any finding to highlight it on the canvas. Device names respect the system-wide display name mode setting. CSV export filename: `spof-report.csv`.

#### Routing Stability

**Reports > Diagnostics > Routing Stability**

Analyzes topology event patterns to identify flapping links, unstable devices, and area-level instability. Displayed in 3 tabs:

- **Flapping Links**: Links with at least 4 state changes. Severity by their number: warning (4-7), high (8-15), critical (16 or more). A cable that carries both OSPFv2 and OSPFv3 is shown once; parallel cables between two routers are shown separately, with the port names.
- **Unstable Routers**: Routers with at least 6 events. Severity: warning (6-11), high (12-23), critical (24 or more). **Changes** counts how often the router itself disappeared or came back, **Link Flaps** the state changes of its links; **Events** also holds the other events, such as attached prefixes that came or went.
- **Area Scores**: A score from 0 to 100 per area, where 100 is quiet. Each event per day costs one point and each state change of a link five more. The worst area comes first. The score does not take the size of an area into account, so compare an area with itself over time rather than with a much smaller one.

The adjacencies of Osprey's own recorders are left out: they go down with every restart of Osprey.

**Period selector**: 1 hour, 6 hours, 24 hours, 7 days, or 30 days. The CSV export holds the tab that is open.

#### Route Deviations

**Reports > Diagnostics > Route Deviations**

Shows which routers have other routes installed than Osprey computes. A static route, a filter or another administrative distance makes a router do something else than its routing protocols say, and a path or simulation through it can then be wrong. When several networks are open, each has its own entry.

Osprey reads the routing table of each router over SNMP once a day, and compares it with the routes it computes. It reads a table again when the configuration of the router changed, and those of the routers around a change of the topology ten minutes after the last one: a static route kept in reserve comes into use only when the routing protocols have lost the network. There is one row per router and address family:

| Status | Meaning |
|---|---|
| **deviates** | Two readings found the same difference |
| **unconfirmed** | One reading found a difference; a second one decides, usually after 20 minutes and at most after about an hour |
| **not compared** | Osprey does not know whether this router follows. The reason is beside it |
| **follows** | No compared route is another one than Osprey computes |

Click a count at the top to see that status only, **show routes** for the routes of one router with what is computed and what is installed, and the router name to highlight it on the canvas. A route **to Null0 (discards)** throws the traffic away. Osprey does not know the cause: the configuration of the router tells.

**Show static routes** lists the static routes to networks that no routing protocol knows. They contradict nothing, so the router still follows; a route kept in reserve is among them while it is in use.

A path that crosses a router with another route to the destination says so in the path panel. A path that ends for want of a route names the static route the last router has.

#### Traffic

**Reports > Diagnostics > Traffic**

The traffic of every port of the open networks and areas over the last 24 hours, 7 days, 30 days or year: the peak load, average and 95th percentile in and out, the volume and the new errors. A link is in the list once from each end.

- **Ports**: those with a link, or every port of the routers.
- **Order**: busiest first. Click **Peak**, **Volume**, **New errors** or **Port** for another order.
- **Click a row** for the graph of that port.
- **CSV** holds every port, not only the page that is shown.

*Not measured in this period* means that Osprey has no reading of the port: it is not idle. *no speed* means that the router reports no speed, as some do for a tunnel, so the load is not known.

#### Congestion Trend

**Reports > Diagnostics > Congestion Trend**

Identifies interfaces with sustained high utilization over configurable periods. Requires SNMP targets configured and hourly utilization bucketing data.

- **Period selector**: 24 hours, 7 days, or 30 days.
- **Threshold selector**: 60%, 70%, 80%, or 90% utilization.
- **Order**: the interface with the most hours above the threshold comes first.

| Column | Description |
|--------|-------------|
| Device | Device display name |
| Interface | Interface name |
| Speed | Interface speed |
| Max % | Peak utilization in the period. A question mark means that the peak was recorded before version 1.6, when a reading over a few seconds also counted: the real peak can have been much lower |
| Avg % | Average utilization in the period |
| Hours Above | Hours above the selected threshold |
| Trend | Whether the usual load rose or fell between the two halves of the period; a peak of a few hours is no trend. **Too short** when one of the halves has no measurements |
| History | Inline sparkline chart showing utilization over time |

CSV export filename: `congestion-trend.csv`.

#### Timer Consistency

**Reports > Diagnostics > Timer Consistency**

Checks OSPF timer and configuration differences across link endpoints. It requires SNMP interface data. The Reports menu disables it for an IS-IS-only selection; inspect IS-IS timers in the **Link Detail Panel**.

- **Summary bar**: Shows on how many links both ends gave their timers, how many links could not be compared, the mismatch count and the age of the oldest reading. A timer changed after its reading is not seen until the next counter poll.
- **Mismatches table** with 5 columns: Parameter (with severity badge), Side A (device name), Value A, Side B (device name), Value B.

Severity levels:

- **Critical**: OSPF hello interval, dead interval, or authentication type mismatches that can prevent adjacency formation.
- **Warning**: Network type differences: check both interface configurations. Also **Nondefault Timers**: both ends agree, but not on the OSPF defaults of 10 and 40 seconds. That works, and is often a mistake in a template.

For IS-IS, compare hello, hold-time, and metric information in the link details. This OSPF report does not evaluate IS-IS timers.

Click any finding to highlight the affected link on the canvas. CSV export filename: `timer-consistency.csv`.

#### MTU Mismatch

**Reports > Diagnostics > MTU Mismatch**

Detects MTU mismatches between interfaces on opposite ends of a link. Requires the SNMP poller to have walked IF-MIB `ifMtu` (`.1.3.6.1.2.1.2.2.1.4`), which is read with every counter poll and during the per-network interface discovery (default every 6 hours, configurable in the network's **Enrichment** panel).

- **Summary bar**: Shows on how many links both ends gave their MTU, how many links could not be compared, and the count of mismatched links.
- **Mismatches table** with 4 columns: Side A (device + interface + IP), MTU A, Side B, MTU B.
- Click any row to highlight the affected link on the canvas.
- CSV export filename: `mtu-mismatch-report.csv`.

MTU mismatches are common on links between routers using different default MTUs (e.g., jumbo frames on one side, 1500 on the other). While OSPF uses `interface MTU` from the DBD exchange to detect this at adjacency formation, the MTU Mismatch report provides a topology-wide overview without requiring a GRE recorder.

The MTU value also appears in the **Link Detail Panel** OSPF Configuration section and as a hidden column in **Reports > Inventory > Interfaces** (toggle via column picker).

#### Best Practices

**Reports > Diagnostics > Best Practices**

OSPF-only. Audits the OSPF areas of the selection for compliance with OSPF design best practices. Findings are grouped into categories:

- **Backbone Design**: An area other than 0.0.0.0 with no ABR that is also in area 0.0.0.0 of the same instance: its devices are isolated from the backbone. When Osprey does not monitor that area 0.0.0.0, the finding says that the connection is unknown.
- **Stub Compliance**: ASBRs in stub or totally stubby areas, which forbid Type-5 LSAs. NSSA areas are not flagged, nor is a border router that is also in a normal or NSSA area: it may bring its external routes in there.
- **Links without OSPFv3**: Links on which OSPFv2 has an adjacency and OSPFv3 has none, although both routers have IPv6 on the port or one of them does. The link itself is up, so nothing else warns about it. IPv6 has one path fewer; a router with only that link has no IPv6 at all, and the finding is then critical. The text names the port to check. Links on whose ports Osprey knows no IPv6 address are counted in the summary as not compared: they carry IPv4 only, or the addresses were not read over SNMP.

Each finding has a severity level (critical, warning, info) and lists the affected devices. Click any finding to highlight its devices on the canvas. CSV export filename: `best-practices-report.csv`.

The summary counts the devices and areas checked. Areas of another protocol in the selection, such as IS-IS or EIGRP, are not checked and are counted as not applicable. When no area was checked, the panel says why (no area, only other protocols, or only OSPF areas without devices) instead of reporting that all checks passed; beside a clean result it names the OSPF areas without devices that were not checked. Duplicate router IDs are not checked here: Osprey records one device per router ID, so two routers with one ID appear as one device.

> **Note**: IS-IS best practices checks are not yet available. When only IS-IS areas are selected, this report is disabled.

### Change Summary

**Reports > Change Summary**

Shows a summary of recent topology changes with visual distribution analysis.

- **Period selector**: 1 hour, 6 hours, 24 hours, 7 days, or 30 days.
- **Summary cards**: Device changes (added/removed/changed counts), Link changes, and Stub Network changes with color-coded badges.
- **Distribution chart**: Visual breakdown of change types over the selected period.
- **Other Events section**: Lists topology events that don't fall into the device/link/stub categories.

### Topology Diff

**Reports > Topology Diff**

Compare topology at two points in time:

1. Set the **From** and **To** timestamps using datetime pickers (defaults to last 24 hours).
2. Click **Compare**.
3. Results show in 3 tabs: **Devices**, **Links**, **Stub Networks**.
4. Each entry shows whether it was added (green), removed (red), or changed (amber) with summary badges per tab. A link names its protocol and area, because two routers can have a link in each protocol over the same wire, and a change shows the old value before the new one. A router also counts as changed when it sets or clears the overload bit (`overloaded_in` names the areas) or stops offering a way out of a level-1 area (`attached_in`): paths move by it while every link stays as it was.
5. Click any entry to highlight it on the canvas.

When a side has no recorded topology at its time, the dialog says **The comparison was not made** and names that side, instead of **No changes detected**. When a side left areas out, an empty result reads **No changes detected in the areas that were compared**.

CSV export filename: `topology-diff.csv`. Useful for change review, maintenance window validation, and troubleshooting.
