# domaincrush für Claude

Domains, DNS, Webhosting und E-Mail Ihres [domaincrush](https://domaincru.sh)-Kundenkontos aus Claude heraus verwalten.

## Claude Code

```
/plugin marketplace add domaincru-sh/claude-plugin
/plugin install domaincrush@domaincrush
```

Danach in Claude Code `/mcp` eingeben, **domaincrush** wählen und anmelden: Der Browser öffnet domaincru.sh, dort einloggen, „Erlauben“ klicken, fertig. Meldet Claude Code „Run /reload-plugins to apply“, vorher `/reload-plugins` eingeben.

Ohne Plugin, nur der MCP-Server:

```
claude mcp add --transport http domaincrush https://mcp.domaincru.sh/mcp
```

## Claude (Web, Desktop, Mobil)

Einstellungen → Connectors → Benutzerdefinierten Connector hinzufügen → URL `https://mcp.domaincru.sh/mcp`.

## Inhalt

- `plugins/domaincrush/.mcp.json` – der MCP-Server (`https://mcp.domaincru.sh/mcp`, OAuth 2.1)
- `plugins/domaincrush/skills/` – Anleitungen für DNS-Einrichtung/-Umzug, E-Mail-Einrichtung und Zustellprobleme, Domainbestellung

## Sicherheit

- Claude hat genau die Rechte Ihres Kundenkontos.
- Passwort, Sitzungen und API-Tokens lassen sich nicht über Claude ändern.
- Jede Verbindung erscheint unter domaincru.sh → Einstellungen → Aktive Sitzungen und lässt sich dort trennen.


## Lizenz

MIT, siehe [LICENSE](LICENSE).
