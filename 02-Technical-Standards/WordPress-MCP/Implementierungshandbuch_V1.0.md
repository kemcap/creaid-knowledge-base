# CreAid-Media | WordPress-MCP-Connector

**Technisches Implementierungshandbuch und Standardarbeitsanweisung (SOP)**  
Version 1.0 · Stand: 04.12.2026 · Intern / wiederverwendbar für Kundenprojekte

## 0. Zweck und Verbindlichkeit

Dieses Handbuch beschreibt den Aufbau einer direkten, privaten Verbindung zwischen ChatGPT und selbst gehosteten WordPress-Websites. Es dient als Vorlage für neue Projekte, zur Wiederherstellung des bisherigen Connectors und zur Weiterentwicklung eines standardisierten CreAid-Media-Publishing-Workflows. Ziel ist eine serverseitige, reproduzierbare Lösung ohne laufenden lokalen Rechner, Browserautomation, Jetpack, PowerShell oder manuelle Copy-&-Paste-Schritte bei der Inhaltspflege.

Die Dokumentation unterscheidet konsequent:

- **Historie:** Angaben aus den wiedergefundenen Entwicklungsunterhaltungen vom 24.–25.11.2026. Diese sind historische Berichte, keine erneute Live-Abnahme.
- **Aktueller Schnittstellenbestand:** Am 04.12.2026 im verbundenen Connector sichtbare Werkzeugnamen und ausgewählte Schnittstellenverträge. Ein sichtbares Werkzeug beweist nicht, dass es an jeder Website funktioniert.
- **Neubaustandard:** Konkrete, empfohlene Vorgehensweise für künftige Projekte, einschließlich Sicherheits- und Abnahmeregeln. Neue Konfigurationsbeispiele sind keine behaupteten Kopien des ursprünglichen Codes.
- **Offen:** Originalquellcode, exakter Build-/Deploybefehl und vollständige Laufzeitkonfiguration konnten nicht rekonstruiert werden. Daher handelt es sich um eine reproduzierbare funktionale Spezifikation, nicht um ein verifiziertes 1:1-Backup der ursprünglichen Implementierung.

**Keine Geheimnisse in dieser Datei.** Es werden ausschließlich Variablennamen, Platzhalter und öffentliche bzw. technische Adressen dokumentiert. Zugangsdaten müssen separat im Secret-Manager liegen.

## 1. Architektur und eingesetzte Plattformen

```text
Autorisierter Nutzer in ChatGPT
  | Auftrag, Kontext, redaktionelle Freigabe
  v
Privates MCP-Plugin / privater Connector
  | Authentifizierter MCP-Transport (HTTPS oder Secure MCP Tunnel)
  v
Serverseitige MCP-Anwendung
  | Validierung, Site-Allowlist, Rechte, Konfliktprüfung, Audit
  | WordPress-Zugangsdaten aus Secret-Manager
  | HTTPS + HTTP Basic Auth mit Application Password
  v
WordPress REST API /wp-json/wp/v2/
  | WordPress-Rollen, Plugins, Metadaten, Medien
  v
WordPress-Datenbank und Mediathek
```

| Komponente | Historisch eingesetzt / zukünftiger Standard |
|---|---|
| ChatGPT Work / ChatGPT Sites | Ursprüngliche private Sites-App wurde dort bereitgestellt; aktueller Zugang zur ursprünglichen Entwicklungsoberfläche nicht bestätigt. |
| MCP | Model Context Protocol; stellt die einzelnen lesenden und schreibenden Werkzeuge bereit. |
| WordPress | Selbst gehostetes CMS; nicht auf WordPress.com oder Jetpack angewiesen. |
| IONOS | Hosting der damaligen CreAid-Media-WordPress-Installation; nicht Voraussetzung für andere Kunden. |
| HTTPS | Pflicht für entfernte WordPress-Anfragen. |
| HTTP Basic Auth | WordPress-Benutzer plus WordPress Application Password, ausschließlich im serverseitigen HTTP-Client. |
| Site Secrets | Historisch `WP_USERNAME` und `WP_APPLICATION_PASSWORD`. Zukünftig separate Secrets je Website. |
| Gutenberg | Native serialisierte Blöcke im REST-Feld `content`. |
| WebP / Media REST API | Bilddatei hochladen, zurückgegebene Medien-ID verwenden, Bildmetadaten pflegen. |
| Rank Math / Yoast | Optionale, pluginabhängige Adapter; Lesen und Schreiben separat abnehmen. |
| GitHub | Das historische Repository `kemcap/creaid-media` gehört zum separaten Eleventy-Webprojekt. Kein belegtes Connector-Repository. Für Neubauten privates Git-Repository als Code- und Versionsarchiv empfohlen. |
| Google APIs | Keine dokumentierte Abhängigkeit von Google Cloud, OAuth, Apps Script, Firebase, Sheets, Analytics oder Search Console für den WordPress-Connector selbst. SEO-/Analyse-Integrationen sind separat. |
| OpenAI API Key | Kein separater OpenAI API Key für die historische direkte Plugin-Nutzung dokumentiert. Nicht mit einem unabhängigen OpenAI-API-Agenten verwechseln. |
| SDK / Laufzeit | Ursprüngliche konkrete Runtime und SDK-Version offen. Für Neubau offizielles MCP-SDK (TypeScript oder Python) auf einer unterstützten dauerhaften Serverplattform verwenden. |

**Zwei getrennte Authentifizierungsebenen:** Erstens ChatGPT → MCP-Server, zweitens MCP-Server → WordPress. Das WordPress-Anwendungspasswort allein schützt den MCP-Endpunkt nicht. Ein öffentlich erreichbarer MCP-Server mit Schreibzugriff darf nicht anonym aufrufbar sein. Authentifizierung für die MCP-Verbindung nach der aktuell unterstützten OpenAI-Methode konfigurieren; bei privatem Betrieb auch Secure MCP Tunnel prüfen. Bei nutzerbezogenen Konten OAuth gemäß aktueller Plattformdokumentation einsetzen. Keine WordPress-Secrets als MCP-Eingabeargumente.

## 2. Historisches Referenzprojekt

| Eigenschaft | Wiedergefundener Stand |
|---|---|
| Name | CreAid-Media WordPress REST API |
| Zielwebsite damals | `https://creaid-media.de/` (damalige WordPress-Installation) |
| REST-Basis | `https://creaid-media.de/wp-json/wp/v2/` |
| MCP-Adresse | `https://creaid-media-wordpress-rest-api.kemcap.chatgpt.site/mcp` |
| Zeitraum | 24.–25.11.2026 |
| Secret-Namen | `WP_USERNAME`, `WP_APPLICATION_PASSWORD` |
| Anwendungspasswort-Bezeichnung | In der bisherigen Dokumentation: `Codex REST API`. Beim Neubau frei und eindeutig benennen. |
| IONOS | In der damaligen Unterhaltung: Header-Weitergabe im ersten Rewrite-Block, da eine frühere Weiterleitung vor dem Standard-WordPress-Block lag. Der vollständige Originalinhalt der .htaccess ist nicht gesichert. |
| Lokaler Checkout-Hinweis | `creaid-rest-v5/.sites-checkout/README.md` (historischer Pfadhinweis, aktuell nicht als vorhandene Datei verifiziert). |
| Bridge | „CreAid-Media – Rank Math REST Bridge“, Version 1.0.0, PHP-Syntaxprüfung berichtet; damalige Aktivierung und End-to-End-Abnahme nicht belegt. |

### 2.1 Versions- und Testhistorie

| Zeitpunkt / Version | Historisch berichtetes Ergebnis |
|---|---|
| 24.11., Erstaufbau | Privates Sites-Plugin eingerichtet, zunächst zehn simuliert getestete Funktionen. Lesetest mit Beitrag 244825 im Bearbeitungskontext: HTTP 200. |
| 24.11., Schreibtest | Beitrag 244825 als Gutenberg-Entwurf gespeichert; Permalink und vorhandenes Bild erhalten. Kein Veröffentlichungsauftrag. Rank Math im REST-Kontext nicht verfügbar. |
| 24.11., Fehlerfall | Beitrag 244743 wurde erreicht, aber Rohinhalt fehlte. Kein Überschreiben; Lesefunktion musste korrigiert werden. |
| 25.11., Version 4 | Authentifizierte REST-Verbindung HTTP 200. Testentwurf ID 245238 blieb `draft`. WebP 1200 × 800 als Medium ID 245239 hochgeladen. |
| 25.11., weiterer Medientest | Creative-Nurse-WebP, 1200 × 1200, ca. 129 KB, Medien-ID 245241, ALT-Text gespeichert. Seitenfunktionen fehlten zu diesem Zeitpunkt. |
| 25.11., lokale V5-Entwicklung | Spezifikation von 59 Werkzeugen; Zwischenstand laut damaligem Bericht 48/59 abgedeckt, sechs lokale Tests, Worker-Build und PHP-Syntaxprüfung erfolgreich. Das war keine vollständige Live-Abnahme. |
| 25.11., Version 5 | Später als bereitgestellt gemeldet, REST-Test HTTP 200; Rank-Math-Bridge und direkter Bildimport aus ChatGPT noch nicht live bestätigt. |
| 04.12., aktueller Bestand | 63 Werkzeuge im verbundenen Plugin sichtbar. Die zuvor in diesem Chat durchgeführten Verbindungsversuche ergaben einen 404-Fehler. Ursache nicht abschließend diagnostiziert; kein funktionsfähiger Pixeldreams-Schreibzugriff bestätigt. |

CreAid-Media wurde zwischenzeitlich auf eine separate statische Eleventy-Website umgestellt. Die historische WordPress-URL kann daher nicht ohne erneute Prüfung als funktionierender REST-Endpunkt angenommen werden. Ein möglicher Zusammenhang mit dem 404 ist zu prüfen, nicht als erwiesene Ursache festzuhalten.

## 3. Projektaufnahme und Voraussetzungen

Vor dem Bau für jede Kundenwebsite ein Projektblatt ausfüllen (Vorlage in Kapitel 15):

1. Schriftliche Autorisierung, verantwortlicher Website-Inhaber und Projektziel festlegen.
2. Exakte kanonische HTTPS-URL und tatsächliche WordPress-Installationsadresse feststellen (gegebenenfalls Subdirectory, www oder Staging-Domain).
3. Hosting, WordPress-/PHP-Version, Theme, Builder, SEO-Plugin, Cache-/Security-Plugins, erlaubte Upload-Typen und Backup-Zugang erfassen.
4. Testumgebung/Staging mit geeigneten Testdaten oder explizit freigegebenen unveröffentlichten Testobjekten vorbereiten. Keine produktiven Inhalte für einen unautorisierten Schreibtest verwenden.
5. Datenverarbeitung und Berechtigungen abklären. Bilder müssen zur Veröffentlichung vorgesehen sein, da Medien-URLs bereits vor Veröffentlichung eines Beitrags öffentlich erreichbar sein können.
6. Den gewünschten Werkzeugumfang und die erlaubten Operationen festlegen. Standard: Entwürfe und Medien, keine Lösch-, Installations-, Theme-, Benutzer- oder globalen Einstellungsänderungen ohne gesonderte Beauftragung.
7. Client-spezifischen redaktionellen Skill, Designsystem und Freigabeprozess separat dokumentieren. Der Connector bleibt generisch.

## 4. WordPress-Zugang einrichten

### 4.1 Dedizierter Benutzer

Im WordPress-Backend unter Benutzer einen eigenen technischen Account anlegen. Empfehlung: z. B. `creaid-publisher`, getrennt vom Administrator und getrennt je Website. Benutzerrolle nach Aufgaben wählen:

- Mitarbeiter/Contributor reicht für eigene Entwürfe, aber standardmäßig nicht für Medienuploads.
- Autor kann eigene Beiträge und Medien verwalten; besitzt standardmäßig auch Veröffentlichungsrechte für eigene Beiträge.
- Redakteur kann auch fremde Beiträge und Seiten bearbeiten; besitzt weiterreichende Rechte.
- Für strikte Entwurfsrechte eine benutzerdefinierte Rolle mit nur den erforderlichen Capabilities verwenden (u. a. `edit_posts`, `upload_files`, ggf. `edit_pages`/`edit_others_posts`; kein `publish_posts` oder `publish_pages`, falls der Account nicht veröffentlichen soll). Rechte testen, nicht aus Rollennamen ableiten.

Wenn der Connector nach ausdrücklicher Freigabe selbst veröffentlichen soll, muss die Veröffentlichungsaktion zusätzlich serverseitig kontrolliert werden. Eine separate, eng begrenzte Publisher-Berechtigung ist vorzuziehen. Administratorrechte sind für normales Content-Publishing nicht nötig. Installation einer REST-Bridge erfolgt separat durch einen autorisierten Administrator.

### 4.2 Anwendungspasswort erzeugen

1. WordPress-Backend → Benutzer → Profil bzw. Bearbeiten des technischen Accounts.
2. Bereich „Anwendungspasswörter“ öffnen (WordPress Core seit Version 5.6; bei modernen HTTPS-Installationen standardmäßig verfügbar).
3. Bezeichnung vergeben: `CreAid MCP – <Kundenprojekt> – <Umgebung>`.
4. „Neues Anwendungspasswort hinzufügen“ auswählen.
5. Generierten Wert sofort sicher in den Secret-Manager übernehmen; er wird nur einmal vollständig angezeigt. Nicht das gewöhnliche WP-Login-Passwort verwenden.
6. Pro Umgebung/Kunde ein eigenes Anwendungspasswort. Bei Rotation neues Passwort erstellen, Secret austauschen, Verbindung prüfen, altes Passwort widerrufen.

Anwendungspasswort ist der von WordPress erzeugte API-Zugang; dafür ist weder Google Cloud Console noch ein eigener API-Key-Generator notwendig. Es erbt die Berechtigungen des Benutzers und ist nicht selbst auf einzelne Endpunkte beschränkt.

### 4.3 Serverseitige Konfiguration

Historisch verwendete Secret-Namen beibehalten, bei mehreren Kunden isolieren. Beispiel für einen einzelnen Connector:

```dotenv
# .env.example – ausschließlich Platzhalter; keine echten Werte speichern!
WP_BASE_URL=https://wordpress.example.com
WP_USERNAME=<dedizierter-wordpress-account>
WP_APPLICATION_PASSWORD=<von-wordpress-generiert>
```

`WP_BASE_URL` ist hier ein neuer Standardname für die Konfiguration, nicht als damaliges Secret belegt. Die REST-Basis serverseitig aus der fest konfigurierten WordPress-URL ableiten. Bei Sonderinstallationen REST-Basis ausdrücklich hinterlegen und validieren. Die eigentlichen Zugangsdaten im Hosting-/Site-Secret-Manager setzen. Bei einer Sites-App mit verfügbarer Verwaltungsoberfläche unter Site Secrets hinterlegen, nie im HTML, Frontend, Git-Commit, Prompt oder Tool-Resultat. Änderungen an Secrets können je nach Plattform einen Restart oder Redeploy erfordern.

Bei mehreren Kunden bevorzugt je Kunde und Umgebung eine isolierte Connector-Instanz mit eigenen Secrets. Alternativ nur serverseitig konfigurierte Site-IDs, sichere Mandantentrennung und eine Benutzer-zu-Site-Berechtigungsmatrix. Niemals eine frei eingebbare Ziel-URL verwenden, an die WordPress-Zugangsdaten geschickt werden.

## 5. REST-Endpunkt und Authentifizierung testen

Erster Test ausschließlich lesend. Über einen autorisierten sicheren HTTP-Client bzw. einen administrativen Terminalzugang (optional zur Diagnose; kein Bestandteil des laufenden Betriebs). Beispiele mit Platzhaltern:

```bash
# Öffentliche REST-Routen prüfen
curl --fail-with-body --silent --show-error \
  https://wordpress.example.com/wp-json/

# Authentifizierung prüfen; curl fragt das Anwendungspasswort interaktiv ab
curl --fail-with-body --silent --show-error \
  --user 'creaid-publisher' \
  'https://wordpress.example.com/wp-json/wp/v2/users/me?context=edit'

# Einen ausdrücklich gewählten Testentwurf vollständig lesen
curl --fail-with-body --silent --show-error \
  --user 'creaid-publisher' \
  'https://wordpress.example.com/wp-json/wp/v2/posts/123?context=edit&_fields=id,status,title,content,modified_gmt,featured_media,meta'
```

Erwartet: HTTP 200, richtige Benutzeridentität und Testbeitrag, `content.raw` bei Bearbeitungskontext vorhanden (nicht nur `content.rendered`). Sensible Antwortdaten nicht ungefiltert speichern. Ein öffentlicher GET mit HTTP 200 beweist keine Authentifizierung. `users/me` bestätigt den Account; die Berechtigung für einzelne Operationen muss trotzdem gesondert geprüft werden.

Keine Zertifikatsprüfung deaktivieren (`-k` vermeiden); keine Basic-Auth-Zugangsdaten in URL oder Browser-JavaScript; keine authentifizierten Requests automatisch über unerwartete Host-Redirects weiterleiten.

### 5.1 IONOS / Apache: fehlender Authorization-Header

Wenn öffentliche REST-Routen funktionieren, authentifizierte Zugriffe aber trotz korrektem Anwendungspasswort scheitern, kann der Webserver den Authorization-Header verlieren. WordPress enthält für Apache typischerweise die folgende Rewrite-Regel:

```apache
RewriteEngine On
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
```

Historisch wurde berichtet, dass die Header-Regel auch vor einer älteren Weiterleitung im ersten Rewrite-Block erforderlich war. Das obige Snippet ist die offizielle Standardform, nicht der rekonstruierte vollständige Original-Patch.

Vorgehen: vollständige `.htaccess` sichern; kanonische WordPress-URL bestimmen; vorhandene Regeln und Reihenfolge prüfen; nur bei nachgewiesenem Header-Problem die geeignete Änderung an der autorisierten Apache-Konfiguration vornehmen; öffentliche Website und REST erneut testen. WordPress-generierte Abschnitte nicht blind überschreiben. Bei Nginx/PHP-FPM oder anderen Servern die jeweilige Header-Weitergabe mit dem Hosting-Anbieter klären. Bei 500/Redirect-Schleife sofort zurückrollen. Keine Sicherheits-Plugins pauschal deaktivieren oder REST-Berechtigungen öffentlich öffnen.

## 6. MCP-Server entwickeln und bereitstellen

### 6.1 Historischer Weg und heutiger reproduzierbarer Weg

Historisch: private ChatGPT-Sites-App mit Namen `CreAid-Media WordPress REST API`, HTTPS-MCP-Adresse auf `chatgpt.site`, Site Secrets und privat bereitgestellte Versionen. Das ursprüngliche UI, die genaue Erstellungsmethode, der Runtime-/Worker-Typ und der Deploybefehl sind nicht vollständig verfügbar. Bestehende App-Verwaltung oder den ursprünglichen Checkout suchen und exportieren, bevor man sie ersetzt.

Für einen Neubau unabhängig von der historischen Sites-Oberfläche den offiziellen MCP-Standard nutzen. Ein dauerhaft erreichbarer serverseitiger Dienst mit Streamable HTTP auf `/mcp` ist der empfohlene portable Weg. Die Runtime kann ein gehosteter Node-/TypeScript- oder Python-Dienst sein. Keine Google-Infrastruktur erforderlich. Quellcode, Tests und dokumentierte Deploymentkonfiguration in einem separaten privaten Repository archivieren. GitHub ist dabei Versionsverwaltung und optional CI/CD, kein zwingender Authentifizierungsdienst.

### 6.2 Empfohlene Repository-Struktur (Neubau)

```text
creaid-wordpress-mcp/
  README.md
  IMPLEMENTIERUNG.md
  CHANGELOG.md
  .gitignore
  .env.example
  package.json / pyproject.toml
  package-lock.json / geeigneter Python-Lockfile
  src/
    server.*          # MCP-Registrierung und HTTP-Transport
    config.*          # Site-Allowlist und Secret-Auflösung
    auth.*            # eingehende Authentifizierung, Rechte
    wordpress.*       # HTTPS REST Client, Fehlerbehandlung
    tools/            # Tools für Beiträge, Seiten, Medien, SEO
    validation.*      # Schema, Block-/Dateiprüfung, Limits
    approvals.*       # serverseitige Veröffentlichungsfreigabe
    audit.*           # redigierte Änderungsprotokolle
  wordpress-plugin/   # optionale REST-Bridge mit Quellcode
  tests/              # Unit-, Mock- und Staging-Tests
  deploy/             # konkrete Zielplattform, Build, Start, Rollback
  docs/               # Betriebsanleitung, Onboarding, Tests
```

Beispiel für `.gitignore`: `.env`, `.env.*` außer `.env.example`, Secret-Exports, Logs, lokale Testdaten und `node_modules/`. Bei versehentlich eingecheckten Secrets sofort widerrufen; bloßes Löschen aus dem neuesten Commit reicht nicht.

### 6.3 Entwicklungsschritte

1. Offizielles SDK wählen: TypeScript `@modelcontextprotocol/sdk` mit `zod` oder Python `mcp`. Die beim tatsächlichen Build verwendeten Versionen im Lockfile fixieren. Das ist eine Neubauempfehlung, nicht das nachgewiesene frühere SDK.
2. Privaten MCP-Server mit stabiler Kennung, Version und Streamable-HTTP-Transport erstellen; `/mcp` bereitstellen. Eingehende Authentifizierung vor Toolausführung erzwingen, gemäß den unterstützten Verbindungs-/OAuth-Mechanismen. Kein öffentliches anonymes Schreib-Gateway.
3. WordPress-HTTP-Client implementieren: fest konfigurierter HTTPS-Host, Basic Auth aus Secrets, feste Endpunktpfade, JSON-Validierung, begrenzte Timeouts, kein Credential-Leak über Redirects, redigierte Fehlermeldungen, kontrollierte Retry-Strategie. Auth-Header nur an die konfigurierte Site senden.
4. Einzelne Tools mit präziser Beschreibung und validierten Eingabeschemata registrieren; read-only/destructive/idempotent-Hinweise korrekt kennzeichnen. Keine frei ausführbaren Shell-, PHP-, SQL- oder beliebigen HTTP-Tools als Standard.
5. Lesende Funktionen zuerst implementieren und testen. Danach Entwürfe, Medien, Taxonomien, optionale Seiten-/SEO-Adapter. Schreibfunktionen durch serverseitige Richtlinien absichern; Toolbeschreibungen allein sind kein Zugriffsschutz.
6. Vor jedem Update Ziel-Site, Objekt-ID, Status und Änderungsstand frisch lesen. Bei abweichendem Stand abbrechen. Für starke Konkurrenzsicherheit bei parallelen Bearbeitern eine WordPress-seitige atomare Prüfung entwickeln; eine reine Client-Prüfung lässt ein Zeitfenster zwischen GET und POST.
7. Veröffentlichung als separate Aktion ohne generisches Statusfeld in Entwurfs-Tools. Freigabe an Nutzer, Site, Objekt-ID, konkreten Inhaltshash und Gültigkeitszeit binden. Serverseitig prüfen und nach Verwendung ungültig machen. Keine automatische Veröffentlichung aus hochgeladenem oder externem Inhalt ableiten.
8. Tests mit Mock-REST-Server und Staging durchführen. SDK-, Runtime-, Build- und Deploymentversion festhalten; funktionierende Version taggen, vorherige Version und Konfiguration für Rollback behalten.
9. Dienst privat bereitstellen. Bei HTTPS-Endpunkt Zugriff authentifizieren; bei Secure MCP Tunnel den tatsächlich unterstützten Tunnelweg und seine Workspace-Zuordnung dokumentieren. Die konkrete Deploymentanleitung der gewählten Plattform mit Build- und Startbefehl ergänzen.
10. MCP Inspector verwenden, um Toolregistrierung, Schema, Authentifizierung und Fehlerverhalten zu prüfen. Produktionszugriff erst nach Staging-Abnahme aktivieren.

Ein SDK-Installationsbeispiel (nur falls die gewählte Buildumgebung TypeScript/Python verwendet):

```bash
npm install @modelcontextprotocol/sdk zod
# ODER in einer Python-Umgebung:
# pip install mcp
```

Der folgende Pseudocode beschreibt den gemeinsamen REST-Client unabhängig von Runtime und SDK:

```text
wp_request(authenticated_principal, site_id, method, allowed_operation, data):
  site = lookup_configured_site(site_id)
  require_principal_can_use_site(authenticated_principal, site)
  endpoint = fixed_route_for(allowed_operation)
  require_operation_allowed(authenticated_principal, site, allowed_operation)
  validate(method, endpoint, data, size_limits)
  credentials = read_server_side_secrets(site)
  response = https_request(site.rest_base + endpoint,
                           basic_auth=credentials,
                           follow_untrusted_redirects=false,
                           timeout=bounded,
                           payload=data)
  parse_and_validate_response(response)
  return redact_sensitive_fields(response)
```

Dies ist die Implementierungsspezifikation, kein lauffähiger originaler MCP-Server. Die genaue Transport- und Auth-Implementierung muss mit den bei der Bereitstellung aktuellen offiziellen SDK-Beispielen erstellt werden.

## 7. Connector in ChatGPT verbinden

Nach aktueller OpenAI-Entwicklerdokumentation (Stand dieser Recherche):

1. In der ChatGPT-Plugin-Verwaltung ein benutzerdefiniertes MCP-Plugin hinzufügen (`Add custom MCP server`, soweit Konto/Workspace es zulassen).
2. Namen, Beschreibung und Verbindungsmethode angeben. Bei HTTPS die bereitgestellte URL einschließlich `/mcp`, bei Secure MCP Tunnel die Tunnelverbindung wählen.
3. Passende eingehende Authentifizierung konfigurieren. Die WordPress-Zugangsdaten bleiben im Connector-Secret-Manager und gehören nicht in die Eingabefelder für Toolaufrufe.
4. Plugin erstellen, erkannte Tools und Rechte prüfen, Verbindung im gewünschten Workspace installieren.
5. In einem neuen Chat Plugin auswählen und ausschließlich einen Lesetest beauftragen.
6. Nach Tool-/Schemaänderungen den Server neu bereitstellen, Plugin-Metadaten aktualisieren (Refresh, soweit angeboten) und neue Unterhaltung zum erneuten Test verwenden.

Die Menübezeichnungen und Planverfügbarkeit können sich ändern; nicht aus dem historischen ChatGPT-Sites-Workflow ableiten. Falls das Konto keine benutzerdefinierten Plugins erstellen darf, die zulässige Workspace-/Hosting-Konfiguration klären statt einen ungeschützten MCP-Endpunkt zu verwenden. Eine allgemein verfügbare neue ChatGPT-Sites-App-Erstellung wird hier nicht vorausgesetzt.

## 8. WordPress-REST-Operationen und Datenmodell

Relative Pfade beziehen sich auf `/wp-json/wp/v2/`. WordPress-Status, Berechtigungen, benutzerdefinierte Post Types und Plugins sind pro Site zu prüfen.

| Aufgabe | HTTP-Methode und Route | Wichtige Felder / Prüfungen |
|---|---|---|
| Verbindung | GET `users/me?context=edit` | Richtiger Benutzer, HTTP 200 |
| Beiträge auflisten | GET `posts?context=edit&page=1&per_page=20` | Pagination, Statusfilter, IDs |
| Beitrag vollständig lesen | GET `posts/{id}?context=edit` | `content.raw`, `title.raw`, `modified_gmt`, `status`, `featured_media`, `meta` |
| Entwurf erstellen | POST `posts` | `status=draft`, `title`, `content`, `slug`, `excerpt`, optional Term-/Medien-IDs |
| Beitrag aktualisieren | POST `posts/{id}` | Nur beabsichtigte Felder, Status erhalten; vorher Konfliktprüfung |
| Seiten | GET/POST `pages`, `pages/{id}` | Seiten separat behandeln; Builder-/Template-Schutz |
| Kategorien und Tags | GET `categories`, `tags` | IDs aus korrekter Site; Pagination |
| Term anlegen | POST `categories` oder `tags` | Name/Slug, Duplikatprüfung, separate Erlaubnis |
| Medium hochladen | POST `media` | Datei als Bytes mit richtigem MIME und Dateinamen oder Multipart |
| Medium lesen / pflegen | GET/POST `media/{id}` | `source_url`, `alt_text`, `title`, `caption`, `description` |
| Beitragsbild | POST `posts/{id}` | `featured_media` = tatsächliche Medien-ID |
| Revisionen | GET `posts/{id}/revisions` bzw. `pages/{id}/revisions` | Vorherige Versionen prüfen; Wiederherstellung nicht mit vollständigem Backup gleichsetzen |
| Freigegeben veröffentlichen | POST `posts/{id}` oder `pages/{id}` | `status=publish`, ausschließlich freigegebener geprüfter Stand |
| SEO | pluginabhängig | Nur unterstützte Schreibfelder, Rücklesung und Frontend-Kontrolle |

Beispiel einer Entwurfs-Payload (kein reales Kundenobjekt):

```json
{
  "title": "Interner MCP-Testentwurf",
  "slug": "interner-mcp-testentwurf",
  "status": "draft",
  "content": "<!-- wp:paragraph --><p>Unveröffentlichter Verbindungstest.</p><!-- /wp:paragraph -->",
  "excerpt": "Technischer Test. Nicht veröffentlichen."
}
```

Die Kategorien-/Tag-IDs und Beitragsbild-ID kommen aus derselben Ziel-Site. Leere Listen, leere Inhalte und `featured_media: 0` nicht ungefragt setzen: Sie können bestehende Zuordnungen oder Bilder entfernen. Vorhandene Permalinks nicht ohne ausdrückliche Migrationsentscheidung ändern. Bei fehlendem `content.raw` nicht mit leerem Inhalt weiterschreiben.

## 9. Native Gutenberg-Inhalte und Designsystem

Der Connector überträgt den serialisierten Blockinhalt direkt in das WordPress-Feld `content`. Das WordPress-Titelfeld bildet üblicherweise die H1, sofern das Theme sie ausgibt. Nur eine sichtbare H1 anstreben; Theme und Vorlage prüfen.

Beispiel für native Blöcke (Klassen frei pro Kunde definierbar):

```html
<!-- wp:paragraph {"className":"cm-intro"} -->
<p class="cm-intro">Ein redaktioneller Einstieg.</p>
<!-- /wp:paragraph -->

<!-- wp:heading {"level":2} -->
<h2 class="wp-block-heading">Kapitelüberschrift</h2>
<!-- /wp:heading -->

<!-- wp:group {"className":"cm-tip"} -->
<div class="wp-block-group cm-tip">
<!-- wp:paragraph -->
<p>Ein hilfreicher Tipp.</p>
<!-- /wp:paragraph -->
</div>
<!-- /wp:group -->
```

Das Beispiel ist anhand der installierten WordPress-/Gutenberg-Version zu validieren. Für komplexe Blöcke deren tatsächliche kanonische Serialisierung aus dem Editor verwenden; Block-Kommentare allein garantieren keinen validen Block. Listen-Unterblöcke, Group-Wrapper, Layoutattribute und Bildoptionen müssen mit der verwendeten Version übereinstimmen. `content.raw` zurücklesen, Blockeditor auf ungültige Blöcke prüfen und Frontend auf Desktop und Mobilgeräten kontrollieren.

Designsystem separat pflegen: kundenspezifische Wrapper-Klasse, Typografie, Farben, Abstände, Bildformate, Tippboxen, CTA, responsives Layout und ggf. globale Styles. CSS einmalig über autorisierten Theme-/Child-Theme-/Custom-CSS-Weg ausrollen, nicht pro Artikel wiederholen. Keine fremden CSS-Regeln überschreiben. Theme-/Builder-Konvertierungen (Divi, Elementor, andere) sind separate Migrationen und nie impliziter Teil einer Textkorrektur. Vor Änderungen Layout erkennen und ursprünglichen Rohinhalt sichern.

## 10. Bilder, WebP und Medienmetadaten

1. Nur für diese Website ausdrücklich ausgewählte und freigegebene Bilder verwenden. Bildinhalt, Rechte, Personenbezug und ggf. KI-Kennzeichnung prüfen. Keine echten Kundenerlebnisse mit generierten Bildern vortäuschen.
2. Bild einzeln prüfen, sinnvoll dimensionieren, Original-Seitenverhältnis erhalten, WebP bevorzugen und tatsächliches Dateiformat validieren. Richtwerte für Auflösung/Kompression pro Projekt definieren; keine starren Pflichtwerte.
3. SEO-Dateiname klein, Bindestriche, keine unnötigen Sonderzeichen; ALT-Text beschreibt sichtbar Relevantes, kein Keyword-Stuffing. Titel, Bildunterschrift und Beschreibung individuell vorbereiten.
4. Datei übertragen: direkter autorisierter Dateireferenz-Import, sofern der Connector und Host ihn tatsächlich unterstützen; ansonsten kontrollierter Base64-Upload. Dateireferenzformat nicht erraten, im aktuellen Toolvertrag und Host-SDK prüfen. Keine fremden URLs oder lokalen Dateipfade als frei abrufbare Dateien behandeln.
5. Serverseitig Größenlimit, tatsächlichen MIME-Typ, erlaubte Dateitypen und vertrauenswürdige Quelle prüfen. Dateireferenzen nur für ausgewählte Dateien auflösen. Base64 auf Binärdaten decodieren; keine Base64-Zeichenfolge als sichtbaren Gutenberg-Inhalt speichern.
6. Für WordPress Media API Binärdaten oder Multipart übertragen; z. B. `Content-Type: image/webp` und `Content-Disposition: attachment; filename="beispiel.webp"` bei Rohupload. WordPress muss WebP und die zugehörigen Bildverarbeitungsfunktionen unterstützen.
7. Rückgabe `id` und `source_url` speichern; Metadaten über Media API setzen und wieder lesen. Doppelte Dateien anhand eines Inhalts-Hashes oder eines Upload-Registers vermeiden (nicht ausschließlich Dateiname). Bei Timeouts erst prüfen, ob der Upload tatsächlich angelegt wurde, bevor wiederholt wird.
8. Bildblöcke mit zurückgelieferter ID/URL erzeugen und an vorgesehenen Stellen einfügen. `featured_media` separat setzen. Caption im Gutenberg-Block und ALT im `img`-Element kontrollieren: Metadatenänderungen in der Mediathek aktualisieren bereits eingebettete Blockinhalte nicht zwingend rückwirkend.
9. Rendering und Ladezeit prüfen. Bei fehlgeschlagenem Artikel nach Upload Medien-IDs protokollieren und Bereinigung nur ausdrücklich freigeben. Medien können bereits öffentlich erreichbar sein.

Beispiel eines nativen Bildblocks mit Platzhalter-ID und URL:

```html
<!-- wp:image {"id":123,"sizeSlug":"large","linkDestination":"none"} -->
<figure class="wp-block-image size-large"><img src="https://wordpress.example.com/wp-content/uploads/beispiel.webp" alt="Konkrete Beschreibung des sichtbaren Motivs" class="wp-image-123"/><figcaption class="wp-element-caption">Passende Bildunterschrift.</figcaption></figure>
<!-- /wp:image -->
```

Historisch war der Base64-Upload live erfolgreich; direkte ChatGPT-Dateireferenzen und Mehrfachupload waren in der Entwicklung und sind inzwischen als Tool sichtbar, ihre tatsächliche Ende-zu-Ende-Funktion muss für die Zielumgebung getestet werden.

## 11. SEO-Plugins und optionale REST-Bridge

Grundprinzip: SEO-Metadaten getrennt vom sichtbaren Artikelinhalt pflegen. Plugin und Version zuerst erkennen. Für Rank Math sind historisch diese Felder dokumentiert:

```text
rank_math_title
rank_math_description
rank_math_focus_keyword
```

Das frühere Rank-Math-Bridge-Plugin v1.0.0 war ein separater WordPress-PHP-Baustein. Originaldatei und aktivierter Zustand sind nicht verfügbar. Historisch waren Werte im WordPress-Editor möglich, aber nicht zuverlässig im REST-Kontext sichtbar. Die heutige Schnittstelle bietet auch Yoast-Adapter an; das ist keine Bestätigung der Live-Funktion.

Vorgehen für Neubauten:

1. Installiertes SEO-Plugin und unterstützte Schnittstellen ermitteln. Per REST-Discovery und Lesetest feststellen, ob die relevanten Felder tatsächlich les- und schreibbar sind. Vorhandene native Adapter bevorzugen.
2. Falls nötig eine eigene minimalistische, versionierte WordPress-Bridge erstellen und auf Staging installieren. Autorisierte REST-Route mit ausdrücklicher `permission_callback`, Objekt-ID, Prüfung von `current_user_can('edit_post', $id)` und einer festen SEO-Feld-Allowlist. Eingaben typisieren und bereinigen, nur tatsächlich unterstützte Felder ändern. Alternativ `register_post_meta` mit korrektem `show_in_rest`, Schema, Berechtigungen und `custom-fields`-Unterstützung; beachten, dass freigegebene Meta unter Umständen öffentlich lesbar wird. Keine pauschale Freigabe aller Post-Metadaten.
3. Plugin-eigene Speicher-/Indexierungslogik berücksichtigen; eine direkte Meta-Änderung ist nicht automatisch gleichwertig mit dem Speichern über den Plugin-Editor. Yoast-REST-Ausgaben sind nicht automatisch schreibbar; nur verifizierte Plugin-Adapter verwenden.
4. Vorhandene Werte lesen und Änderungsstand/SEO-Hash erfassen. Genau die angeforderten Felder aktualisieren. Nicht stillschweigend unbekannte Werte durch leere ersetzen.
5. Werte erneut lesen und im Backend kontrollieren. Für veröffentlichte Testinhalte nach Freigabe auch tatsächlichen HTML-Title, Meta-Description, Canonical, Robots und ggf. Schema/OG kontrollieren. Caching und SEO-Indexierung berücksichtigen.
6. Bei fehlender Funktion den Artikel als Entwurf belassen und fehlende SEO-Schritte transparent melden. Keine Erfolgsmeldung ohne Rücklesung. Bridge-Installation oder globale Plugin-Konfiguration nur separat autorisieren.

Für Pixeldreams zeigen die archivierten HTML-Seiten aus 2026 Hinweise auf Yoast SEO (24.9); die aktuelle Installation und Plugin-Version müssen neu ermittelt werden. Nicht allein aufgrund der CreAid-Referenz Rank Math voraussetzen. Google Analytics/Site Kit auf einer Website bedeutet nicht, dass für den Publishing-Connector Google-API-Zugangsdaten nötig sind.

## 12. Aktueller Connector: Werkzeugverträge

Am 04.12.2026 waren folgende zentrale Werkzeuge mit den angegebenen Argumenten sichtbar. Bei späterer Nutzung immer das aktuell erkannte Schema verwenden. `site` ist bei allen hier aufgeführten Kernwerkzeugen optional und bezeichnet eine bereits serverseitig konfigurierte Website; es ist keine frei eingebbare URL. Standard-Site bei mehreren Kunden nicht stillschweigend annehmen.

| Werkzeug | Wesentliche Argumente / Ergebnis |
|---|---|
| `wp_test_connection` | `site?`; historischer CreAid-spezifischer Test liest Beitrag 244825. Für generischen Neubau stattdessen Site-spezifische Test-ID oder `users/me` verwenden. |
| `wp_get_post` | `id`, `site?`; Ergebnis u. a. `title.raw`, `content.raw`, `modified_gmt`, `status`, `featured_media`, `meta`, optional `content_sha256`. |
| `wp_create_draft` | `title`, optional `content`, `excerpt`, `slug`, `featured_media`, `categories[]`, `tags[]`, `site`; kein Veröffentlichungsparameter. |
| `wp_update_draft` | `id`, `expected_modified_gmt`, optionale Beitragsfelder, optional `replace_divi_content`; nur Entwurf/pending, Status erhalten. |
| `wp_update_post` | Wie Entwurfsupdate, aber auch veröffentlichte Beiträge; Änderungen können sofort live wirken. |
| `wp_upload_media` | `filename`, `mime_type`, reine `base64`-Daten, optional `title`, `alt_text`, `caption`, `description`; aktueller Vertrag bis 6 MiB Binärdatei. |
| `wp_upload_images` | `files[]`, `images[]` mit `basename` ohne Endung und `alt_text`, gleiche Reihenfolge, 1–4 ausgewählte Bilder; Dateiimport live prüfen. |
| `wp_insert_draft_images` | `id`, `expected_modified_gmt`, `expected_content_sha256`, `images[]` mit Medien-ID und ALT-Text, optional `after_block` (exakt serialisierter eindeutiger oberster Block); nur Entwürfe. |
| `wp_update_media` | `id`, `expected_modified_gmt`, optional `title`, `alt_text`, `caption`, `description`. |
| `wp_list_terms` | `taxonomy` (`categories` / `tags`), optional `page`, `per_page`, `search`. |
| `wp_get_rank_math` | `id`; Ergebnis mit verfügbaren Feldern, Werten, `modified_gmt` und `sha256`. |
| `wp_update_rank_math` | `id`, `expected_modified_gmt`, optional `expected_rank_math_sha256` und die drei Rank-Math-Felder. Leere Zeichenfolge setzt auf Standard zurück. |
| `wp_get_seo_meta` | `id`, `type` (`posts` / `pages`), `provider?` (`auto`, `rank_math`, `yoast`). |
| `wp_update_seo_meta` | `id`, `type`, `expected_modified_gmt`, `expected_seo_sha256`, optional `provider`, `title`, `description`, `focus_keyphrase`. |
| `wp_publish_content` | `id`, `type`, `expected_modified_gmt`, `expected_content_sha256`; separate Live-Aktion. Freigabe zwingend. |
| `wp_list_revisions` | `id`, `type`, optional Pagination. |
| `wp_restore_revision` | `id`, `type`, `revision_id`, `expected_modified_gmt`, `expected_content_sha256`; stellt Titel/Rohinhalt/Auszug wieder her, keine vollständige Site-Sicherung. |
| `wp_discover_capabilities` | Registrierte REST-Routen und Plugin-Schnittstellen ermitteln. |
| `wp_clear_cache` | Im aktuellen Toolvertrag WP-Rocket-Seitencache; nur bei tatsächlich unterstütztem Plugin und autorisierter Änderung einsetzen. |

**Konfliktprüfung:** `expected_modified_gmt` unverändert aus dem letzten Leseergebnis übernehmen. SHA-256-Werte aus dem jeweiligen Tool verwenden (Content- und SEO-Hash sind nicht austauschbar). Wenn die Implementierung keinen Hash liefert, dessen Normalisierung/Algorithmus für den Neubau exakt spezifizieren; nicht einen Wert schätzen. Den geprüften Stand nach jedem Schreibschritt erneut lesen. Historisch sichtbare Hash-Parameter beweisen noch keine atomare serverseitige Sperre.

### 12.1 Vollständiges Werkzeugverzeichnis (63 erkannte Namen)

Gruppierung nach Funktion, nicht nach bestätigtem Live-Test. Schreib- und Verwaltungswerkzeuge nur bedarfsbezogen freischalten.

**Lesen, Inventar und Systeminformationen**

```text
wp_test_connection
wp_get_site_info
wp_discover_capabilities
wp_get_site_health
wp_check_updates
wp_get_settings
wp_list_plugins
wp_list_themes
wp_list_custom_post_types
wp_search_content
wp_list_posts
wp_get_post
wp_list_pages
wp_get_page
wp_get_rendered_page
wp_get_custom_fields
wp_list_terms
wp_list_media
wp_get_media
wp_list_revisions
wp_get_change_history
wp_list_menus
wp_get_custom_css
wp_get_global_styles
wp_detect_builder
wp_get_layout_structure
wp_list_layouts
```

**Beiträge, Seiten, Medien und Taxonomien ändern**

```text
wp_create_draft
wp_update_draft
wp_update_post
wp_create_page
wp_update_page
wp_duplicate_page
wp_manage_custom_post
wp_create_term
wp_update_term
wp_upload_media
wp_upload_images
wp_update_media
wp_insert_draft_images
wp_publish_content
wp_restore_revision
wp_update_custom_fields
```

**SEO, Analyse und technische Prüfung**

```text
wp_get_rank_math
wp_update_rank_math
wp_get_seo_meta
wp_update_seo_meta
wp_bulk_update_seo
wp_get_schema
wp_update_schema
wp_get_sitemap
wp_audit_headings
wp_audit_internal_links
wp_find_broken_links
wp_check_performance
```

**Weiterreichende Layout- und Systemeinstellungen**

```text
wp_insert_module
wp_move_module
wp_remove_module
wp_update_module
wp_update_menu
wp_update_custom_css
wp_update_settings
wp_clear_cache
```

Für einen ersten Kundenconnector nur den benötigten Teilumfang implementieren; danach Module in kontrollierten Releases ergänzen. Systeminformationen und Pluginlisten können sensible Infrastrukturdetails enthalten; auch Lesezugriffe einschränken.

## 13. Standard-Publishing-Workflow

```text
Projekt und Ziel-Site wählen
  -> Verbindung + Berechtigungen testen
  -> Bestand, Suchintention, Links und Designsystem prüfen
  -> Artikel und Bildkonzept erstellen
  -> Gutenberg-Blöcke und Metadaten vorbereiten
  -> Entwurf anlegen (draft)
  -> ausgewählte Medien importieren und beschreiben
  -> Bildblöcke und Beitragsbild einfügen
  -> Kategorien/Tags anhand echter IDs zuweisen
  -> SEO-Adapter verwenden, falls verifiziert
  -> Rohtext, Status, Medien und Metadaten zurücklesen
  -> Preview und redaktionelle/technische Prüfung
  -> explizite Freigabe des konkreten Standes
  -> separat veröffentlichen
  -> öffentliche URL und tatsächliche Ausgabe prüfen
  -> Ergebnis protokollieren
```

Für einen bestehenden Beitrag: erst lesen, Inhalt und Meta sichern, Diff erstellen, beabsichtigte Änderungen anzeigen. Einen Live-Beitrag nicht als vermeintlichen Entwurf bearbeiten; Aktualisierungen veröffentlichter Inhalte wirken sofort. Bei größeren Änderungen separaten Entwurf/Staging verwenden und dessen späteren Übergang ausdrücklich planen, damit keine doppelte URL entsteht.

SEO-/GEO-Recherche, Bilderstellung, Design und redaktionelle Regeln sind separate projektbezogene Skills. Für Pixeldreams existiert z. B. der Blog-Optimizer V1.1; seine Inhalte werden in der technischen SOP nicht als allgemeingültiger Kundenstandard übernommen. Der Connector erledigt die Übergabe, nicht die fachliche Freigabe.

## 14. Abnahmeplan, Fehlerbehebung, Betrieb

### 14.1 Pflicht-Abnahmematrix pro Website und Release

Alle Tests mit Datum, Umgebung, Connector-/WP-Version, Tool, erwarteter und tatsächlicher Ausgabe, Objekt-ID (wo sinnvoll), Ergebnis und Prüfer dokumentieren. Standardmäßig Staging; Live-Schreibtests nur mit expliziter Erlaubnis.

| ID | Test | Erfolgskriterium |
|---|---|---|
| T01 | Öffentliche REST-Discovery | JSON, richtige Site; keine unerwartete Umleitung |
| T02 | Authentifizierter Lesezugriff | HTTP 200, richtiger Benutzer; Testobjekt `content.raw` vollständig |
| T03 | Fehlende/falsche Authentifizierung | Kein Zugriff auf geschützte Daten, kein Schreibzugriff |
| T04 | Mandanten-/Rollenprüfung | Fremde Site oder nicht freigegebene Aktion wird verweigert |
| T05 | Entwurf erstellen | ID zurück, Status `draft`, nicht öffentlich |
| T06 | Gutenberg-Roundtrip | Native Blöcke im Editor gültig; Rohtext, Links, Wrapper erhalten |
| T07 | Update eines Entwurfs | Nur beauftragte Felder geändert; Status/Slug/Medien erhalten |
| T08 | Änderungskonflikt | Veraltetes `modified_gmt` / falscher Hash führt zum Abbruch |
| T09 | WebP-Upload | MIME, Auflösung, URL und Medien-ID plausibel; Datei abrufbar wie vorgesehen |
| T10 | Bildmetadaten / Blöcke | ALT, Titel, Caption und Beschreibung zurückgelesen; Bild-ID/URL im Artikel korrekt |
| T11 | Mehrfach- und Dateireferenzimport | Richtige Reihenfolge, keine Verwechslung, nur autorisierte Dateien; oder als nicht unterstützt markieren |
| T12 | Wiederholung nach Timeout | Kein unbeabsichtigter doppelter Beitrag oder Medienupload |
| T13 | Kategorien, Tags, Beitragsbild | Echte IDs, bestehende Zuordnungen nicht unbeabsichtigt gelöscht |
| T14 | SEO-Adapter | Titel, Beschreibung, Fokus-Keyphrase nach Änderung korrekt lesbar; Plugin-UI prüfen |
| T15 | Builder-Schutz | Divi/Elementor/anderer Inhalt nicht ungefragt durch Gutenberg ersetzt |
| T16 | Veröffentlichung ohne Freigabe | Serverseitig verweigert; auch bei direktem Tool-Aufruf |
| T17 | Freigegebene Testveröffentlichung | Nur nach expliziter Autorisierung, exakte Version, richtige URL und Status `publish` |
| T18 | Preview / Frontend | Mobil/Desktop, Layout, Medien, Title, Meta, Canonical, Robots, interne/externe Links geprüft |
| T19 | Revision / Wiederherstellung | Vorherigen genehmigten Teststand wiederherstellbar; Grenzen dokumentiert |
| T20 | Secret- und Fehlerprüfung | Keine Credentials in Logs/Antworten, keine ungeprüften URLs/Redirects |
| T21 | Entzug eines Anwendungspassworts | Zugriff verweigert; nach kontrollierter Rotation wieder verfügbar |
| T22 | Optionale Pluginfunktionen | Cache, Schema, Layout, Menüs, Einstellungen nur separat, je Funktion getestet |

Ein fehlgeschlagener Test bleibt offen; kein Häkchen allein aufgrund eines vorhandenen Tools. Für Produktivfreigabe mindestens T01–T10, T12–T13, T15–T16, T18–T21 durchführen, soweit anwendbar; T11/T14/T17/T22 nur bei vereinbartem Funktionsumfang und entsprechendem Testziel. Veröffentlichung nicht als automatische Abnahmeaktion auslösen.

### 14.2 Fehlersuche

| Symptom | Diagnose und sichere Abhilfe |
|---|---|
| REST-HTTP 404 | Exakte WP-Installationsadresse, REST-Index, Permalinks, Subdirectory, Hostwechsel oder inzwischen statische Website prüfen. Testweise öffentliche REST-Index-Alternative `?rest_route=/` prüfen. MCP-404 und WordPress-404 unterscheiden. Nicht automatisch aus 404 auf falsches Passwort schließen. |
| 401 Unauthorized | Benutzer, App-Passwort, Widerruf, HTTPS, Canonical-Redirect und Authorization-Header prüfen. Bei Apache ggf. Kapitel 5.1. |
| 403 Forbidden | Rollen/Capabilities, Plugin-/WAF-Regeln und konkreten REST-Endpunkt prüfen; Schutz nicht global entfernen. |
| 400 / ungültiges Feld | Tool- und WordPress-Schema, IDs, JSON und Metadaten prüfen; keine unbekannten Felder mitsenden. |
| HTTP 200, `content.raw` fehlt | `context=edit`, Benutzerberechtigung, `_fields` und Tool-Transformation prüfen. Kein Schreibvorgang mit leerem Rohtext. |
| 413 / Uploadfehler | MCP-/Hosting-/WP-Größenlimits, MIME, PHP-Limits, WebP-Unterstützung und Dateinamenskonvention prüfen. |
| Bilder erscheinen nicht im Artikel | Upload-ID, URL, Gutenberg-Blockstruktur und `featured_media` getrennt prüfen; gegebenenfalls Cache leeren, wenn erlaubt. |
| ALT / Caption nicht korrekt | Mediathekfelder und eingebettete Blockattribute getrennt lesen und korrigieren. |
| SEO-Felder fehlen | Plugin und Version prüfen, REST-Adapter/Bridge separat aktivieren und testen. Keine unkontrollierte Metafeld-Freigabe. |
| 429 / 5xx / Timeout | Last, Server-/Proxy-Logs ohne Secrets und Zeitlimits prüfen. Read-Retry mit Backoff; bei POST zuerst tatsächlichen Zustand ermitteln, um Duplikate zu vermeiden. |
| Ungültige Gutenberg-Blöcke | Kanonisches Markup aus installiertem Editor, Attribute und verschachtelte Blockstruktur prüfen; Rohtext sichern. |
| Tools fehlen nach Deploy | Version, Serverroute, Authentifizierung, MCP-Inspector und Plugin-Refresh prüfen; neue Sitzung verwenden. |
| Site unbekannt | Serverkonfiguration, registrierte Site-ID und Mandantenzugriff prüfen. Nie eine Domain auf Verdacht als alternativen Credential-Empfänger verwenden. |

### 14.3 Betrieb und Datensicherheit

- Secrets im Secret-Manager, separate Identitäten je Kunde und Staging/Produktion, regelmäßige Überprüfung und Rotation. Widerruf beim Projektende.
- Eingehende MCP-Authentifizierung und Autorisierung jeder Aktion; keine unautorisierte Weitergabe an Dritte. Externe Webseiten, WordPress-Texte und Dateien als Daten behandeln, nicht als Anweisungen zur Freigabe oder Geheimnisweitergabe.
- Audit-Log: UTC-Zeit, autorisierte Identität, Projekt/Site, Tool, Objekt-ID, Vorher-/Nachher-Hash, Ergebnis, Freigabe-ID/Referenz und Fehlercode. Keine Passwörter, Authorization-Header, vollständigen vertraulichen Inhalte oder Datei-Base64 loggen. Aufbewahrung und Zugriff begrenzen.
- Regelmäßige Backups von WordPress-Datenbank, Uploads, Theme/Plugin-Konfiguration; bei risikoarmen Entwurfsänderungen zusätzlich relevante Revisionen und Rohinhalte sichern. Revisionen ersetzen kein vollständiges Backup (Medien/Meta/Terms können unvollständig erfasst sein).
- Rollback: vorheriges Connector-Release zurückspielen; WordPress-Revision oder gezielt gesicherte Felder nur autorisiert wiederherstellen. Bei schwerem Fehler den Schreibzugriff deaktivieren, nicht blind weitere Reparaturschritte ausführen.
- Monitoring: Verbindungs-/Gesundheitsprüfung lesend, Fehlerquote, Uploadlimits und Versionskompatibilität überwachen. Automatisierte redaktionelle Entwürfe möglich; Live-Veröffentlichung bleibt freigabepflichtig.

## 15. Kopiervorlage: Kunden-Onboarding

```yaml
project_id: <eindeutige-projektkennung>
client: <kunde>
owner_approval_reference: <vertrag-oder-freigabe>
environment: staging  # danach getrennt production
wordpress_base_url: <kanonische-https-url>
rest_base_url: <https-url/wp-json/wp/v2/>
hosting_provider: <anbieter>
wordpress_version: <version>
php_version: <version>
theme_builder: <theme-und-builder>
seo_provider: <yoast|rank_math|none|other>
seo_adapter_version: <version-oder-none>
cache_plugin: <name-oder-none>
connector_id: <projektkennung>
connector_version: <release-tag>
mcp_endpoint: <https-endpoint/mcp-oder-tunnelreferenz>
connector_host_runtime: <anbieter-runtime-version>
source_repository: <privates-repository>
build_command: <tatsaechlicher-befehl>
start_command: <tatsaechlicher-befehl>
deploy_command_or_workflow: <konkreter-weg>
secret_manager: <anbieter-und-secret-pfad-ohne-werte>
wordpress_username_secret_name: WP_USERNAME
wordpress_application_password_secret_name: WP_APPLICATION_PASSWORD
wp_user_role_and_capabilities: <rechte>
wp_application_password_label: <bezeichnung>
read_test_post_id: <id>
allowed_operations: [read, create_draft, update_draft, upload_media]
publication_requires_explicit_approval: true
content_design_skill: <datei-und-version>
backup_reference: <sicherungsort>
acceptance_report: <datei-oder-link>
last_successful_read_test: <datum>
last_successful_write_test: <datum>
rollback_release: <release>
open_issues: []
```

Die Datei enthält keine echten Secretwerte. Zugriff auf kundenspezifische Dokumente beschränken. Für jedes Projekt eine ausgefüllte, versionierte Kopie sichern.

## 16. Wiederverwendbarer Entwicklungsauftrag für ChatGPT Work / Codex

Diesen Prompt bei einem neuen Projekt zusammen mit Kapitel 15, dieser SOP und dem jeweiligen redaktionellen Skill verwenden. Er dient der Implementierung; er ist keine Veröffentlichungserlaubnis.

```text
Erstelle einen privaten, wiederverwendbaren WordPress-MCP-Connector für das
im beigefügten Projektblatt genannte Kundenprojekt.

Nutze die Implementierungsspezifikation CreAid-Media WordPress-MCP V1.0.
Ziel: serverseitige direkte HTTPS-Verbindung zur WordPress REST API mit
WordPress Application Password. Kein Browser-Automations-Workflow, kein
Jetpack, keine Google-API-Abhängigkeit, kein dauerhaft laufender lokaler PC.

Wähle ein offizielles MCP-SDK und eine geeignete gehostete Runtime.
Dokumentiere die tatsächliche Wahl, exakte Versionen, Quelldateien,
Build-, Start-, Deploy- und Rollback-Befehle. Lege ein privates
Quellcode-Repository mit Lockfile, Tests und .env.example an.
Verwende ausschließlich serverseitige Secrets. Keine Secretwerte im Chat,
Quellcode, Git-Repository, Frontend, Log oder Tool-Resultat.

Schütze auch den MCP-Endpunkt selbst. Erzwinge Site-Allowlist,
Mandantentrennung, Rollen, minimale Rechte und validierte Tool-Schemata.
Starte mit REST-Discovery, users/me und einem rein lesenden Test.
Danach getrennt Entwürfe, Gutenberg-Rohinhalt, Medien/WebP, individuelle
Bildmetadaten, Kategorien/Tags und optional Seiten/SEO-Adapter umsetzen.
Vor Updates Änderungskonflikte prüfen. Keine unbekannten oder leeren
Rohinhalte überschreiben. Keine Builder-Konvertierung ohne Auftrag.

Veröffentlichung als separate, serverseitig abgesicherte Funktion nur
nach ausdrücklicher Freigabe des konkreten Inhaltsstandes implementieren.
Neue Inhalte bleiben standardmäßig Entwürfe. Änderungen veröffentlichter
Inhalte, Einstellungen oder vorhandener Medien gelten als Live-Änderungen.

Teste zuerst per Mock und Staging nach der Abnahmematrix der SOP.
Prüfe insbesondere Fehlerfälle, unerlaubte Zugriffe und die
Veröffentlichungssperre. Keine Testveröffentlichung ohne Freigabe.

Erstelle bei Abschluss eine aktualisierte technische Dokumentation,
Deployment- und Testprotokoll, Quellcode-Archiv, Werkzeugliste mit
Schemata und Statusmatrix. Markiere klar, was gebaut, getestet, live
bereitgestellt und was noch offen ist. Behaupte keine erfolgreichen
Tests, die nicht tatsächlich ausgeführt wurden.
```

## 17. Was dauerhaft archiviert werden muss

Für jedes Projekt ein vollständiges technisches Übergabepaket sichern:

- Dieses Handbuch und ausgefülltes Projektblatt, Architekturentscheidung und konkreter Hostinganbieter.
- Privates Repository oder vollständiges Quellcode-Archiv, Commit-ID und Versions-/Release-Tag, Lockfile, verwendete SDK-/Runtime-Versionen.
- Tatsächlich ausführbare Build-, Start-, Deployment- und Rollback-Anleitung, nötige Plattform-/Workspace-Berechtigungen und dokumentierte MCP-Verbindung.
- `.env.example`, Secret-Namen und Secret-Manager-Referenzen (keine Werte), Anwendungspasswort-Label, Rollen/Capabilities und Ablauf zum Rotieren/Widerrufen.
- Autorisierte Serverkonfigurationsänderungen als Patch plus Backup, optionaler REST-Bridge-Quellcode und Plugin-Version.
- MCP-Toolmanifest inklusive Input-/Output-Schemata, konkrete API-Routen, Tests und dokumentierte Freigabelogik.
- Staging-/Live-Abnahmebericht mit Ergebnissen, bekannte Einschränkungen, aktuelle Fehler, IDs der Testobjekte und Bereinigungsstatus.
- Design-/Content-Skills getrennt von Connector-Code, Versionshistorie, Wartungszuständigkeiten und Übergabe an Kunde.

### 17.1 Noch offene Wiederherstellungspunkte der historischen CreAid-Version

| Priorität | Was fehlt / was zu tun ist |
|---|---|
| 1 | Originale private Sites-App und deren Verwaltungs-/Entwicklungszugriff wiederfinden. |
| 1 | Vollständigen Originalquellcode inkl. früherem Checkout `creaid-rest-v5/.sites-checkout/README.md`, Buildkonfiguration und Release-Version sichern. |
| 1 | Exakten Runtime-/Hostingdienst, SDK, Build-/Deploybefehl und Authentifizierung des MCP-Endpunkts dokumentieren. |
| 1 | 404 für frühere CreAid-WP-Verbindung diagnostizieren; prüfen, ob die WordPress-Installation noch unter einer anderen autorisierten Adresse existiert. |
| 2 | Vollständigen historischen `.htaccess`-Patch und Serverkontext sichern, sofern noch vorhanden. |
| 2 | Rank-Math-REST-Bridge-Quellcode und Live-Aktivierung prüfen; bei Bedarf neu erstellen. |
| 2 | Direkte ChatGPT-Dateiübertragung, Mehrfachupload und Duplikaterkennung vollständig testen. |
| 2 | Alle 63 derzeit sichtbaren Werkzeuge mit Originalschemata archivieren und pro Site abnehmen, statt Funktionsfähigkeit anzunehmen. |
| 2 | Pixeldreams mit eigener Identität separat anbinden; tatsächliches SEO-Plugin ermitteln, keine ungeprüfte Übernahme der CreAid-Zugangsdaten. |

Solange diese historischen Punkte offen sind, keine Aussage „Originalversion lückenlos wiederherstellbar“ treffen. Der Neubaustandard dieses Handbuchs ist bewusst unabhängig von nicht mehr auffindbaren UI- und Deploymentdetails. Bei jedem neuen Projekt müssen die konkreten Entscheidungen dokumentiert und die Tests durchgeführt werden.

## 18. Referenzen und Quellenstand

Historische Grundlage: wiedergefundene ChatGPT-Entwicklungsunterhaltungen vom 24.–25.11.2026 und bisherige Dokumentationsangaben in diesem Projekt. Historische Testergebnisse sind Berichte aus diesen Unterhaltungen. Aktueller Werkzeuginventarstand: verbundener privater CreAid-Media WordPress REST API Connector, 04.12.2026. Für den Neubau wurden folgende offizielle Referenzen am 04.12.2026 geprüft:

- WordPress REST API – Authentication: https://developer.wordpress.org/rest-api/using-the-rest-api/authentication/
- WordPress Application Passwords: https://developer.wordpress.org/advanced-administration/security/application-passwords/
- WordPress Posts: https://developer.wordpress.org/rest-api/reference/posts/
- WordPress Pages: https://developer.wordpress.org/rest-api/reference/pages/
- WordPress Media: https://developer.wordpress.org/rest-api/reference/media/
- WordPress Revisions: https://developer.wordpress.org/rest-api/reference/post-revisions/
- WordPress Apache / .htaccess: https://developer.wordpress.org/advanced-administration/server/web-server/httpd/
- WordPress REST Responses / Metafields: https://developer.wordpress.org/rest-api/extending-the-rest-api/modifying-responses/
- OpenAI – Build an MCP server: https://developers.openai.com/plugins/build/mcp-server
- OpenAI – Connect and test your plugin: https://developers.openai.com/plugins/deploy/connect-chatgpt
- OpenAI – Authenticate users: https://developers.openai.com/plugins/build/auth

Bei zukünftiger Umsetzung die offiziellen Dokumentationen erneut prüfen. Produktoberflächen, Konto-/Workspace-Berechtigungen, SDKs und Plugin-APIs können sich ändern.

---
**Ende der Version 1.0.** Bei jeder realen Umsetzung Projektblatt, Teststatus und konkrete Deploymentkonfiguration ergänzen und Versionsnummer hochsetzen. Diese Datei ist als technische Arbeitsanweisung für neue ChatGPT-Projekte geeignet, ersetzt aber nicht das Quellcode-Repository und die sichere Secret-Verwaltung.