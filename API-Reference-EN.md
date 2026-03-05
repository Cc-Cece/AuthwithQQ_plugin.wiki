## API Reference (RESTful)

AuthWithQq exposes a set of RESTful APIs for integration with QQ bots, web backends, and other services.

> The examples below are based on the current README. Exact fields may change; always confirm against your running instance and configuration.

---

## General Notes

- **Base URL**
  - `http://[SERVER_IP]:[PORT]/`
  - Example: `http://yourserver.com:8081/`

- **Authentication**
  - For admin/sensitive endpoints, add the header:
    - `X-API-Token: YOUR_CONFIGURED_TOKEN`
  - The token value comes from `server.token` in `config.yml`.

- **Data Format**
  - Requests: JSON (`Content-Type: application/json`)
  - Responses: JSON

---

## 1. Get Custom Field Metadata

### `GET /api/meta`

- **Description**
  - Returns the list of custom fields defined in `config.yml`, so front‑ends can build dynamic forms.
- **Authentication**
  - No authentication required.

- **Sample Response (200 OK)**

```json
[
  {
    "name": "school",
    "type": "text",
    "label": "School",
    "required": true
  },
  {
    "name": "major",
    "type": "text",
    "label": "Major",
    "required": false
  }
]
```

---

## 2. Player QQ Binding

### `POST /api/bind`

- **Description**
  - Completes QQ binding for a player using a verification code.
- **Authentication**
  - No `X-API-Token` required; the verification code itself serves as proof.

- **Request Body (application/json)**

```json
{
  "uuid": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "qq": 1234567890,
  "code": "123456",
  "meta": {
    "school": "Example University",
    "major": "Computer Science"
  }
}
```

- **Fields**
  - `uuid`: player’s Minecraft UUID;
  - `qq`: player’s QQ number;
  - `code`: verification code from `/bind getcode` or your QQ bot;
  - `meta`: optional JSON object with custom fields.

- **Success Response (200 OK)**

```json
{
  "success": true
}
```

- **Error Responses (400 Bad Request)**

```json
{
  "success": false,
  "error": "Invalid or expired code"
}
```

or:

```json
{
  "success": false,
  "error": "This QQ number has reached the binding limit"
}
```

---

## 3. Get Live Server Status

### `GET /api/status`

- **Description**
  - Returns live metrics such as TPS, RAM usage, and current online players.
- **Authentication**
  - Requires `X-API-Token`.

- **Sample Response (200 OK)**

```json
{
  "online_players": 10,
  "max_players": 20,
  "tps": 19.98,
  "ram_free": 1024,
  "ram_total": 2048,
  "online_player_names": ["Steve", "Alex", "Player3"]
}
```

---

## 4. Get All Bound Players

### `GET /api/players`

- **Description**
  - Returns detailed information for all bound players.
- **Authentication**
  - Requires `X-API-Token`.

- **Sample Response (200 OK)**

```json
[
  {
    "UUID": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
    "Name": "Steve",
    "QQ": "1234567890",
    "Created": "1700000000000",
    "school": "Example University",
    "major": "Computer Science"
  },
  {
    "UUID": "f1e2d3c4-b5a6-9876-5432-10fedcba9876",
    "Name": "Alex",
    "QQ": "9876543210",
    "Created": "1700000000000"
  }
]
```

---

## 5. Unbind a Player

### `POST /api/unbind`

- **Description**
  - Unbinds the QQ account associated with the specified player UUID and updates in‑game state accordingly.
- **Authentication**
  - Requires `X-API-Token`.

- **Request Body**

```json
{
  "uuid": "a1b2c3d4-e5f6-7890-1234-567890abcdef"
}
```

- **Success Response (200 OK)**

```json
{
  "success": true
}
```

---

## 6. Get Current Plugin Configuration

### `GET /api/config`

- **Description**
  - Returns the current runtime configuration. Sensitive values (e.g. `server.token`) are masked.
- **Authentication**
  - Requires `X-API-Token`.

- **Sample Response (200 OK)**

```json
{
  "binding.code-length": 6,
  "binding.code-expiration": 300,
  "binding.max-accounts-per-qq": 1,
  "binding.max-bots-per-player": 0,
  "whitelist.players": [],
  "whitelist.bypass-ops": true,
  "server.port": 8081,
  "server.token": "********",
  "guest-mode.allow-move": true
  // ... other config entries
}
```

---

## 7. Bot Binding & Unbinding

### `POST /api/bot/bind`

- **Description**
  - Binds a bot to a specified player (owner).
- **Authentication**
  - Requires `X-API-Token`.

- **Request Body**

```json
{
  "owner_uuid": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "bot_name": "MyBotName"
}
```

- **Fields**
  - `owner_uuid`: UUID of the real player who owns the bot;
  - `bot_name`: name of the bot.

- **Success Response (200 OK)**

```json
{
  "success": true
}
```

- **Error Responses (400 Bad Request)**

```json
{
  "success": false,
  "error": "Owner is not bound to a QQ"
}
```

or:

```json
{
  "success": false,
  "error": "Reached max bot binding limit"
}
```

---

### `POST /api/bot/unbind`

- **Description**
  - Unbinds a bot owned by a given player.
- **Authentication**
  - Requires `X-API-Token`.

- **Request Body**

```json
{
  "owner_uuid": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "bot_name": "MyBotName"
}
```

- **Success Response (200 OK)**

```json
{
  "success": true,
  "message": "Bot MyBotName unbound successfully"
}
```

- **Error Response (400 Bad Request)**

```json
{
  "success": false,
  "error": "Bot not found or not owned by you"
}
```

---

## 8. Recommendations

- Always use HTTPS or private networks for admin APIs to protect the token;
- Keep tokens out of public repositories (use environment variables or config files excluded from VCS);
- If you suspect token leakage:
  1. Change `server.token` in `config.yml` to a new strong value;
  2. Reload or restart the server;
  3. Update all services (bots, proxies, etc.) to use the new token.

