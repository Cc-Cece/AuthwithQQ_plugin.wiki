## In‑Game Commands

AuthWithQq exposes two main command groups:

- Player self‑service binding commands: `/bind`
- Admin management commands: `/auth`

---

## 1. Player Commands: `/bind`

Regular players use `/bind` to complete QQ binding and manage their bots.

> Note: exact syntax may vary slightly between versions; use `/help bind` in‑game for the latest list.

### `/bind getcode`

- **Purpose**
  - Obtain the current account’s **verification code** for QQ binding.
  - This code is used on the web auth page or via your QQ bot.

- **Typical Flow**
  1. Player joins the server;
  2. Runs `/bind getcode` in chat;
  3. Copies the returned code;
  4. Opens the web auth page or follows your QQ bot instructions;
  5. Completes the QQ binding flow.

---

### `/bind profile`

- **Purpose**
  - Get a link to the player’s profile page, showing their current binding info.

- **Use Cases**
  - Verify whether the account is already bound;
  - Check stored data such as QQ and custom fields.

---

### `/bind bot add <botName>`

- **Purpose**
  - Bind a bot/fakeplayer to the current player.

- **Prerequisites**
  - `binding.max-bots-per-player` > 0 in `config.yml`;
  - The player is already bound to a QQ account;
  - The bot name is valid for your fakeplayer plugin.

- **Example**
  - `/bind bot add MyBot_1`

---

### `/bind bot remove <botName>`

- **Purpose**
  - Unbind a bot previously associated with the current player.

- **Example**
  - `/bind bot remove MyBot_1`

---

## 2. Admin Commands: `/auth`

All `/auth` commands require **OP permission** (or the appropriate permission nodes if configured).

> Be cautious when granting `/auth` permissions, as misuse can bypass binding logic or disrupt data.

### `/auth reload`

- **Purpose**
  - Reload plugin configuration (e.g. `config.yml`) without restarting the server.

- **When to Use**
  - After editing `config.yml` (whitelist, guest mode, custom fields, etc.).

---

### `/auth csv export`

- **Purpose**
  - Export all current binding data to an `export.csv` file.

- **Use Cases**
  - Back up binding data;
  - Prepare for server migration or major changes.

---

### `/auth csv import`

- **Purpose**
  - Import player binding data from an `import.csv` file.

- **Use Cases**
  - Migrate data from an old server to a new one;
  - Import data that was edited or generated externally.

> Always back up existing data before performing imports and test on a staging server when possible.

---

### `/auth whitelist add <playerName>`

- **Purpose**
  - Add a player to the plugin‑managed whitelist, allowing them to bypass QQ binding.

- **Use Cases**
  - Trusted technical accounts, temporary test accounts, etc.

---

### `/auth whitelist remove <playerName>`

- **Purpose**
  - Remove a player from the plugin whitelist so that binding checks apply again.

- **Use Cases**
  - A previously exempted account should now follow normal binding rules.

---

### `/auth bind <playerName> <qq>`

- **Purpose**
  - Manually bind a QQ number to a player, without requiring them to use web/robot flow.

- **Use Cases**
  - Helping players who have issues with the standard flow;
  - Importing QQ data collected offline.

---

### `/auth unbind <playerName>`

- **Purpose**
  - Force‑unbind a player from their QQ account.

- **Use Cases**
  - Player changes QQ;
  - Security / dispute resolution;
  - Clearing invalid bindings.

---

### `/auth bot add <ownerPlayerName> <botName>`

- **Purpose**
  - Grant and bind a bot slot to the specified player.

- **Example**
  - `/auth bot add RealPlayer MyBot_1`

- **Use Cases**
  - Centralized bot naming and assignment by admins;
  - Helping players who are not comfortable with commands.

---

## 3. Summary & Best Practices

- For players:
  - Use `/bind getcode` and your QQ/web flow for binding;
  - Use `/bind profile` and `/bind bot ...` for status and bots.
- For admins:
  - Use `/auth reload` after config changes;
  - Use `/auth csv export/import` for backup and migration;
  - Manage bypass rules via `/auth whitelist ...`;
  - Handle exceptional bindings via `/auth bind` and `/auth unbind`.

For automation or bots that need deeper integration, see [[API-Reference-EN|API Reference]].

