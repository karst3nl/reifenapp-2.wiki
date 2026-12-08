# Erste Anmeldung

Die Administration ist passwortgeschützt. Die normalen Werkstattseiten
(Startseite, Einlagerung, Reservierung, Radwechsel, Auslagerung, Historie)
benötigen weiterhin keinen Login.

## Anmelden

1. `http://127.0.0.1:8080/admin.html` oder **Administration** auf der Startseite
   öffnen.
2. Benutzer **`admin`** ist bereits eingetragen.
3. Startpasswort **`Reifenapp-Start2026!`** eingeben.

Beim ersten Login ist nur der Passwortwechsel freigeschaltet. Erst danach
erscheinen die Adminbereiche.

## Startpasswort ersetzen

- Mindestens 12 Zeichen, höchstens 72 Bytes.
- Das Startpasswort und das bisherige Passwort dürfen nicht erneut gewählt werden.
- Nach dem Speichern werden alle alten Sitzungen ungültig.
- Spätere Änderungen über **Passwort ändern** verlangen zusätzlich das aktuelle
  Passwort.
- Ein Passwort-Reset ohne aktuelles Passwort ist nicht vorgesehen; dafür nicht die
  Kundendatenbank löschen.

Das Passwort wird nur als bcrypt-Hash in der lokalen SQLite-Datenbank gespeichert.
Es gilt getrennt für die normale und die Entwicklungsdatenbank. Details zur
Sitzung und API stehen unter [Betrieb und HTTP-API](Betrieb-und-API), die
PDF-Verwaltung unter [PDF-Designer](PDF-Designer).

## Aktuelle Adminbereiche

Die Navigation enthält diese Bereiche in fester Reihenfolge:

| Bereich | Aufgabe | Anleitung |
| --- | --- | --- |
| Lagerplätze | Lagerorte anlegen, Nummernbereiche ändern, Frist für fehlende Bewegung | [Lagerplätze](Lagerplaetze) |
| Overlay | Suchtreffer- und Lagerplatzfarben, Startseiten-Buttons | [Overlay-Farben](Overlay-Farben), [Startseite konfigurieren](Startseite-konfigurieren) |
| Bestand bearbeiten | Belegungen und Reservierungen korrigieren, Lagerplatz wechseln, löschen und rückgängig machen | [Lagerlogik](Lagerlogik) |
| Mitarbeiter | KPI-Karten, Detail-Dialog, Gesamt-Vorgänge-Anzeige, Erfolge zurücksetzen | [Mitarbeiter](Mitarbeiter) |
| Erfolge | Erfolgsdefinitionen verwalten | [Erfolge](Erfolge) |
| PDF-Editor | A4-Vorlagen und Firmenlogo bearbeiten | [PDF-Designer](PDF-Designer) |
| Backup | Vollständiges ZIP-Backup herunterladen und in eine Neuinstallation laden | [Backups](Backups) |
| Zubehör | Aufbewahrungsorte für Radkappen, Radschrauben und Felgenschloss | [Zubehör](Zubehoer) |
| Fahrzeuge | Fahrzeughersteller für die Formulare pflegen | [Betrieb und HTTP-API](Betrieb-und-API) |
| Softwareupdate | Stabile GitHub-Releases prüfen und auf dem Pi installieren | [Softwareupdates](Softwareupdates) |
| Etikettendrucker | CUPS-Warteschlange, Etikettenvorlage und Testdruck | [Etikettendrucker](Etikettendruck) |
| CSV-Import | Altbestand prüfen, importieren und fehlende Bestände nachrüsten | [CSV-Import](CSV-Import) |

Der Button **Administration** auf der Startseite lässt sich im Bereich
**Overlay** ausblenden. Der Adminbereich bleibt dann direkt über `/admin.html`
erreichbar.
