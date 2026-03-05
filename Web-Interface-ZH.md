## Web 界面与 HTTP 服务

AuthWithQq 内置了一个轻量级 HTTP 服务器，用于提供认证页面、服务器看板以及 Web 管理后台。

---

## 1. HTTP 服务基础

- **监听地址**
  - IP：通常为服务器 IP（可配置监听在 `0.0.0.0` 或本地地址，视实现而定）；
  - 端口：由 `config.yml` 中的 `server.port` 控制，例如 `8081`。

- **访问方式**
  - 浏览器直接访问对应地址；
  - 或通过反向代理（如 Nginx、Caddy 等）映射到域名。

示例：

- `http://yourserver.com:8081/...`
- `http://127.0.0.1:8081/...`

请将 `yourserver.com` 和端口替换为你自己的服务器域名/IP 与实际配置的端口。

---

## 2. 玩家认证页面（/web/auth.html）

**路径示例：**

- `http://[服务器IP]:[端口]/web/auth.html?uuid=xxx&name=xxx`

例如：

- `http://yourserver.com:8081/web/auth.html?uuid=a1b2c3d4-e5f6-7890-1234-567890abcdef&name=Steve`

**用途：**

- 玩家通过该页面输入：
  - 自己的 QQ 号；
  - 从游戏内 `/bind getcode` 或 QQ 机器人处获取的验证码；
  - 以及（可选）服务器配置的自定义字段信息（如学校、专业等）。

**工作流程（推荐）：**

1. 玩家进入游戏；
2. 通过 `/bind getcode` 获取验证码，或由 QQ 机器人主动下发；
3. 玩家打开 Web 认证页面（可以是机器人发送的链接，也可以是公告中的链接），填写信息并提交；
4. 后端通过 `POST /api/bind` 接口完成 QQ 绑定；
5. 玩家在游戏内状态更新，退出游客模式，获得完整权限。

---

## 3. 服务器看板（/dashboard）

**路径示例：**

- `http://[服务器IP]:[端口]/dashboard`

例如：

- `http://yourserver.com:8081/dashboard`

**功能：**

- 展示当前服务器的一些实时信息，例如：
  - 在线玩家数量与上限；
  - 当前 TPS；
  - 内存使用情况；
  - 在线玩家列表等。

**适用场景：**

- 运维人员快速查看服务器状态；
- 在 Web 页面中嵌入一个简易状态监控面板。

---

## 4. 管理员后台（/admin）

**路径示例：**

- `http://[服务器IP]:[端口]/admin`

例如：

- `http://yourserver.com:8081/admin`

**访问控制：**

- 进入 `/admin` 页面时，会要求提供 API Token：
  - 通常通过浏览器弹窗或表单输入；
  - 也可以直接在 URL 后添加 `?token=YOUR_API_TOKEN`。

**主要功能（视实现版本而定）：**

- 查看所有已绑定玩家的列表与详情；
- 搜索玩家（按玩家名、UUID、QQ 号等）；
- 强制解绑玩家 QQ；
- 管理白名单与假人绑定等。

> 注意：为了服务器安全，请务必妥善保管 `server.token`，只将后台地址和 Token 提供给受信任的管理员。

---

## 5. 与 QQ 机器人/反向代理的结合

### 与 QQ 机器人配合

- QQ 机器人可以：
  - 发送 Web 认证链接给玩家；
  - 调用插件提供的 API（如 `POST /api/bind`、`GET /api/status` 等）；
  - 在群里展示服务器在线人数、TPS 等状态。

要使用管理类 API，请在请求头中加上：

- `X-API-Token: YOUR_CONFIGURED_TOKEN`

### 与反向代理（Nginx 等）结合

如果你希望通过域名访问 Web 界面（例如 `https://auth.yourserver.com`），可以：

1. 在反向代理中配置：
   - 将 `/` 或特定路径转发到 `http://127.0.0.1:server.port`；
2. 配置 HTTPS 证书，提高安全性；
3. 根据需要增加访问控制（如 HTTP Basic Auth、IP 限制等）。

> 提示：若使用反向代理，请确保插件监听地址与端口允许本地访问，并在防火墙中适当收紧外网对该端口的直接访问。

---

## 6. 常见问题

部分常见问题，也可参考 [[FAQ-ZH|常见问题（FAQ）]]：

- **访问 `/dashboard` 或 `/admin` 报错/超时**
  - 检查服务器是否正常运行；
  - 检查 `server.port` 是否配置正确，且端口已开放；
  - 若使用反向代理，检查反代配置是否正确。

- **浏览器访问 `/admin` 时提示未授权**
  - 确认 URL 中是否包含正确的 `token` 参数，或在弹出框中正确输入了 API Token；
  - 确认 `config.yml` 中的 `server.token` 与使用的一致。

