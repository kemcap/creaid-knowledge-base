# Projektsteckbrief: WordPress-MCP-Connector

**Status:** Historisch implementiert und teilweise getestet; aktuelle Betriebsfähigkeit und Quellcodeablage müssen erneut verifiziert werden.  
**Historischer Zeitraum:** November 2026.  
**Historische Zielwebsite:** creaid-media.de.  
**Connector:** privater CreAid-Media WordPress REST API Connector.

## Dokumentation
- [Implementierungshandbuch V1.0](../02-Technical-Standards/WordPress-MCP/Implementierungshandbuch_V1.0.md)

## Historisch berichtete Architektur
ChatGPT / MCP-Connector → HTTPS → WordPress REST API → WordPress.

Berichtet wurden WordPress Application Password, HTTP Basic Authentication und serverseitige Konfiguration über die Secret-Namen `WP_USERNAME` und `WP_APPLICATION_PASSWORD`. Keine tatsächlichen Secret-Werte in diesem Repository speichern.

## Offene Verifikationen
- Vollständigen Connector-Quellcode und dessen Ablageort feststellen.
- Hosting-/Runtime-Plattform und Deployment-Prozess nachweisen.
- Aktuelle Verbindung testen; ein späterer Test lieferte HTTP 404.
- Berechtigungen und Benutzerrolle prüfen.
- Rank-Math-Felder und eventuelle PHP-Bridge vollständig testen.
- Reproduzierbaren End-to-End-Test mit Entwurf, Medienupload und Gutenberg-Blöcken dokumentieren.
