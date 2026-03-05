## Installation & Requirements

This page walks you through installing AuthWithQq and verifying that it runs correctly.

---

## Requirements

- **Minecraft Server Version**
  - Recommended: **1.20.x – 1.21.x**
  - Other versions: not officially tested; try at your own risk.

- **Server Core**
  - Recommended: **Paper**
  - Compatible: **Spigot / Bukkit**

- **Java Environment**
  - Requires **Java 21 or newer**.
  - Make sure the server is actually launched with Java 21+ (not an older JRE left in `PATH`).

- **Network & Firewall**
  - The plugin runs its own HTTP server and needs an open port (e.g. `8081`, defined in `config.yml` as `server.port`).
  - If you are using a panel (Pterodactyl, proprietary hosting panels, etc.), ensure that:
    - the port is exposed by the panel;
    - the host firewall allows access from the outside (or at least from your reverse proxy).

---

## Downloading the Plugin

1. Open the project’s GitHub Releases page.  
2. Download the latest plugin JAR, e.g.:
   - `AuthWithQq-1.11-SNAPSHOT.jar` (actual version may differ).

---

## Installation Steps

1. **(Recommended) Stop the Server**
   - Gracefully shut down your Minecraft server to avoid file locks or partial reload issues.

2. **Place the Plugin JAR**
   - Copy the downloaded JAR into the server’s `plugins` directory.
   - If you already have an older version of AuthWithQq, back up the old JAR and config files first.

3. **Start the Server**
   - Start or restart your server.
   - On first run, the plugin will create its data directory, e.g. `plugins/AuthWithQq/`, and default config files such as `config.yml`.

4. **Check for Successful Load**
   - Look for `AuthWithQq` entries in the console/logs.
   - If errors occur, first verify:
     - Java version (must be 21+);
     - server core version (too old?);
     - whether the JAR is intact (re‑download if needed).

---

## Initial Configuration (Mandatory for First‑Time Setup)

After confirming the plugin has loaded, edit:

- `plugins/AuthWithQq/config.yml`

At minimum, set:

- `server.port` – HTTP listen port (e.g. `8081`);
- `server.token` – API token for admin/sensitive endpoints (**use a strong secret**);
- `binding.max-accounts-per-qq` – maximum number of Minecraft accounts per QQ;
- `binding.max-bots-per-player` – maximum number of bots per real player (set `0` if you don’t use bots).

You may also want to adjust:

- `whitelist.players` – list of player names that can bypass binding;
- `whitelist.bypass-ops` – whether OPs should bypass verification by default;
- `guest-mode` options – how restricted unbound players should be (movement, chat, commands, etc.).

After editing, apply the config in‑game or from console:

- `/auth reload`

No full server restart is required for config reload.

---

## Quick Health Check

1. **Plugin Loaded**
   - Confirm there are no critical errors in the startup log and that AuthWithQq reports as enabled.

2. **Commands Registered**
   - In‑game (as OP), run:
     - `/auth reload`
   - If the command is recognized and runs without errors, commands are working.

3. **HTTP Server Reachable**
   - In your browser, open (replace with your actual host/port):
     - `http://yourserver.com:8081/dashboard`
   - If you see the dashboard page, the HTTP service is functioning.

If any of these steps fail, cross‑check your environment and configuration, then see [[FAQ-EN|FAQ]] for troubleshooting tips.

