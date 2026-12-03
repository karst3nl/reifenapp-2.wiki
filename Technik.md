# Technik und Projektstruktur

Reifenapp 2.0 ist ein Go-Webserver mit eingebetteter Oberfläche und lokaler
SQLite-Datenbank. Es gibt keinen separaten Datenbankserver, keine Cloudpflicht
und keinen Frontend-Build.

## Bausteine

- **Backend:** Go ≥ 1.23 mit `net/http`, ohne Web-Framework.
- **Datenbank:** SQLite im WAL-Modus, Fremdschlüssel und versionierte
  SQL-Migrationen.
- **Frontend:** eingebettetes HTML, CSS und Vanilla JavaScript.
- **PDF:** A4-Belege und Etiketten werden im Go-Prozess erzeugt.
- **Auslieferung:** eine Binärdatei für Linux ARM64 und AMD64, inklusive
  Webdateien, Migrationen und PDF-Schriften.

## Projektstruktur

```text
main.go        Start, Flags und HTTP-Routen
internal/      Datenbank, Handler, Modelle, PDF und Updater
web/           Oberfläche (HTML, CSS, JavaScript)
migrations/    Versionierte SQL-Migrationen
docs/          Dokumentation und Screenshots
deploy/        systemd- und Update-Vorlagen
scripts/       Startskript für die Testumgebung
```

## Datenhaltung

Die Datenbank liegt im gewählten Datenordner unter `data/reifenapp.sqlite`.
SQLite erzeugt zusätzlich WAL-/SHM-Dateien und zeitgestempelte Sicherungen neben
der Datenbank.

Im Direktstart mit `--data-dir ./daten` bleibt alles im Testordner. Ohne
`--data-dir` fragt die App beim ersten Start nach einem Datenordner und speichert
die Auswahl unter `~/.config/reifenapp/config.json`.

## Sicherheit

- Der Server lauscht standardmäßig nur auf `127.0.0.1`.
- Der Adminbereich ist passwortgeschützt.
- Die normalen Werkstattfunktionen haben derzeit keinen Login.
- Für den LAN-Betrieb ist ein abgesichertes Werkstattnetz erforderlich.
- Eine öffentliche Bereitstellung im Internet ist nicht der vorgesehene
  Betriebsmodus.

Weiter: [Betrieb und HTTP-API](Betrieb-und-API) · [Entwicklung](Entwicklung) ·
[Backups](Backups)
