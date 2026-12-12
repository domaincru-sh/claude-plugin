---
name: dns-setup
description: DNS bei domaincrush einrichten oder umziehen – Domain auf einen Server/Webspace zeigen lassen, Subdomains, CNAME/TXT-Verifizierungen (z. B. Google, Microsoft 365), Umzug von einem anderen DNS-Anbieter. Nutzen, wenn der Benutzer DNS-Einträge einer domaincrush-Domain ändern oder prüfen will.
---

# DNS bei domaincrush einrichten

Arbeite mit den Tools des `domaincrush`-MCP-Servers.

1. **Domain finden:** `list_domains` aufrufen und die ID der gewünschten Domain merken. Nie IDs raten.
2. **Ist-Zustand lesen:** `list_dns_records` mit `domainId`. Bestehende Einträge dem Benutzer kurz zusammenfassen, bevor du etwas änderst.
3. **Änderungen planen:** Zeige die geplanten Einträge als Tabelle (Typ, Name, Wert, TTL). Hinweise:
   - `@` bzw. leerer Name = Apex-Domain; Subdomains nur mit dem Präfix (`www`, nicht `www.example.de`).
   - Am Apex ist kein CNAME möglich, dort A/AAAA verwenden.
   - Bei einem Umzug zuerst alle Einträge des alten Anbieters übernehmen (MX, TXT/SPF, DKIM, DMARC, Verifizierungs-TXT), dann erst Nameserver umstellen.
   - Soll eine Domain auf einen domaincrush-Webspace zeigen, ist `add_webspace_domain` meist der bessere Weg: die nötigen Einträge und das TLS-Zertifikat werden automatisch angelegt.
4. **Ausführen** erst nach Bestätigung des Benutzers: `create_dns_record`, `update_dns_record`, `delete_dns_record`. Löschen/Überschreiben nur für Einträge, die der Benutzer ausdrücklich genannt oder bestätigt hat.
5. **Prüfen:** erneut `list_dns_records` und das Ergebnis zeigen. Darauf hinweisen, dass Änderungen je nach TTL einige Minuten bis Stunden brauchen.
