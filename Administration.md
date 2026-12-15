## 11. Administration

Administrative and monitoring features are under the **Admin** menu in the menu bar. The menu is visible to users with `admin` or `engineer` roles. Engineers can access monitoring features (Alert Rules, SNMP Targets, Credential Profiles, Notification Channels, Maintenance Windows, SRLG Groups, Device Sessions) but cannot manage users, system settings, API keys, audit logs, or backups. Operator-role users cannot see the Admin menu.

### Users & Security

#### User Management

**Admin > Users & Security > Users**

- **Create users**: Set username, password, display name, and role (admin, engineer, or operator).
- **Edit users**: Change display name, role, or active status.
- **Reset passwords**: Admin can reset any user's password.
- **Delete users**: Remove user accounts (cannot delete yourself).

Password complexity requirements are enforced per the settings in **Admin > System Settings > Security** (see [System Settings](#system-settings) below).

#### Login Sessions

**Admin > Users & Security > Login Sessions**

View currently logged-in users:

- Username, IP Address, User Agent, Last Activity
- Activity status: online (active), idle, offline
- **Force Logout**: Revoke individual sessions or all sessions for a user
- Auto-refreshes every 15 seconds

#### API Keys

**Admin > Users & Security > API Keys**

Create API keys for headless or automated access:

1. Click **Create API Key**.
2. Set a name, role (admin/engineer/operator), and optional expiration. Leave **Read-only access** checked for inventory and search, BGP peers and routes, route lists, MPLS and EVPN services, alerts, events and the supported observation reports. Uncheck it only when the integration needs the role's broader permissions.
3. To give the key only some networks, check **Limit to networks** and choose them (read-only keys without the analysis grant). The key then observes only those networks; reads that cannot be confined to them, such as search, alerts and incidents, are refused. Deleting a network removes it from the key; a key never gains a network. The key is shown only when the server confirms the restrictions you chose; if it does not, Osprey deletes the key again and tells you (or names the key to delete, if that fails).
4. The raw key is shown **once** -- copy it immediately.
5. Use the key via HTTP header: `X-API-Key: osprey_<key>`

API keys bypass JWT authentication and are ideal for scripts, monitoring integrations, and CI/CD pipelines.

Read-only access is enforced by the server and excludes changes, terminal access,
WebSockets and endpoints outside its allowed observation set. The operator role
alone is not read-only: it can also change layouts and handle or ignore alerts.
Use a separate key per integration and revoke it when no longer needed. When
connecting to an older release, verify that it supports the read-only restriction;
an older server can ignore an unknown creation field.

The set of reads a read-only key may use grows with reviewed additions, and an
addition reaches every read-only key, the ones you issued earlier included. Each
addition is listed in the release notes. Unless it is limited to networks
(step 3 above), a read-only key reads every network of the installation. It can read the BGP peers
of each router with their AS numbers and addresses, the best paths with their
prefixes, next hops, AS paths and communities, and the neighbor table of a
device. That shows who a network peers with and which prefixes it carries.
Revoke a read-only key whose holder should not see that. It can also search
devices and interfaces by name or address across all networks, and read which
recorded times exist for an area and which areas had stopped reporting at such
a time. And it can read the services a network carries: MPLS-TE tunnels, the
VRFs of each PE with their names, descriptions and route targets, pseudowires
and EVPN instances, and the prefixes the routers advertise between areas and
from outside the routing domain. VRF names and descriptions often name a
customer.

From Osprey 1.5.0 the form also shows **Analysis grant** under
**Read-only access**. It is unchecked by default and belongs to a read-only key:
unchecking **Read-only access** clears it. With the grant a read-only key can
also run analyses, which read the network and change nothing but take compute
time: paths and computed routing tables, the SPF tree and local repair, the
topology comparison, the diagnostics, the dependency report and the failure
simulations. A simulation takes its scenario in the request and stores
nothing; saving a scenario and exporting stay refused. The key's role still
applies: the failure assessment needs the engineer or admin role. Keys that exist do not gain the grant; create
a new key for an integration that needs it. The list shows *Read-only, with
analysis* for a key that holds it. An installation that does not offer the grant
shows no such checkbox.

Read-only keys require Osprey 1.4.3 or later. To inspect refused operations,
open **Admin > Audit Log**, select entity type **API key** and action
**Read-only key denied**. Use the key's ID to identify which integration needs
attention. Repeated denials are sampled, so this is not a complete request
history. A refusal does not update the key's **Last Used** timestamp.

#### Single Sign-On (SSO)

**Admin > Users & Security > Authentication**

Osprey supports OpenID Connect sign-in through an identity provider. Users are provisioned automatically on first sign-in and their role follows your configured IdP group mapping.

Identity-provider integration acceptance testing is still pending, including Entra ID, Okta, Keycloak and Active Directory. Before rollout, validate sign-in, group-to-role mapping and, if enabled, provisioning with your provider.

**Setup:**

1. Set the **External URL** under **Admin > System Settings > Authentication** — the canonical HTTPS address of your Osprey installation (e.g. `https://osprey.example.com`). All redirect URIs derive from it.
2. Open **Admin > Users & Security > Authentication** and click **Add OIDC provider**.
3. Enter the **Issuer URL** and **Client ID** from your IdP's app registration; add the **Client secret** if your registration is a confidential client (public clients using PKCE need none). For an IdP on a private/RFC1918 address, enable **Allow provider on a private network**.
4. Copy the displayed **Redirect URI** into your IdP's app registration.
5. Configure the **role mapping**: each row maps an IdP group to an Osprey role; the highest matched role wins (admin > engineer > operator). The **default role** applies when no group matches — set it to *Deny access* to admit only mapped groups. Use the built-in preview to test group combinations.
6. Click **Test** to verify TLS, discovery, and JWKS reachability per check, then enable the provider. It appears as a button on the login page.

**SAML 2.0:** Click **Add SAML provider** and supply the IdP metadata URL or XML. Copy the displayed **SP metadata URL** into the IdP to register Osprey. Then map the assertion's group attribute to Osprey roles.

Osprey creates its signing keypair automatically. Users start sign-in from the provider button on Osprey's login page. IdP-initiated sign-in is unsupported.

**LDAP / Active Directory:** Click **Add LDAP provider**. Directory users sign in through the normal username/password form. Osprey verifies their password with the directory and applies the configured group mapping.

Configure:

- A directory URL. Use `ldaps://`, or `ldap://` with StartTLS; unencrypted LDAP fails the connection test.
- An optional search account (**Bind DN** and password), and the **Base DN**.
- **Resolve nested groups** for Active Directory when transitive membership is needed.
- A **Group search filter** for directories without `memberOf`, such as `(&(objectClass=groupOfNames)(member=%s))`.

Local accounts are authenticated locally and are not retried against LDAP. Directory outages are logged and do not count as failed-password attempts toward Osprey's lockout.

**Notes:**

- Roles of SSO users are re-evaluated at **every** sign-in — the IdP is the source of truth. Manually changing an SSO user's role in User Management is disabled for that reason; adjust the group mapping instead.
- Entra ID omits the groups claim beyond 200 groups ("groups overage"). Prefer app roles, or enable **Fetch groups via userinfo** on the provider.
- Osprey refuses a SAML response whose signed part holds more than 1000 XML elements — a fixed limit of the signature library. Every attribute value counts as an element, so a user in many hundreds of groups exceeds it; the API log then records `saml assertion rejected` with `traversal limit reached`. Have the IdP send only the groups your role mapping uses.
- Osprey identifies a SAML user by the NameID the IdP sends, so the IdP must send the same NameID for a user every time: a persistent identifier, an email address or a username, never a transient one. Osprey asks for the unspecified format, which lets the IdP send what it is configured with. Before 2026-11-17 it asked for a transient NameID, and Microsoft Entra ID then sent a new value at every sign-in, so a user's second SAML sign-in failed with "an account with this email already exists". After upgrading, such a user's first sign-in brings their lasting NameID and fails that way once; enable **Link SSO sign-ins to existing accounts by email** for it, or delete the account so that sign-in creates it again.
- Osprey also refuses a SAML assertion that lacks an `AudienceRestriction` naming Osprey's SP entity ID (its SP metadata URL), a bearer `SubjectConfirmation` or an `AuthnStatement`. The SAML Web Browser SSO profile requires all three, so a conforming IdP sends them. If the IdP encrypts assertions, it must wrap the key with RSA-OAEP, the method Osprey's SP metadata advertises; an assertion whose key uses RSA PKCS#1 v1.5 (`rsa-1_5`) is refused. The API log records each refusal as `saml assertion rejected` with the reason.
- **Local-login policy** (**Admin > System Settings > Authentication**): `enabled` (default), `admins_only` (password form collapses behind a link), or `disabled` (form hidden; administrators can still reach it via `/?local=1`). Administrators can **always** sign in with a password — a dead IdP never locks everyone out.
- Linking an SSO identity to an existing local account by email is **off** by default (email reuse at an IdP is an account-takeover vector). When off, such sign-ins fail with "an account with this email already exists".
- Disabling or deleting a provider revokes all sessions of its users immediately; remaining access ends within the access-token lifetime (15 minutes by default).
- Every sign-in event (success, failure with reason, SSO, token replay) is recorded in **Admin > Audit Log** under entity type `auth`.

**Automatic provisioning (SCIM 2.0):** An identity provider can create, update, and deactivate Osprey accounts.

1. Open **Admin > Users & Security > Authentication**.
2. Generate a **SCIM provisioning token** and copy it; it is shown once.
3. Configure the IdP with `https://<your-osprey>/api/v1/scim/v2` and the token as its bearer credential.

Provisioned users start with the read-only **operator** role and sign in through SSO. Their role is updated from the group mapping at sign-in. Deprovisioning deactivates the account and ends its sessions within minutes. Revoke a compromised token from the same screen; revocation preserves its history.

**Break-glass recovery** (all IdPs down, or all admins locked out) — on the Osprey host:

```bash
# Reset a password (also converts an SSO account back to local login):
osprey auth reset-password admin --db-url "postgres://osprey:<pw>@localhost:5432/osprey?sslmode=disable"
# Re-enable password login for all roles:
osprey auth enable-local-login --db-url "..."
# Disable a compromised provider and revoke its users' sessions:
osprey auth disable-provider <name> --db-url "..."
# Remove a lost second factor for one account:
osprey auth reset-mfa admin --db-url "..."
# Emergency only: remove mandatory MFA enrollment for all roles:
osprey auth clear-mfa-requirement --db-url "..."
```

Use the real database connection string in place of `...`. Prefer resetting the affected account's MFA over relaxing the policy for everyone. After recovery, enroll a new factor and restore any MFA requirement you removed under **Admin > System Settings > Authentication**.

### Device Sessions

**Admin > Device Sessions**

See [SSH Terminal > Session History](SSH-Terminal#session-history) above.

### Monitoring

#### Alert Rules

**Admin > Monitoring > Alert Rules**

Create, edit, enable/disable, and delete alert rules. System rules (e.g., SNMP Target Failure) can only be toggled, not edited or deleted. Templates for common traffic and error rules are available via the **Add from Template** button. See [Alerts & Incidents](Alerts-and-Incidents#9-alerts--incidents) for details on alert behavior.

#### SNMP Targets

**Admin > Monitoring > SNMP Targets**

Manage devices polled for traffic statistics:

- Add targets with IP, SNMP version, and credentials
- **Auto-discover**: Discover devices from seed IPs
- Monitor status: active, disabled, consecutive failures
- Targets auto-disable after a configurable number of consecutive failures (default 10, configurable per network under **Enrichment > Advanced > Auto-disable after**)
- Re-enable manually to resume polling

#### Credential Profiles

**Admin > Monitoring > Credential Profiles**

Create reusable SNMP credential templates:

- **v2c profiles**: Named community string
- **v3 profiles**: Username, authentication (MD5/SHA), privacy (DES/AES)

Profiles can be referenced by multiple SNMP targets and recorders, eliminating credential duplication.

> **Security**: All SNMP credentials (community strings, v3 auth/priv passwords) are encrypted at rest in the database using AES-256-GCM when `OSPREY_ENCRYPTION_KEY` is configured. The Debian installer generates this key automatically. API responses always mask credentials with `***`.

#### Notification Channels

**Admin > Monitoring > Notification Channels**

See [Alerts & Incidents > Managing Alerts](Alerts-and-Incidents#managing-alerts) for channel type details (webhook, email, Slack, Teams, in-app).

#### Maintenance Window Administration

**Admin > Monitoring > Maintenance Windows**

See [Alerts & Incidents > Maintenance Windows](Alerts-and-Incidents#maintenance-windows) for setup details.

### System Settings

**Admin > System Settings**

Runtime configuration in a tabbed layout with a vertical sidebar for section navigation (Display, Topology, Routing, Retention, Security, Authentication, License). Each tab shows a blue dot when it has unsaved changes. Settings are saved all at once with the **Save** button. The dialog warns you before discarding unsaved changes. A **Reset to Defaults** button at the bottom-left restores all factory defaults.

![System Settings on the Display tab, with the section list on the left and Reset to Defaults, Cancel and Save along the bottom](images/ug-22-system-settings.webp)

#### Display Section

- **Device Name Format**: How devices are labeled across the UI (events, alerts, incidents, diagnostics). Individual users can override this for the topology canvas via View > Node Labels. IS-IS devices display hostname from TLV 137 (Dynamic Hostname) as the primary label; the name fallback chain is: hostname > router_id > system_id.
  - `hostname` -- SNMP sysName or IS-IS Dynamic Hostname (TLV 137) (default)
  - `dns` -- Reverse DNS (PTR) name
  - `router_id` -- OSPF router ID or IS-IS system ID
  - `hostname_ip` -- Hostname with router ID in parentheses
- **OSPF Area ID Format**: How OSPF area IDs are displayed throughout the application — sidebar, canvas, reports, alerts, and panels. This is purely visual; stored values always remain in dotted quad format. This setting does not affect IS-IS levels, which are always displayed as "Level 1" / "Level 2".
  - `dotted_quad` -- Standard dotted quad notation, e.g. 0.0.0.0, 0.0.0.1, 0.0.1.0 (default)
  - `decimal` -- Decimal integer, e.g. 0, 1, 256. Shorter and often matches what is configured on routers (`router ospf 1` / `area 0`)
- **IGP Area Coloring**: When a device runs both OSPF and IS-IS simultaneously, this determines which protocol's area membership is used for area-based coloring on the canvas.
  - `OSPF areas` -- Color by OSPF area membership (default)
  - `IS-IS areas` -- Color by IS-IS level membership
- **Area Cloud Auto-threshold**: Number of areas that triggers automatic activation of Area Cloud Overview mode (range 2--100, default: 10). When the user checks this many or more areas in the sidebar, the canvas switches to the aggregated cloud view. Users can manually toggle the view regardless of this threshold. Set to a high value (e.g., 100) to effectively disable auto-activation.

#### Topology Section

- **Stale Device Retention (hours)**: How long unreachable devices/links remain visible before auto-deletion. Range: 1--8760. Default: 168 hours (7 days). A warning appears if set below 24 hours, as brief maintenance windows could trigger device removal.

#### Routing Section

Administrative distance (AD) determines which protocol's routes are preferred when multiple protocols advertise the same prefix. Lower values are preferred. These settings affect the Route Path computation and the per-router RIB view.

These values apply across the entire Osprey installation. Defaults follow Cisco
conventions and are not learned from the routers. Other vendor defaults or
locally changed distances can produce different route choices, especially during
a protocol migration. Per-device distance overrides are not available.

- **OSPFv2**: Administrative distance for OSPFv2 routes (range 1--255, default: 110). Applies to all OSPFv2 route types (intra-area, inter-area, external). Internal preference within OSPF (intra > inter > external) is handled by OSPF metric comparison, not AD.
- **OSPFv3**: Administrative distance for OSPFv3 routes, in both the IPv6 instance and an RFC 5838 IPv4 instance (range 1--255, default: 110). Separate from OSPFv2 to allow independent tuning in dual-stack environments.
- **IS-IS**: Administrative distance for IS-IS routes (range 1--255, default: 115). Applies to both Level-1 and Level-2 routes.
- **EIGRP (internal)**: Administrative distance for internal EIGRP routes (range 1--255, default: 90).
- **EIGRP (external)**: Administrative distance for redistributed EIGRP routes (range 1--255, default: 170).
- **eBGP**: Administrative distance for external BGP routes (range 1--255, default: 20). eBGP routes are learned from BMP peers in different autonomous systems.
- **iBGP**: Administrative distance for internal BGP routes (range 1--255, default: 200). A warning appears if iBGP AD is set lower than OSPFv2 AD, as this is unusual and would cause iBGP routes to be preferred over OSPF internal routes.

> **Example**: With default values, a prefix advertised by both OSPF (AD 110) and eBGP (AD 20) will use the eBGP path. To prefer OSPF, set the OSPFv2 AD below 20 (e.g., 15).

#### Retention Section

- **Event History**: Days to keep topology events (range 1--365, default: 90).
- **Topology Snapshots**: Days to keep time-travel snapshots (range 1--365, default: 30).
- **SSH Session Logs**: Days to keep SSH/telnet session recordings (range 1--365, default: 90).
- **Audit Log**: Days to keep admin audit entries (range 1--365, default: 90).
- **Alerts**: Days to keep alert history (range 1--365, default: 90).
- **Incidents**: Days to keep incident records (range 1--365, default: 90).
- **BGP History**: Days to keep BGP best-path, peer and full-RIB history partitions (range 1--365, default: 90).
- **User Sessions**: Days to keep user session records (range 1--365, default: 90).

- **Interface Stats**: Days to keep utilization-history partitions for traffic graphs (range 1--365, default: 30). This is a global retention setting, separate from per-network polling intervals in Enrichment.

#### Security Section

**Password Policy:**

- **Minimum Password Length**: Range 4--72 (bcrypt limit). Default: 8.
- **Require Uppercase Letter**: Default: enabled.
- **Require Number**: Default: enabled.
- **Require Special Character**: Default: enabled.

**Login Protection:**

- **Max Login Attempts**: Consecutive failed logins before lockout. Set to 0 for unlimited (no lockout). Default: 5. A warning appears if set to 1.
- **Lockout Duration (minutes)**: How long to lock an account after exceeding max login attempts (range 1--1440). Default: 15 minutes. This field is disabled and grayed out when Max Login Attempts is set to 0.

**Transport:**

- **Disable SSH Terminal Proxy**: When enabled, the SSH terminal proxy feature is completely disabled. The right-click "SSH to" context menu item is hidden, the SSH button in node detail panels is removed, and WebSocket connections for SSH are rejected at the API level with 403. Default: disabled (SSH proxy is available). Use this in environments where the proxy is not permitted by security policy.
- **Allow Telnet Fallback**: When enabled, the SSH terminal proxy falls back to cleartext telnet (port 23) if SSH (port 22) fails. Default: disabled. Warning: telnet transmits credentials in cleartext. This setting has no effect when the SSH terminal proxy is disabled.

#### Authentication Section

Global sign-in settings that apply across every identity provider. Per-provider OIDC/SAML/LDAP setup itself lives on the separate **Admin > Users & Security > Authentication** page -- see [Single Sign-On (SSO)](#single-sign-on-sso) above.

- **Osprey URL**: The canonical HTTPS address of this Osprey installation (the `auth.external_url` setting). Use the browser-facing address, including a reverse proxy if applicable. Every provider's redirect URI derives from it; this is required for single sign-on.
- **Local-login policy**: `enabled` (default), `admins_only`, or `disabled` -- see the Notes under [Single Sign-On (SSO)](#single-sign-on-sso) above for what each mode hides and how administrators always retain a way in.
- **Link SSO sign-ins to existing accounts by email**: Off by default (email reuse at an IdP is an account-takeover vector).
- **MFA required roles** (`auth.mfa.required_roles`): Which roles must enroll two-factor authentication -- see [Two-Factor Authentication (TOTP)](Getting-Started#two-factor-authentication-totp) above.

#### License Section

Open **Admin > System Settings > License** to check the node allowance, current count, grace deadlines, and available replacement capacity. The panel also explains rejected discovery attempts.

| Status | What it means |
|---|---|
| **active** | The installation is operating within its entitlement. |
| **overage grace** | The node allowance has been exceeded. Full operation continues for 30 days. |
| **expiry grace** | The paid license has expired. Full operation continues for 30 days. |
| **restricted** | Grace has ended, or none applied. Existing devices keep updating; new devices are admitted only within the available allowance. |

Grace applies to installed licenses only. It exists so a licensed installation is not cut off while a purchase is being arranged.

Without an installed license, the evaluation allowance is **64 nodes** and there is no grace. The allowance is applied when devices are discovered, and the status goes to **restricted** as soon as the count exceeds it. Everything already discovered keeps updating, and deleting a device frees its slot immediately. Osprey's own recorder nodes are excluded from the count; discovered network devices, including BGP-LS devices, count normally.

**A network larger than the allowance.** Discovery does not refuse the whole network. It admits devices up to the allowance and refuses the rest, so a 128-router network is monitored as 64 routers rather than none. The selection follows router ID in ascending order, which is stable: the same devices are chosen after a restart or a re-discovery, and an already-monitored device is never dropped to make room for a lower router ID. Links to devices that were not admitted are not drawn. A banner reports that the cap is reached and that new devices are not being added. Install a license to monitor the rest; previously refused devices are then re-discovered automatically.

Installing a license that still does not cover the current count starts a normal 30-day grace at that moment and re-discovers the devices that were refused.

**Install a license:** Paste the signed key and click **Upload License**. A valid key takes effect immediately. A license that covers the current node count also triggers rediscovery of previously rejected devices without resetting routing adjacencies.

Alternatively, place the key at the configured `license_file` path. Osprey adopts it if no database key exists, if it was issued later, or if it extends the expiry of the same issuance. An older file cannot replace a newer uploaded key.

**After grace ends**, a discovery batch containing new devices must fit the allowance in full. Existing devices continue updating. Deleting devices frees replacement capacity immediately. A licensed overage episode resets after 24 continuous hours within the allowance; evaluation records no episode, so returning below the allowance restores normal discovery without granting a grace period. An unlimited license does not become a zero-node allowance after expiry.

### Audit Log

**Admin > Audit Log**

Audit trail of recorded administrative and authentication activity:

- **Columns**: Timestamp, User, Action (create/update/delete/toggle/refresh), Entity Type, Entity ID, IP Address
- **Detail**: Expand a row to inspect what changed
- **Filtering**: By action and entity type; the API also supports user and time filters
- **Export**: CSV download
- **Retention**: Configurable in System Settings (default: 90 days)

Recorded actions include creating users, modifying alert rules, changing system settings, enabling/disabling recorders, deleting devices and DNS refresh triggers.

**Read-only key denied** records identify refused requests by key ID and owner,
without recording the secret or request content. Repeated events are limited to
one per key per minute, with a shared ten-per-minute budget (burst ten) per API
process. Expanded details may include a count of suppressed events across all
keys, not just the key in that row. These records are best-effort; absence of a
record does not prove a key was unused.

### Backup & Restore

**Admin > Backup & Restore**

Osprey offers two backup levels:

| | Configuration Backup (JSON) | Database Backup (SQL) |
|---|---|---|
| **What** | Selected configuration | All PostgreSQL data; host files and encryption keys must be saved separately |
| **Format** | Readable JSON, portable | Raw SQL (pg_dump) |
| **Use case** | Migration to a new installation | Disaster recovery |
| **Hierarchy** | ✅ Networks, ASes, RDs, PIs, Areas | ✅ |
| **Collectors & SNMP targets** | ✅ (credentials redacted) | ✅ |
| **Users & roles** | ✅ (no passwords) | ✅ (with password hashes) |
| **Alert rules & notifications** | ✅ | ✅ |
| **System settings** | ✅ | ✅ |
| **Maintenance windows** | ✅ | ✅ |
| **Topology** (devices, links, interfaces) | ❌ (re-discovered automatically) | ✅ |
| **Canvas layouts** | ❌ | ✅ |
| **User settings** (theme, preferences) | ❌ | ✅ |
| **Icon packs** (imported Visio stencils) | ❌ | ✅ |
| **SNMP credential profiles** | ❌ | ✅ |
| **API keys** | ❌ | ✅ |
| **SSH known hosts** | ❌ | ✅ |
| **Event history & time-travel data** | ❌ | ✅ |
| **Audit log** | ❌ | ✅ |
| **Restore mode** | Additive (skips existing) | Destructive (replaces all) |

#### Export Configuration

Click **Export Configuration** to download a JSON file with hierarchy, recorders, users, alert rules, SNMP targets, and system settings. This backup is designed for quick migration — after restoring, topology is automatically re-discovered by the recorders.

#### Export Database

Click **Export Database** for a complete PostgreSQL dump. This includes all data: topology, canvas layouts, event history, icon packs, audit log, and everything in the configuration backup.

If export cannot start, the panel shows an error. Check database access and whether the installed `pg_dump` supports your PostgreSQL server version.

A failure after downloading has started can leave a partial file. Check the server logs if a download ends unexpectedly, and verify a backup with a restore test before relying on it.

**Keep the encryption key with your recovery materials.** The database dump includes encrypted credentials but does not include `OSPREY_ENCRYPTION_KEY` from the host. A restored installation needs that same key to read the credentials. See [Migrating to a New Machine](#migrating-to-a-new-machine).

#### Restore Configuration

1. Click the file picker under **Restore** and select a previously exported `.json` file.
2. Review the entity count preview.
3. Click **Import Configuration**, then confirm.

Configuration restore is additive — existing entities with matching names are skipped, not duplicated. No data is deleted. Credentials (SNMP community strings, notification passwords) are not included in configuration backups — you will need to re-enter them after restore.

#### Restore Database

1. Click the file picker under **Restore Database** and select a previously exported `.sql` file.
2. Review the file name and size.
3. Click **Restore Database**, then confirm.

**Warning:** A successful database restore replaces the entire database. Save a backup before proceeding.

Osprey first stages and checks the uploaded SQL in `api.restore_staging_dir` (default `/var/lib/osprey/restore`). It checks available disk space for the staged file, configured reserve, and database/WAL headroom. Schema replacement, import, and schema verification then run in one transaction; a failure rolls that transaction back. Uploaded commands that could end the transaction early are rejected.

Restart the Osprey services after a successful restore.

#### Migrating to a New Machine

To migrate Osprey to a new installation with full history and working credentials:

1. **Export the database** on the source machine (Admin > Backup & Restore > Export Database).
2. **Copy the encryption key** from the source machine to the new machine:
   - The key is `OSPREY_ENCRYPTION_KEY` in `/etc/osprey/osprey.env`.
3. **Install Osprey** on the new machine and configure it with the copied encryption key.
4. **Restore the database** on the new machine (Admin > Backup & Restore > Restore Database).
5. **Restart all services** after the restore completes.

Without the matching encryption key, the database restore will succeed but all encrypted credentials (SNMP communities, v3 passwords, notification channel secrets) will be unreadable. You would need to re-enter them manually.

If you only need to migrate configuration without history, use **Export Configuration** instead — it produces a portable JSON file that works on any installation (credentials are excluded and must be re-entered).
