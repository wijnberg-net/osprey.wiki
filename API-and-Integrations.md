# API & Integrations

Use the Osprey API to read network observations from your own scripts, dashboards
or other clients. Requests go to **your Osprey installation**, not to this wiki
or the documentation website.

- [API reference and editions](https://wijnberg-net.github.io/osprey/)
- [Release downloads](https://github.com/wijnberg-net/osprey/releases)
- [API key management](https://github.com/wijnberg-net/osprey/wiki/Administration#api-keys)

## Start with read-only access

Read-only API keys are available from **Osprey 1.4.3**. Ask an administrator to
create a dedicated key under **Admin > Users & Security > API Keys**, leaving
**Read-only access** enabled. Give it a recognizable name and an expiry date.
Store the secret securely; Osprey shows it only once. Do not paste it into tickets,
source control or conversations with external services.

Read-only keys allow a specific set of observation requests, not every GET
endpoint. Their owner's permissions still apply. They are not restricted to a
particular tenant or network. The operator role alone is **not** read-only.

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

## Choose the matching reference

Compare the version response with the reference edition. Each published edition
has its own URL and remains available when a newer release appears. The same
reference is bundled with its installation at `/api-reference/`.

The HTML pages describe the broader API. The downloadable **OpenAPI specification
covers eight observation operations**, not the complete API or every operation
allowed by a read-only key. Obtain `openapi.json` from the matching GitHub release
or reference edition. When importing it into a client, set the server URL to
`https://your-osprey-server/api/v1`; its relative `/api/v1` URL must not be resolved
against the documentation host.

Start with low request rates and request only the scope and time range you need.
Follow each endpoint's pagination and evidence limitations: missing observations
are not proof that the network is healthy. Keep credentials and returned network
data within the services you trust. Revoke the dedicated key when the integration
is no longer needed.
