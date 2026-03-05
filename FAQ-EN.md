## FAQ

This page collects common questions and troubleshooting tips for AuthWithQq.

---

## Q1: Players stay in “guest / unverified” mode. What should I check?

**Checklist:**

1. **HTTP service not working**
   - Verify `server.port` in `config.yml` is correct;
   - Ensure firewalls / panels allow traffic to that port;
   - Open `http://yourserver.com:PORT/dashboard` in a browser to see if the dashboard loads.

2. **QQ bot or web page not calling `POST /api/bind` correctly**
   - Check URL, port, and path in your bot / web code;
   - Inspect plugin logs for binding‑related errors.

3. **Invalid or expired verification codes**
   - Ensure players are using a code recently obtained via `/bind getcode`;
   - Check `binding.code-expiration` in `config.yml`.

4. **Whitelist / OP bypass behaviour differs from expectations**
   - Re‑check `whitelist.bypass-ops` and `whitelist.players`.

---

## Q2: How do I migrate to a new server and keep all bindings?

**Recommended steps:**

1. On the old server, run:
   - `/auth csv export`
   - Back up the resulting `export.csv`.
2. Install AuthWithQq on the new server and complete basic setup.
3. Copy `export.csv` to the new server (into the appropriate plugin data folder).
4. On the new server, run:
   - `/auth csv import`
5. Restart or run `/auth reload` as needed to ensure changes take effect.

Always test the migration on a staging server before doing it in production.

---

## Q3: Can one QQ account bind multiple Minecraft accounts?

Yes, this is controlled by:

- `binding.max-accounts-per-qq` in `config.yml`.

Examples:

- `1`: strict one QQ per Minecraft account (recommended for anti‑alt);  
- `>1`: allow a certain number of alts per QQ.

---

## Q4: How are bots / fakeplayers managed?

1. Ensure in config:
   - `binding.max-bots-per-player` > 0
2. Player‑side commands:
   - `/bind bot add <botName>`
   - `/bind bot remove <botName>`
3. Admin‑side commands:
   - `/auth bot add <ownerPlayer> <botName>`

If you get errors about max bots reached or owner not bound, see [[API-Reference-EN|API Reference]] for typical error messages and meanings.

---

## Q5: I can’t open `/admin` or it says “unauthorized”.

**Troubleshooting:**

1. Confirm the HTTP server works by opening `/dashboard`;
2. When accessing `/admin`:
   - Are you providing the correct API token (prompt or `?token=...` in the URL)?;
3. Double‑check `server.token` in `config.yml`;
4. If using a reverse proxy:
   - Ensure headers and query parameters are preserved;
   - Confirm the path mapping is correct.

---

## Q6: What if the API token is leaked?

1. Immediately change `server.token` in `config.yml` to a new strong secret;
2. Reload or restart the server so the new token is in effect;
3. Update all services (QQ bots, admin tools, proxies, etc.) to use the new token;
4. Avoid:
   - committing tokens to public repos;
   - sharing full URLs containing `?token=...` in public chats.

---

## Q7: Plugin won’t load due to dependency/version issues.

Common causes:

- Java version too low (must be Java 21+);
- Server core too old compared to the plugin’s target version (e.g. running pre‑1.20);
- Corrupted or partially downloaded plugin JAR.

**Recommendations:**

1. Use a recent Paper server in the 1.20.x–1.21.x range;
2. Confirm you actually launch with Java 21+;
3. Re‑download the plugin from a trusted source;
4. For older servers (1.16.5, 1.12.2, etc.), you may need to:
   - change the Paper API version in `build.gradle`;
   - adapt code to older APIs;
   - rebuild and thoroughly test (see [[Development-EN|Build & Development]]).

---

## Q8: Still stuck?

If this FAQ doesn’t cover your issue:

1. Check the console/logs for detailed error messages and stack traces;
2. Compare your configuration against [[Configuration-EN|Configuration (config.yml)]];
3. Review the project README and existing GitHub issues;
4. When asking for help, include:
   - plugin version, server core & version, Java version;
   - relevant config snippets (with secrets masked);
   - full error logs/stack traces.

