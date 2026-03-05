## Plugin Overview

**AuthWithQq** is a multi‑purpose plugin that provides **QQ account‑based authentication** for Minecraft servers.  
It is designed for servers that want to uniquely identify players by their QQ account, prevent multi‑account abuse, and offer a web‑based management experience.

Core capabilities include:

- Player identity verification via QQ binding;
- An embedded lightweight HTTP server with web auth pages and admin console;
- A live server status dashboard (TPS, memory usage, online players, etc.);
- Bot/Fakeplayer binding & management;
- A RESTful API for integration with QQ bots, websites, or other services.

---

## Main Features

- **QQ Binding & Authentication**  
  Players are required to complete QQ binding before they can fully play.  
  Unbound players can be restricted to a “guest mode” with limited actions.

- **Web Authentication Page**  
  Built‑in web pages (such as `auth.html`) allow players to finish QQ binding in a browser.  
  Custom fields (e.g. school, major) are supported for extra info collection.

- **Live Server Dashboard**  
  A `/dashboard` page shows basic runtime metrics:
  - current online player count;
  - TPS;
  - memory usage;
  - online player list, etc.

- **Web Admin Console**  
  An `/admin` console lets administrators:
  - view and search bound players;
  - forcibly bind/unbind QQ accounts;
  - manage whitelist and bots;
  - all protected by an API token.

- **Flexible Auth Logic**  
  Supports combinations such as:
  - whitelist players bypassing verification;
  - OPs skipping verification;
  - bots/NPCs being automatically allowed.

- **Multi‑Account Limits**  
  Configure how many Minecraft accounts can be bound to a single QQ account,  
  effectively controlling alt account usage.

- **Bot / Fakeplayer Support**  
  Compatible with fakeplayer‑style plugins.  
  Bots can be bound to real players and managed via commands or APIs.

- **Open RESTful API**  
  Exposes endpoints for:
  - player binding/unbinding;
  - server status querying;
  - configuration lookup;
  - bot management, etc.

---

## Typical Use Cases

- Servers that want each player to be uniquely identified by a QQ account (e.g. campus / community servers);
- Servers that need to **limit multi‑account abuse** (alts, farms, etc.);
- Ops teams that prefer a **web‑based admin console** for managing players;
- Infrastructures that integrate heavily with **QQ bots or web backends**.

---

## Compatibility & Requirements (Short)

For full details, see [[Installation-EN|Installation & Requirements]]. In short:

- Server versions: **Minecraft 1.20.x – 1.21.x** (others untested / use at your own risk);  
- Server core: recommended **Paper**, compatible with **Spigot / Bukkit**;  
- Java: requires **Java 21 or newer**.

If you want to run on older versions (e.g. 1.16.5 or 1.12.2), you will likely need to:

- downgrade the Paper API dependency in the source;  
- adjust code where APIs differ;  
- rebuild the plugin and test thoroughly.

