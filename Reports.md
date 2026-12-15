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
  - Invalid regex patterns (e.g., `[unclosed`) show a red border on the input and fall back to literal substring match, so typing is never broken.
  - Live route reports support server-side text and regex search. The external-default preset supplies an exact filter and hides the search input.
- **Column configuration**: Click the gear icon to show/hide columns and drag-to-reorder.
- **Sorting**: Click any column header to sort ascending, click again for descending.
- **CSV export**: Download the current (filtered, sorted) view as CSV.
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
| Cost (fwd) | Yes | Forward IGP cost (OSPF cost or IS-IS metric) |
| Cost (rev) | Yes | Reverse IGP cost |
| State | Yes | Link state with color badge (green=up, red=down) |
| Source RID | No | Source router ID |
| Target RID | No | Target router ID |
| Source System ID | No (IS-IS) | Source IS-IS system ID; shown when IS-IS areas are included |
| Target System ID | No (IS-IS) | Target IS-IS system ID; shown when IS-IS areas are included |
| Source Interface | No | Source interface name |
| Target Interface | No | Target interface name |
| Speed | No | Link speed |
| Type | No | Link type (P2P, broadcast for IS-IS, transit for OSPF) |
| Area | No | OSPF area ID or IS-IS level |

#### Interfaces

**Reports > Inventory > Interfaces**

Lists all router interfaces. When IS-IS areas are checked, additional IS-IS timer columns appear. CSV export filename: `interfaces.csv`.

| Column | Default Visible | Description |
|--------|:-:|-------------|
| Router | Yes | Router ID |
| Hostname | Yes | Device display name |
| Interface | Yes | Interface short name (e.g., `Gi0/0/1`) |
| IP Address | Yes | Interface IPv4 address; dual-stack interfaces stack the IPv6 address beneath it |
| DNS Name | Yes | Reverse DNS (PTR) for the interface IP |
| Mask | Yes | Subnet mask; dual-stack interfaces stack the IPv6 prefix length beneath it |
| Peer | Yes | Peer router ID |
| Cost | Yes | IGP interface cost/metric |
| Type | Yes | Link type |
| Speed | No | Interface speed |
| Description | No | ifAlias description |
| Full Name | No | Full interface name (ifDescr) |
| Hello Int. | No | OSPF hello interval (seconds) |
| Dead Int. | No | OSPF dead interval (seconds) |
| Auth Type | No | OSPF authentication type |
| Net Type | No | OSPF network type |
| IS-IS Hello | No (IS-IS) | IS-IS hello interval; shown when IS-IS areas are included |
| IS-IS Hold | No (IS-IS) | IS-IS hold time; shown when IS-IS areas are included |
| IS-IS Metric | No (IS-IS) | IS-IS interface metric; shown when IS-IS areas are included |
| Circuit Type | No (IS-IS) | IS-IS circuit type; shown when IS-IS areas are included |
| Level | No (IS-IS) | IS-IS interface level; shown when IS-IS areas are included |
| First Seen | No | First discovery timestamp |
| Last Seen | No | Most recent update timestamp |

#### Software Versions

**Reports > Inventory > Software Versions**

A specialized report (not a standard table) that groups devices by software attribute for fleet-wide analysis.

- **Group-by selector**: Choose how to group: by Software Version, Vendor, Platform, or Vendor + Version combination.
- **Summary bar**: Shows total device count and number of distinct groups.
- **Group rows**: Each row shows the group name, device count, and a percentage distribution bar. The group with the fewest devices is highlighted with a "rarest" badge.
- **Expandable rows**: Click any group to expand and see the individual devices in that group with their router ID, hostname, and additional details.
- **Search filter**: Filter groups by name.
- **CSV export**: Export the grouped data as `software-versions.csv`.

#### CDP/LLDP Neighbors

**Reports > Inventory > CDP/LLDP Neighbors**

Lists all LLDP and CDP neighbor adjacencies discovered via SNMP across every network your current selection touches — a selection spanning several networks shows all of them, each row labelled with its network. Endpoints without bridge or router capability are excluded.

- **Summary bar**: Total neighbor count, unique remote devices (counted per network — the same hostname in two networks is two devices), "spanning N networks" when the scope crosses network boundaries, LLDP count, CDP count.
- **Columns**: Network, Local Device, Local Port, Remote Device, Remote Port, Mgmt IP, Protocol (LLDP/CDP/LLDP+CDP badge), Capabilities, Chassis ID, Platform, Software Version, First Seen, Last Seen.
- **Software Version**: Extracted from CDP (`cdpCacheVersion`) or LLDP (`lldpRemSysDesc`). Long version strings are truncated at "Technical Support:" for readability.
- **Protocol merging**: When both LLDP and CDP discover the same neighbor, the record shows "LLDP+CDP" and combines data from both protocols.
- **Column configuration**: Toggle column visibility, drag to reorder, resize. Settings are persisted in your user profile.
- **Search**: Free-text filter across all visible columns.
- **Sort**: Click any column header to sort ascending/descending.
- **CSV export**: Export visible data as `l2-neighbors.csv`.
- **Exclude entries**: Each row ends in a crawl toggle. Switching it off hides the neighbor from the report and the L2 canvas overlay and excludes it from SNMP-driven L2 topology views — scoped to that row's own network. The flag persists across discovery cycles — new polls do not reset it. To see excluded entries, check the "Excluded (N)" checkbox in the toolbar and switch the toggle back on to restore them.

Enable **L2 Discovery** in each network's **Enrichment** panel to collect these observations.

### Routing Reports

#### LSDB Browser

**Reports > Routing > LSDB Browser**

A reconstructed view of the OSPF link-state database, in 6 tabs: Router (Type 1), Network (Type 2), Summary (Type 3), ASBR (Type 4), External (Type 5), NSSA (Type 7).

![The LSDB Browser on its Router tab: one row per LSA with router ID, hostname, ABR and ASBR flags, link count, age, sequence number and checksum](images/ug-13-lsdb.webp)

The **External** and **NSSA** tabs also retain stored advertisements excluded
from route calculations. **Routing check** explains an area-type conflict;
**Area (current)** identifies the area and its current classification, including
when viewing history. Totally-stub and totally-NSSA classifications are operator
declarations here. Other classification sources, and missing collector
attribution, are shown as **Unknown**. **Collector** identifies the last recorded
reporter, not every source that may have reported the advertisement. No exclusion
is not proof that a route is usable. Search includes this diagnostic information.
The existing per-type limit still applies: narrow the selected area scope when
the browser reports truncation. Advertisements discarded before storage cannot
be recovered by this view.

The browser is **OSPF-only**. On an IS-IS-only selection the menu entry is disabled with the tooltip "OSPF only — IS-IS uses LSPs, not LSAs"; IS-IS state you would look for here lives elsewhere: overload/attached flags and per-level membership in the Node Detail Panel, adjacencies and timers in the link details. For automation, `GET /api/v1/isis-lsdb` returns raw IS-IS LSP *headers* (sequence number, remaining lifetime, overload/attached bits) — populated only where a GRE IS-IS recorder receives LSPs; it has no browser UI.

Common features:

- **Summary badges**: Each tab header shows a count badge with the number of LSAs of that type.
- **Expandable rows**: Click any LSA row to see its full decoded content.
- **Search filter**: Filter by advertising router, link ID, or content.
- **Auto-refresh toggle**: Enable to automatically refresh the LSDB view every 30 seconds when topology updates occur. A manual **Refresh** button is also available.

> **Note**: Age, Sequence Number and Checksum are live protocol header fields. They exist only where a GRE recorder received the LSA over a real adjacency (the engine persists them); an LSDB reconstructed from SNMP walks has the LSA contents but no live headers. Where headers exist, the browser shows them as **Age / Seq# / Cksum** columns, with partial coverage disclosed as a count ("live LSA headers on X of Y shown"); where none exist, the summary bar states "(LSAge, SeqNo, Checksum not available)" instead of rendering zeroes that would look like freshly flooded LSAs.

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

Lists stub networks from the IGP LSDB (OSPF connected subnets and IS-IS IP reachability prefixes). This report is IGP-only — for BGP prefixes/routes, use the **BGP Routes** report. CSV export filename: `prefixes.csv`.

Columns: Network, Cost, Router, Area, First Seen, Last Seen.

The header shows both the row count and the number of **unique prefixes** when they differ. A prefix can appear in several areas' databases. For example, an IS-IS Level 2 database can also carry prefixes learned from Level 1. Use the **Area** column to identify each observation's source.

#### Inter-Area Routes

**Reports > Routing > Inter-Area Routes**

Shows Type 3 LSA summary routes learned via ABRs. CSV export filename: `inter-area-routes.csv`.

Columns: Network, Metric, Advertising Router, Router, First Seen, Last Seen.

#### External Routes

**Reports > Routing > External Routes**

The exclusion notice counts stored advertisements excluded by the current area
type across the **whole selected scope**, before search or prefix filtering.
Those advertisements are not included in the route or group totals. For their
retained evidence, open **Reports > Routing > LSDB Browser > External** using
the same scope and time. An unavailable count is not zero. Historical results
use the current area classification. Isolation-impact details in Dependency
Analysis similarly disclose the excluded advertisements of isolated devices.


Shows stored Type 5/7 external advertisements, grouped by process, prefix,
metric type and LSA type. Type 5 uses E1/E2; Type 7 uses N1/N2. **Advertisers**
counts distinct stored devices within each group. **Process** identifies the
network, AS, routing domain, protocol, process and address family. An NSSA
original and translation can have different advertisers; counts do not establish
independent origins.

Choose **View > External OSPF defaults** for exactly `0.0.0.0/0` and `::/0` in
the selected scope. This is a stored-observation report, without a completeness
or freshness claim, even when rows are present. Advertisements from unknown
originators are not stored. SNMP external changes may only appear at the hourly
refresh; a stopped area can retain old rows indefinitely.

Click a prefix for **all** its types/processes in scope, with router names and
per-area rows. **Record Since** is when that area record was first stored; it
resets when the advertisement disappears from snapshots for a while. The summary
shows the earliest current record start. **Last Seen** is visible by default in
the preset; the summary's **Newest Last Seen** is the newest contributing row,
not proof that every row is current. Timestamps are UTC, not configuration history.

Page/sort refresh retains the previous rows with Updating status and disables
navigation/CSV until completion. CSV exports the loaded page and visible columns
as `external-ospf-defaults.csv` (`external-routes.csv` for the ordinary view).
Stable sort tie-breakers do not freeze changing data between page requests.
Entering Time Travel exits the preset; returning to live keeps All external
routes until the user explicitly selects the preset again.

Stub-area summary defaults, IS-IS defaults, default history and per-router
route-choice impact are outside this preset. Type-5 rows in known stub/NSSA
areas, including totally variants, are excluded from the two report readers.
No acquisition or route-computation behavior is changed by this view.

#### BGP Peers

**Reports > Routing > BGP Peers**

Lists BGP peers discovered from either BMP or SNMP BGP4-MIB walks. BMP targets can be configured from the BGP instance in the sidebar or through the API; see [Setting Up BGP Monitoring](Setting-Up-Topology-Discovery#setting-up-bgp-monitoring-bmp). SNMP-discovered peers provide session state and the fields exposed by the MIB, but no RIB visibility; route and per-peer candidate history require BMP.

| Column | Description |
|--------|-------------|
| Peer IP | Remote BGP peer IP address |
| AS | Remote peer ASN |
| Type | Internal (iBGP) or external (eBGP) |
| AF | Address family (IPv4 / IPv6) |
| State | Peer state with colored dot (green = established, red = down) |
| Prefixes | Number of prefixes received from this peer |
| Rejected 24h | The router's own inbound-policy reject counter with a 24-hour trend sparkline. Comes from BMP Statistics Reports; a "—" means the router does not send them (on Cisco IOS, configure `stats-reporting-period` under the BMP server) — it never means "nothing rejected" |
| Path t½ | Median lifetime of the candidate paths this peer offered in the last 24 hours (requires a full-RIB history target; the tooltip carries the p90 and cohort counts) |
| Churn shape | Most common type of candidate-path change over 24 hours, with its share. Hover for the breakdown and busiest prefixes. Requires full-RIB history. |
| Router ID | Peer's BGP router ID |
| Last Seen | Most recent update from this peer |

**Churn shape** describes what changed:

- **Selection flips**: Attributes stayed the same but the selected path changed. With inferred selection, this describes Osprey's recomputation; with Loc-RIB, it reflects the router's choice.
- **Next-hop only**: The next hop changed while the AS path stayed the same.
- **Path hunting**: The AS path changed while the origin stayed the same.
- **Cosmetic**: Only MED or communities changed. This category describes the fields; it does not establish that the change was operationally harmless.
- **Announcements / withdrawals**: Candidate paths appeared or disappeared.

Changes faster than the feed or recording interval can be missed. Rebuilding a history baseline is not counted as a new announcement. **Hot prefixes** are the prefixes responsible for the most recorded changes.

Fields that require BMP Statistics Reports or full-RIB history show an explicit dash/reason when the peer was discovered only through SNMP; absence is never rendered as a measured zero.

- **Search**: Free-text filter across all columns.
- **Pagination**: Server-side, with configurable page size.
- **CSV export**: Download filtered data as `bgp-peers.csv`.
- **What-if**: the ⋯ menu on a peer row estimates the effect of a peer failure — how many best paths are lost and on how many routers, how many of them would leave a prefix unreachable, and how many peers survive. The count covers every router of the AS that loses its best path, not only the router of the session: a router that held the path as an iBGP copy loses it too, and an iBGP session fails at both of its routers (the What-if names the router at the other end). When more than one router is affected it lists what each loses, and it names the sessions that still hold a path for prefixes shown as unreachable. Below the counts it says what they rest on, in the same sentences as the BGP card of a simulation ([Simulation Impact Tab](Tools#simulation-impact-tab)): prefixes that move to a path of another router, prefixes shown as unreachable that have a path elsewhere, sessions without routing-table visibility, and prefixes the router originates itself. For a session known through SNMP only it gives the reason instead of counts. As of a selected time, a session that was recorded without its session ID stays listed, but its What-if is unavailable — a peer failure names a session by that ID — and its tooltip says so. Closing the What-if or the report, opening another peer's What-if, or changing the scope or time cancels the computation. Deeper multi-mutation scenarios live in the Simulation panel.

#### BGP Routes

**Reports > Routing > BGP Routes**

Searches BGP best paths received through BMP. The **Source** column distinguishes the router's Loc-RIB from Osprey's inferred selection. Supports three prefix match modes for flexible route analysis.

**Inferred** selections can omit the router's own locally originated routes,
including when the received routes are post-policy. A neighbor next hop and an
`only_path` result therefore do not prove that the router chose that path.
This missing-candidate limit can also affect BGP-backed path answers and AS-flow
summaries. Compare the router's own BGP table or a Loc-RIB feed before treating
such a result as its selected route.

**Local routes not observed** appears beside affected selections and expanded
candidates, in the path view and in AS-flow. Open its help for the coverage
explanation. **Selection source unavailable** means that the selection's
provenance could not be established. Historical views use recorded provenance.
In path answers, a shorter BGP aggregate excluded by longest match adds no
selection label; a session-only exit has no BGP selection to qualify.
These labels qualify the result; they do not establish that a local route exists
for the destination or change which route Osprey selected.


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
| LOCAL_PREF | BGP local preference value |
| MED | Multi-Exit Discriminator |
| Source | How the best path was determined: `loc_rib` (from router's own LocRIB via BMP) or `inferred` (engine-computed best-path selection) |
| ECMP | Equal-cost multipath count -- the number of next-hops that tied across all 6 best-path comparison steps |
| Updated | Timestamp of last best-path change |

- **Pagination**: Server-side, 100 routes a page. The server reads no deeper than 100,000 routes, to prevent slow queries on large RIBs, so the report pages as far as route 100,100; when more routes match, its last page says so. Narrow the prefix, community or address-family filter to see them.
- **CSV export**: Download filtered data as `bgp-routes.csv`.

> **ECMP**: A count above 1 means multiple next hops tie under Osprey's BGP comparison rules. It does not confirm that the router installed every tied path or that traffic is evenly balanced. Check the source and the router's multipath policy.

##### Per-Peer Received Paths

Expand **Show N paths** on a route to compare the candidates received by its selecting router. Each row identifies the peer, next hop, AS path, origin, LOCAL_PREF, MED, IGP metric, and communities. **BEST** marks the selected path.

If a **ROA set** has been imported, paths with a known origin also show:

| Badge | Meaning |
|---|---|
| **valid** | A covering authorization permits this origin and prefix length. |
| **invalid** | Covering authorizations exist, but none permits this origin and length. |
| **roa?** | No covering authorization was found. |

No badge is shown when no ROA set is loaded.

The expansion follows the time-travel clock. At a historical time it serves the candidates recorded then, which requires a BMP target recording **full** history (`history_mode: "full"`) for the AS — without it no candidates were recorded at that time, the path count reads 0 and rows offer no expansion.

#### BGP Change Replay

Hover a route row and click the **↺ replay** button to open the change replay for that prefix — a focused view of how that one route changed over time. It requires BGP history recording (a BMP target with a history mode other than *off* — see the target's settings), and it works on the same timeline as [Time Travel](Tools#time-travel): there is no second clock. The window opens as a fixed span (±12 hours) around the moment you were looking at.

- **Event strip**: a density band across the window — announcements and attribute changes above the line, withdrawals below, with small ticks for peer session changes. A vertical line marks the current time; click anywhere on the strip to jump the whole app's clock to that instant.
- **Event table**: every change in time order, showing the old → new next-hop and AS-path side by side. The row for the current time is highlighted. Click a row (or use the **◀ / ▶** buttons) to step to that change. Reconciliation entries (recorded when monitoring resumes) are labelled and can be hidden; a busy window that exceeds the display cap shows a banner asking you to narrow the range.
- **On the map**: while the replay is open, the followed prefix's exit is drawn on the topology canvas as an animated dashed line from the router holding the route to its next-hop router, with everything else dimmed. Routers whose BGP session flaps at the cursor time pulse briefly.
- **Compare**: click **Compare** to pin the current time as *T1*, then scrub the timeline — the view lists exactly what changed between T1 and where you scrub to (paths added, removed, or with new attributes). Useful for confirming "what did this maintenance window actually change".
- **Candidate paths** (full mode only): if the BMP target records **full** history (all received paths, not just the winner), a panel lists every candidate path from each peer at the cursor time, with the selected best one marked — so you can see *why* the best path changed (for example, the previous best peer withdrew, or a higher-local-preference path arrived). On best-path-only targets this panel shows a short "requires full mode" note instead. Candidate lanes carry the **ROA badge** too, validated against the authorizations that were loaded **when that candidate appeared** — updating your ROA set never rewrites what an old candidate was.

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

Distance means **hop distance over observed adjacencies**. It is not a per-route minimum. The main tree groups an AS under its heaviest observed upstream. Dashed connections show other relationships that do not fit in that tree. Two neighboring ASes in an AS path do not necessarily have a direct BGP session; a transparent route server can sit between them.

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
| **Fold beyond / Name top N** | Choose how many origins remain individually named; the default is 12. Other origins are grouped under **⬡ other**. Transit ASes remain visible. |

The header states the counting unit. Candidate entries count a prefix separately for each router and peer path, so their totals can exceed best-path totals. **candidates ≡ best** means the feed supplies only best paths.

At the live time, **Best paths** is a forwarding view. An inferred exit is left out when its exact prefix is directly connected on the router that selected it, according to that router's own OSPF stub prefix or EIGRP connected route. The header then shows **N inferred exits omitted: connected locally**; its help lists each router, prefix and exit AS. The received BGP route and its selection stay unchanged, and **All candidates** still shows it. An IS-IS advertisement, another router's advertisement, an address alone, another VRF or a more-specific subnet is not enough. Earlier times keep such exits, because Osprey has no connected-route evidence for that moment; **connected check: live only** says so when inferred selections are present. **Diff** compares recorded selections at both times, so this omission never appears as a change.

In Radial, each branch can have its own amber **other** arc. Click it to inspect the anchor AS, then choose **⌖ AS flow from here** to explore that branch. Use **Back** to return. This remains your observation of those paths, not that AS's own routing view.

Named origins are chosen at the start of the time window, so playback does not continually rename the graph. An origin can appear in more than one folded branch; do not add branch origin or address-space counts to get a unique total.

##### AS Flow timeline and comparison

The timeline covers a window around the selected time. Announcements and changes appear above its baseline, withdrawals below, and session flaps as diamonds.

- **Play** animates changes and slows through busy periods. Step buttons move to the previous or next change.
- **+N/−N badges** identify affected ASes. Hover a badge for its counting unit; a summary below the graph describes the change.
- **Diff** pins the current time as T1. Move the cursor to compare T1 with T2. The comparison lists rerouted, announced, and withdrawn prefixes. Sample prefixes open [BGP Change Replay](#bgp-change-replay).
- In comparison mode, green flows gained share and red flows lost share.

In **Best paths** mode, a dashed presence strip along a flow shows when that adjacency appeared in recorded paths across the window. Gaps indicate periods without recorded presence. Hover for the bucket count. Candidate paths and folded groups do not carry this strip.

Read the **coverage line** before interpreting a quiet timeline. It shows observed session time, monitoring gaps, new history baselines, and periods when high volume suppressed recording. Missing observations do not establish routing stability.

##### AS Flow details

Click a bubble to open its **AS dossier**:

| Detail | Meaning |
|---|---|
| Share trend and churn | How this AS's share changed; routes gained, lost, or rerouted. |
| Shadow share | Prefixes for which this AS is the only offered path or provides a backup. Requires full history. |
| Path half-life | Median and p90 candidate-path lifetime. If many paths are still present, the displayed value may be a lower bound. Requires full history. |
| Prefixes and exit routers | Open a prefix's replay or locate its exit on the topology canvas. |
| Session health | Available observations of your sessions to the AS. |
| Transit details | Observed upstreams, the AS's own origins, deaggregation, and transit reach. Unique IPv4 reach counts overlapping address space once. |

Click a flow line to see its two ASes, entry count, and each side's share. At the live time, the card also explains **why paths win here**: the deciding BGP comparison step and median winning margin. **Only path offered** means there was no alternative. **Undetermined** means Osprey could not reconcile the comparison with the stored selection. Historical views do not substitute this live explanation.

The **shape row** summarizes origins, named share, transit-spine coverage, paths outside the main tree, and paths at five or more hops. Use these figures to understand how much detail the visible graph groups together.

AS Flow requires a BMP target with history recording enabled. Historical **All candidates**, shadow share, and candidate lifetime analysis require **full** history.

#### BGP Security

**Reports > Routing > BGP Security**

This report checks the candidate paths offered on your monitored BGP sessions. Select an AS with an enabled BMP target. The panel shows live findings; the API can also query historical candidates when full history covers the requested time.

- **Multiple origins offered**: a prefix open with two or more distinct origin ASes across your sessions, each origin with the sessions that offered it. Legitimate anycast and misconfiguration look identical from one vantage — the report states the offers and stops there.
- **More-specifics under another origin's cover**: a candidate open for a prefix while a covering prefix with a *different* origin is open — the classic shape of both traffic engineering and interception.
- **Paths already containing your AS**: A peer offered an AS path containing your own ASN. Investigate the peer and the router's loop-prevention policy. The observation alone does not establish which policy the router applied. [RFC 4271, section 9.1.2](https://www.rfc-editor.org/rfc/rfc4271.html#section-9.1.2), describes the normal loop check and leaves configurations accepting their own ASN outside its scope.

Each finding identifies a path offered on a named session at a particular time. It does not establish that the router accepted it or that it was malicious. Anycast, traffic engineering, and configuration mistakes can produce similar patterns.

If candidate data does not cover the selected scope, the report displays the reason. An empty result under that warning is not an all-clear. Lists also indicate when a display limit has truncated them.

#### BGP-LS Panel

**Reports > Routing > BGP-LS...**

Inspect the nodes, links, and prefixes received from BGP-LS exporters. Use the **Links**, **Nodes**, and **Prefixes** tabs to browse objects. The **Sources** tab lists BMP sources and direct peers; engineers and administrators can add, edit, pause, or delete direct peers there.

| Label | Meaning |
|---|---|
| Reporter chip | Lists the exporters that reported the object. Identical objects appear once. Agreement between exporters relaying the same database is not independent confirmation. |
| **withheld** | The object arrived without its BGP-LS attribute. Required details, such as link metrics, are unavailable. |
| **attr discarded** | A malformed attribute was discarded. Check the exporter. |
| **pseudonode** | Represents a broadcast segment, rather than a router. |
| **stale** | The reporting session is down. This is a monitoring gap, not a route withdrawal. |
| **refusal** | Osprey cannot safely use this source's topology. The panel names the reason, such as an object budget or lost input. |

An empty panel distinguishes **no source configured** from **nothing received**. If a source is configured, check the router's link-state export and address family. For BMP sources, also check that BMP mirrors the BGP-LS session. See [BGP-LS setup](Setting-Up-Topology-Discovery#bgp-ls-topology-export-two-ways-in).

##### Inspect advertised SR policies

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

Select a VPN to inspect its sites and highlight them on the canvas. Osprey groups VRFs by their route-target relationships. A full-mesh VPN draws membership connections between sites; a hub-and-spoke VPN draws them from the hub.

These connections describe VPN membership, not the forwarding path through the core. A site marked **off-view** is outside the displayed topology; that label alone does not mean it is down. Per-VRF route counts are shown only when the router supplies its VRF performance table. A missing route total does not mean the VRF has no routes.

If no VPNs appear, check MPLS discovery, SNMP access to the PEs, and the MIBs those routers expose. The canvas overlay is live-only.

#### VPWS Wires

**Reports > Routing > VPWS Wires**

Use this panel to inspect point-to-point pseudowires. It requires [MPLS discovery](Setting-Up-Topology-Discovery#mpls-discovery-te-tunnels-l3vpns--l2vpn-pseudowires) and pseudowire information from the endpoint routers.

Select a wire to inspect its endpoint PEs, VC ID, attachment circuits, per-end status, and signalling label: **LDP**, **static**, or **EVPN**. When both endpoints can be placed, the canvas draws an arc between them.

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

- **`evpn_mac_move`** -- a host moved between PEs, detected via the RFC 7432 MAC-Mobility sequence. All-active multihoming is understood: a MAC advertised by several PEs on the *same* Ethernet Segment is aliasing, never a move. A per-MAC debounce and a per-target hourly ceiling keep a broadcast storm from becoming an event flood.
- **`evpn_pe_lost`** -- a PE dropped out of an EVI, fired only when *no live BMP feed* still sees the membership. A BMP session going down is a monitoring gap, never treated as a withdrawal.

These events can be attached to a related device or link incident. They do not open an incident on their own, and correlation is not proof of the underlying cause.

If a BMP target disconnects, its EVPN observations are flagged **stale** and the panel says so -- Osprey never presents last-known state as live.

#### EIGRP Topology

**Reports > Routing > EIGRP Topology** -- appears only on networks with a discovered EIGRP instance.

The EIGRP topology view combines neighbor observations from individual routers. Each resolved physical adjacency appears once. **Bidirectional** means both ends reported each other; **half** means only one side is known.

For one router's neighbors, right-click it and choose **EIGRP topology from here**. This replaces **SPF tree from here** for EIGRP, which uses DUAL rather than an SPF tree. The action is available in both scoped and global topology views.

### Diagnostic Reports

#### Topology Health

**Reports > Diagnostics > Topology Health**

Checks the displayed topology for issues. Results are grouped into 5 categories, each collapsible:

- **Down Links** (error severity): Links in a non-operational state.
- **Asymmetric Costs** (warning severity): Links where forward and reverse IGP costs differ.
- **Isolated Devices** (error severity): Routers with no active adjacencies (excludes recorder nodes).
- **Single-Homed Routers** (info severity): Devices with only one link (potential SPOFs).
- **ABR Anomalies** (warning severity): ABRs with unexpected area memberships.

A summary bar at the top shows error/warning/info counts. Each finding is clickable -- selecting it highlights the affected device or link on the canvas. Device names respect the system-wide **Device Name Format** setting (Admin > System Settings > Display) -- showing hostnames, DNS names, router IDs, or hostname+IP depending on your configuration. CSV export filename: `topology-diagnostics.csv`.

#### IP Conflicts

**Reports > Diagnostics > IP Conflicts**

Detects four categories of IP address conflicts, displayed in tabs:

- **Duplicate Router IDs**: Multiple devices using the same OSPF router ID or IS-IS system ID.
- **Duplicate IPs**: Multiple interfaces on different devices with the same IP address.
- **Duplicate Prefixes**: The same stub network advertised by 3+ devices (normal for 2 on point-to-point links).
- **External Conflicts**: External routes for the same prefix with different metrics or types from different ASBRs.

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

**Peer AS history.** Choose a **Scorecard window** from 6 hours to 7 days; the default is 24 hours. These columns supplement the live reachability figures:

| Column | Meaning |
|---|---|
| **Flaps** | Recorded session state transitions, excluding history re-baselines. |
| **Uptime** | Recorded uptime, weighted by the observed time of each session. |
| **Churn share** | This AS's share of recorded candidate-path changes. Requires full history. |
| **Path t½** | Median offered-path lifetime. **≥** means it is a lower bound because many paths are still present. |

Hover a **dash** for the reason a value is unavailable. It is not a measured zero.

The **Sessions** block includes recorded sessions that are currently down. It shows their flaps, uptime, churn, and last table-dump duration and route count. The coverage line identifies missing observations and suppressed recording. A quiet period during a BMP outage does not establish stability.

#### Single Points of Failure

**Reports > Diagnostics > Single Points of Failure**

Identifies network reliability risks using graph theory, displayed in 2 tabs:

- **Articulation Points**: Devices whose failure would partition the network. Shows how many disconnected segments would result.
- **Bridge Links**: Links whose failure would partition the network. Two active links between the same pair of devices back each other up, so neither is listed.

![The Single Points of Failure report: how many devices and links were analysed, then the articulation points with the number of components each would leave behind](images/ug-15-spof.webp)

Severity levels: critical (red) for high-impact SPOFs affecting 3+ segments, warning (yellow) for lower impact (2 segments). Results are sorted by impact descending. Click any finding to highlight it on the canvas. Device names respect the system-wide display name mode setting. CSV export filename: `spof-report.csv`.

#### Routing Stability

**Reports > Diagnostics > Routing Stability**

Analyzes topology event patterns to identify flapping links, unstable devices, and area-level instability. Displayed in 3 tabs:

- **Flapping Links**: Links with frequent state changes. Severity-coded by transition count: critical (10+ transitions, red), warning (5-9, yellow), info (2-4, blue).
- **Unstable Routers**: Devices with high event counts. Severity: critical (50+ events), warning (20-49), info (fewer than 20).
- **Area Scores**: Per-area instability scoring based on event density. Each area receives a numeric stability score derived from the total event count relative to the number of devices and links in that area. Higher scores indicate more volatile areas that may warrant investigation. Areas are sorted by score descending.

**Period selector**: 1 hour, 6 hours, 24 hours, or 7 days. CSV export filename: `stability-report.csv`.

#### Congestion Trend

**Reports > Diagnostics > Congestion Trend**

Identifies interfaces with sustained high utilization over configurable periods. Requires SNMP targets configured and hourly utilization bucketing data.

- **Period selector**: 24 hours, 7 days, or 30 days.
- **Threshold selector**: 60%, 70%, 80%, or 90% utilization.

| Column | Description |
|--------|-------------|
| Device | Device display name |
| Interface | Interface name |
| Speed | Interface speed |
| Max % | Peak utilization in the period |
| Avg % | Average utilization in the period |
| Hours Above | Hours above the selected threshold |
| Trend | Direction indicator (increasing, stable, or decreasing) |
| History | Inline sparkline chart showing utilization over time |

CSV export filename: `congestion-trend.csv`.

#### Timer Consistency

**Reports > Diagnostics > Timer Consistency**

Checks OSPF timer and configuration differences across link endpoints. It requires SNMP interface data. The Reports menu disables it for an IS-IS-only selection; inspect IS-IS timers in the **Link Detail Panel**.

- **Summary bar**: Shows total endpoints checked and mismatch count.
- **Mismatches table** with 5 columns: Parameter (with severity badge), Side A (device name), Value A, Side B (device name), Value B.

Severity levels:

- **Critical**: OSPF hello interval, dead interval, or authentication type mismatches that can prevent adjacency formation.
- **Warning**: Network type differences. Check both interface configurations.

For IS-IS, compare hello, hold-time, and metric information in the link details. This OSPF report does not evaluate IS-IS timers.

Click any finding to highlight the affected link on the canvas. CSV export filename: `timer-consistency.csv`.

#### MTU Mismatch

**Reports > Diagnostics > MTU Mismatch**

Detects MTU mismatches between interfaces on opposite ends of a link. Requires the SNMP poller to have walked IF-MIB `ifMtu` (`.1.3.6.1.2.1.2.2.1.4`), which is collected during the per-network interface-discovery interval (default 6 hours, configurable in the network's **Enrichment** panel).

- **Summary bar**: Shows count of mismatched links.
- **Mismatches table** with 4 columns: Side A (device + interface + IP), MTU A, Side B, MTU B.
- Click any row to highlight the affected link on the canvas.
- CSV export filename: `mtu-mismatch-report.csv`.

MTU mismatches are common on links between routers using different default MTUs (e.g., jumbo frames on one side, 1500 on the other). While OSPF uses `interface MTU` from the DBD exchange to detect this at adjacency formation, the MTU Mismatch report provides a topology-wide overview without requiring a GRE recorder.

The MTU value also appears in the **Link Detail Panel** OSPF Configuration section and as a hidden column in **Reports > Inventory > Interfaces** (toggle via column picker).

#### Best Practices

**Reports > Diagnostics > Best Practices**

OSPF-only. Audits the OSPF areas of the selection for compliance with OSPF design best practices. Findings are grouped into categories:

- **Backbone Design**: An area other than 0.0.0.0 with no ABR that is also in area 0.0.0.0 of the same instance: its devices are isolated from the backbone.
- **Stub Compliance**: ASBRs in stub or totally stubby areas, which forbid Type-5 LSAs. NSSA areas are not flagged.
- **Passive Interfaces**: Interfaces with an address and no OSPF neighbor, other than loopback, stub and virtual interfaces, that could be passive.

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
4. Each entry shows whether it was added (green), removed (red), or changed (amber) with summary badges per tab.
5. Click any entry to highlight it on the canvas.

When a side has no recorded topology at its time, the dialog says **The comparison was not made** and names that side, instead of **No changes detected**. When a side left areas out, an empty result reads **No changes detected in the areas that were compared**.

CSV export filename: `topology-diff.csv`. Useful for change review, maintenance window validation, and troubleshooting.
