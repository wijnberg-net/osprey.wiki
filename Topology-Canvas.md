## 4. The Topology Canvas

The topology canvas shows devices as nodes and routing adjacencies as links. Select areas in the sidebar to choose what to display. Changes arrive automatically: affected elements briefly flash, and a notification summarizes the update.

![The topology canvas: routers colored by area, the minimap bottom-right, and the bottom bar with layout selector, overlay pills and topology counts](images/ug-07-canvas.webp)

### Navigation

| Action | How |
|--------|-----|
| **Pan** | Click and drag on empty canvas |
| **Zoom** | Mouse wheel (scroll up = zoom in) |
| **Zoom in/out** | Click the +/- icons in the menu bar (top-right) |
| **Node/label size** | Click the circled ⊖/⊕ icons in the menu bar (top-right, left of search). Shrinks or enlarges all node icons and labels **in place** — positions and zoom stay put, so shrinking frees up room on the links for cost, interface and IP labels. Also available under **View > Size** as **Size Down**, **Size Up**, and **Size Reset** (restores 100%). |
| **Fit to screen** | Click the fit-to-screen icon in the menu bar (top-right) |
| **Select device** | Left-click a node (opens Node Detail Panel) |
| **Select link** | Left-click an edge (opens Link Detail Panel) |
| **Context menu** | Right-click a node or link |
| **Search** | Ctrl+K / Cmd+K (or Tools > Search) |
| **Deselect** | Left-click empty canvas (deselects; panels remain open) |
| **Return to dashboard** | Topology > Dashboard |
| **Refresh topology** | Topology > Refresh |
| **Export** | Topology > Export as PNG or Topology > Export as SVG. Exports use the current theme background color. If the grid is enabled (View > Grid), it is included in the export. |

### Selecting an Area

Use the **sidebar** (left panel) to navigate the hierarchy. Click an area (OSPF area or IS-IS level) to load its topology on the canvas. You can check/uncheck multiple areas within the same protocol instance to view them together. IS-IS levels appear in the sidebar as "Level 1" and "Level 2" instead of dotted-decimal area IDs.

The sidebar is resizable -- drag its right edge. Toggle it via **View > Sidebar**.

### Context Menu (Right-Click)

Right-click a device for its context menu. What it offers depends on the device, your role, and whether you view the live network:

![The node context menu, grouping the per-device actions under section headers](images/ug-08-context-menu.webp)

**Inspect**:

| Action | Description |
|--------|-------------|
| Inspect | Open the Node Detail Panel |
| Show events | Open Activity Tray filtered to this device |
| Show routing table | Open the IGP routing table viewer for this device (OSPF, IS-IS or EIGRP routes, labeled in each area's own vocabulary) |
| Show neighbors | Open the Neighbor Table panel for this device |
| View timeline | Open chronological event history for this device |
| SPF tree from here | View the Dijkstra shortest-path tree rooted at this device (see [SPF Tree](Device-and-Link-Inspection#spf-tree)). A device in several areas offers a choice of area |
| EIGRP topology from here | On a device that runs EIGRP: its EIGRP neighbors, on a panel of its own |

**Routing**:

| Action | Description |
|--------|-------------|
| Set as route source | Mark as SPF path source (green highlight) |
| Set as route destination | Mark as SPF path destination (red highlight) |

**Layout** submenu (applies to all selected devices when you selected more than one):

| Action | Description |
|--------|-------------|
| Hide [device name] | Remove from the canvas. **Unhide (N)** in the bottom bar and **View > Filters > Unhide All** bring it back |
| Re-layout neighbors | Reapply layout to this device and its direct neighbors using the fCoSE algorithm. If multiple nodes are selected, this becomes "Re-layout N selected" and applies to all selected nodes. |
| Rotate right / Rotate left | With several nodes selected: turn the selection 90 degrees |

**Icons** submenu:

| Action | Description |
|--------|-------------|
| Change icon... | Override this device's icon from the Icon Library |
| Reset icon | Revert to the default icon for this device type |

**Connect**:

| Action | Description |
|--------|-------------|
| SSH to [device name] | Open an SSH terminal session to this device (administrators and engineers only; live mode, enabled SSH proxy and IPv4 router ID required) |

**Export** submenu (when one or more nodes are selected; with one, it carries the name of the device):

| Action | Description |
|--------|-------------|
| Export N selected > PNG image | Export selected nodes and mutual edges as a PNG image |
| Export N selected > SVG image | Export selected nodes and mutual edges as a vector SVG |
| Export N selected > Visio diagram | Export selected nodes and mutual edges as a .vsdx file |

**Danger zone** (below a separator):

| Action | Description |
|--------|-------------|
| Delete [device name] | Permanently remove the device from the topology. Administrators and engineers only; enabled only when the device is stale or all its connected links are down. Requires confirmation. |

Right-click a link for:

| Action | Description |
|--------|-------------|
| Inspect link | Open the Link Detail Panel |
| Show events | Open Activity Tray filtered to this link |
| View timeline | Open chronological event history for this link |
| Traffic: [interface] | Open the traffic graph of the interface at that end, when it is known |
| Delete link | Permanently remove the link. Administrators and engineers only; enabled only when the link is down or stale. Requires confirmation. |

### Layout

Osprey uses force-directed layout by default. The **bottom bar** contains the layout toolbar on the left side and status indicators on the right side.

**Layout algorithm dropdown** (four options):

- **Force-Directed** (default): Automatically spreads devices according to their connections.
- **Geometric**: Places devices on a grid with right-angle connections.
- **Octilinear**: Similar to Geometric, with 45-degree diagonals allowed.
- **Circle**: Arranges devices in a circle.

**Layout actions** in the bottom bar:

- **Re-layout** runs the selected algorithm again.
- **Layout picker** opens the shared library. The same layouts are available whether you open one area, a whole network, or several networks together. Existing layouts appear here too. The owner's name helps distinguish layouts with the same name.
- **Save** updates your active layout. Administrators can also update another user's layout. For everyone else, Save asks for a name and creates a separate copy. A warning dot means there are unsaved changes.
- The arrow beside Save offers **Save as new layout...** and **Revert to saved positions**. Saving from a smaller selection preserves the saved positions and hidden nodes outside that selection. Save as also preserves these when copying an existing layout, and never overwrites a layout just because its name matches.

A layout saves node positions, zoom and pan, hidden nodes, and node/label size. Dragging a node or changing its size marks the active layout as modified.

**Snap-to-grid**: Enable the "Snap" checkbox in the bottom bar to lock dragged nodes to a grid. Choose grid spacing (10px, 20px, or 40px) from the adjacent dropdown.

Drag nodes to adjust their position, then save when you are happy with the arrangement.

#### Share a Standard Layout

1. Arrange the topology and choose **Save as new layout...**. Give the layout a name that tells colleagues what it is for.
2. An administrator can open the layout picker and click the star, **Set as shared default**.
3. Other users can select it from the same library. It opens automatically for users who have not chosen a layout themselves. Choosing another layout changes only their own selection.

The shared default is marked **(default)**. Changing networks or areas does not change your chosen layout. Devices with saved positions keep them; devices the layout does not cover receive an initial position that you can adjust.

#### Delete or Restore a Layout

The owner or an administrator can click the **X** beside a layout. Osprey asks for confirmation, then moves it to **Deleted layouts…** in the same picker. Other users can no longer select it.

To recover it, open **Deleted layouts…** and click **Restore** beside its name. Owners can restore their own layouts; administrators can restore any layout. Positions and other saved settings are preserved. If its name has been reused, the recovered layout gets a distinct name. Restoring does not replace the current shared default; an administrator can set it as the default again.

Deleted layouts stay recoverable without a database restore. This applies to deletions made with this feature; it cannot recover layouts permanently deleted by older versions.

### MiniMap

A minimap overlay appears in the bottom-right corner of the canvas when enabled. It shows a bird's-eye view of the entire graph with:

- Colored dots for nodes (blue for normal, orange for ABRs, red for down devices)
- Gray lines for edges
- A blue rectangle indicating the currently visible viewport area

Click or drag on the minimap to pan the main canvas to that location.

### Node Appearance

A node's icon indicates its role: router, ABR/L1L2, ASBR, combined role, or recorder. Its label follows **View > Node Labels**. Color follows **View > Color**; built-in icons adapt to area colors.

Use **View > Size** or the circled **⊖/⊕** buttons to change icon and label size without moving nodes. Smaller icons leave more room for link labels. The size is saved with a layout; without an active layout it returns to 100% after reload.

Stale devices are dimmed. Devices affected by a topology update flash briefly.

### Link Appearance

| Appearance | Meaning |
|---|---|
| Solid line | The link is up. |
| Dashed red | The link is down. For a merged link, every member protocol is down. |
| Dashed in the normal area color | A merged link is degraded: some protocols are down, while others remain up. |
| Dashed and dimmed | The link's area data is stale. A merged link is dimmed only when all of its contributing areas are stale. |

Use **View > Link Labels** to show costs, interface names, or addresses. Asymmetric costs show both directions. Large IS-IS metrics are abbreviated, such as **10K** or **1.2M**.

When SNMP identifies the same physical interface for several protocol links, Osprey merges them into one slightly thicker edge. A suffix such as **[2P]** identifies multiple protocol instances; **[L1L2]** identifies both levels of one IS-IS instance. Hover or open link details to compare each protocol's cost and state. Without the required interface mapping, links remain separate.

### Collectors on the Canvas

Osprey's own recorder nodes are **hidden by default**. To show them, clear **View > Filters > Hide Recorders**. They appear as muted, dashed nodes near their monitored routers.

Recorder tunnel links are displayed as up and excluded from ordinary link-failure diagnostics. Use the recorder's sidebar status to assess collection health. Recorder nodes are also excluded from the license count and device diagnostics.

### L2 Topology Overlay

The L2 toggle button in the toolbar renders discovered switches and L2 adjacencies on the topology canvas as an overlay alongside the L3 IGP topology (OSPF or IS-IS).

**What it shows:**

- **L2 switches** appear as dashed-border nodes, positioned near their connected L3 routers.
- **L2 links** appear as dashed gray edges between switches and between switches and routers.
- **Router-to-router L2 edges** are suppressed -- only edges to L2-only devices are shown (avoids duplicating the existing OSPF links).

**Interaction:**

- Click an L2 edge to open the **L2 Link Detail Panel**, showing LLDP/CDP adjacency details, capabilities, and protocol.
- Where parallel L2 links are grouped under a **LAG** marker, click it to inspect the member links and ports. The grouping does not by itself prove that the devices have configured a port channel.
- Right-click context menu guards prevent actions that do not apply to L2-only devices (RIB, SSH, SPF tree).
- L2 topology auto-refreshes via WebSocket when changes are detected.

### Area Cloud Overview

When viewing large multi-area topologies, Osprey can display an aggregated "cloud view" that shows each area as a stylized cumulus cloud instead of rendering every individual device. This provides a high-level overview of inter-area connectivity without overwhelming the canvas with hundreds of nodes.

Clouds stand for the areas of one routing process: the one of which you last checked an area. Devices of the other checked processes keep their normal place on the canvas.

**Activating cloud view:**

- **Automatic**: When 10 or more areas are checked in the sidebar, cloud view activates automatically. The threshold is configurable via **Admin > System Settings > Display > Area Cloud Auto-threshold**.
- **Manual**: Toggle **View > Area Cloud Overview** or click the cloud icon in the toolbar to switch between cloud view and full topology.
- **Per-user preference**: Your explicit toggle overrides the auto-threshold until you reset it.

**Cloud appearance:**

- Each area appears as a colored cumulus cloud shape, sized proportionally to its device count (200-440px based on log scale).
- The cloud label is the area's name, or its area ID. Hover the cloud for its counts.
- Cloud border style indicates area type: solid for normal areas, dashed for stub, dot-dash for NSSA, long-dash for totally stubby.
- A colored glow around the cloud shows its health: yellow for a warning, red for critical, gray for unknown. A healthy area has no glow.

**Between the clouds:**

- One line stands for all links between two clouds. With more than one link it carries the number, such as **3×**.
- An area border router belongs to one cloud: that of the backbone when the backbone is checked. The line from that cloud to another area is made of the links it has in that area.
- When one of the two clouds is expanded, you see the links themselves, with their labels.

**Interacting with clouds:**
| Action | Result |
|--------|--------|
| **Single-click** | Opens the Area Detail Panel showing device/link counts, health, alerts, and connected ABRs. Health is a warning when no recorder updates the area any more, and **unknown** when no router is known in it |
| **Double-click** | Expands the cloud in place and shows the devices inside |
| **Right-click** | Context menu: **Expand area** or **Collapse area**, **Open area detail panel**, **Hide this area**, and for OSPF **Open LSDB Browser**. **Unhide** in the bottom bar brings a hidden area back |
| **Hover** | After a short, deliberate pause, shows a popup with area stats: devices, intra-area links, inter-area edges, ABRs, alerts (hidden while a context menu is open) |

**Expanded clouds:**

- When you double-click a cloud, it expands to show the area's devices rendered inside a dashed hull boundary.
- Double-click its border, its label or a device inside it to collapse it again, or use **Collapse area** in the context menu.
- With the keyboard focus on a cloud, **Escape** collapses all expanded areas.
- Expansion state is preserved while in cloud view but resets when switching to full topology.

**Accessibility:**

- Full keyboard navigation: Tab through clouds, Enter to expand/collapse, Space to open panel, Escape to collapse all, Arrow keys to navigate between clouds.
- Screen reader accessible with ARIA labels: "Area {label}, {count} devices, health {status}, {n} alerts".
- Focus indicators appear as visible borders around the focused cloud.

**In time travel:** clouds show device and link counts from the selected time's snapshots. Alert and incident counts follow their recorded active periods. An area without a snapshot at that time appears empty; that alone does not prove the area did not exist.

### Topology Export

Open the **Topology** menu to export the canvas as PNG, SVG, or Visio. You can also export a selection from the [context menu](#context-menu-right-click).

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

Generates a native Microsoft Visio (.vsdx) file that reproduces the on-screen topology almost exactly (background and grid excluded). In time travel the file holds the topology of the chosen time, which is in its name. When an export fails, a message at the bottom of the map says why.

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
