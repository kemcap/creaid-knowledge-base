# Verbindliche Arbeits- und Dokumentationsregeln

Diese Datei gilt für alle Arbeiten in diesem Repository.

1. Vor Projektarbeit README, Projektsteckbrief sowie relevante Standards und Skillsets lesen.
2. Nach jeder wesentlichen Entwicklung das passende Dokument aktualisieren und die Änderung im CHANGELOG oder in der Projektchronik erfassen.
3. Technische Dokumentation enthält Zweck, Architektur, Plattformen, Voraussetzungen, konkrete Einrichtungsschritte, Konfigurationsnamen, Quellcode-/Deployment-Verweise, Tests, Fehlerbehebung, Sicherheitsregeln und offene Punkte.
4. Beobachtete Tatsachen, historische Berichte, Annahmen und Empfehlungen getrennt kennzeichnen. Ungeprüfte Funktionen niemals als getestet ausgeben.
5. Keine Secret-Werte, Passwörter, Zugriffstoken, privaten Schlüssel, personenbezogenen Rohdaten oder Produktionsdatenbanken einchecken. Geheimnisse ausschließlich in geeigneten Secret-Managern speichern.
6. Kundenprojekte isolieren und Berechtigungen minimieren. Keine Veröffentlichung, produktive Änderung oder irreversible Aktion ohne passende Freigabe.
7. Bestehende Dokumentation gezielt ergänzen; keine stillen Überschreibungen. Versionsnummer bei wesentlichen Änderungen erhöhen. Git-Historie zur Nachvollziehbarkeit nutzen.
8. Vor Abschluss relevante Tests und Dateiverweise prüfen. Blocker ausdrücklich melden. Keine nicht ausgeführten Commits, Tests oder Deployments behaupten.
9. Projektfremde Informationen nicht ohne Prüfung übertragen. Projektregister mit Datum und Status pflegen.
10. Google Drive nur mit freigegebenen Ordnern und benötigten Dokumenten nutzen. In Git nur notwendige Verweise und technische Dokumentation ablegen, keine unnötigen Duplikate.
11. Zugangsdaten pro Kunde und Anwendung trennen. Keine produktiven Secrets zwischen Kundenprojekten wiederverwenden.
12. Bei Connectoren und APIs mindestens Lese-, Schreib-, Fehler- und Berechtigungstests dokumentieren. Schreibtests zunächst mit Testinhalten durchführen.
13. Bei Deployments Zielumgebung, Commit/Version, Ergebnis und Rollback-Möglichkeit festhalten.
14. Dokumentationsstatus kennzeichnen: **verifiziert**, **historisch berichtet**, **angenommen**, **empfohlen** oder **offen**.
15. Bei Änderungen an Dateien zuerst den bestehenden Inhalt und Git-Status prüfen; Änderungen möglichst klein und nachvollziehbar halten.

## Öffentliche Ablagegrenze (09.12.2026)

Dieses Repository ist öffentlich. Ausschließlich zur Veröffentlichung geeignete Standards, Vorlagen und Dokumentation dürfen hier abgelegt werden. Interne Projektregister, Kundeninformationen, detaillierte Prüfberichte und Sicherungen verbleiben ausschließlich in der zugriffsgeschützten Google-Drive-Ablage. Auch Branches, Issues, Pull Requests und die Git-Historie sind als öffentlich zu behandeln. Bei Zweifeln nichts veröffentlichen; vorhandene Inhalte gesondert prüfen. Secret-Werte bleiben in geeigneten Secret-Managern.
