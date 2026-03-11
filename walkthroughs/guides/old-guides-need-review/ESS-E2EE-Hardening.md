# ESS — End-to-End Encryption Hardening Guide

This guide covers every layer of configuration needed to ensure that all individual and group chats on `thedigitalethos.org` use end-to-end encryption (E2EE) by default, that users cannot accidentally bypass it, and that the server is hardened to maximise the value of that encryption.

---

## Table of Contents

1. [How Matrix E2EE Works](#1-how-matrix-e2ee-works)
2. [Critical Conflict: `secure-homeserver.yaml`](#2-critical-conflict-secure-homeserveryaml)
3. [Synapse E2EE Configuration](#3-synapse-e2ee-configuration)
4. [Element Web E2EE Configuration](#4-element-web-e2ee-configuration)
5. [Key Backup (SSSS)](#5-key-backup-ssss)
6. [Cross-Signing & Device Verification](#6-cross-signing--device-verification)
7. [Hookshot Encryption](#7-hookshot-encryption)
8. [Auditing Unencrypted Rooms](#8-auditing-unencrypted-rooms)
9. [What E2EE Protects and What It Does Not](#9-what-e2ee-protects-and-what-it-does-not)
10. [Summary Checklist](#10-summary-checklist)

---

## 1. How Matrix E2EE Works

Matrix E2EE is implemented entirely in the **client**. The Synapse server never holds plaintext message content — it stores and relays opaque ciphertext blobs only. This has important implications for what the server can and cannot enforce.

**The server can:**
- Default all new rooms to encrypted at creation time
- Store users' encrypted key backups (which users unlock with their own recovery key)
- Store cross-signing public keys (used for device trust, not message content)
- Audit which rooms are or are not encrypted via the admin API
- Remove stale device keys so fewer targets exist for key distribution errors

**The server cannot:**
- Decrypt any E2EE message — ever
- Force a misbehaving client to encrypt outgoing messages
- Verify that a client's claimed device key belongs to the claimed user (this is TOFU — Trust On First Use, resolved by users verifying each other out-of-band)

The cryptographic primitives are:
- **Olm** — an asymmetric double-ratchet protocol used for 1:1 device-to-device key exchange
- **Megolm** — a symmetric ratchet used for group messaging; a single session key is shared with each device in a room via Olm

Each user's devices hold their own private keys locally. When a user logs in on a new device, Synapse notifies other devices via the **device list** mechanism (`/keys/changes`) so they can send that device the current Megolm session keys.

---

## 2. Critical Conflict: `secure-homeserver.yaml`

The current `secure-homeserver.yaml` file contains this line:

```yaml
# Disable Device Tracking
enable_device_list_tracking: false
```

**This setting directly undermines E2EE and must not be used.**

`enable_device_list_tracking` is not a recognised Synapse configuration key (Synapse will silently ignore it), but the intent — disabling device list tracking — would be catastrophic for E2EE if it were ever effective:

- Device list tracking is the mechanism by which Synapse tells clients "user X has added a new device since you last checked."
- Without it, when a user logs in on a second device, no existing clients are notified. Those clients continue encrypting only to the known device. The new device receives ciphertext it cannot decrypt, silently failing.
- This means E2EE appears to work from the sender's perspective while the recipient's new device sees nothing.

**Action required:** Remove this block from `secure-homeserver.yaml`. It provides no real effect currently (the key is unknown to Synapse), but it documents an incorrect intent that must not be realised in future.

```yaml
# REMOVE these lines entirely:
# Disable Device Tracking
# enable_device_list_tracking: false
```

---

## 3. Synapse E2EE Configuration

All settings below are injected via `synapse.additional` in your Helm values. Create or update `~/ess-config-values/e2ee-synapse.yaml`:

```yaml
synapse:
  additional:
    e2ee-hardening.yaml:
      config: |

        # ── Encryption Defaults ────────────────────────────────────────────────

        # Encrypt all new rooms by default.
        # "all"    → every new room is encrypted (DMs, groups, public rooms)
        # "invite" → only invite-only rooms are encrypted by default
        # "off"    → no default (original Synapse behaviour)
        encryption_enabled_by_default_for_room_type: all

        # Use the most current stable room version.
        # Room v11 includes knock-restricted join rules and other improvements.
        default_room_version: "11"

        # ── Stale Device Cleanup ───────────────────────────────────────────────

        # Remove device keys for devices not seen in 90 days.
        # Fewer registered devices = fewer Megolm key shares per message,
        # and fewer abandoned decryption targets.
        delete_stale_devices_after: 90d

        # ── Room Access Controls ───────────────────────────────────────────────

        # Prevent guest access — guests cannot participate in E2EE rooms.
        allow_guest_access: false

        # Prevent public room listings — reduces exposure of room membership.
        allow_public_rooms_without_auth: false
        allow_public_rooms_over_federation: false

        # ── Push Notification Privacy ──────────────────────────────────────────

        # Send only event IDs to push gateways, not message content.
        # Prevents plaintext message content reaching push notification services.
        push:
          enabled: true
          include_content: false
          group_unread_count_by_room: false
```

Apply by re-running the helm upgrade command with the new values file:

```bash
helm upgrade --install --namespace ess ess oci://ghcr.io/element-hq/ess-helm/matrix-stack \
  -f ~/ess-config-values/hostnames.yaml \
  -f ~/ess-config-values/tls.yaml \
  -f ~/ess-config-values/e2ee-synapse.yaml \
  --wait
```

### What each setting does

| Setting | Effect |
|---|---|
| `encryption_enabled_by_default_for_room_type: all` | All rooms created after this change are E2EE by default. Existing rooms are unaffected — they must be encrypted manually or via admin action. |
| `default_room_version: "11"` | New rooms use room version 11, which has the best-defined access control semantics. |
| `delete_stale_devices_after: 90d` | Devices absent for over 90 days have their keys pruned. Clients will see a "unable to decrypt" for messages sent after pruning if the device reconnects — acceptable tradeoff for a closed deployment. |
| `push.include_content: false` | Message body is never sent to push notification infrastructure (FCM/APNS). Only event IDs are sent, and the client fetches content over HTTPS when the notification is tapped. |

> **Note:** `encryption_enabled_by_default_for_room_type: all` affects only newly created rooms. To encrypt existing unencrypted rooms, see [Section 8](#8-auditing-unencrypted-rooms).

---

## 4. Element Web E2EE Configuration

Element Web has its own set of E2EE configuration options, injected as JSON under `elementWeb.additional`. Create or update `~/ess-config-values/e2ee-element-web.yaml`:

```yaml
elementWeb:
  additional:
    e2ee-config.json: |
      {
        "e2ee": {
          "secure_backup_required": "optional",
          "secure_backup_setup_methods": ["key", "passphrase"]
        },
        "features": {
          "feature_disable_login_email": false
        },
        "settingDefaults": {
          "sendReadReceipts": false,
          "sendTypingNotifications": false,
          "UIFeature.shareSocialMedia": false
        }
      }
```

### Option: Require key backup before use

If you want to prevent users from using the client until they have set up encrypted key backup, change `"optional"` to `"mandatory"`:

```json
"e2ee": {
  "secure_backup_required": "mandatory",
  "secure_backup_setup_methods": ["key", "passphrase"]
}
```

With `"mandatory"`, Element Web blocks the room list and displays the key backup setup dialog until the user completes it. This ensures no messages can be sent before a recovery path exists for the keys.

### What each setting does

| Setting | Effect |
|---|---|
| `e2ee.secure_backup_required: "optional"` | Prompts users to set up key backup; they can dismiss it. Use `"mandatory"` to block access until backup is configured. |
| `e2ee.secure_backup_setup_methods` | `"key"` = recovery key (printable), `"passphrase"` = passphrase-derived key. Providing both gives users a choice. |
| `settingDefaults.sendReadReceipts: false` | Disables read receipts by default, preventing metadata leakage about when messages were read. |
| `settingDefaults.sendTypingNotifications: false` | Prevents typing indicators, which are unencrypted metadata. |
| `UIFeature.shareSocialMedia: false` | Removes the share-to-social-media buttons, which would share room links externally. |

Apply alongside the other values files:

```bash
helm upgrade --install --namespace ess ess oci://ghcr.io/element-hq/ess-helm/matrix-stack \
  -f ~/ess-config-values/hostnames.yaml \
  -f ~/ess-config-values/tls.yaml \
  -f ~/ess-config-values/e2ee-synapse.yaml \
  -f ~/ess-config-values/e2ee-element-web.yaml \
  --wait
```

---

## 5. Key Backup (SSSS)

Secure Secret Storage and Sharing (SSSS) is the Matrix mechanism for backing up room decryption keys server-side in an encrypted form that only the user can unlock.

### How it works

1. The client generates a **recovery key** (or derives one from a passphrase).
2. All Megolm session keys are encrypted with that recovery key and uploaded to the server.
3. The server stores only ciphertext — it cannot reconstruct room keys without the user's recovery key.
4. When a user signs in on a new device or loses local keys, they enter their recovery key and the client downloads and decrypts the backup.

### Why it matters for E2EE

Without key backup, a user who logs out, clears browser storage, or loses their device permanently loses access to all historical messages. This pressures users to keep clients logged in permanently and to avoid using multiple devices — poor operational security. Key backup removes this pressure while keeping the server unable to read messages.

### User instructions (for reference or internal documentation)

**Setting up key backup (Element Web):**

1. Open **Settings → Security & Privacy → Secure Backup**.
2. Click **Set up** and choose a recovery method:
   - **Recovery Key**: generates a random key. Print or export it and store it securely offline.
   - **Security Phrase**: a passphrase you choose. More memorable, but must be strong.
3. After setup, the client automatically uploads encrypted key backups continuously.

**Verifying backup is active:**

In **Settings → Security & Privacy**, the "Backup" row should show a green checkmark and "Backed up".

**Restoring from backup on a new device:**

1. Log in on the new device.
2. A banner will appear: "Verify this device / Enter recovery key".
3. Enter the recovery key or passphrase.
4. Historical messages in all rooms decrypt automatically.

---

## 6. Cross-Signing & Device Verification

Key backup protects keys at rest. Cross-signing protects against key substitution attacks — ensuring that the devices you are encrypting to are actually controlled by the intended user.

### How cross-signing works

Each user has three cross-signing key pairs stored on the server (public keys only):
- **Master signing key (MSK)** — the root of trust for this user's devices
- **Self-signing key (SSK)** — used to sign the user's own devices
- **User-signing key (USK)** — used to sign other users' MSKs

When a user verifies their own new device (via emoji verification between their two devices), the existing device signs the new device's key with the SSK. Other users who have previously verified the user's MSK automatically trust the new device — no per-device verification needed.

### Device verification workflow

**Verifying a new device of your own (Element Web):**

1. Log in on a new device. A yellow shield appears in the top-left.
2. On an existing verified session, go to **Settings → Security & Privacy → Other sessions**.
3. Find the new device and click **Verify**.
4. On both devices, confirm that the emoji sequence matches and click **They match**.

**Verifying another user (for trust in DMs):**

1. Open a DM with the user.
2. Click their name → **Direct Messages → Verify**.
3. Follow the emoji verification steps.
4. Once complete, a green shield appears next to their messages.

### Server-side storage of cross-signing keys

The public cross-signing keys are stored on Synapse under `/_matrix/client/v3/keys/`. No special Synapse configuration is required — the server stores and serves them but cannot use them.

The private cross-signing keys can optionally be stored in SSSS (encrypted key backup) so they are available on new devices after recovery key entry. This is enabled by default in Element Web when setting up secure backup.

---

## 7. Hookshot Encryption

If Hookshot is enabled (it is disabled by default), enable E2EE for its bridge rooms so that notifications from GitHub, GitLab, etc. are delivered to encrypted rooms:

```yaml
hookshot:
  enabled: true
  enableEncryption: true
```

With `enableEncryption: true`, Hookshot uses its own Olm/Megolm session to encrypt messages it sends into rooms. The bot's device key should be verified by an admin after the first run. Verify it in Element Web under the bot's profile → **Security** → verify the device.

---

## 8. Auditing Unencrypted Rooms

`encryption_enabled_by_default_for_room_type: all` applies to rooms created after the setting is applied. Rooms that already exist remain as they were. Use the Synapse admin API to find them.

### List all unencrypted rooms

```bash
# Get your admin user's access token from Element Web:
# Settings → Help & About → Access Token

ADMIN_TOKEN="syt_..."
SYNAPSE_HOST="https://matrix.thedigitalethos.org"

curl -s -H "Authorization: Bearer $ADMIN_TOKEN" \
  "$SYNAPSE_HOST/_synapse/admin/v1/rooms?is_encrypted=false&limit=100" \
  | jq '.rooms[] | {room_id, name, joined_members}'
```

The response lists each unencrypted room with its ID, name, and member count.

### Enable encryption in an existing room

Encryption can only be enabled by a user who is a room admin. There is no server-side API to force-enable room encryption — it is a state event that must be sent by a member:

**Via Element Web:**
1. Open the room → **Room settings (cog icon) → Security & Privacy**.
2. Toggle **Enable end-to-end encryption** to on.
3. Confirm the warning (this cannot be undone).

**Via the client-server API** (for scripted bulk conversion):

```bash
# This must be run as a user who is admin in the room
ROOM_ID="!roomid:thedigitalethos.org"
ACCESS_TOKEN="syt_..."

curl -s -X PUT \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"algorithm": "m.megolm.v1.aes-sha2"}' \
  "https://matrix.thedigitalethos.org/_matrix/client/v3/rooms/$ROOM_ID/state/m.room.encryption"
```

> Once encryption is enabled in a room it cannot be disabled. Messages sent before encryption was enabled remain unencrypted.

### Make an admin user room admin in a room they don't control

If unencrypted rooms were created by other users, a server admin can use the Synapse admin API to make themselves (or another admin account) a room admin:

```bash
curl -s -X POST \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "@youradmin:thedigitalethos.org"}' \
  "$SYNAPSE_HOST/_synapse/admin/v1/rooms/$ROOM_ID/make_room_admin"
```

Then use that elevated membership to send the `m.room.encryption` state event as shown above.

### Automate regular audits

A simple cron or Kubernetes `CronJob` that alerts on new unencrypted rooms:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: ess-e2ee-audit
  namespace: ess
spec:
  schedule: "0 6 * * *"   # Daily at 06:00 UTC
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: audit
              image: curlimages/curl:latest
              env:
                - name: ADMIN_TOKEN
                  valueFrom:
                    secretKeyRef:
                      name: ess-admin-token
                      key: token
              command:
                - sh
                - -c
                - |
                  COUNT=$(curl -sf \
                    -H "Authorization: Bearer $ADMIN_TOKEN" \
                    "http://ess-synapse/_synapse/admin/v1/rooms?is_encrypted=false&limit=1" \
                    | grep -o '"total_rooms":[0-9]*' | cut -d: -f2)
                  if [ "$COUNT" -gt 0 ]; then
                    echo "ALERT: $COUNT unencrypted rooms found on $(date)"
                    exit 1
                  fi
                  echo "OK: All rooms encrypted."
```

Store the admin token in a Kubernetes Secret:

```bash
kubectl create secret generic ess-admin-token \
  -n ess \
  --from-literal=token="syt_..."
```

---

## 9. What E2EE Protects and What It Does Not

Understanding the boundaries of E2EE is essential to avoid a false sense of security.

### Protected

| Threat | Protection |
|---|---|
| Server operator reading message content | Server stores ciphertext only — cannot decrypt without user keys |
| Database breach or server compromise | Attacker gets encrypted blobs; without user private keys they are useless |
| Network-level eavesdropping (TLS terminated at ingress) | E2EE provides a second layer; even if TLS is stripped, content remains encrypted |
| Message forgery by the server | The Megolm MAC is computed over key material only clients hold |

### Not Protected

| Threat | Limitation |
|---|---|
| **Metadata** | Who talks to who, how often, at what time, and in which rooms is visible to the server. Room membership lists, event timestamps, and read receipts are unencrypted. |
| **Misbehaving clients** | A client that sends plaintext into an E2EE room (e.g., a buggy bridge or compromised app) will do so without Synapse detecting it. The room encryption state event is advisory to clients, not enforced by the server. |
| **Key verification not completed** | Until users verify each other's devices, encryption is TOFU — you are encrypting to the right keys only if the key distribution hasn't been tampered with. Encourage emoji verification for all contacts. |
| **Synapse signing key** | Synapse's server signing key is used for federation. If it is compromised, an attacker can impersonate your server to other homeservers. Keep it backed up and rotate it using the procedure in the maintenance guide (CVE-2026-24044). |
| **Push notification metadata** | With `push.include_content: false`, the body is withheld, but the push gateway still learns that a message event occurred in a room, involving your user. |
| **Media attachments (pre-Matrix 1.12)** | Encrypted media (images, files) uploaded via the old `mxc://` scheme is encrypted by the client but the URL itself (and upload time) is visible to the server. Matrix 1.12 authenticated media improves this. |
| **Device keys not yet verified** | When a user first joins and has not yet verified, messages encrypted to them are encrypted to keys you have not confirmed belong to them. |

---

## 10. Summary Checklist

Use this checklist when deploying or auditing the E2EE posture of `thedigitalethos.org`.

### Synapse (server-side)

- [ ] `enable_device_list_tracking: false` **removed** from `secure-homeserver.yaml`
- [ ] `encryption_enabled_by_default_for_room_type: all` applied and Synapse restarted
- [ ] `default_room_version: "11"` set
- [ ] `delete_stale_devices_after: 90d` configured
- [ ] `allow_guest_access: false` confirmed
- [ ] `push.include_content: false` applied
- [ ] All existing unencrypted rooms identified via admin API and encrypted

### Element Web (client-side defaults)

- [ ] `e2ee.secure_backup_required` set (`"optional"` minimum; `"mandatory"` for stricter posture)
- [ ] `e2ee.secure_backup_setup_methods` set to `["key", "passphrase"]`
- [ ] `sendReadReceipts: false` as default
- [ ] `sendTypingNotifications: false` as default

### Key management (per user)

- [ ] Every user has set up key backup (recovery key exported and stored securely)
- [ ] Every user has completed cross-signing setup (green shield on their own sessions)
- [ ] Users have verified each other in DMs they consider sensitive (emoji verification)

### Hookshot (if enabled)

- [ ] `hookshot.enableEncryption: true` set in Helm values
- [ ] Hookshot's device key verified by an admin in Element Web after first run

### Ongoing

- [ ] Regular audit of unencrypted rooms (daily `CronJob` or manual check)
- [ ] Admin token for audit stored in a Kubernetes `Secret`, not in values files
- [ ] Synapse signing key backed up and `CVE-2026-24044` remediation applied if applicable
