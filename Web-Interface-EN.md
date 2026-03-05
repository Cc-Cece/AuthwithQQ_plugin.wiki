## Web Interfaces & HTTP Service

AuthWithQq includes a lightweight embedded HTTP server that powers the auth page, dashboard, and admin console.

---

## 1. HTTP Service Basics

- **Listen Address**
  - IP: typically the server IP or `0.0.0.0` (depending on implementation);
  - Port: controlled by `server.port` in `config.yml` (e.g. `8081`).

- **Access Methods**
  - Directly from a browser;
  - Or via a reverse proxy (e.g. Nginx, Caddy) mapped to a domain.

Examples:

- `http://yourserver.com:8081/...`
- `http://127.0.0.1:8081/...`

Replace `yourserver.com` and the port with your actual domain/IP and configured port.

---

## 2. Player Auth Page (`/web/auth.html`)

**Example URL:**

- `http://[SERVER_IP]:[PORT]/web/auth.html?uuid=xxx&name=xxx`

For instance:

- `http://yourserver.com:8081/web/auth.html?uuid=a1b2c3d4-e5f6-7890-1234-567890abcdef&name=Steve`

**Purpose:**

- Players use this page to:
  - enter their QQ number;
  - enter the verification code obtained via `/bind getcode` or from a QQ bot;
  - optionally fill in custom fields (school, major, etc.) defined in config.

**Recommended Flow:**

1. Player joins the server;
2. In chat, runs `/bind getcode` to obtain a one‑time code (or receives one via QQ bot);
3. Player opens the web auth page (a link from your bot / announcements);
4. Player fills in QQ, code, and any required custom fields, then submits;
5. Backend calls `POST /api/bind` to complete binding;
6. Player’s in‑game state updates, leaving guest mode and gaining full access.

---

## 3. Server Dashboard (`/dashboard`)

**Example URL:**

- `http://[SERVER_IP]:[PORT]/dashboard`

For example:

- `http://yourserver.com:8081/dashboard`

**Functionality:**

- Shows basic live metrics, such as:
  - online player count and max player slots;
  - TPS;
  - memory usage;
  - list of online players.

**Use Cases:**

- Quick health check for admins / ops;
- Simple status panel to embed in a website.

---

## 4. Admin Console (`/admin`)

**Example URL:**

- `http://[SERVER_IP]:[PORT]/admin`

For example:

- `http://yourserver.com:8081/admin`

**Access Control:**

- Requires the API token for access:
  - Typically requested by a browser prompt or input field;
  - Or passed via URL as `?token=YOUR_API_TOKEN`.

**Typical Features (may vary by version):**

- View list/details of all bound players;
- Search players by name, UUID, QQ, etc.;
- Force‑unbind players;
- Manage whitelist and bots.

> Security note: keep `server.token` secret and share the admin console only with trusted staff.

---

## 5. Integration with QQ Bots / Reverse Proxies

### With QQ Bots

- A QQ bot can:
  - send auth links to players;
  - call plugin APIs such as `POST /api/bind` and `GET /api/status`;
  - display live server status in QQ groups.

For admin‑level APIs, include the header:

- `X-API-Token: YOUR_CONFIGURED_TOKEN`

### With Reverse Proxies (e.g. Nginx)

If you want to expose the web UI via a domain like `https://auth.yourserver.com`:

1. Configure your reverse proxy to forward traffic to:
   - `http://127.0.0.1:server.port`
2. Set up HTTPS certificates for secure access;
3. Optionally add extra access controls (HTTP basic auth, IP allow lists, etc.).

> Tip: when using a reverse proxy, you can restrict direct external access to the raw HTTP port, allowing only the proxy to connect.

---

## 6. Common Issues

Some issues are also covered in [[FAQ-EN|FAQ]]:

- **Dashboard or admin page not reachable**
  - Check that the Minecraft server is running and the plugin is enabled;
  - Confirm `server.port` is correct and open;
  - Verify your reverse proxy configuration, if any.

- **Unauthorized when accessing `/admin`**
  - Make sure you are passing the correct token (via prompt or `?token=...`);
  - Confirm `server.token` in `config.yml` matches what you’re using;
  - Ensure the proxy is not stripping or altering headers/parameters.

