## 9. Alerts & Incidents

### Alert System

Osprey monitors the network and fires alerts when conditions are met. Access via the **Alerts** menu in the menu bar.

#### Built-in Alert Rules

Three alert rules are there by default:

- **SNMP Target Failure**: Auto-disables targets after 10 consecutive poll failures (configurable per network under **Enrichment > Advanced > Auto-disable after**). You can edit this rule and link it to a notification channel, not delete it.
- **Area no longer seen**: Fires when no recorder sees an area any more, for example because the router it reads from does not answer. A failure in that area does not show while this lasts, so treat the silence as unknown and not as healthy. The alert resolves when a recorder sees the area again. You can edit this rule, link it to a notification channel, or delete it.
- **BGP session down**: Fires when a BGP session that was up goes down, and resolves when it is up again. It names the router, the peer and its AS, and the event says who closed the session when the router reports over BMP. A session that Osprey knows from SNMP is seen down at the next walk of the router. The loss of a BMP feed alone does not count, and neither does a session that was never up. When a router fails, each of its neighbors reports its own session. You can edit or delete this rule too; add the condition `peer_type` = `ebgp` in the API to be told of external sessions only.

Create additional alert rules under **Admin > Monitoring > Alert Rules**. The Alert Rule Manager provides templates for common rules (congestion warning/critical thresholds, interface error rate) that you can add with one click. You can also create custom rules from scratch.

![The Alert Rule Manager: each rule with its severity, the event type it matches, its scope, notification channels and enable toggle](images/ug-20-alert-rules.webp)

A rule on `device_removed`, such as the template *Device Down*, fires when a router leaves an area. When the router is still up in another area, the alert says so: *left one area, still up in IS-IS level-2*.

Use *Link Down* for a lost link between two routers. *Adjacency Down* is about the adjacency of a GRE recorder of Osprey with its own router, and never fires in a network that Osprey reads over SNMP.

#### Creating an Alert Rule

Admins and engineers can open **Admin > Monitoring > Alert Rules** and create a rule from a template or from scratch.

1. Give it a descriptive name, such as “Core link removed”, and choose a severity.
2. Select the event to watch. For this example, use `link_removed`; `link_*` also matches other link changes and will be noisier. A wildcard rule raises a separate alert for each kind of event on a device or link — a cost change and a link going down are two alerts, and the summary names the event, for example `[link_cost_changed]` — so an open alert of one kind never holds back another. Traffic and interface-error templates provide the relevant threshold fields.
3. Choose the network and, if needed, a narrower scope. Check the **Watching** summary before saving.
4. Set a **Cooldown**, the minimum time between repeated alerts for the same entity and event — under a wildcard rule each kind of event has its own. **Custom** accepts seconds. This limits repetition; it is not a delay before the first alert. When a link goes down again within the cooldown, the second failure alerts as soon as the cooldown ends, unless the link is up again by then. The same holds for an adjacency, a BGP session, a device, and a BGP prefix with several origins. Other repeats within the cooldown give no alert, such as those of a pseudowire or an MPLS tunnel.
5. Select notification channels and, for each, whether to notify on firing, resolution, or both. A channel set to **Firing** receives no all-clear and one set to **Resolved** no new alerts. Traffic and interface-error rules notify the same way. Save the rule and check that it is enabled.

An alert on the load or the errors of a port ends with a reading below the threshold. When Osprey has had no reading of the port for an hour, or the rule is switched off, it ends as well, and the message and the alert list say so: Osprey did not see that the problem ended.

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
| **Clear all** | Deletes all alert records of every network, active ones included, not just the rows in your current filter. Osprey asks first. Only administrators and engineers have it. |

All roles can acknowledge, resolve, and ignore alerts. A link's alerts can appear together across areas or address families. Group actions apply to the group's alerts; **Ignore** suppresses the rule-and-entity combinations represented in that group, not every possible future rule for the link. A group never spans networks: two networks that reuse the same router IDs, or that both see the same BGP prefix, keep separate groups, so a group action in one never resolves or suppresses alerts in the other.

**Alerts that resolve themselves:** a down alert closes when the entity recovers — a link comes back up, a removed device reappears, a BGP prefix is offered with one origin again, or a lost EIGRP neighbor, MPLS tunnel, pseudowire, VRF or EVPN PE works again — and a link's down alert also closes when the link is removed from the topology. Some recoveries leave no event, so Osprey also checks every five minutes: a removed device that is seen alive again, a down link that no longer exists, and a multiple-origins alert whose prefix your network's recorded paths now show with one origin (for example after the alert outlived a restart of Osprey) all close. This holds for wildcard rules such as `device_*` too. Change alerts (a cost, flag or designated-router change), "link removed" alerts a tunnel that took another path, a MAC address that moved, and a service that was removed on purpose stay until you resolve them.

**Alerts that end without a solution:** some alerts have nothing left that could end them. After an hour Osprey resolves them and says why, in the list and in the message:

| Note | Meaning |
|---|---|
| **no longer measured** | A port gave no reading for an hour, or the router of a service is not polled any more |
| **rule switched off** | The alert rule was disabled |
| **no recorder sees the area any more** | Every recorder of the area is switched off or removed |
| **no longer on the router** | The router answers and no longer lists the VRF, tunnel or pseudowire, as after its removal from the configuration |

A lost EIGRP neighbor and a PE that left an EVPN instance stay open while their router is watched: Osprey cannot tell a removal from a failure there. Resolve the alert when it was on purpose.

**Undo Ignore:** ask an admin or engineer to open **Admin > Monitoring > Alert Rules > Ignored Alerts** and remove the suppression. The list says in which network an alert is ignored. The next matching event can then raise an alert again. Resolving an alert or deleting its record does not undo an existing suppression.

**Admin > Monitoring > Notification Channels** (admin or engineer): Configure where alerts are sent:

- **Webhook**: POST JSON to any URL. An optional **Message template** adds a text of your own ([Webhook Payload](#webhook-payload)). Custom headers are entered as a JSON object, for example `{"Authorization": "Bearer <token>"}`; the form refuses text that is not valid JSON. After saving, header values are shown as `***` — keep `***` to leave a value unchanged, or replace it with a new one. A channel saved by an older version may have headers that are not valid JSON; those are shown as a single `***` with a warning, are not sent, and stay as they are unless you enter a JSON object. Two header names that differ only in case, such as `Authorization` and `authorization`, are one HTTP header, so the form refuses them; keep one.
- **Email**: SMTP delivery (STARTTLS, implicit TLS on port 465). Fill in **Username** and **Password** when the relay asks for a sign-in; without TLS they are not sent, and the delivery fails, unless the relay runs on the Osprey server itself. With **Use TLS** checked (the default), a relay that does not offer STARTTLS is refused instead of receiving the alert in cleartext — use port 465 for implicit TLS, or clear **Use TLS** for an internal relay that only speaks plaintext. A relay that accepts the connection but stops responding fails the delivery after 60 seconds instead of holding it indefinitely.
- **Slack**: Incoming webhook with formatted messages (severity emoji, rule name, summary). The webhook decides the Slack channel; make one webhook for each
- **Microsoft Teams**: Incoming webhook with MessageCard format (color-coded severity)

Stored secrets — a Slack or Teams webhook URL, an SMTP password, custom header values — are hidden as `***` when you edit a channel. Editing other fields, such as the name, keeps them unchanged. They are encrypted in the database when an encryption key is configured; the Debian installer generates one.

Every alert is in the Activity Tray as well, also when its rule has no channel. A channel without an address, or with a template that cannot be read, is refused when you save it.

Each channel has a **Test** button that sends a real test notification to verify delivery. If delivery fails, the specific error is displayed (e.g., SMTP connection refused, HTTP 404).

An email, Slack or Teams message names the severity, the rule, what is affected and since when. When the alert is over, its title begins with **Resolved:** and it gives the time of that; the summary still describes the failure.

Each channel sends its messages in order, one at a time, with up to three attempts; a message that a mail relay refuses for good is not tried again. When an endpoint does not answer, up to 1,000 messages wait for it and later ones are dropped; other channels are not affected. When Osprey restarts, or the alert engine was not running for a while, the messages about alerts of the past hour that did not go out are sent a few minutes later.

The **Delivery** column of the channel list says whether messages arrive: when the last one was delivered, or when it failed and why. Hover it for the counts of the last 24 hours.

#### Webhook Payload

Generic webhooks send a JSON object with `alert_id`, `rule` (the rule's name), `severity`, `status`, `summary`, and `fired_at`. `router_id` is included when the alert has one, and `resolved_at` in a resolution notification. `failed_at` is there when the failure began before the alert, which a maintenance window or a cooldown held back. A resolution carries `resolved_reason` when Osprey did not see the problem end: `not_measured` or `rule_disabled`. Use `alert_id` to associate notifications about the same alert; `fired_at` remains its firing time, including in a resolution notification.

The **Message template** of the channel adds a `message` field; it does not replace the JSON envelope. Templates use Go template syntax, for example `{{.rule}}: {{.summary}}`, with the names of the fields above. Test delivery to your receiver before relying on a custom template.

### Incident Correlation

Osprey's event correlation engine automatically groups related topology events into **incidents**. For example, if a core router goes down, the subsequent link failures on all its interfaces are grouped into a single incident with the device failure identified as the root cause. Neighbors notice a failure one after the other, so the incident can grow and name a better cause in its first half minute.

Incidents appear in:

- The **Active Incidents** card on the dashboard.
- The **Activity Tray** (bottom-left), mixed with standalone events.
- **Incident cards** with severity-colored borders, collapsible child events, and clickable root cause.

Correlation groups events within a 30-second window and prioritizes device failures over their dependent symptoms. A router that lost some of its links and has others left is reported as links that went down on that router; only a router without any link left is reported as failed.

An incident of a lost link or router closes within minutes after all its links and routers are back. A router that stays away keeps its incident open. The same link failing again adds to the open incident; another link of that router has its own. Changes that a restored link brings along open no incident. An incident without a proposed cause closes when an hour has passed without a new event, so it can still be active while nothing is wrong any more.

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

1. Click **Create Window**, give the window a name and, if you like, a description.
2. Set the start and end time. A window counts once: create one for each period.
3. Choose the scope: global, a network, routing domain, protocol instance or area, or one device, which you search by name or address.

During an active maintenance window, matching alerts are suppressed. A link, adjacency, BGP session or router that failed inside the window and is still down when it ends gives its alert then, within about a minute; its message names the time of the failure under *Since*. A link that Osprey has removed by then, after the retention time for links that stay down, and a BGP session that was taken out of the configuration give none. Changes during the window, such as a new cost, give none. A device window also suppresses alerts on that device's links, whichever end is in maintenance. The list shows each window as *Upcoming*, *Active* or *Past*.
