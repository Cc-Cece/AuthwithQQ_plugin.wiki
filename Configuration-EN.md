## Configuration (config.yml)

This page describes the key options in `plugins/AuthWithQq/config.yml`.  
Field names may change slightly between versions; always refer to the actual generated file.

---

## 1. Server & HTTP Service

These settings control the built‑in HTTP server.

- **`server.port`**
  - Type: integer
  - Purpose: HTTP listen port, e.g. `8081`.
  - Tips:
    - Ensure no other process is using this port;
    - Make sure it is open in firewalls / hosting panels if you need external access.

- **`server.token`**
  - Type: string (secret)
  - Purpose: API token for admin and sensitive endpoints (used via `X-API-Token` header).
  - Recommendations:
    - Use a long, strong secret (16+ chars with mixed types);
    - Do not share with regular players;
    - Avoid reusing the same token across different systems.

---

## 2. Binding Logic (`binding`)

These options control QQ binding behaviour and limits.

- **`binding.code-length`**
  - Length of the verification code (e.g. `6` digits).

- **`binding.code-expiration`**
  - Code validity in seconds, e.g. `300` for 5 minutes.

- **`binding.max-accounts-per-qq`**
  - Maximum number of Minecraft accounts a single QQ account may bind.
  - Examples:
    - `1`: strict one‑to‑one (recommended to prevent multi‑account abuse);
    - `2+`: allow some level of alts.

- **`binding.max-bots-per-player`**
  - Maximum number of bots (fakeplayers) a single real player may own.
  - `0` means bot binding is disabled.

---

## 3. Whitelist & Bypass Rules (`whitelist`)

These options decide who can bypass binding.

- **`whitelist.players`**
  - Type: list of player names
  - Purpose: players listed here can skip QQ binding and still play normally.

- **`whitelist.bypass-ops`**
  - Type: boolean (`true` / `false`)
  - Purpose: whether OPs should automatically bypass binding.
  - Recommendations:
    - Enable in development/testing for convenience;
    - In production, enable or disable based on your security requirements.

---

## 4. Guest Mode (`guest-mode`)

Controls behaviour of players who have not completed binding yet.

Typical options (names may vary slightly):

- **`guest-mode.allow-move`**
  - Whether unbound players are allowed to move.

- **`guest-mode.allow-chat`**
  - Whether unbound players are allowed to chat.

- **`guest-mode.allow-command` / `guest-mode.allowed-commands`**
  - Whether unbound players may run commands;
  - Which commands are whitelisted (e.g. `/bind` commands).

By tuning guest mode, you can:

- Prevent unbound players from damaging your world;
- Still allow them some freedom (walk around spawn, read announcements, etc.).

---

## 5. Custom Fields (`meta` / `custom-fields`)

AuthWithQq supports collecting extra information on the web auth page (e.g. school, major, student ID).

Example configuration:

```yaml
meta:
  - name: "school"
    type: "text"
    label: "School"
    required: true
  - name: "major"
    type: "text"
    label: "Major"
    required: false
```

Field description:

- `name`: internal key used in storage and APIs;
- `type`: field type (e.g. `text`, `number`, etc.);
- `label`: human‑readable label shown on the web page;
- `required`: whether this field is mandatory.

Related API:

- `GET /api/meta` – returns this list so front‑ends can dynamically build forms.

---

## 6. Logging & Debugging

If the config includes logging/debug options, you can:

- enable more verbose debug logs while testing;
- log API calls for auditing.

Recommendations:

- Avoid overly verbose logging in production (performance & privacy concerns);
- Use detailed logs temporarily on test servers when diagnosing issues.

---

## 7. After Changing Config

Each time you edit `config.yml`:

1. Double‑check YAML indentation (spaces only, no stray tabs);
2. Reload the plugin:
   - `/auth reload`
3. Watch the console/log for any errors;
4. If issues occur, revert from a backup and re‑apply changes step by step.

It is strongly recommended to **back up `config.yml`** before major changes so you can easily roll back.

