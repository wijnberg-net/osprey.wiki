# API & Integrations

Use the Osprey API to read network observations from your own scripts, dashboards
or other clients. Send requests to your Osprey installation’s API endpoint.

- [API reference and editions](https://www.wijnberg.net/api/)
- [Osprey 1.6.0 reference](https://www.wijnberg.net/api/v1.6.0/) · [OpenAPI JSON](https://www.wijnberg.net/api/v1.6.0/openapi.json) · [Agent catalogue](https://www.wijnberg.net/api/v1.6.0/agent-catalog.json)
- [Release downloads](https://github.com/wijnberg-net/osprey/releases)
- [API key management](https://github.com/wijnberg-net/osprey/wiki/Administration#api-keys)

## Start with read-only access

The 1.6.0 reference includes 88 reviewed OpenAPI operations: 69 observation
and 19 analysis operations. A separate file describes the 29 operations of a key
that may manage Osprey's own discovery. Check your
installation's version and capabilities; the notes below distinguish older releases.

Read-only API keys are available from **Osprey 1.4.3**. Ask an administrator to
create a dedicated key under **Admin > Users & Security > API Keys**, leaving
**Read-only access** enabled. Give it a recognizable name and an expiry date.
Set the key's **Role** to **operator** for an observation-only integration.
Store the secret securely; Osprey shows it only once. Do not paste it into tickets,
source control or conversations with external services.

Read-only keys allow a [specific set of observation requests](https://www.wijnberg.net/api/v1.6.0/api-read-only-api-keys.html),
not every GET endpoint. The effective role is the lower of the key's role and
its owner's current role. Role and read-only access are separate controls:
the operator role alone is **not** read-only. A key reads every network of
the installation unless it is limited to networks (see below).

From Osprey 1.5.0, an installation that lists `api_keys.analysis_grant` under
capabilities can also give a read-only key the **analysis grant**. With it the key reaches
nineteen analysis operations beside the observation requests: paths and
computed routing tables, the SPF tree, local repair, the topology comparison,
the diagnostics, the dependency report, the simulations and their batches. Six of them are
`POST` requests that carry a scenario in the body; they compute from the
stored network and write nothing. The failure assessment also needs the
engineer or admin role. Saved scenarios and exports stay refused. A key
without the grant gets `403` with code `ANALYSIS_GRANT_REQUIRED` there. On an
installation that does not list the capability, a read-only key gets `403`
with code `AUTH_FORBIDDEN` on these operations.

## Make your first request

Set `OSPREY_URL` to your installation's HTTPS address and supply `OSPREY_API_KEY`
through your client's secret store. For example, in a shell with those variables
already set:

```bash
# Check the installed version; this endpoint does not require a key. From 1.6.0
# it also names where the installation serves its reference and OpenAPI file.
curl --fail-with-body "$OSPREY_URL/api/v1/version"

# List networks using your restricted key.
curl --fail-with-body \
  --header "X-API-Key: $OSPREY_API_KEY" \
  "$OSPREY_URL/api/v1/networks"
```

Use a trusted server certificate. For an installation using a private certificate
authority, configure your client to trust that authority; do not disable TLS
verification as a permanent workaround.

Check the restriction with a harmless request:

```bash
curl --silent --show-error --output /dev/null --write-out '%{http_code}\n' \
  --header "X-API-Key: $OSPREY_API_KEY" \
  "$OSPREY_URL/api/v1/settings"
```

Expect **403** for a working read-only key. A **200** means this restriction is
not being enforced; do not give that key to a read-only client. A **401** means
authentication failed. On older servers, a successful key-creation request does
not establish read-only protection: unsupported fields can be ignored.
This deliberate denial may appear as `api_key.read_only_denied` in the audit
log and as a server warning; repeated denials are sampled.

## Choose an area

`GET /api/v1/hierarchy/tree` returns an object containing a `networks` array.
Within each network, follow `autonomous_systems`, `routing_domains` and
`protocol_instances` to their `areas`. Use the chosen area's `id` UUID in
`GET /api/v1/devices?area_id=<uuid>` and `GET /api/v1/events?area_id=<uuid>`.
The area's `area_id` property (for example `0.0.0.0`) is a protocol label,
not the identifier these queries require. The hierarchy endpoint is available
to read-only keys and is included in the OpenAPI file.

The 1.4.3 HTML hierarchy example omits the outer `networks` wrapper; use the
object shape above. Networks and devices use the `data` response array;
events use `events`. Pagination metadata is alongside those arrays.

## Check recorded coverage

When capabilities include `observations.coverage`, a read-only key can call
`GET /api/v1/observations/coverage` with one `area_id` or `as_id` and an
optional RFC 3339 `at`. Check the last snapshot and recorded staleness for
an area, or recorded gaps for an AS. The AS window defaults to one hour.
Set `from` up to 24 hours before `at`. Oldest timestamps describe the
retained area events, snapshots or peer intervals independently of policy.
Treat source settings as current. A retention cutoff describes policy.
A zero gap count cannot establish uninterrupted recording. The OpenAPI file
describes this operation as `getObservationCoverage`, with its limitation codes.

## Follow events

When capabilities include `events.feed`, `GET /api/v1/events/feed` delivers
every recorded topology event at least once, in the order of the transaction
that wrote it. Keep the `next_cursor` of each answer and send it back with the
same `area_id` and `type`; `wait` (up to 30 seconds) holds the request until an
event is ready. Deduplicate by event `id`: an answer lost in transit is read
again from the same cursor. When an answer carries `resync: true`, the feed
cannot continue from your position by itself: read the history you need from
`/events`, then continue from the `next_cursor` it gave (if that is `null`, ask
again after `Retry-After`). Events recorded before the installation had the
feed are readable from `/events` only. Sort by `event_time` yourself when you
need time order.

## Limit a key to networks

When capabilities include `api_keys.network_binding`, a read-only key can be
created for one or more networks. It then observes those networks only: an
object of another network is answered `404`, as one that does not exist, and a
scoped read names exactly one scope of the key's networks. Before Osprey 1.6.0
some reads were refused with `403` and code `NETWORK_BINDING_UNSUPPORTED`:
search, BGP peers and routes, device neighbors and incidents (they answer when
capabilities include `api_keys.network_bound_reads`), and alerts
(`api_keys.network_bound_alerts`). When capabilities also include `api_keys.analysis_binding`
(from Osprey 1.6.0), the key can hold the analysis grant too and run the
analyses of its own networks: every object a request names must belong to them,
and an analysis that would have to read outside them is refused whole with
`403` and code `ANALYSIS_OUTSIDE_BINDING`. On an older installation a bound key
cannot hold the grant. Deleting a
network removes it from its keys; a key never gains a network. An earlier
version of Osprey refuses a bound key rather than reading it as unbound. The
OpenAPI file marks what each operation does for a bound key in
`x-osprey-network-binding`.

## Let an agent set up discovery

From Osprey 1.6.0, an installation that lists `api_keys.manage_grant` under
capabilities can give a read-only key that is limited to networks the
**manage grant**. The key can then change Osprey's own discovery in those
networks: SNMP poll targets, recorders over SNMP or over a GRE tunnel to a
router, and the hierarchy below a network.
It can also plan a maintenance window of at most 24 hours on an object of its
networks, and acknowledge an alert there. It never configures a router, and every other write stays refused.

An administrator prepares it: create the key, allow the credential profiles and
management prefixes of the network, and switch agent writes on (off by default,
and the way to stop every agent at once). The key never reads or sends a
credential.

The reference of such an installation holds two more files at
`/api-reference/`: `openapi-manage.json`, the operations of the grant, and
`agent-guide.html`, the rules an agent follows. The most important one: an
accepted write proves that Osprey stored a configuration, not that discovery
works.

## Error handling and compatibility

In 1.4.4, ordinary REST errors use the structured `error.code`/`error.message`
envelope. Check HTTP status and content type too: authentication protocols and
reverse proxies can have other response formats. For configuration clients,
use the documented POST toggle actions; older PUT aliases remain deprecated.
Toggle actions reverse state and must not be retried automatically.

### Older 1.4.3 installations

Error responses are not uniform in this release. Ordinary REST endpoints can
return either `{"error":{"code":"NOT_FOUND","message":"alert not found"}}`
or `{"error":"alert not found"}`. Unknown paths and unsupported HTTP methods
can return plain text. Check the HTTP status and content type, then handle both
JSON shapes. Do not assume every error has an `error.code` property.

The read-only guide does not require any toggle requests. For clients that also
manage configuration, the documented `PUT /…/toggle` actions reverse the current
state: repeating a request reverses it again. Disable automatic retries for
these actions and read the current state after an uncertain timeout.

In the device examples, `vendor` identifies the manufacturer, such as `Cisco`.
The example value `industrial` belongs to the icon-pack vocabulary.

## Choose the matching reference

Compare the version response with the reference edition. Each published edition
has its own URL and remains available when a newer release appears. The same
reference is bundled with its installation at `/api-reference/`.

The HTML pages describe the broader API. The downloadable **OpenAPI specification
covers a reviewed set of observation operations**, not the complete API or every operation
allowed by a read-only key. The specification of an edition that offers the analysis
grant also describes the nineteen analysis operations the grant admits; each
operation states its tier as `x-osprey-access`. Obtain `openapi.json` from the matching GitHub release
or reference edition. When importing it into a client, set the server URL to
`https://your-osprey-server/api/v1`; the 1.4.3 specification uses a relative
`/api/v1` URL, which must not be resolved against the documentation host.

The read-only route list also includes device details, device interfaces, link
details and alert details. Those routes and hierarchy discovery are included
in the 1.4.4 specification; they are absent from the published
1.4.3 OpenAPI subset.

The OpenAPI files of the 1.4.4 to 1.4.13 editions describe four features as
available only in a "development snapshot": the additional device and link
scope selectors, conditional device and link lists, cursor pagination of
events, and incident reads with a read-only key. All four are available in
every release from 1.4.4. The HTML reference pages of these editions are not
affected.

Osprey 1.4.4 also offers authenticated `GET /api/v1/capabilities`,
including access with a read-only key. It identifies supported API features and
the bundled OpenAPI path; it does not describe configured protocols or network
health. Resolve its `openapi_url` against your installation origin. If an older
installation returns 404, keep using its matching release reference.

If capabilities includes `observations.list_etag`, device/link list responses
support conditional requests. Keep the ETag with its list URL and body, then
send `If-None-Match` when checking that same URL again. A 304 has no JSON body;
reuse the saved response. This reduces data transfer, not database work.

Osprey 1.4.4 installations advertising `api_keys.read_only_incidents` in capabilities
allow restricted keys to read `/api/v1/incidents` and `/api/v1/incidents/{id}`.
Use the list's incident UUID for details. Incident reads are installation-wide;
acknowledge/resolve and upgrades remain denied. A 500 means the incident or its
child events could not be read; do not treat it as an empty successful result.
Older installations may reject these reads with 403.

Installations advertising `api_keys.read_only_bgp_neighbors` allow restricted
keys to read `/api/v1/bgp/peers`, `/api/v1/bgp/routes`, `/api/v1/bgp/summary`
and `/api/v1/devices/{id}/neighbors`. This reaches every read-only key, keys
issued before the upgrade included. These reads are installation-wide and
disclose routing data: peers with their AS numbers and addresses, and best
paths with prefixes, next hops, AS paths and communities. Scope the BGP reads
with `as_id` (a UUID from the hierarchy) and page through the route list.
On these installations the four reads refuse with `400` what would answer
more than was asked: an empty or non-UUID `as_id`, `device_id`, `target_id`
or `selecting_device_id`, a repeated filter, a non-integer `origin_as`, an
`af` other than `ipv4` or `ipv6` on routes, and a `prefix` or `next_hop` the
database cannot read. Older installations answer `403` to a restricted key on
these four operations.

Installations advertising `api_keys.read_only_search_snapshots` allow restricted
keys to read `/api/v1/search`, `/api/v1/topology/snapshots/timeline` and
`/api/v1/topology/snapshots/stale-areas`, again for every read-only key. Use
the search to find a device or interface by name or address; it has no scope
and answers for the whole installation, with at most `limit` matches per
category and no total. Use the timeline to learn which recorded times exist
for a scope before you ask for the network as it was (`at`), and the stale
areas to learn which areas had stopped reporting at that time. An empty
stale-areas answer is not proof that the areas were observed then. On these
installations a scope selector on the search, a repeated parameter, a scope
value that is no UUID and an unreadable `from` or `to` answer `400`; an older
installation ignores an unreadable bound and answers for the last seven days.

Installations advertising `api_keys.read_only_services_routes` allow restricted
keys to read the service inventory of a network (MPLS-TE tunnels, L3VPN VRFs
and the L3VPNs derived from them, pseudowires with the VPWS wires and VPLS
instances derived from them, EVPN instances and Ethernet segments) and the
route lists of a scope (inter-area and external routes with their summaries,
and ASBR entries), again for every read-only key. Three things to hold on to
when you read them. The service lists hold what the polled routers and the BMP
targets reported: an empty list is not proof that the network carries no such
service, and a derived object (an L3VPN, a wire, a VPLS instance) is built from
the observed ends only. The route lists hold advertisements from the link-state
database, not the routing table of a router. And with `at` a route list answers
from the rows stored now that already existed at that time: a route withdrawn
since is missing, and the attributes are the present ones. On these
installations a scope selector on a service read, a repeated parameter, an empty
`device_id` or one that is no UUID, a scope value that is no UUID, and a
parameter the answering reader would not apply (`at` on a summary or with
`network`; `search` with `at` or with `network`) answer `400`; an older
installation ignores such a parameter and answers more than, or something
other than, was asked. `pw_id=0` selects VC ID 0 there; an older installation
reads it as no filter.

Installations advertising `api_keys.read_only_network_state` allow restricted
keys to read the state of a network: which devices answer SNMP, the CDP and
LLDP neighbors, the traffic of links, devices and interfaces, the EIGRP
adjacencies, the attached prefixes and interfaces of a scope, the OSPF and
IS-IS link-state databases and the maintenance windows, again for every
read-only key. Read an absent row as "not observed", never as "none": a link
without utilization was not measured, an IS-IS level without LSP headers has no
recorder that speaks IS-IS, and a device that does not answer SNMP can forward
traffic all the same. No operation returns the configuration or the logs of a
device, or whose traffic crosses a link. A signed-in user sees more than a
read-only key: the statistics and AS-level views of the BGP history, the summary of the RPKI checks, BGP-LS
and SRv6 objects and suppressed alerts have no operation in the reference. Counters are read every few minutes, so check
`collected_at` before you call a value current. When an outage raised no alert,
look for a maintenance window. These reads refuse a parameter they would
otherwise ignore, as the ones above do.

Installations advertising `api_keys.read_only_traffic_report` answer the
question a traffic grapher answers for all links at once: `GET /reports/traffic`
gives every port of a scope over 24 hours, 7, 30 or 365 days, busiest first, with
average, 95th percentile, peak, bytes and new errors in both directions. Add
`step=day` or `step=hour` for the course. A link is in the answer from both ends;
join them on `link_ids`. A port with `hours_measured: 0` was not measured: do not
report it as idle.

Installations advertising `api_keys.read_only_bgp_security` tell whether another
AS announces your address space: `GET /reports/bgp-security` lists the prefixes
that come from more than one AS, the parts of a prefix that come from another AS,
and the routes that already passed your own. A finding is a route that was
offered, not a proof of misuse. When `available` is false or a `notice` is there,
do not report empty lists as an all-clear.

Installations advertising `api_keys.read_only_srlgs` let you find the links that
fail together: `GET /srlgs?network_id=…` lists the shared-risk groups of a network
and `GET /srlgs/{id}` the links of one. Pass the id as `srlg_id` to fail the whole
group in a simulation. People enter these groups, so an empty list does not mean
that no links share a duct.

Installations advertising `api_keys.read_only_route_deviations` tell you which
routers do something else than their routing protocols say, for example because of
a static route or a filter: `GET /networks/{networkID}/route-deviations` lists the
routers and `GET /devices/{deviceID}/route-deviations` the routes of one. Read it
before you rely on a computed path. A router with `status` `not_compared` is not
known to follow the computation; `reason` says why. A computed path that crosses a
router with another route to the destination carries the advisory `router_deviates`.

Installations advertising `api_keys.read_only_bgp_history` allow restricted keys
to read what a router knew of one BGP prefix. `GET /bgp/rib-paths` lists every
path it received with the chosen one marked, now or at a past time;
`GET /bgp/history/scenario` gives the best path at the start of a window, each
change after it with the old and the new route, and the sessions that went down
or came up; `GET /bgp/history/candidates` gives every received path with the
time it was there. To find why traffic took another exit, read the scenario
around the time, look for a session event just before the change, and compare
the paths. In a feed before policy a listed path can be one the router refuses.
`full_available: false` and a `notice` mean that nothing was recorded, not that
there was no path.

If capabilities includes `analysis.strict_scope`, the thirteen analysis reads
(path, both RIB reads, SPF tree, local repair, topology diff, the six
diagnostics and the dependency report) answer `400` for a query string they
cannot parse, a repeated selector or parameter, a selector the read does not
apply and a scope value that is no UUID, and the dependency report for a
request that names no scope. An older installation drops an unparseable pair
and answers without it, so a path or RIB asked as of a time can come back for
the present; check the capability before you rely on the refusal. The
capability says nothing about access: a read-only key reaches these reads only
with the analysis grant, on an installation that offers it.

If capabilities includes `analysis.dependency_refusal`, the dependency report
and its impact detail are answered only when there was something to analyse. A
scope without topology, a device, link or SRLG that the scope does not hold
and a peer AS without a BGP session answer `404` or `422`. An older
installation answers such a request with an empty report or with an impact
without isolated devices; there, an empty answer is no statement about the
network. Check the capability before you conclude that a failure costs
nothing.

If capabilities includes `analysis.temporal_basis`, every analysis that takes
a time (path, both RIB reads, SPF tree, topology diff, simulation evaluate,
simulation path and failure assessment) states in `history_scope` which
recorded state its answer used. To keep several calls about the past
consistent:

1. Send every call the same `at`, at least one minute old.
2. Read `coverage` of each answer. `partial` or `unavailable` means that
   areas without a snapshot at that time were left out: the answer is not the
   network of that time, and a device that is "not found" may only lie in an
   area that was left out. The `404` then carries the same `history_scope`.
3. Compare the answers per class of evidence. Two answers used the same
   state of a class only when an area or router they both list has the same
   `snapshot_id` in each and both read the class `as_of`. A different
   `snapshot_id` for the same area means they did not. An equal `at` alone
   shows nothing, and neither does "both read the BGP history": that class
   offers no identity.
4. Treat every class an answer reports as `live`, `retained` or
   `unavailable` as not of that time. A traffic estimate at a time, for
   example, puts today's load on the topology of that time.

An older installation sends `history_scope` on the RIB reads only, at a time
alone and without the lists; there, two answers offer nothing to compare.
The full rule is in the reference, under "The state an answer used".

If capabilities includes `observations.strict_scope`, the reads available to
read-only keys answer `400` instead of a broader answer: for a query string
they cannot parse, a scope selector the endpoint does not apply, a repeated
selector or feed filter, and an invalid filter value on events, incidents or
alerts. Events, incidents and alerts are scoped by `area_id` only. Treat such
a `400` as a request to correct, never as an empty result. Older installations
ignore an unsupported selector, so `GET /api/v1/events?network_id=<uuid>`
answers for the whole installation there: scope these feeds by area UUID.

Follow the [rate limits for your reference edition](https://www.wijnberg.net/api/v1.6.0/api-rate-limiting.html)
and request only the scope and time range you need.
Follow each endpoint's pagination and evidence limitations: missing observations
are not proof that the network is healthy. Keep credentials and returned network
data within the services you trust. Revoke the dedicated key when the integration
is no longer needed.
