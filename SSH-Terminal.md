## 10. SSH Terminal

Osprey provides a browser-based SSH terminal to connect directly to network devices.

The terminal is available to administrators and engineers. Operators are read-only and cannot open SSH or Telnet sessions.

### Connecting

1. Right-click a device on the canvas and select **SSH to [device name]**.
2. Or click the **SSH** button in the Node Detail Panel.
3. Type your username at the `Login:` prompt and press Enter.
4. Osprey connects to the device, and the device's own **banner and password prompt** are relayed into the terminal — type your password there, exactly as in a native SSH client. A wrong password re-prompts against the device.

![The SSH terminal opening a session to a router, waiting at the Login: prompt](images/ug-21-ssh.webp)

The terminal uses xterm.js with full interactive support. The SSH connection is proxied through the Osprey API server via WebSocket. The SSH proxy can be completely disabled by an administrator via **Admin > System Settings > Security > Transport > Disable SSH / telnet terminal proxy**. When disabled, the SSH context menu item and SSH button are hidden across the UI, and WebSocket connections are rejected at the API level.

Telnet fallback is available but disabled by default for security (telnet transmits credentials in cleartext). To enable it, set **Allow Telnet Fallback** in **Admin > System Settings > Security**. When enabled and SSH fails, the proxy falls back to telnet (port 23) with a warning displayed to the user.

### Legacy Device Compatibility

The SSH proxy prefers modern algorithms and offers legacy fallbacks for older devices. These include CBC/3DES ciphers, SHA-1 key exchange, `hmac-sha1-96`, and `ssh-rsa` host keys. RC4 and DSA are excluded. Host-key verification still applies when a legacy algorithm is used.

### Host Key Verification

On the first connection to a device, Osprey records its SSH host key (Trust On First Use). On later connections it checks the device still presents the same key. If the key has **changed**, Osprey refuses the connection and shows a red banner in the terminal — this protects against man-in-the-middle attacks.

![SSH terminal refusing a connection because the offered host-key fingerprint differs from the stored fingerprint](images/ug-22-ssh-host-key-warning.png)

A changed key is not proof of an attack: the device may have been replaced or
given a new SSH key. If you cannot independently verify the change, leave the
connection blocked. Do not clear the stored key just to dismiss the warning.

If the change is expected — the device was **re-keyed or replaced** (RMA, certificate rotation) — an **administrator** can resolve it from the terminal. The banner shows the **stored** and **offered** key fingerprints; verify out-of-band that the offered fingerprint is the device's real new key, then click **Clear stored key & reconnect** and confirm. Osprey removes the stored key, reconnects, and trusts the device's current key. The action is recorded in the audit log (who cleared which key, and when). Non-administrators see the warning but must ask an administrator to clear the key.

### Session Recording

If enabled by an administrator via **Admin > System Settings > Security > Transport > Record terminal sessions** (the `ssh.session_recording` system setting), the device output of SSH/telnet sessions — including the banner and login prompts — is recorded for audit purposes. Osprey does not record the input stream. Text echoed back by the device is part of its output and can appear in the recording. Administrators and engineers can review recordings under **Admin > Device Sessions**. Session log retention is configurable in **Admin > System Settings > Retention > SSH / Telnet Session Logs** (default: 90 days).

While recording is on, a session that cannot be recorded does not start. Output that could not be stored leaves the line `[Osprey: N bytes of this recording are missing]` in its place.

When `OSPREY_ENCRYPTION_KEY` is configured, session recordings are encrypted at rest using AES-256-GCM before storage. Older plaintext recordings remain readable.

A session ends when its Osprey login does: when the session is revoked, or the account is disabled, deleted or gets another role. A restart of the Osprey API ends every session.

### Session History

**Admin > Device Sessions**

Browse all SSH sessions with:

- Device, Protocol, Osprey User, Device Account, Client IP, Started, Duration, and bytes sent/received
- Terminal-style log viewer for recorded sessions (click a row, or **View Log**)
- Filter by protocol, and search across device name, router ID, Osprey user and device account. The search, the filter and a sort on a column header cover all sessions, not only the page that is shown

The **Device** column shows the device's hostname; when none was recorded it falls back to the router ID, shown dimmed. **Osprey User** is the Osprey account that opened the session — it reflects the account's current name, so renaming a user also changes it on their earlier sessions. **Device Account** is the username supplied for the SSH or Telnet login. It records the attempted account, not proof of a successful login. Older sessions show **Not recorded**; their device account cannot be reconstructed.
