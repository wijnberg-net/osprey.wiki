## 5. View Controls

All view settings are accessed from the **View** menu in the menu bar.

![The View menu open, listing Renderer, Node Labels, Link Labels, Color, Theme, Icons, Filters, Size, and the Grid, Area Boundaries, Area Cloud Overview, L2 Devices, Sidebar and Activity toggles](images/ug-09-view-menu.webp)

### Renderer preference

Open **View > Renderer** to choose how Osprey draws the topology:

- **Canvas** is the default and recommended option.
- **WebGL — Beta (not recommended)** is experimental. Some status indicators and
  path markings may be missing, icons may be less sharp, and labels may briefly disappear.

To switch, select an option, save any layout or form changes, then reload the
browser tab. The new renderer takes effect after the reload.

Osprey remembers your choice for your account in this browser, including new
tabs and future visits. Tabs that are already open apply the change when you
reload them. Other users, browsers and devices keep their own preference.

### Cloud View Toggle

Toggle **View > Area Cloud Overview** to switch between cloud view (aggregated areas) and full topology (all devices). See [Area Cloud Overview](Topology-Canvas#area-cloud-overview) in Section 4 for details. The toggle state persists across sessions. When auto-activated by threshold, you can manually toggle off to see the full topology.

![Area cloud overview: each OSPF area drawn as one colored cloud around the backbone area 0.0.0.0, with the inter-area link count on each connection](images/ug-10-area-clouds.webp)

### Node Labels

| Mode | Shows |
|------|-------|
| System Default | Uses the admin-configured display name mode (see Admin > System Settings > Display) |
| SNMP Hostname | Device hostname from SNMP sysName |
| DNS Hostname | Reverse DNS (PTR) name |
| Router ID | OSPF router ID (IPv4 address) or IS-IS system ID (XXXX.XXXX.XXXX) |
| Hostname (IP) | Hostname with router ID in parentheses |
| Area ID | OSPF area ID for the device's primary area |
| No Labels | Hides all node labels |

### Link Labels

Three independent toggles (can be combined):

- **Cost**: IGP metric cost (forward/reverse if asymmetric). OSPF cost or IS-IS wide metric. When OSPFv2 and OSPFv3, or the two IS-IS levels, have different costs on the link, each is named, such as `v2 10 · v3 1`.
- **Interface Names**: SNMP-discovered interface names (abbreviated, e.g., `Gi0/0/1`).
- **IP Addresses**: Endpoint IPs with CIDR notation.

### Color Modes

| Mode | Description |
|------|-------------|
| By Area | Each OSPF area or IS-IS level gets a distinct color. Builtin pack icons are recolored to match; imported packs keep original colors. Edges always colored by area. |
| By Metric Cost | Gradient from green (low cost) to red (high cost) |
| By Utilization | Heatmap based on SNMP traffic data (green 0% to yellow 50% to red 100%) |
| No Color | All nodes/links use default neutral styling |

Utilization coloring requires SNMP targets to be configured and polling. It auto-refreshes every 15 seconds. A port whose counters were not read at the last two polls does not count: a link with no other measurement keeps the color of one without data. In time travel it is unavailable: the canvas drops the coloring entirely rather than painting live rates onto a historical topology — blank means *not available at that time*, not zero traffic.

### Themes

Osprey supports twelve color themes. Select via **View > Theme**:

| Theme | Description |
|-------|-------------|
| **Dark** | Default dark theme |
| **Midnight** | Deep desaturated blue-gray with steel teal accent |
| **Morning** | Soft warm light with sunrise palette |
| **Solarized** | Low-contrast Solarized scientific palette |
| **Gruvbox** | Retro warm earth tones |
| **Warm Slate** | Muted warm-gray professional theme |
| **Miami** | Vibrant 1980s pink and teal |
| **Horizon** | Warm neutral light with professional blue accent |
| **Alphabet** | Light sky-blue blueprint |
| **Daylight** | Bright light theme for high-ambient environments |
| **Sakura** | Soft pink cherry-blossom light theme |
| **High Contrast** | Maximum contrast for accessibility (WCAG AAA) |

The canvas, panels, and terminal all follow the selected theme.

### Icon Packs

Choose a pack under **View > Icons**:

| Pack | Appearance |
|---|---|
| **Clarity** (default) | Flat router symbols with separate role badges. |
| **Industrial** | Traditional network-equipment symbols. |
| **Osprey 3D** | Shaded router and switch icons, with a symbol for each role. |
| **Imported packs** | Custom icons imported from Visio `.vssx` stencils. |

**Area coloring**: All three builtin packs recolor icons by OSPF area or IS-IS level — Clarity and Industrial substitute their brand color, Osprey 3D tints the face of its pucks. Imported packs preserve their original brand colors on the canvas — only edges are colored by area.

The selected icon pack, per-device-type defaults, and per-device icon overrides are all carried into Visio exports — the exported .vsdx matches the canvas appearance.

#### Importing Custom Icon Packs (Admin)

1. Open **View > Icons > Icon Library...**.
2. Click **"Import Stencil"** in the Icon Library panel.
3. Select a `.vssx` Visio stencil file. The file is uploaded and each master shape is converted to SVG.
4. The new pack appears in the **View > Icons** submenu and can be selected immediately.

Vendor stencils from Cisco, Juniper, Arista, Fortinet, and others are supported. Both geometry-based shapes and EMF-embedded icons are converted.

#### Assigning Icons to Roles

To set defaults for an imported pack, open **Icon Library**, select a role (**Router**, **ABR**, **ASBR**, **ABR+ASBR**, or **Switch**), then click an icon. **Unassign** removes a role assignment. To use the same artwork for a second role, duplicate the icon and assign the copy. Administrators can delete imported packs from the library; this removes the pack, not just its selection on your canvas.

#### Per-Device Icon Overrides

Right-click any device on the canvas to access icon overrides:

- **Change icon...** — Opens the Icon Library panel. Select any icon from any pack to override this device's icon.
- **Reset icon** — Removes the per-device override, reverting to the pack's default icon for this device type.

Overrides are stored in your user settings and persist across sessions.

### Hiding Nodes

You can hide devices from the canvas:

- **Right-click > Hide**: Hides a single device.
- **View > Filters > Hide Leaf Nodes**: Hides devices with at most one neighbor. Several links to the same neighbor count once, and a recorder is no neighbor.
- **View > Filters > Hide Failed Nodes**: Hides isolated/unreachable devices.
- **View > Filters > Hide Unconnected**: Hides devices without a neighbor.
- **View > Filters > Vendor**: Filter to show only a specific vendor. A submenu lists all discovered vendors; select one, or choose "All Vendors" to reset.
- **View > Filters > Role**: Choose **ABRs Only** or **ASBRs Only**. Select **All Roles** to reset.
- **View > Filters > Unhide All**: Switches all filters off, brings back every hidden device and area, and shows the recorders.

A filter also applies to devices that appear later, for example when you check another area or open an area cloud. The clouds themselves stay. A saved layout keeps what you hid yourself, not what a filter hides. While devices are hidden, the bottom bar shows **Unhide (N)**. Click it to switch the filters off and bring them back; recorders stay as they were.

### Area Boundaries

Toggle **View > Area Boundaries** to draw colored translucent hull overlays around each OSPF area's or IS-IS level's devices, visualizing area containment. The hulls automatically redraw as you pan, zoom, or move nodes. This setting persists across sessions via user settings.

### Grid Background

Toggle **View > Grid** to show a dot-grid background on the canvas. This is a visual aid for manual node placement and works independently of the snap-to-grid feature in the bottom bar.

### Panel Toggles

The View menu also contains toggles for UI panels:

- **Grid**: Show/hide the dot-grid background.
- **Area Boundaries**: Show/hide colored area hull overlays.
- **L2 Devices**: Show/hide the L2 topology overlay (only appears when L2 data is available).
- **Sidebar**: Show/hide the left hierarchy navigation panel.
- **Activity**: Show/hide the activity tray (events, alerts, logs).

### Panel Management

Detail views, reports, tools, and terminals open as floating panels. You can keep several visible while working with the canvas.

**Key behaviors:**

- **Multiple panels**: Up to 3 panels can be open at once. Opening a 4th panel automatically minimizes the least-recently-used panel to make room. Up to 16 total panels (open + minimized) are tracked; exceeding this limit auto-closes the oldest minimized panel.
- **Title bar**: Every panel has a title bar with the panel title, a minimize button, and a close button. Drag the title bar to reposition the panel.
- **Minimize / Restore**: Click the minimize button (or press Escape) to collapse a panel to a compact pill in the **pill bar** at the bottom of the screen. The panel keeps its scroll position, column settings, and form input. Click the pill to restore the panel to its previous position and size.
- **Resize**: Drag any edge or corner of a panel to resize it (dual-edge handles). Each panel type has its own minimum size constraint.
- **Z-ordering**: Click any panel to bring it to the front. Panels maintain a stacking order; the most recently interacted panel is always on top.
- **Cascade positioning**: New panels spawn at the right edge of the viewport and cascade leftward with 24px offsets, avoiding overlap with the sidebar and previously opened panels.

**Keyboard shortcuts:**

| Shortcut | Action |
|----------|--------|
| `Escape` | Minimize the focused panel |
| `Shift+Escape` | Close the focused panel |
| `Ctrl+Shift+M` | Minimize all open panels (clear the canvas) |
| `Ctrl+Shift+R` | Restore all minimized panels |

The same controls apply to report panels, device and link details, terminals, path details, traffic graphs, and the Icon Library.

#### Help without losing your place

Question-mark buttons explain a field, column or method. Click or tap
one, or focus it and press Enter/Space. Longer explanations open inside the
panel. Escape
closes the help before affecting the panel. Your input is preserved.

Shortened values are not help: hover or focus the value itself to read its full
text in a selectable balloon, or hold it on touch. The same applies to exact
timestamps behind relative ages and full software banners. A fully visible
value with no additional detail does not add another keyboard stop.

Action buttons show a short description on hover or keyboard focus. On touch,
hold the control to read the description; a normal tap still performs its
action. Warnings, required formats and limitations of a result stay visible
without opening help.

Help does not resize the window. Scroll inside the panel, or resize it yourself.
System Settings stacks its fields and changes to horizontal section navigation
when space is narrow. Topic links open this guide in a separate tab, using your
current theme, so you can consult a procedure without leaving your work.

### Activity Tray

The Activity Tray is a collapsible panel anchored to the bottom-left of the screen. It provides real-time visibility into topology events, alerts, and application logs. Resize it vertically by dragging its top edge.

The tray has two tabs for all users, and a third admin-only tab:

- **Events**: Live topology events (device/link additions, removals, state changes) and correlated incidents. The open list is read again every 15 seconds; an older page stays as it is. The events of an incident are told by its card. With a filter on a type, an entity or a router, the list shows every matching event by itself and no incident cards. A filter on a router includes the events of its links.
- **Alerts**: Currently firing and acknowledged alerts with severity badges. Acknowledge or resolve alerts directly from this tab.
- **Logs** (admin only): Real-time application log viewer streaming logs from all Osprey services (engine, API, collector-manager, SNMP poller, recorders). Includes level filtering (debug/info/warn/error), service filtering, and text search. Consecutive identical log messages are collapsed with a "(message repeated N times)" counter to reduce noise. Auto-scroll can be toggled on/off.

> **Tip**: The Logs tab replaces the need for `journalctl` for day-to-day operational debugging directly from the browser.

#### What the events are about

The event list can be filtered on type; the types are grouped by what they are about.

- **Devices, links and stub networks**: what the IGP lost, gained or changed, for OSPF, IS-IS and EIGRP alike. A new designated router (OSPF) or DIS (IS-IS) is *link DR changed*. A router that is still up in another area is told as such.
- **BGP**: lost and returned sessions, prefixes offered with more than one origin AS, and your own AS offered back.
- **Services**: EIGRP neighbors, MPLS TE tunnels, pseudowires, L3VPN and EVPN.
- **Areas**: an area that no recorder sees any more, or sees in two halves, and its return.
- **Recorder adjacency**: a GRE recorder of Osprey and its own router. These come at every start of a recorder, also after an upgrade of Osprey, and say nothing about the adjacencies between your routers.
- **Database**: an LSA that was flushed, or an IS-IS LSP that was purged.
