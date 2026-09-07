## 4. The Topology Canvas

The topology canvas shows devices as nodes and routing adjacencies as links. Select areas in the sidebar to choose what to display. Changes arrive automatically: affected elements briefly flash, and a notification summarizes the update.

![The topology canvas: routers coloured by area, the minimap bottom-right, and the bottom bar with layout selector, overlay pills and topology counts](images/ug-07-canvas.webp)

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

### Hiding Nodes

You can hide devices from the canvas:

- **Right-click > Hide**: Hides a single device.
- **View > Filters > Hide Leaf Nodes**: Hides devices with one or fewer links.
- **View > Filters > Hide Failed Nodes**: Hides isolated/unreachable devices.
- **View > Filters > Hide Unconnected**: Hides devices with zero connected edges.
- **View > Filters > Vendor**: Filter to show only a specific vendor. A submenu lists all discovered vendors; select one, or choose "All Vendors" to reset.
- **View > Filters > Role**: Choose **ABRs Only** or **ASBRs Only**. Select **All Roles** to reset.
- **View > Filters > Unhide All**: Resets all filters at once (also available in the bottom bar).

Hidden nodes are indicated by an "Unhide (N)" badge in the bottom bar. Click it to restore all hidden nodes.

### Collectors on the Canvas

Osprey's own recorder nodes are **hidden by default**. To show them, clear **View > Filters > Hide Recorders**. They appear as muted, dashed nodes near their monitored routers.

Recorder tunnel links are displayed as up and excluded from ordinary link-failure diagnostics. Use the recorder's sidebar status to assess collection health. Recorder nodes are also excluded from the license count and device diagnostics.

### Area Boundaries

Toggle **View > Area Boundaries** to draw colored translucent hull overlays around each OSPF area's or IS-IS level's devices, visualizing area containment. The hulls automatically redraw as you pan, zoom, or move nodes. This setting persists across sessions via user settings.

### Grid Background

Toggle **View > Grid** to show a dot-grid background on the canvas. This is a visual aid for manual node placement and works independently of the snap-to-grid feature in the bottom bar.

### Area Cloud Overview

When viewing large multi-area topologies, Osprey can display an aggregated "cloud view" that shows each area as a stylized cumulus cloud instead of rendering every individual device. This provides a high-level overview of inter-area connectivity without overwhelming the canvas with hundreds of nodes.

**Activating cloud view:**

- **Automatic**: When 10 or more areas are checked in the sidebar, cloud view activates automatically. The threshold is configurable via **Admin > System Settings > Display > Area cloud auto-threshold**.
- **Manual**: Toggle **View > Area Cloud Overview** or click the cloud icon in the toolbar to switch between cloud view and full topology.
- **Per-user preference**: Your explicit toggle overrides the auto-threshold until you reset it.

**Cloud appearance:**

- Each area appears as a colored cumulus cloud shape, sized proportionally to its device count (200-440px based on log scale).
- The cloud label shows the area ID, device count, and alert count (if any).
- Cloud border style indicates area type: solid for normal areas, dashed for stub, dot-dash for NSSA, long-dash for totally stubby.
- Health status is indicated by border color: green (healthy), yellow (warning), red (critical).

**Inter-area edges:**

- Bundled edges connect clouds that share ABRs. Edge thickness scales with the number of ABRs.
- Hover an edge to see the connected areas and ABR count.
- Virtual link edges are labeled "VL" with a distinctive style.

**ABR nodes:**

- ABRs appear as smaller nodes between the clouds they connect.
- ABR labels show hostname (or router ID if no hostname).
- ABR role badges indicate: ABR, ASBR, L1/L2, or combined roles.

**Interacting with clouds:**
| Action | Result |
|--------|--------|
| **Single-click** | Opens the Area Detail Panel showing device/link counts, health, alerts, and connected ABRs |
| **Double-click** | Expands the cloud in place, revealing all devices inside with animated transition |
| **Right-click** | Context menu: Expand/Collapse, Open Detail Panel, Hide Area, Open LSDB |
| **Hover** | After a short, deliberate pause, shows a popup with area stats: devices, intra-area links, inter-area edges, ABRs, alerts (hidden while a context menu is open) |

**Expanded clouds:**

- When you double-click a cloud, it expands to show the area's devices rendered inside a dashed hull boundary.
- The cloud background fades out and child nodes fade in over 250ms (two-phase animation).
- Double-click again to collapse back to the cloud view.
- Use the context menu's "Collapse area" or press **Escape** to collapse all expanded areas.
- Expansion state is preserved while in cloud view but resets when switching to full topology.

**Performance:**

- Animations are skipped when more than 3 areas are expanded simultaneously.
- Osprey respects your browser or operating system preference for reduced motion.

**Accessibility:**

- Full keyboard navigation: Tab through clouds, Enter to expand/collapse, Space to open panel, Escape to collapse all, Arrow keys to navigate between clouds.
- Screen reader accessible with ARIA labels: "Area {label}, {count} devices, health {status}, {n} alerts".
- Focus indicators appear as visible borders around the focused cloud.

**In time travel:** clouds show device and link counts from the selected time's snapshots. Alert and incident counts follow their recorded active periods. An area without a snapshot at that time appears empty; that alone does not prove the area did not exist.
