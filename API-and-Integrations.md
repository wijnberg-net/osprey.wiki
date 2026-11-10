# API & Integrations

Use the Osprey API to read network observations from your own scripts, dashboards
or other clients. Send requests to your Osprey installation’s API endpoint.

- [API reference and editions](https://www.wijnberg.net/api/)
- [Osprey 1.4.12 reference](https://www.wijnberg.net/api/v1.4.12/) · [OpenAPI JSON](https://www.wijnberg.net/api/v1.4.12/openapi.json)
- [Release downloads](https://github.com/wijnberg-net/osprey/releases)
- [API key management](https://github.com/wijnberg-net/osprey/wiki/Administration#api-keys)

## Start with read-only access

The 1.4.12 reference includes 20 reviewed OpenAPI operations. Check your
installation's version and capabilities; the notes below distinguish older releases.

Read-only API keys are available from **Osprey 1.4.3**. Ask an administrator to
create a dedicated key under **Admin > Users & Security > API Keys**, leaving
**Read-only access** enabled. Give it a recognizable name and an expiry date.
Set the key's **Role** to **operator** for an observation-only integration.
Store the secret securely; Osprey shows it only once. Do not paste it into tickets,
source control or conversations with external services.

Read-only keys allow a [specific set of observation requests](https://www.wijnberg.net/api/v1.4.12/api-read-only-api-keys.html),
not every GET endpoint. The effective role is the lower of the key's role and
its owner's current role. Role and read-only access are separate controls:
the operator role alone is **not** read-only. Keys are not restricted to a
particular tenant or network.

## Make your first request

Set `OSPREY_URL` to your installation's HTTPS address and supply `OSPREY_API_KEY`
through your client's secret store. For example, in a shell with those variables
already set:

```bash
# Check the installed version; this endpoint does not require a key.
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
to read-only keys and is included in the 1.4.12 OpenAPI subset.

The 1.4.3 HTML hierarchy example omits the outer `networks` wrapper; use the
object shape above. Networks and devices use the `data` response array;
events use `events`. Pagination metadata is alongside those arrays.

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
allowed by a read-only key. Obtain `openapi.json` from the matching GitHub release
or reference edition. When importing it into a client, set the server URL to
`https://your-osprey-server/api/v1`; the 1.4.3 specification uses a relative
`/api/v1` URL, which must not be resolved against the documentation host.

The read-only route list also includes device details, device interfaces, link
details and alert details. Those routes and hierarchy discovery are included
in the 1.4.4 specification; they are absent from the published
1.4.3 OpenAPI subset.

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
Older installations may reject these reads with 403. BGP and device-neighbor
operations in OpenAPI still require ordinary credentials.

Follow the [rate limits for your reference edition](https://www.wijnberg.net/api/v1.4.12/api-rate-limiting.html)
and request only the scope and time range you need.
Follow each endpoint's pagination and evidence limitations: missing observations
are not proof that the network is healthy. Keep credentials and returned network
data within the services you trust. Revoke the dedicated key when the integration
is no longer needed.
