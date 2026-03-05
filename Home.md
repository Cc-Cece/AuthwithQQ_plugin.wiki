## AuthWithQq 插件 Wiki（中文）

欢迎使用 **AuthWithQq** —— 为 Minecraft 服务器提供 QQ 账号绑定认证的多功能插件。

本 Wiki 旨在帮助服主和开发者快速了解、部署和扩展 AuthWithQq 插件。

---

## 目录

- [[Overview-ZH|插件概览]]
- [[Installation-ZH|安装与环境要求]]
- [[Configuration-ZH|配置说明（config.yml）]]
- [[Web-Interface-ZH|Web 界面与 HTTP 服务]]
- [[Commands-ZH|游戏内指令说明]]
- [[API-Reference-ZH|API 接口文档]]
- [[FAQ-ZH|常见问题（FAQ）]]
- [[Development-ZH|构建与二次开发]]

---

## 英文文档 / English Documentation

如果你更习惯阅读英文，请访问：

- [[Home-EN|AuthWithQq Plugin Wiki (English)]]

## 简介 / Introduction

AuthWithQq 是一款为 Minecraft 服务器提供 **QQ 账号绑定认证** 的多功能插件，集成了内置 HTTP 服务器、Web 认证页面、服务器看板和管理后台等功能，帮助服主更安全、便捷地管理玩家。

AuthWithQq is a multi‑purpose **QQ account binding & authentication** plugin for Minecraft servers. It ships with an embedded HTTP server, web auth pages, a simple live dashboard, and an admin console to help server owners manage players securely and efficiently.

---

## 主要特性 / Key Features

- **QQ 绑定认证 / QQ Binding & Authentication**  
  - 玩家需要完成 QQ 绑定后才能正常游玩或解除游客限制。  
  - Players must bind their QQ account before they can fully access the server or leave guest mode.

- **Web 认证页面 / Web Auth Page**  
  - 内置认证页面，支持自定义字段（如学校、专业等），可通过浏览器完成绑定。  
  - Built‑in web auth page with customizable fields (e.g., school, major) so players can complete binding in a browser.

- **服务器看板 / Live Server Dashboard**  
  - 通过网页查看 TPS、内存占用、在线人数与玩家列表。  
  - View TPS, memory usage, online player count and player list via a simple web dashboard.

- **Web 管理后台 / Web Admin Console**  
  - 管理员可在网页上查看/解绑玩家、管理白名单和假人。  
  - Admins can inspect & unbind players, manage whitelist and bots from a web UI.

- **灵活认证逻辑 / Flexible Validation Logic**  
  - 支持白名单、OP 跳过验证，自动放行假人等。  
  - Supports whitelist, OP‑bypass and automatic allowance for bot/NPC players.

- **多账号限制 / Multi‑Account Limits**  
  - 可限制单个 QQ 号最多绑定的 MC 账号数量。  
  - Limit how many Minecraft accounts can be bound to a single QQ number.

- **假人支持 / Bot Player Support**  
  - 兼容假人插件（如 Fakeplayer），支持绑定/解绑假人。  
  - Works with fake player plugins and lets you bind/unbind bots.

- **指令与开放 API / Commands & Open API**  
  - `/auth` 管理指令、`/bind` 玩家指令 + 一套 RESTful API 接口。  
  - `/auth` admin commands, `/bind` player commands, and a RESTful API for integrations.

---

## 环境要求 / Requirements

- **服务端版本 / Server Version**: Minecraft **1.20.x – 1.21.x**（其它版本请自行测试）  
  Minecraft **1.20.x – 1.21.x** (other versions not officially tested).
- **服务端核心 / Server Core**: 推荐 **Paper**，兼容 **Spigot/Bukkit**  
  Recommended **Paper**, compatible with **Spigot/Bukkit**.
- **Java 版本 / Java Version**: **Java 21** 或更高 / **Java 21** or newer.
- 若需在 1.20 以下版本使用，可能需要下调 API 版本并重新构建插件。  
  For versions below 1.20 you may need to lower the Paper API version and rebuild.

---

## 快速开始 / Quick Start

1. **下载插件 / Download the Plugin**  
   - 前往 GitHub Releases 页面下载最新 `AuthWithQq-xx.xx-SNAPSHOT.jar`。  
   - Go to the GitHub Releases page and download the latest `AuthWithQq-xx.xx-SNAPSHOT.jar`.

2. **安装插件 / Install**  
   - 将 JAR 放入服务器根目录下的 `plugins` 文件夹。  
   - Put the JAR file into your server `plugins` folder.

3. **启动服务器 / Start the Server**  
   - 启动或重启服务器，自动生成默认配置文件。  
   - Start or restart the server to generate default config files.

4. **配置插件 / Configure**  
   - 编辑 `plugins/AuthWithQq/config.yml`：  
     - 设置 HTTP 端口 `server.port`  
     - 设置 API Token `server.token`  
     - 配置绑定逻辑、白名单、游客模式等。  
   - Edit `plugins/AuthWithQq/config.yml`:  
     - Set HTTP port via `server.port`  
     - Set API token via `server.token`  
     - Configure binding rules, whitelist, guest mode, etc.

5. **重载配置 / Apply Config**  
   - 在游戏内执行 `/auth reload`，无需重启服务器。  
   - Run `/auth reload` in‑game, no server restart needed.

6. **开始绑定 / Start Binding**  
   - 玩家进入服务器后，使用 `/bind getcode` 或通过机器人指令获取验证码，再访问 Web 页面完成认证。  
   - Players join the server, get a verification code via `/bind getcode` or your QQ bot, then use the web page to complete binding.

---

## Web 界面 / Web Interfaces

插件内置轻量级 HTTP 服务器，启用后即可通过浏览器访问下列地址（用你的服务器 IP 和端口替换示例中的 `yourserver.com:8081`）。  
The plugin includes a lightweight HTTP server. Once enabled, you can access the following endpoints in a browser (replace `yourserver.com:8081` with your own host and port).

- **玩家认证页面 / Player Auth Page**  
  - `http://[服务器IP]:[端口]/web/auth.html?uuid=xxx&name=xxx`  
  - 示例 / Example: `http://yourserver.com:8081/web/auth.html?uuid=...&name=Steve`

- **服务器看板 / Server Dashboard**  
  - `http://[服务器IP]:[端口]/dashboard`  
  - 示例 / Example: `http://yourserver.com:8081/dashboard`

- **管理员控制台 / Admin Console**  
  - `http://[服务器IP]:[端口]/admin`  
  - 访问时需要在浏览器弹窗中输入 API Token，或在 URL 后添加 `?token=YOUR_API_TOKEN`。  
  - Requires entering the API token in the browser prompt or appending `?token=YOUR_API_TOKEN` to the URL.

---

## 玩家指令 / Player Commands (`/bind`)

- `/bind getcode`  
  - **中文**：获取当前绑定验证码，用于在 Web 或 QQ 机器人中完成绑定。  
  - **EN**: Get your current binding verification code for use on the web or via QQ bot.

- `/bind profile`  
  - **中文**：获取个人资料页面链接，用于查看当前绑定信息。  
  - **EN**: Get a link to your profile page showing current binding info.

- `/bind bot add <假人名 / botName>`  
  - **中文**：将一个假人绑定到自己名下（需配置 `max-bots-per-player` > 0）。  
  - **EN**: Bind a bot player under your account (requires `max-bots-per-player` > 0).

- `/bind bot remove <假人名 / botName>`  
  - **中文**：解绑自己名下的假人。  
  - **EN**: Unbind a bot that belongs to you.

---

## 管理员指令 / Admin Commands (`/auth`)

所有 `/auth` 指令需要 OP 权限。  
All `/auth` commands require OP permission.

- `/auth reload`  
  - **中文**：重载配置文件。  
  - **EN**: Reload plugin configuration.

- `/auth csv export` / `/auth csv import`  
  - **中文**：导出/导入所有玩家绑定数据到 `export.csv` / 从 `import.csv` 读入。  
  - **EN**: Export/import all binding data to `export.csv` / from `import.csv`.

- `/auth whitelist add <玩家名 / playerName>`  
  - **中文**：将玩家加入白名单，可跳过绑定。  
  - **EN**: Add a player to whitelist so they can bypass binding.

- `/auth whitelist remove <玩家名 / playerName>`  
  - **中文**：将玩家移出白名单。  
  - **EN**: Remove a player from whitelist.

- `/auth bind <玩家名 / playerName> <QQ号 / qq>`  
  - **中文**：为指定玩家强制绑定 QQ。  
  - **EN**: Force‑bind a QQ number to a specific player.

- `/auth unbind <玩家名 / playerName>`  
  - **中文**：强制解绑玩家的 QQ。  
  - **EN**: Force‑unbind QQ for a player.

- `/auth bot add <所有者玩家名 / owner> <假人名 / botName>`  
  - **中文**：为指定玩家添加一个假人名额并绑定。  
  - **EN**: Grant a bot slot for a player and bind that bot.

---

## API 概览 / API Overview

插件提供一组 RESTful API，方便与 QQ 机器人、网站后台或其他服务集成。  
The plugin exposes RESTful APIs for integration with QQ bots, websites, or other services.

- **认证头 / Auth Header**  
  - 对于管理类或敏感接口，需要在请求头中添加：  
    `X-API-Token: YOUR_CONFIGURED_TOKEN`  
  - For admin / sensitive endpoints, add:  
    `X-API-Token: YOUR_CONFIGURED_TOKEN`

- **示例接口 / Example Endpoints**  
  - `GET /api/meta` – 获取自定义字段定义 / Get custom field metadata  
  - `POST /api/bind` – 玩家 QQ 绑定 / Bind QQ for a player using code  
  - `GET /api/status` – 获取实时服务器状态 / Get live server status  
  - `GET /api/players` – 获取所有已绑定玩家数据 / Get all bound players  
  - `POST /api/unbind` – 解绑玩家 QQ / Unbind a player’s QQ  
  - `GET /api/config` – 获取当前插件配置（敏感项已隐藏） / Read runtime config (sensitive values masked)  
  - `POST /api/bot/bind` / `POST /api/bot/unbind` – 绑定/解绑假人 / Bind/unbind bot players

> 详细请求体、响应示例请参考仓库中的 `README.md` 或未来的 “API 参考 / API Reference” 子页面。  
> For full request/response examples, see `README.md` or a dedicated “API Reference” wiki page.

---

## 常见问题 / FAQ

**Q1：玩家进服后一直处于游客状态怎么办？**  
**Q1: Player stays in guest mode and can’t play normally, what should I do?**  
- 检查是否正确配置了 `server.port` 并确保 HTTP 端口未被防火墙或面板拦截。  
- 确认 QQ 机器人或 Web 页面是否正确调用 `POST /api/bind` 完成绑定。  
- 检查白名单和 OP 跳过设置是否符合预期。  
- Verify `server.port` is set correctly and not blocked by firewall/panel.  
- Check that your QQ bot or web page is correctly calling `POST /api/bind`.  
- Review whitelist and OP‑bypass settings in `config.yml`.

**Q2：如何迁移到新服务器或新数据库？ / How to migrate to another server?**  
- 使用 `/auth csv export` 在旧服导出数据，将 `export.csv` 复制到新服，再执行 `/auth csv import`。  
- Run `/auth csv export` on the old server, copy `export.csv` to the new one, then run `/auth csv import`.

**Q3：QQ 号绑定数量有限制吗？ / Can a QQ account bind multiple Minecraft accounts?**  
- 可以在 `config.yml` 中通过 `binding.max-accounts-per-qq` 配置。  
- You can configure this via `binding.max-accounts-per-qq` in `config.yml`.

---

## 构建与开发 / Build & Development

如果你希望自行构建插件或对源码进行修改：  
If you want to build the plugin yourself or contribute:

```bash
./gradlew build
```

- 构建完成后，JAR 位于 `build/libs/` 目录。  
- After build, the JAR will be under `build/libs/`.
- 将 `AuthWithQq-X.Y-SNAPSHOT.jar` 放入服务器 `plugins` 文件夹即可部署。  
- Deploy by copying `AuthWithQq-X.Y-SNAPSHOT.jar` into your server `plugins` folder.

欢迎通过 Issue 或 Pull Request 参与贡献。  
Contributions via issues and pull requests are welcome.
