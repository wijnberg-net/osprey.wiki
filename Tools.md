## 8. Tools

### Common Tasks

These procedures connect the panels used for everyday investigation and maintenance. Check the [scope, source, and freshness of the data](Getting-Started#understanding-data-quality) before drawing a conclusion.

#### Investigating an Outage

1. Open **Alerts > Active Alerts** and note the affected device or link and the event time. If you acknowledge an alert, that records attention; it does not repair the fault.
2. Find the related [incident](Alerts-and-Incidents#incident-correlation) in the dashboard or Activity Tray. Expand it to see the grouped symptoms and proposed root cause.
3. Open the affected [device](Device-and-Link-Inspection#node-detail-panel) or [link](Device-and-Link-Inspection#link-detail-panel). Compare neighbor states, protocol states, and traffic. Check whether the source itself has lost contact.
4. Use [Time Travel](#time-travel) to compare the topology before and after the event. Confirm historical coverage for the devices involved.
5. Use [Topology Diff](Reports#topology-diff) to list changes, and inspect a [path](Device-and-Link-Inspection#spf-path-visualization) between affected endpoints. Read any missing-data explanation before concluding that traffic was unreachable.
6. Export the relevant report or topology for your incident record. Click **Go Live** when finished and check the current state.

Incident correlation is a starting point for investigation. A monitoring outage can remove visibility without proving a device or circuit failed.

#### Preparing Network Maintenance

Administrators and engineers can manage maintenance windows. Simulation itself evaluates the discovered model and does not apply router changes.

1. Select the affected areas and confirm that the devices, links, and traffic samples are current.
2. Open **Tools > Simulation** and check the protocol instance selector.
3. Add the planned link, node, or peer failures. For a shared failure such as several circuits in one duct, use an [SRLG](#simulation-mutations-tab) containing those links.
4. Inspect [Impact](#simulation-impact-tab) for isolated devices and estimated utilization. Read the traffic estimate's available data and limitations.
5. Inspect [Paths](#simulation-paths-tab) for changed or broken routes. Check important source/destination pairs as well as the summary.
6. Save the changes in [Scenarios](#simulation-scenarios-tab) so the same case can be reviewed again. A saved scenario stores the simulated changes; later results depend on the topology used when it is loaded.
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

#### Stopping or Replacing a Recorder

Use these steps for a recorder whose management actions are available. You need an administrator or engineer account. Check all sources covering the area before stopping one: another recorder may continue updating the same topology.

1. Expand the area's **GRE**, **SNMP**, or **BGP-LS** label and identify the source you intend to replace. A recorder shown as covering another area must be managed from its home area.
2. Note its protocol, area or level, endpoints, and credentials. Follow the relevant [discovery procedure](Setting-Up-Topology-Discovery#3-setting-up-topology-discovery) for the replacement. A replacement GRE recorder must have a valid tunnel endpoint combination; do not assume duplicate tunnels can run together.
3. When the two sources can coexist, verify the replacement's data before pausing the old recorder. Otherwise, plan for the collection gap during the switch.
4. Pause the old recorder and confirm its status becomes **stopped**. Check that the intended replacement supplies current data for the area.
5. Keep the paused configuration while validating the replacement. Delete it when it is no longer needed. Removing that configuration is separate from deleting the area or its topology.

Pausing a topology recorder does not pause [SNMP enrichment and traffic polling](Setting-Up-Topology-Discovery#snmp-traffic-monitoring). Pausing regular SNMP polling also does not stop every on-demand request. Historical data remains subject to its configured retention.

If a recorder has no management actions, check the [IS-IS bootstrap ownership rules](Setting-Up-Topology-Discovery#is-is-bootstrap-to-strict-per-area-recorders). If area deletion is blocked, follow the named source dependency instead of repeatedly trying to delete it.

### Search (Ctrl+K)

**Tools > Search** or press `Ctrl+K` / `Cmd+K`.

Opens a search dialog for quickly locating any device or interface. Type to search across:

- Router ID, Hostname, DNS Name, Label, Vendor (device fields)
- Interface name, IP address, interface description (interface fields)
- CIDR subnet containment (e.g., entering `192.168.1.0/24` finds all interfaces in that subnet)

Results are grouped into **Devices** and **Interfaces** sections with match highlighting. Use arrow keys to navigate results, Enter to select. The selected device is highlighted on the canvas and its Node Detail Panel opens.

### Device and Link Timelines

Right-click a device or link and choose **View timeline** to inspect its recorded changes. The default window is **24h**; choose **1h**, **6h**, **7d**, or **30d** for another period. Device timelines include related events, and the panel loads up to 200 events per query.

Use the timeline to find when a change was recorded, then use [Time Travel](#time-travel) to inspect historical topology. Opening a timeline does not itself switch the canvas into the past. An empty result means no matching events were returned for that scope and window, not proof that nothing happened outside recording coverage.

### Time Travel

**Tools > Time Travel**, or click the **clock button** in the bottom bar's mode cluster.

View the network topology at any historical point:

1. Activate Time Travel to show the time scrubber bar at the bottom of the screen.
2. The bar has transport controls: skip backward/forward, step, play/pause.
3. Adjust playback speed (0.5x to 10x) and the time window (1h–30d or a custom range).
4. Drag the scrubber slider to any point in time.
5. The topology canvas reconstructs the historical state from snapshots.
6. A blue tint and **TIME TRAVEL** label on the bar indicate you're viewing historical data (amber = simulation).
7. Click the green **Go Live** button to return to real-time.

![The Time Travel bar: transport controls, playback speed, time-window buttons, the snapshot scrubber with one dot per snapshot, the selected timestamp and the Go Live button](images/ug-19-timetravel.webp)

Keyboard shortcuts while in Time Travel mode: `Space` (play/pause), `Left arrow` (step backward), `Right arrow` (step forward).

Osprey records topology snapshots per area. EIGRP forwarding history is recorded per router. Complete, unchanged polls extend the recorded coverage without creating duplicate route snapshots.

When time travel is active, the **Node Detail Panel** and **Link Detail Panel** adapt automatically:

- An amber banner shows "Viewing at [timestamp]" at the top.
- Critical state banners (device down / link down) reflect the historical topology state at the playback timestamp.
- Live traffic polling and boost are suppressed.
- The Events section filters to ±1 hour around the playback timestamp.
- Utilization charts show a vertical highlight marker at the playback time.

**History coverage and limits:**

- **Utilization coloring switches off.** View > Color > By Utilization drops its colors at a historical time — the canvas deliberately does not paint today's traffic onto yesterday's topology. Blank means *not available at this time*, not *no traffic*. Per-link utilization history is still available in the Link Detail Panel's charts, with the playback marker.
- **LSA header metadata stays live.** The LSDB browser reconstructs LSAs and routes as of the selected time, but age/sequence/checksum have no history; a banner in the browser says they keep live values.
- **EIGRP history is sampled.** The path and routing-table panels distinguish an exact sample, equal observations before and after the selected time, and an earlier sample still within its freshness period. Missing router data makes the affected direction or segment partial or unavailable. An observed empty table and missing coverage are different results. Optional ECMP branches can have less coverage than the primary path.

**Combining Time Travel and Simulation:** Click the clock in Simulation, or the gear in Time Travel. Your selected time is preserved. A combined bar shows both mode labels, and moving through history reapplies the simulated changes to each snapshot.

**Go Live** exits both modes. Its dropdown also offers **Exit Time Travel** to keep simulating, or **Exit Simulation** to keep viewing history.

For EIGRP simulations, each surviving path retains its own sample time and coverage. Promoting a recorded ECMP alternative does not make it a fresh observation. The explanation identifies it as an installed alternative from the selected historical sample.

### Refresh DNS

**Tools > Refresh DNS** (admin or engineer; hidden for other roles)

Forces a full re-resolution of all PTR (reverse DNS) records for device router IDs and interface IP addresses. Use this when:

- DNS records have been updated (renumbering, device replacement)
- New PTR records have been added
- You want to sync DNS names after zone changes

The refresh happens asynchronously -- the engine clears its DNS cache and re-resolves all cached IPs. Results appear within seconds.

### Simulation (What-If Engineering)

**Tools > Simulation**, or click the **gear button** in the bottom bar's mode cluster (next to the Time Travel clock).

Simulation lets you test failures, cost changes, hypothetical links, and shared risk link group (SRLG) failures against the discovered topology. It does not change router configuration or the live topology.

OSPF and IS-IS results use shortest-path calculations over the changed model. EIGRP results use the observed primary and installed alternatives where available; they do not predict a new DUAL calculation. Treat traffic redistribution and path changes as model results when planning maintenance.

**Entering simulation mode:**

When activated, the canvas displays an amber overlay border and a **"SIMULATION"** watermark to clearly distinguish the simulated view from the live topology. The bottom bar is replaced by the amber **simulation bar**: SIMULATION label, **Baseline/Simulated** view toggle, **Undo/Redo**, a Time Travel entry (clock), the loaded scenario name with mutation count and SPF compute time, the system status cluster, and **Go Live** to exit. Mutations, impact analysis, paths, batch assessment, and scenarios live in the **simulation panel** (opens automatically).

> **Tip**: Simulation and Time Travel can be used simultaneously. Click the clock icon in the simulation bar to activate time-travel, or enter Simulation while already viewing historical topology. Simulation results automatically recompute as you advance through snapshots during playback.

**Simulating failures and cost changes:**

- **Right-click a link** and select **Simulate Failure** to take the link down in the simulation, or **Change Cost...** to edit that edge's OSPF cost.
- **Right-click a node** and select **Simulate Node Failure** to take the device and all its links down.

**BGP peer failure:**

- **Right-click a device** and select **Simulate BGP peer failure...** to open the peer picker pre-filtered to that device's own BGP sessions, or click **B Peer Failure** in the Mutations tab action bar to pick from every peer in scope.
- Peers are grouped by AS number with select-all per group, a search box, and impact badges giving an at-a-glance affected-prefix count per peer.
- Select one or more peers to add them as mutations; the simulation treats each as a downed BGP session. The peer list itself is time-travel aware (fetched as of the selected time), but impact badges are live-only and hidden during time travel -- the impact-summary endpoint has no historical mode.
- **Include BGP** checkbox (next to the peer-failure button): when enabled, simulations also model BGP hot-potato routing and traffic redistribution effects on top of the IGP-only impact.

**Hypothetical routers:**

- **Right-click empty canvas space** and select **Add Hypothetical Router...** to place a synthetic device on the topology.
- Enter a display name (e.g. "new-core-rtr"). The node appears with a dashed cyan border to distinguish it from real devices.
- The hypothetical router has no area membership at creation — it joins areas when you connect hypothetical links to it, matching real OSPF behavior where area membership is determined by interfaces, not the router.
- If you connect a hypothetical router to devices in two or more areas, it is automatically classified as an ABR.
- **Right-click a hypothetical router** to remove it (all connected hypothetical links are cascade-deleted) or to add links/simulate failures.

**Hypothetical links:**

- **Right-click a node** (real or hypothetical) and select **Add Hypothetical Link...** to create a synthetic link between two devices.
- Click the source device on the canvas, then click the target device.
- **Select the OSPF area** for the link. If both devices share exactly one common area, it is auto-selected. If they share multiple areas, choose from a dropdown (shows area ID and protocol). If no common area exists, all areas from both devices are offered with a warning that the other device will be added to the selected area.
- Set the OSPF cost (symmetric by default, or set forward/reverse independently).
- Hypothetical links appear as dashed green edges on the canvas and are included in SPF computation.

**SRLG (Shared Risk Link Group):**

- **Right-click a node** and select **Start SRLG Group...** to begin defining a group.
- While the SRLG panel is open, right-click additional nodes or links and select **Add to SRLG Group** to accumulate members.
- Name the group and click **Create SRLG**. The group appears as a single mutation in the Mutations tab, but all members fail simultaneously during SPF computation.
- **Load Saved SRLG**: Click the "Load Saved SRLG" dropdown to populate members from a persistent SRLG group. Saved SRLGs are managed via **Admin > Monitoring > SRLG Groups...** (network-scoped, stores link memberships in the database). When a saved SRLG is applied, the server expands it to individual link failures automatically.

**SRLG Groups** (Admin > Monitoring):

Manage persistent SRLG definitions that can be reused across simulation sessions. Open via **Admin > Monitoring > SRLG Groups...**. Select a network, then create/edit/delete SRLG groups with named link members. Each SRLG is scoped to a single network and stores its member links in the database. These groups appear in the "Load Saved SRLG" dropdown during simulation.

**Simulation panel:**

The **instance selector** at the left of the tab bar chooses the protocol instance being simulated. The canvas can display several instances, but a simulation evaluates one at a time.

Switching instance keeps the checked areas and node positions. Simulation and area-cloud focus follow the selected instance. Existing changes are retained; changes that do not apply to the new instance are ignored. With only one visible instance, the selector is a label.

The simulation panel has five tabs:

| Tab | Purpose |
|-----|---------|
| [Mutations](#simulation-mutations-tab) | Review, enable, disable, or remove simulated changes. |
| [Impact](#simulation-impact-tab) | Inspect isolated devices, affected links, and estimated traffic redistribution. |
| [Paths](#simulation-paths-tab) | Compare baseline and simulated paths: cost, route type, and hops. |
| [Assessment](#simulation-assessment-tab) | Test individual node or link failures in a batch. |
| [Scenarios](#simulation-scenarios-tab) | Save, load, update, or share named sets of changes. |

#### Simulation Mutations Tab

Open **Tools > Simulation > Mutations** to review the changes in the current scenario. Add failures or hypothetical elements using the action buttons and canvas context menu described above.

Use each entry's checkbox to include or exclude it, or remove it when it is no longer part of the case. Undo and Redo let you compare successive choices. An SRLG represents a set of links that fail together; check its members before using it for a shared-risk assessment.

Check the protocol instance selector before interpreting results. Changes outside that instance may be retained in the list without affecting its calculation. Use **Scenarios** to save the set of changes.

#### Simulation Impact Tab

Open **Tools > Simulation > Impact** after adding changes. Review isolated devices, affected links, and estimated traffic redistribution. Utilization badges use **ok** below 80%, **warning** from 80% to below 95%, and **critical** at 95% or above.

Compare before and after values and inspect the affected links. An estimate depends on the available traffic measurements and model; it does not guarantee spare capacity during a real change. Where BGP traffic is estimated from prefix counts, read that label before treating the value as measured traffic.

If the result seems unexpectedly empty, check the selected instance, enabled mutations, discovery coverage, and available traffic data. A missing measurement is not zero utilization.

#### Simulation Paths Tab

Open **Tools > Simulation > Paths** to compare baseline and simulated routes. Use the category filters to inspect broken, increased-cost, decreased-cost, new, or rerouted paths. Compare the hop list and cost, and note any hypothetical elements marked **[SIM]**.

Read the path explanation when data is incomplete. OSPF and IS-IS use the changed topology model. EIGRP can use recorded installed alternatives but does not predict a new DUAL calculation. In Time Travel, those alternatives retain the coverage and sample time of the historical data.

#### Simulation Assessment Tab

Open the **Assessment** tab in the simulation panel to run a batch assessment. This iterates every link or every node in the topology, simulates individual failure for each, and shows which devices become unreachable (isolated from the network).

Only failures that cause actual device isolation are shown — redundant links/nodes whose failure has no isolation impact are filtered out. Click any row to expand it and see the names of the unreachable devices.

Results are displayed in a sortable table. Click column headers to sort by devices lost or entity name. Use **Export CSV** to download the full assessment for offline analysis.

#### Simulation Scenarios Tab

Simulation supports saving mutation sets as named scenarios for reuse, via the **Scenarios tab** in the simulation panel:

- With mutations active, the tab shows a **"Save current mutations"** row: type a name and click **Save new**, or click **Update "name"** to overwrite the loaded scenario with the current mutations.
- The list below shows all saved scenarios (own + shared). Click any scenario to load its mutations onto the canvas; hover for share/delete actions on your own scenarios.
- Scenarios are stored per-user and scoped to the protocol instance or network.
- Use scenarios to preserve pre-validated maintenance plans, compare alternative failure mitigation strategies, or share standard test cases across sessions.

#### Trying a Simulation

1. Click the **gear button** in the bottom bar (or Tools > Simulation).
2. Right-click a core link and select **Simulate Failure**.
3. Open the **Impact** tab to see traffic redistribution and which devices become isolated.

   ![The simulation panel's Impact tab after failing one backbone link, listing the affected links and their before/after utilization](images/ug-18-simulation.webp)

4. Open the **Paths** tab to compare original vs. new path costs for affected device pairs.
5. Right-click another link and select **Change Cost...** to test a traffic engineering adjustment.
6. Open the **Assessment** tab to run a batch analysis of all links and identify the most critical failure points.
7. Right-click a device and select **Add Hypothetical Link...** to test adding redundancy.
8. Right-click empty canvas space and select **Add Hypothetical Router...** to model a planned new device. Connect it with hypothetical links to evaluate the routing impact.
9. Use **Undo** in the Mutations tab to step back through changes.
10. Click **Go Live** to return to the live topology.

> **Tip**: Simulation is useful for pre-validating maintenance plans. Before shutting down a link for maintenance, simulate the failure to verify that all devices remain reachable, that traffic redistribution stays within capacity, and that no new single points of failure are created. Use the batch assessment to identify the network's most critical links before they become a problem. For incident post-mortems, combine Simulation with Time Travel to replay a past outage and test whether proposed topology changes would have prevented the impact.

### Topology Export

Osprey supports three export formats for the topology canvas.

#### PNG Export

**Topology > Export as PNG**

Exports the current canvas view as a raster image:

- All visible nodes, edges, labels, and area boundary hulls are included.
- The background uses the active theme color (dark or light).
- If the grid is enabled (**View > Grid**), the grid pattern is rendered in the export.
- Area boundaries (colored convex hulls) are included if area coloring is active.
- Output resolution matches the canvas viewport.

#### SVG Export

**Topology > Export as SVG**

Exports the canvas as a scalable vector graphic:

- Same content as PNG (nodes, edges, labels, area boundaries, grid).
- Vector output — scales to any size without loss of quality.
- Theme-aware: background and element colors match the active theme.
- Suitable for embedding in reports, presentations, or printing.

#### Visio Export

**Topology > Export as Visio**

Generates a native Microsoft Visio (.vsdx) file that reproduces the on-screen topology almost exactly (background and grid excluded):

- **Canvas-faithful geometry**: the browser captures the live layout — exact edge curves (including parallel/LAG bows), border-clipped endpoints, and area-boundary hulls — and the server reproduces them. Links are true bezier curves, not straight lines.
- **Edge-label chips**: cost, interface names and subnets render as the canvas's labels, rotated along each link and kept upright.
- **Connection points**: every device carries Visio connection points (center + cardinal edges), so the diagram stays connectable/editable in Visio.
- **Area boundaries**: when area boundaries are shown on the canvas, area hulls are drawn as area-colored dashed regions with labels.
- A4 landscape page with title block and legend.
- **Icon packs**: Builtin (Clarity/Industrial) and imported Visio stencil packs are supported. The export uses the active icon pack from the toolbar.
- **Per-device overrides**: If you assigned a custom icon to a specific device (right-click > Change icon), that override is rendered in the Visio file.
- **Per-type defaults**: Device-type role mappings from the Icon Library (e.g. all routers use a specific stencil icon) are respected.
- **Priority**: Per-device override > per-type default > active pack fallback.
- Imported vendor stencil icons render as-is (multi-color), matching the canvas behavior.
- Hidden nodes are excluded from the export.
- Requires at least one area selected in the sidebar.

#### Selection Export

Select one or more nodes on the canvas (shift-click or box-drag), then right-click to open the context menu. The **Export N selected** submenu offers:

- **PNG** — Raster image of only the selected nodes and their mutual edges. Non-selected elements are excluded; the bounding box fits the selection.
- **SVG** — Vector graphic of the selection. Same filtering as PNG: only selected nodes, connecting edges, and relevant area hulls.
- **Visio** — Server-side .vsdx containing only the selected devices and their mutual links. Useful for extracting a subnet or site from a larger topology into a Visio diagram.

Both L3 (router) and L2 (switch) nodes can be selected and exported together. Edges that connect a selected node to a non-selected node are excluded.
