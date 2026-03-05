## API 接口文档（RESTful）

AuthWithQq 提供了一组 RESTful API，便于与 QQ 机器人、网站后台或其他服务进行对接。

> 注意：以下示例基于当前 README 中的接口设计，具体字段可能随版本变化，请以实际运行结果与配置为准。

---

## 通用说明

- **基础 URL**
  - `http://[服务器IP]:[端口]/`
  - 示例：`http://yourserver.com:8081/`

- **认证方式**
  - 对于管理类或敏感接口，需要在请求头中添加：
    - `X-API-Token: YOUR_CONFIGURED_TOKEN`
  - 该 Token 来自 `config.yml` 中的 `server.token` 配置项。

- **数据格式**
  - 请求体：JSON（`Content-Type: application/json`）
  - 响应：JSON

---

## 1. 获取自定义字段信息

### `GET /api/meta`

- **描述**
  - 获取 `config.yml` 中定义的自定义字段列表，用于 Web 认证页面动态生成表单。
- **认证**
  - 无需认证。

- **响应示例（200 OK）**

```json
[
  {
    "name": "school",
    "type": "text",
    "label": "学校",
    "required": true
  },
  {
    "name": "major",
    "type": "text",
    "label": "专业",
    "required": false
  }
]
```

---

## 2. 玩家 QQ 绑定

### `POST /api/bind`

- **描述**
  - 玩家通过验证码完成 QQ 绑定。
- **认证**
  - 无需 `X-API-Token`，验证码本身起到身份验证作用。

- **请求体（application/json）**

```json
{
  "uuid": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "qq": 1234567890,
  "code": "123456",
  "meta": {
    "school": "清华大学",
    "major": "计算机科学"
  }
}
```

- 字段说明
  - `uuid`：玩家的 Minecraft UUID；
  - `qq`：玩家的 QQ 号；
  - `code`：玩家从 `/bind getcode` 或 QQ 机器人处获取的验证码；
  - `meta`：可选，自定义字段键值对。

- **成功响应示例（200 OK）**

```json
{
  "success": true
}
```

- **失败响应示例（400 Bad Request）**

```json
{
  "success": false,
  "error": "验证码无效或已过期"
}
```

或：

```json
{
  "success": false,
  "error": "此QQ号码已达到绑定上限"
}
```

---

## 3. 获取服务器实时状态

### `GET /api/status`

- **描述**
  - 获取服务器的 TPS、内存使用、在线玩家数量和玩家列表等信息。
- **认证**
  - 需要 `X-API-Token`。

- **示例响应（200 OK）**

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

## 4. 获取已绑定玩家数据

### `GET /api/players`

- **描述**
  - 获取数据库中所有已绑定玩家的详细信息。
- **认证**
  - 需要 `X-API-Token`。

- **示例响应（200 OK）**

```json
[
  {
    "UUID": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
    "Name": "Steve",
    "QQ": "1234567890",
    "Created": "1700000000000",
    "school": "清华大学",
    "major": "计算机科学"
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

## 5. 解绑玩家 QQ

### `POST /api/unbind`

- **描述**
  - 根据玩家 UUID 解绑其 QQ 号，并同步游戏内状态。
- **认证**
  - 需要 `X-API-Token`。

- **请求体示例**

```json
{
  "uuid": "a1b2c3d4-e5f6-7890-1234-567890abcdef"
}
```

- **成功响应示例（200 OK）**

```json
{
  "success": true
}
```

---

## 6. 获取当前插件配置

### `GET /api/config`

- **描述**
  - 获取插件当前运行时配置。敏感字段（如 `server.token`）会被掩码处理。
- **认证**
  - 需要 `X-API-Token`。

- **示例响应（200 OK）**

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
  // ... 其他配置项
}
```

---

## 7. 假人绑定与解绑

### `POST /api/bot/bind`

- **描述**
  - 为指定玩家绑定一个假人名额。
- **认证**
  - 需要 `X-API-Token`。

- **请求体示例**

```json
{
  "owner_uuid": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "bot_name": "MyBotName"
}
```

- 字段说明
  - `owner_uuid`：假人所有者（已绑定 QQ 的真实玩家）的 UUID；
  - `bot_name`：假人的名称。

- **成功响应示例（200 OK）**

```json
{
  "success": true
}
```

- **失败响应示例（400 Bad Request）**

```json
{
  "success": false,
  "error": "Owner is not bound to a QQ"
}
```

或：

```json
{
  "success": false,
  "error": "达到假人绑定上限"
}
```

---

### `POST /api/bot/unbind`

- **描述**
  - 解绑指定玩家名下的假人。
- **认证**
  - 需要 `X-API-Token`。

- **请求体示例**

```json
{
  "owner_uuid": "a1b2c3d4-e5f6-7890-1234-567890abcdef",
  "bot_name": "MyBotName"
}
```

- **成功响应示例（200 OK）**

```json
{
  "success": true,
  "message": "Bot MyBotName unbound successfully"
}
```

- **失败响应示例（400 Bad Request）**

```json
{
  "success": false,
  "error": "Bot not found or not owned by you"
}
```

---

## 8. 使用建议

- 所有管理类接口请务必通过 HTTPS 或内网访问，以避免 Token 泄露；
- 对接 QQ 机器人时，建议只在机器人配置中保存 Token，不在代码仓库中明文提交；
- 若怀疑 Token 泄露，请立即修改 `config.yml` 中的 `server.token` 并重载/重启服务器。

