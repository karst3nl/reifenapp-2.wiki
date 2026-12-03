# Entwicklung

## Voraussetzungen

- Go ≥ 1.23
- Linux (AMD64 oder ARM64)
- Für ARM64-Builds ein passender Cross-Compiler; die Release-Pipeline baut beide
  Varianten.

## Bauen und testen

```sh
go test ./...
go test -race ./...
go vet ./...
go build -o bin/reifenapp .
```

Automatisierte Tests verwenden temporäre Datenbanken und ausschließlich fiktive
Daten.

## Lokal starten

```sh
go run . -dev
```

`-dev` verwendet die getrennte Datenbank `data/development.sqlite` und befüllt
eine neue Datenbank mit fiktiven Beispieldaten. Ohne `-dev` wird
`data/reifenapp.sqlite` verwendet.

## Migrationen

Ein bestehendes Schema wird beim Start geprüft. Ein erforderliches Upgrade muss
ausdrücklich gestartet werden:

```sh
go run . -migrate
# Nur für die Entwicklungsdatenbank:
go run . -dev -migrate
```

Vorher alle anderen Prozesse mit Zugriff auf die Datenbank beenden. Vor der
Migration wird automatisch eine konsistente Sicherung erstellt.

## Beiträge

- Fehler und Ideen als [Issue](https://github.com/karst3nl/reifenapp-2/issues)
  melden.
- Pull Requests sind willkommen.
- Vor Änderungen die
  [Arbeitsregeln](https://github.com/karst3nl/reifenapp-2/blob/main/AGENTS.md)
  lesen.
- Keine echten Kundendaten, SQLite-Dateien, Backups oder Zugangsdaten
  veröffentlichen.
- In Tests, Screenshots und Fehlerberichten nur fiktive Daten verwenden.

Weiter: [Technik](Technik) · [Betrieb und HTTP-API](Betrieb-und-API)
