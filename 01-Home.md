## AuthWithQq 插件 Wiki

欢迎使用 **AuthWithQq** —— 为 Minecraft 服务器提供 QQ 账号绑定认证的多功能插件。

本 Wiki 旨在帮助服主和开发者快速了解、部署和扩展 AuthWithQq 插件。

---

## 目录

- [[插件概览|插件概览]]
- [[安装与环境要求|安装与环境要求]]
- [[配置说明（config.yml）|配置说明（config.yml）]]
- [[Web 界面与 HTTP 服务|Web 界面与 HTTP 服务]]
- [[游戏内指令说明|游戏内指令说明]]
- [[API 接口文档|API 接口文档]]
- [[常见问题（FAQ）|常见问题（FAQ）]]
- [[构建与二次开发|构建与二次开发]]

---

## 简介

AuthWithQq 是一款为 Minecraft 服务器提供 **QQ 账号绑定认证** 的多功能插件，集成了内置 HTTP 服务器、Web 认证页面、服务器看板和管理后台等功能，帮助服主更安全、便捷地管理玩家。

---

## 主要特性

- **QQ 绑定认证**：玩家需要完成 QQ 绑定后才能正常游玩或解除游客限制。  
- **Web 认证页面**：内置认证页面，支持自定义字段（如学校、专业等），可通过浏览器完成绑定。  
- **服务器看板**：通过网页查看 TPS、内存占用、在线人数与玩家列表。  
- **Web 管理后台**：管理员可在网页上查看/解绑玩家、管理白名单和假人。  
- **灵活认证逻辑**：支持白名单、OP 跳过验证，自动放行假人等。  
- **多账号限制**：可限制单个 QQ 号最多绑定的 MC 账号数量。  
- **假人支持**：兼容假人插件（如 Fakeplayer），支持绑定/解绑假人。  
- **指令与开放 API**：`/auth` 管理指令、`/bind` 玩家指令 + 一套 RESTful API 接口。

---

## 环境要求（简要）

- **服务端版本**：Minecraft **1.20.x – 1.21.x**（其它版本请自行测试）  
- **服务端核心**：推荐 **Paper**，兼容 **Spigot/Bukkit**  
- **Java 版本**：需要 **Java 21** 或更高  
- 若需在 1.20 以下版本使用，可能需要下调 API 版本并重新构建插件。

---

## 快速开始

1. 前往 GitHub Releases 页面下载最新 `AuthWithQq-xx.xx-SNAPSHOT.jar`。  
2. 将 JAR 放入服务器根目录下的 `plugins` 文件夹。  
3. 启动或重启服务器，自动生成默认配置文件。  
4. 编辑 `plugins/AuthWithQq/config.yml`，设置 `server.port`、`server.token`、绑定逻辑、白名单、游客模式等。  
5. 在游戏内执行 `/auth reload` 重载配置。  
6. 玩家进入服务器后，使用 `/bind getcode` 或通过机器人指令获取验证码，再访问 Web 页面完成认证。

---

## Web 与 API 速览

- Web 认证页面：`http://[服务器IP]:[端口]/web/auth.html?uuid=xxx&name=xxx`  
- 服务器看板：`http://[服务器IP]:[端口]/dashboard`  
- 管理员后台：`http://[服务器IP]:[端口]/admin`（需 `server.token`）  
- 管理类 API 通用请求头：`X-API-Token: YOUR_CONFIGURED_TOKEN`

更多内容请参见对应章节页面。

