## 8. Tools

### Search (Ctrl+K)

**Tools > Search** or press `Ctrl+K` / `Cmd+K`.

Opens a search dialog for quickly locating any device or interface. Type to search across:

- Router ID, Hostname, DNS Name, Label, Vendor (device fields)
- Interface name, IP address, interface description (interface fields)
- CIDR subnet containment (e.g., entering `192.168.1.0/24` finds all interfaces in that subnet)

Results are grouped into **Devices** and **Interfaces** sections with match highlighting. Use arrow keys to navigate results, Enter to select. The selected device is highlighted on the canvas and its Node Detail Panel opens.

### Time Travel

**Tools > Time Travel**, or click the **clock button** in the bottom bar's mode cluster.

View the network topology at any historical point:

1. Activate Time Travel to show the time scrubber bar at the bottom of the screen.
2. The bar has transport controls: skip backward/forward, step, play/pause.
3. Adjust playback speed (0.5x to 10x) and the time window (1h–30d or a custom range).
4. Drag the scrubber slider to any point in time. The map shows the state that held at that time, also when it was recorded before the period on the bar. The slider does not go further back than the first recorded state.
5. The topology canvas reconstructs the historical state from snapshots.
6. A blue tint and **TIME TRAVEL** label on the bar indicate you're viewing historical data (amber = simulation).
7. Click the green **Go Live** button to return to real-time.

![The Time Travel bar: transport controls, playback speed, time-window buttons, the snapshot scrubber with a dot where snapshots were recorded, the selected timestamp and the Go Live button](images/ug-19-timetravel.webp)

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
- **The sidebar shows the recorders of now.** While the map shows another time, it carries the badge **Data of now**.
- **Some panels have no history.** While the map shows another time, a panel with **Data of now** in its title bar shows the network as it is now: **Single Points of Failure**, **Neighbor Table**, **IP Conflicts**, **Best Practices**, **Software Versions**, the timer and MTU checks, **Route Deviations**, and the EIGRP, L2, BGP-LS and service panels. **Routing Stability** and **Congestion Trend** carry it too: their period ends now. In the Node Detail Panel this holds for the **Interfaces** and **EIGRP** tabs, which say so, and for the alerts.
- **LSA header metadata stays live.** The LSDB browser reconstructs LSAs and routes as of the selected time, but age/sequence/checksum have no history; a banner in the browser says they keep live values.
- **An analysis says which recorded state it used.** A path, a routing table, an SPF tree, a topology comparison, a simulation result and a failure assessment at a historical time are computed from the newest snapshot of each area at or before that time. Under the result, **Recorded state used** lists per kind of data whether it is as recorded at that time, today's records that already existed then, or today's data. A line above it names what is today's data in the answer, for example interfaces on a path or the traffic load of a traffic estimate.
- **A recorded stale warning** names areas that nobody watched at the selected time: every recorder of the area was silent for ten minutes or longer, or Osprey itself was not running. The map then shows what was known before. Osprey records this from version 1.6 on; for an earlier time, the absence of a warning does not say that it watched.
- **An area without a snapshot is left out.** When an area in scope has no snapshot at the selected time, the analysis is computed without it and a warning says how many areas were left out. Open **Recorded state used** to see their identifiers. **Current label** shows the network, AS, routing domain, protocol instance and area from the last successful sidebar refresh. The area may have had a different name at the selected time. Such a result is not the network of that time: a path can be missing or take another way, and a router of that area is reported as not found. In a topology comparison, everything in an area that is missing on the earlier side is listed as added without having been compared; the dialog says so.
- **A router's routing table at a time covers the areas it was recorded in.** Opened for one router without choosing an area, the table is computed from the areas whose snapshot of that time holds the router, and the note under it says so. An area the router belongs to today is not assumed to have been its area then: when that area has no snapshot holding the router at the selected time, its routes are simply not in the table, without a warning. A router that no snapshot of that time holds gets the message that its areas at that time are not recorded, which is not an empty routing table.
- **Nothing recorded is not an empty result.** At a time for which no topology was recorded, the path panel says the path was **not computed** and the routing table says it was **not recorded at this time**, instead of "No forward path" or zero routes. With areas left out, "No forward path" and "No routes computed" add **in the areas with a snapshot**.
- **EIGRP history consists of samples.** The path and routing-table panels say whether the answer comes from a sample of that moment, from equal samples before and after it, or from an earlier one that is still recent enough. When the data of a router is missing, the path is partial or not available. An empty table that was read is something else than a table that was not. The extra equal-cost paths can have less history than the first one.

**Combining Time Travel and Simulation:** Click the clock in Simulation, or the gear in Time Travel. Your selected time is preserved. A combined bar shows both mode labels, and moving through history reapplies the simulated changes to each snapshot.

**Go Live** exits both modes. Its dropdown also offers **Exit Time Travel** to keep simulating, or **Exit Simulation** to keep viewing history.

In an EIGRP simulation, each path that survives keeps the time of its own sample. When an equal-cost path takes over, the explanation says from which sample it comes.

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

- **Right-click a link** and select **Simulate Failure** to take the link down in the simulation, or **Change Cost...** to edit the cost of that link. When several protocols run on the link, **Applies to** shows the cost of each and lets you change one of them; **Every protocol** changes them all.
- **Right-click a node** and select **Simulate Node Failure** to take the device and all its links down.

**BGP peer failure:**

- **Right-click a device** and select **Simulate BGP peer failure...** to open the peer picker pre-filtered to that device's own BGP sessions, or click **BGP peer failure…** in the Mutations tab action bar to pick from every peer in scope.
- Peers are grouped by AS number with select-all per group, a search box, and impact badges giving an at-a-glance count per peer of the best paths lost when it fails, on every router of the AS that loses one. The picker checks two peers at a time. “Impact busy”, “Impact too large” and “Impact unavailable” mean the picker has no estimate. You can still select the peer. If your session expires while the badges load, the picker stops asking: the remaining peers read “Impact not estimated” and one line asks you to sign in again. It does not retry by itself.
- Select one or more peers to add them as mutations; the simulation treats each as a downed BGP session. The peer list itself is time-travel aware (fetched as of the selected time), but impact badges are live-only and hidden during time travel -- the picker computes them on today's routing table. The What-if on a peer row of the BGP Peers report does follow the selected time. As of a selected time, a session recorded without its session ID is listed but cannot be selected, for the same reason.
- **Include BGP** checkbox (next to the peer-failure button): when enabled, simulations also model BGP hot-potato exit changes and the redistribution of a failed peer's traffic on top of the IGP-only impact. A hot-potato exit change is shown, but its traffic is not projected onto links: interface counters give the traffic of an exit, not the share of the prefixes that move.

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

A link that leaves the topology, because it was gone longer than the retention or its source was switched off, keeps its place in the group. The list shows such links as **not in the topology**, the form names their routers, and a link is a member again when it returns. Tick **Take them out of the group** to give them up.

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

Isolated devices are the routers outside the largest part of the network that remains. When a scenario leaves parts of the same size, such as a ring cut at two opposite links, neither half is the network: it is partitioned. Osprey then lists the half that does not hold the lowest router ID, so the same scenario gives the same list every time. The failure assessment and the dependency analysis follow the same rule.

Compare before and after values and inspect the affected links. Osprey measures the load of each link but not who sends it to whom, so it looks for demands between routers that explain the load of every measured link and moves those along the new paths. Which paths move, and how much the failed link carried, is certain; how that traffic divides is an estimate. Typically four fifths of it lands on the right link, and less where a few routers send nearly all traffic. It does not guarantee spare capacity during a real change. Where BGP traffic is estimated from prefix counts, read that label before treating the value as measured traffic. An interface that would take over BGP traffic but has no traffic measurement yet is not listed, and the notes say so: without its present load, its utilization would be a guess. The traffic it would take over still shows on the links towards it.

If the result seems unexpectedly empty, check the selected instance, enabled mutations, discovery coverage, and available traffic data. A missing measurement is not zero utilization.

The tab says whether the result describes the scenario you built:

- **Scenario not evaluated** — none of the changes could be applied, for instance because a link is not part of the selected instance or did not exist at the selected time. No counts are shown, and each change is listed with the reason. This is an answer about the scenario, not a fault.
- **A result for part of the scenario** — the counts carry an asterisk, and the notes above them name what is missing: a change that was not applied or only in part (such as an SRLG with a member link that could not be failed), or an analysis that was not evaluated (such as BGP effects at a time without full BGP history, or the BGP traffic of a change whose traffic volume Osprey cannot know, such as a hot-potato exit change, or a failed BGP session whose interface has no traffic measurement yet; a session measured at 0 bit/s moves nothing and needs no estimate). The counts are valid for the part that was evaluated. Zero isolated devices is then not a statement about the whole scenario.
- **Too large to compute in full** — on a very large network, one evaluation can need more memory than the server allows a single request. Osprey then leaves out the path changes or the traffic estimate, computes the rest, and the notes name what was left out and how large it would have been. The **Paths Changed** card shows **—** when the path changes were not computed. Fewer changes in the scenario do not help; a smaller protocol instance does.
- **No topology recorded at the selected time** — the isolated-devices, paths-changed and SPOF cards are replaced by **Isolated devices, changed paths and SPOFs were not evaluated: no topology was recorded at this time.** No zero is shown for what was not evaluated; the rest of the result stays.
- **Previous result — recalculating for the current inputs** — you changed the scenario, the time, or a setting, or the network changed, and the new result is not in yet. What you see still belongs to the earlier inputs. On the canvas, isolated devices of a previous result have a dashed outline.

The BGP card follows the same rule. A BGP session discovered only through SNMP (BGP4-MIB) gives Osprey no routing table to compute the impact of its failure: when every failed session is such a session, the card says **prefix impact not evaluated** instead of showing counts, and when some are, its counts carry an asterisk. The Assessment tab leaves such sessions out of the BGP peer table and says how many. When a session's failure leaves prefixes unreachable, the tab also says how many of them have a path on another router without a known iBGP session to carry it, and how many eBGP sessions Osprey cannot see into. Opened, the card also says what its counts rest on:

- **A path of another router.** When a router loses its own path, a path that another router of the AS learned from its eBGP neighbor is an alternative only if an iBGP session can bring it there. The card says how many prefixes move to such a path over an iBGP session between the two routers, and how many reach the router only through other routers, such as a route reflector both have a session with. For the second group it is assumed that those routers pass the path on.
- **Unreachable, with a path elsewhere.** When, with the failed sessions down, no iBGP session that Osprey knows brings another router's path to the router that lost its own, the prefix is shown as unreachable and the card says how many such prefixes there are. There are two ways to get there. The iBGP session that would bring the path is itself part of the failure: the routers are then cut off from each other in BGP, and the count is what the failure does. Or Osprey knows no such session: where the iBGP sessions of a router are not monitored, Osprey reports the prefix as lost and tells you a path exists elsewhere, rather than showing a move it cannot know happens. Monitor the iBGP sessions (BMP or SNMP on both routers) to have them counted.
- **Unreachable, with sessions Osprey cannot see into.** **Unreachable** means that none of the paths Osprey sees reaches the router: when eBGP sessions of the AS are known through SNMP only, the card says how many, because a prefix may still have a path on one of them. For a simulation at a time in the past that number is not recorded, and the card says so.
- **Prefixes the router originates itself.** A router keeps a prefix it announces itself whatever session fails. Osprey recognizes this where another router of the AS received the prefix from it without any AS in the path, or where a monitored router of a neighboring AS received it over eBGP with only the router's own AS in the path, and leaves such prefixes out of the count; the card says how many. The second form is not used when the router also holds a path it could have announced that way: one from another router of its AS without any AS in the path, or one with private AS numbers only.

A failure reaches every router that held the lost path, and the card says who:

- **Both routers of an iBGP session.** An iBGP session is down at both of its routers, whichever of the two you picked. The card lists the session as each router reports it and marks the one you did not pick **other end**; what both routers lose is counted. If the other router is known through SNMP only, the card says that what it loses cannot be computed; if Osprey monitors no session of that router, it says how many session ends are left out.
- **Routers that held a copy.** When a router loses the path it learned from its eBGP neighbor, the other routers of the AS lose the copy they learned from it over iBGP. They are counted, and the card says how many of the lost best paths were such copies. The same holds for a copy that a failed iBGP session cuts off from the router it comes from.
- **A router that fails.** A node failure takes the router's BGP sessions down at the other routers too, and the card reports what the surviving routers lose. The best paths of the failed router itself are not counted as lost prefixes, since a router that is down routes nothing; the card says how many it held.
- **Per router** lists, for each router, the best paths it loses, how many leave it without a path, and how many prefixes were left out because it originates them. **Sessions that hold a path elsewhere** names, by router and peer address, the sessions behind *Unreachable, with a path elsewhere*.

Because every router counts, a prefix that two routers lose is counted twice, and the card says so when more than one router is affected.

Three limits remain. The answer is about the AS of the failed session: what the routers of the neighboring AS lose over an eBGP session is not shown, and a neighboring AS that would offer a new path after the failure is not foreseen. **Unreachable** is a statement about BGP: where routers redistribute between BGP and an IGP, a prefix without a BGP path can still be routed. And when a router fails that originates prefixes, routers that learn them only through a route reflector Osprey does not monitor are not found; the card says when that applies.

Two bounds work the same way: a node failure fails at most 1000 BGP sessions of the router, and the BGP peer assessment reads at most 10000 sessions of an AS. The card or the tab says how many sessions lie beyond a bound. The node failure does not fail them, but a peer failure you add for one of them does; the assessment does not assess them.

A topology change in the network during a live simulation starts a new evaluation, so the result follows the network you are simulating on, and a path open in the Route Path panel is recomputed on the same topology. The canvas itself does not follow live changes while Simulation is active.

#### Simulation Paths Tab

Open **Tools > Simulation > Paths** to compare baseline and simulated routes. Use the category filters to inspect broken, increased-cost, decreased-cost, new, or rerouted paths. Compare the hop list and cost, and note any hypothetical elements marked **[SIM]**.

An empty list has four meanings, and the tab names the one that applies: the scenario was not evaluated, the path changes were not computed because the calculation was too large for one request, no path changed for the part of the scenario that was evaluated, or no path changed.

The tab lists at most 1000 paths, and fewer when they are very long, as on a large ring. When more changed, it lists those with the most impact: lost paths first, then new ones, then the largest change of cost. It says how many were found, for example **5234 path changes found; the 1000 of most impact are listed**. The **Paths Changed** count on the Impact tab is the number found.

Read the path explanation when data is incomplete. OSPF and IS-IS use the changed topology model. EIGRP can use recorded installed alternatives but does not predict a new DUAL calculation. In Time Travel, those alternatives retain the coverage and sample time of the historical data.

#### Simulation Assessment Tab

Open the **Assessment** tab in the simulation panel to run a batch assessment (administrators and engineers). This iterates every link or every node in the topology, simulates individual failure for each, and shows which devices become unreachable (isolated from the network). **BGP Peers** does the same for every BGP session and counts the prefixes left without a surviving path.

Only failures with an impact are listed; a link or node whose failure isolates no device is not shown. The header gives both numbers, for example **2 with impact of 14 assessed**. Click any row to expand it and see the names of the unreachable devices.

Read an empty table as what it is. **None of the 14 single link failures assessed isolated a device** is the outcome of those fourteen failures on this topology. It is not a statement that the network is fully redundant: failures of two elements at once, shared-risk groups, and capacity are not part of this assessment. **Nothing was assessed** means exactly that; a notice gives the reason when there is one, such as BGP history that does not cover the selected time. At a time for which no topology was recorded, the table says **Nothing was assessed: no topology was recorded at this time**; with areas left out, the outcome adds that the assessment covers only the areas with a snapshot at that time.

When the scenario holds changes, link and node failures are assessed on top of them, and a line above the table says so: **Assessed with the scenario applied**, or **Assessed with part of the scenario applied** with the changes that were left out. If none of the changes could be applied, the tab shows **Scenario not evaluated** and no table. The BGP peer assessment does not use the scenario; the tab states that its table describes the network without it.

A BGP peer assessment reads up to 10,000 sessions per AS. If more sessions
exist, the notice tells you how many were left unexamined. The table then
covers only part of the network.

Results are displayed in a sortable table. Click column headers to sort by devices lost or entity name. Use **Export CSV** to download the table for offline analysis.

On a large network the table lists at most 1000 rows by default, those with the most impact, and says how many rows with impact were found. An expanded row names at most 100 unreachable devices and ends with **+N more** for the rest; the count in the row always covers every device. The CSV holds the same rows and names.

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

4. Open the **Paths** tab to compare original vs. new path costs. It lists pairs of routers of which at least one is at the change: an end of the link, or a neighbor of the failed router. Losing one of several equal-cost paths or parallel links is listed only when the path itself moves to other routers. To see what the change does to a path between two other routers, select that path on the canvas.
5. Right-click another link and select **Change Cost...** to test a traffic engineering adjustment.
6. Open the **Assessment** tab to run a batch analysis of all links and identify the most critical failure points.
7. Right-click a device and select **Add Hypothetical Link...** to test adding redundancy.
8. Right-click empty canvas space and select **Add Hypothetical Router...** to model a planned new device. Connect it with hypothetical links to evaluate the routing impact.
9. Use **Undo** in the Mutations tab to step back through changes.
10. Click **Go Live** to return to the live topology.

> **Tip**: Simulation is useful for pre-validating maintenance plans. Before shutting down a link for maintenance, simulate the failure to verify that all devices remain reachable, that traffic redistribution stays within capacity, and that no new single points of failure are created. Use the batch assessment to identify the network's most critical links before they become a problem. For incident post-mortems, combine Simulation with Time Travel to replay a past outage and test whether proposed topology changes would have prevented the impact.
