# CreAid-Media Knowledge Base

Öffentliches, versioniertes Wissensarchiv für zur Veröffentlichung freigegebene technische Standards, Skillsets, Workflows und wiederverwendbare Entwicklungsverfahren.

**Repository:** `kemcap/creaid-knowledge-base`  
**Status:** Öffentliche Wissensbasis · Ablagegrenzen aktualisiert am 09.12.2026  
**Verbindliche Regeln:** siehe [AGENTS.md](AGENTS.md).

## Einstieg

- [Dokumentations- und Arbeitsregeln](AGENTS.md)
- [Projektregister](05-Project-Registry/README.md)
- [WordPress-MCP Implementierungshandbuch V1.0](02-Technical-Standards/WordPress-MCP/Implementierungshandbuch_V1.0.md)
- [Pixeldreams Blog-Optimizer V1.1](01-Skillsets/Pixeldreams/Blog-Optimizer_V1.1.md)
- [SEO-Bildanalyse für Hochzeitslocations](01-Skillsets/Pixeldreams/SEO-Bildanalyse.md)
- [Projektsteckbrief-Vorlage](06-Templates/Projektsteckbrief.md)
- [Technische Abnahme-Vorlage](06-Templates/Technische-Abnahme.md)
- [Änderungshistorie](CHANGELOG.md)

## Verzeichnisstruktur

| Ordner | Zweck |
|---|---|
| `01-Skillsets/` | Wiederverwendbare fachliche Arbeitsanweisungen |
| `02-Technical-Standards/` | Architektur, Schnittstellen, Deployment und Tests |
| `03-Workflows/` | Wiederholbare Arbeits- und Veröffentlichungsprozesse |
| `04-Prompt-Library/` | Wiederverwendbare Prompts |
| `05-Project-Registry/` | Projektsteckbriefe und Verweise auf operative Repositories |
| `06-Templates/` | Vorlagen für neue Projekte und Abnahmen |
| `07-Archive/` | Historische Dokumente und ersetzte Versionen |

## Grundprinzip

GitHub enthält ausschließlich ausdrücklich zur Veröffentlichung geeignete Inhalte. Vertrauliche und interne Dokumentationen, detaillierte Projektregister, Kundenunterlagen, Prüfberichte und Sicherungen gehören ausschließlich in die zugriffsgeschützte Google-Drive-Ablage. ChatGPT-Projekte dienen der aktiven Zusammenarbeit, nicht als einzige dauerhafte Ablage. Vor jedem Commit ist die öffentliche Eignung zu prüfen; diese Regel gilt auch für Branches, Issues, Pull Requests und deren Historie.

## Sicherheit

Keine Passwörter, Token, private Schlüssel, tatsächlichen Secret-Werte, Kundendaten ohne Berechtigung oder Produktionsdatenbanken einchecken. Secret-Werte gehören in geeignete Secret-Manager, nicht in Dokumente oder Backups im Klartext. Eine Änderung der Sichtbarkeit oder das Löschen einer Datei ersetzt keine Prüfung der Git-Historie.
