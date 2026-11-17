## 9. Alerts & Incidents

### Alert System

Osprey monitors the network and fires alerts when conditions are met. Access via the **Alerts** menu in the menu bar.

#### Built-in Alert Rules

One system alert rule is seeded by default:

- **SNMP Target Failure**: Auto-disables targets after 10 consecutive poll failures (configurable per network under **Enrichment > Advanced > Auto-disable after**).

Create additional alert rules under **Admin > Monitoring > Alert Rules**. The Alert Rule Manager provides templates for common rules (congestion warning/critical thresholds, interface error rate) that you can add with one click. You can also create custom rules from scratch.

![The Alert Rule Manager: each rule with its severity, the event type it matches, its scope, notification channels and enable toggle](images/ug-20-alert-rules.webp)

#### Creating an Alert Rule

Admins and engineers can open **Admin > Monitoring > Alert Rules** and create a rule from a template or from scratch.

1. Give it a descriptive name, such as “Core link removed”, and choose a severity.
2. Select the event to watch. For this example, use `link_removed`; `link_*` also matches other link changes and will be noisier. A wildcard rule raises a separate alert for each kind of event on a device or link — a cost change and a link going down are two alerts, and the summary names the event, for example `[link_cost_changed]` — so an open alert of one kind never holds back another. Traffic and interface-error templates provide the relevant threshold fields.
3. Choose the network and, if needed, a narrower scope. Check the **Watching** summary before saving.
4. Set a **Cooldown**, the minimum time between repeated alerts for the same entity and event — under a wildcard rule each kind of event has its own. **Custom** accepts seconds. This limits repetition; it is not a delay before the first alert. A repeated failure inside the cooldown is not lost when Osprey can see it end — a link or adjacency going down, a device disappearing, or a BGP prefix with several origins: if a link goes down, recovers and goes down again within the cooldown, the second failure alerts as soon as the cooldown ends, unless the link has recovered again by then. Other repeats inside the cooldown are skipped, including failures Osprey has no recovery signal for (such as a pseudowire or MPLS tunnel going down).
5. Select notification channels and, for each, whether to notify on firing, resolution, or both. A channel set to **Firing** receives no all-clear and one set to **Resolved** no new alerts. Traffic and interface-error rules notify the same way. Save the rule and check that it is enabled.

A channel's **Test** button checks delivery, not whether your rule matches an event. If an expected alert is missing, check its event type, scope, threshold, cooldown, maintenance windows, and [ignored alerts](#managing-alerts).

#### Alert Bell

The bell icon in the top-right header shows the count of firing alerts (displays "9+" when more than 9 are active). Click the bell to open a dropdown panel showing up to 20 active alerts. Each alert in the dropdown displays:

- A severity-colored indicator dot (red for critical, yellow for warning, blue for info)
- Alert summary text
- Router ID (if applicable) and relative timestamp (e.g., "5m ago")
- An **Ack** button to acknowledge firing alerts directly from the dropdown

The dropdown closes when you click outside it or press Escape.

#### Managing Alerts

**Alerts > Active Alerts**: Opens the Activity Tray on the Alerts tab, filtered to currently firing alerts (severity badges, acknowledge/resolve actions). If the tray is already open, it switches to this view. Every active alert is listed, however long ago it fired and however many alerts were resolved since; above 1,000 active alerts the list says how many it is showing.

**Alerts > Alert History**: Opens the Activity Tray on the Alerts tab with the filter set to All, for browsing current and past alerts.

| Action | Effect |
|---|---|
| **Ack** | Records that someone is handling the alert. It does not fix or resolve the condition. |
| **Resolve** | Closes this alert instance. A later matching event can raise another alert. |
| **Ignore** | Closes the alert and permanently suppresses this rule for this particular entity — under a wildcard rule, for every kind of event it matches there, so the rule's other open alerts on that entity close too. Use it only when you also want to stop future matching alerts. |
| **Delete** | Removes the alert record; it does not suppress the rule. Requires an admin or engineer. |
| **Clear all** | Deletes all alert records, not just the rows in your current filter. Requires an admin or engineer. |

All roles can acknowledge, resolve, and ignore alerts. A link's alerts can appear together across areas or address families. Group actions apply to the group's alerts; **Ignore** suppresses the rule-and-entity combinations represented in that group, not every possible future rule for the link. A group never spans networks: two networks that reuse the same router IDs, or that both see the same BGP prefix, keep separate groups, so a group action in one never resolves or suppresses alerts in the other.

**Alerts that resolve themselves:** a down alert closes when the entity recovers — a link comes back up, a removed device reappears, or a BGP prefix is offered with one origin again — and a link's down alert also closes when the link is removed from the topology. Some recoveries leave no event, so Osprey also checks every five minutes: a removed device that is seen alive again, a down link that no longer exists, and a multiple-origins alert whose prefix your network's recorded paths now show with one origin (for example after the alert outlived a restart of Osprey) all close. This holds for wildcard rules such as `device_*` too. Change alerts (a cost, flag or designated-router change), "link removed" alerts and failures Osprey has no recovery signal for (a pseudowire or MPLS tunnel down) stay until you resolve them.

**Undo Ignore:** ask an admin or engineer to open **Admin > Monitoring > Alert Rules > Ignored Alerts** and remove the suppression. The next matching event can then raise an alert again. Resolving an alert or deleting its record does not undo an existing suppression.

**Admin > Monitoring > Notification Channels** (admin or engineer): Configure where alerts are sent:

- **Webhook**: POST JSON to any URL. Custom headers are entered as a JSON object, for example `{"Authorization": "Bearer <token>"}`; the form refuses text that is not valid JSON. After saving, header values are shown as `***` — keep `***` to leave a value unchanged, or replace it with a new one. A channel saved by an older version may have headers that are not valid JSON; those are shown as a single `***` with a warning, are not sent, and stay as they are unless you enter a JSON object. Two header names that differ only in case, such as `Authorization` and `authorization`, are one HTTP header, so the form refuses them; keep one.
- **Email**: SMTP delivery (STARTTLS, implicit TLS on port 465, optional authentication). With **Use TLS** checked (the default), a relay that does not offer STARTTLS is refused instead of receiving the alert in cleartext — use port 465 for implicit TLS, or clear **Use TLS** for an internal relay that only speaks plaintext. A relay that accepts the connection but stops responding fails the delivery after 60 seconds instead of holding it indefinitely.
- **Slack**: Incoming webhook with formatted messages (severity emoji, rule name, summary)
- **Microsoft Teams**: Incoming webhook with MessageCard format (color-coded severity)

Stored secrets — a Slack or Teams webhook URL, an SMTP password, custom header values — are hidden as `***` when you edit a channel. Editing other fields, such as the name, keeps them unchanged. They are encrypted in the database when an encryption key is configured; the Debian installer generates one.
- **In-App**: Delivered via the activity tray (no external configuration needed)

Each channel has a **Test** button that sends a real test notification to verify delivery. If delivery fails, the specific error is displayed (e.g., SMTP connection refused, HTTP 404).

#### Webhook Payload

Generic webhooks send a JSON object with `alert_id`, `rule` (the rule's name), `severity`, `status`, `summary`, and `fired_at`. `router_id` is included when the alert has one. Use `alert_id` to associate notifications about the same alert; `fired_at` remains its firing time, including in a resolution notification.

A configured message template adds a `message` field; it does not replace the JSON envelope. Templates use Go template syntax, for example `{{.rule}}: {{.summary}}`. Test delivery to your receiver before relying on a custom template.

### Incident Correlation

Osprey's event correlation engine automatically groups related topology events into **incidents**. For example, if a core router goes down, the subsequent link failures on all its interfaces are grouped into a single incident with the device failure identified as the root cause.

Incidents appear in:

- The **Active Incidents** card on the dashboard.
- The **Activity Tray** (bottom-left), mixed with standalone events.
- **Incident cards** with severity-colored borders, collapsible child events, and clickable root cause.

Correlation groups events within a 30-second window and prioritizes device failures over their dependent symptoms.

Acknowledging an incident records that someone is handling it. It does not disable automatic resolution: link and device failure incidents can still close when their affected links recover. The acknowledgment remains in the incident history.

### Area Partition Incidents

OSPF does not signal an **area partition** (RFC 2328 §3.7): when the links joining two halves of an area fail, each half keeps flooding its own LSDB under the same Area ID, and the backbone quietly routes between the halves as if they were separate areas. Osprey detects this when two or more healthy recorders on one area persistently report device sets with **zero overlap**, and raises a dedicated incident (`area_partition`).

The incident names both islands (which recorders see which routers) and classifies what the split means for your network:

| Consequence | Severity | Meaning |
|-------------|----------|---------|
| **bridged** | warning | Every island still has an ABR connected to area 0 — traffic between the halves flows via the backbone. Degraded and suboptimal, but connected. |
| **isolated** | critical | An island has **no** ABR with backbone membership — its prefixes are no longer summarized into area 0 and it is cut off from the rest of the AS. The summary names the isolated routers. |
| **backbone_partition** | critical | Area 0 itself is split: inter-area routing between the halves is broken. Configure virtual links (RFC 2328 §15) or repair the backbone link. |
| **unknown** | warning | No recorder monitors area 0 for this protocol instance, so isolation cannot be determined. Add an area-0 recorder for full classification. |

Where you see it:

- **Sidebar**: the area row shows a pulsing **SPLIT** chip (amber = degraded, red = critical); use its question-mark help for the incident summary naming the islands.
- **Topology canvas**: a warning banner appears at the top when a visible area is partitioned, and every link gets a colored halo per island — each island is tinted by the recorder that still sees it, so the split is visible at a glance. Both islands stay on the map (each recorder's data coexists; a link's reporting recorder is also shown in its detail panel).
- **Activity tray**: the incident appears with a "partition" badge. Expand it to see the consequence, each island's recorders and routers (click a router to highlight it on the canvas — the island dots match the canvas halo colors), and once healed, why it resolved.

**What to do:** Investigate the links between the reported islands. The incident clears when the recorders' device sets overlap again. Loss of monitoring does not prove recovery: a silent recorder or engine restart leaves the incident open. Disabling or deleting a required recorder resolves it as **no longer observable**, rather than healed.

Detection requires at least two healthy recorders, two devices in each island, five minutes of stable observations, and three confirming evaluations. An unchanged topology can still be healthy. IS-IS partition detection is unavailable. Partition badges are live-only and are hidden in Time Travel.

### Maintenance Windows

**Admin > Monitoring > Maintenance Windows**

Schedule maintenance periods to suppress alerts:

1. Click **Create Window**.
2. Set the start and end time.
3. Choose the scope: global, specific network, routing domain, protocol instance, area, or device.
4. Add a description.

During an active maintenance window, matching alerts are suppressed. A device window also suppresses alerts on that device's links, whichever end is in maintenance. The window appears with status indicators: scheduled, active, or expired.
