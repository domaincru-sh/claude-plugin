---
name: domain-order
description: Domains bei domaincrush suchen, Preise vergleichen und bestellen, Webspace oder E-Mail-Pakete dazubuchen, Rechnungen bezahlen. Nutzen, wenn der Benutzer eine Domain registrieren oder ein domaincrush-Produkt kaufen möchte.
---

# Domains und Produkte bestellen

Arbeite mit den Tools des `domaincrush`-MCP-Servers.

1. **Suchen:** `search_domain` für die Wunschdomain. Für Alternativen mehrere Endungen prüfen. Preise mit `get_domain_pricing`, Webspace-/E-Mail-Tarife mit `get_webspace_tiers` / `get_email_tiers`.
2. **Zusammenstellen:** dem Benutzer Optionen mit Preis (inkl. Laufzeit) vorschlagen. Für die Domainregistrierung wird ein Inhaber-Kontakt benötigt: `list_contacts`, sonst `create_contact` mit den Angaben des Benutzers (nichts erfinden).
3. **Warenkorb:** `add_cart_item`, prüfen mit `get_cart`. Rabattcodes nur, wenn der Benutzer einen nennt (`apply_discount`).
4. **Bestellen:** `checkout` erst nach ausdrücklicher Bestätigung von Artikeln und Gesamtpreis. Das Ergebnis enthält einen Stripe-Zahlungslink: dem Benutzer geben, bezahlt wird dort. Den Status danach mit `get_order_status` prüfen.
5. **Offene Rechnungen:** `list_invoices`; `pay_invoice` erzeugt ebenfalls nur einen Zahlungslink.

Kündigungen (`cancel_*`) und Tarifwechsel haben Vertragsfolgen: nur auf ausdrücklichen Wunsch, vorher Frist und Wirkung nennen.
