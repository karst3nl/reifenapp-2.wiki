# Screenshots

Die Bilder unter `docs/images/` zeigen ausschließlich fiktive Testdaten. Sie
werden bei sichtbaren Änderungen der Oberfläche gemeinsam mit README und Wiki
aktualisiert.

## Galerie

| Datei | Motiv |
| --- | --- |
| `startseite.png` | Startseite mit kompaktem Mitarbeiterdiagramm, Kapazitätszählern und Aktionen |
| `startseite-mobil.png` | Startseite in schmaler Ansicht |
| `kapazitaet-aktionen.png` | Freier Platz mit Auswahl Neueinlagerung/Reservierung |
| `interaktive-neueinlagerung.png` | Platzwähler mit freien und reservierten Plätzen |
| `interaktiver-radwechsel.png` | Radwechsel-Schritt „Fahrzeug und Bestand prüfen“ |
| `mitarbeiter-admin.png` | Admin-Reiter Mitarbeiter mit KPI-Karten und Tabelle |
| `rangliste-erfolge.png` | Rangliste und Erfolge |
| `pdf-designer.png` | PDF-Editor mit A4-Vorschau (Aufnahme steht noch aus) |
| `social-preview.png` | GitHub-Social-Preview (1280 × 640) |

## Aufnahmestand

Die vorhandenen Dateien zeigen ausschließlich fiktive Testdaten. `pdf-designer.png`
wird nach der nächsten UI-Prüfung ergänzt; bis dahin enthält die Galerie bewusst
keinen Bildverweis auf diese Datei.

- App-Version: **v0.12.0**
- Desktop: **1440 × 760** für die Startseite, sonst **1440 × 1000**
- Mobil: **390 × 844**
- Firefox im Headless-Modus, reduzierte Bewegung aktiviert

## Reproduktion

1. Frische Entwicklungsdatenbank starten:

   ```bash
   rm -f data/development.sqlite data/development.sqlite-wal data/development.sqlite-shm
   go run . -dev
   ```

2. Fiktive Mitarbeiter, Kunden, Radsätze und Vorgänge anlegen. Keine echten
   Namen, Kennzeichen, Adressen, Notizen oder internen Rechnernamen verwenden.
3. Zustände aufrufen:
   - Startseite: `/`
   - Kapazitätsauswahl: Startseite → Zähler **Frei** → Platz anklicken
   - Neueinlagerung: `/storage.html`
   - Radwechsel: `/wheel-change.html?area=C1&number=25`
   - Administration: `/admin.html` → anmelden → **Mitarbeiter**
   - Rangliste: `/ranking.html`
4. Screenshots als PNG speichern und die Dateinamen aus der Tabelle verwenden.
5. Alt-Texte in README und Wiki prüfen.

Hinweise zur Entwicklungsumgebung: [Entwicklung](Entwicklung). Bedienung der
gezeigten Bereiche: [Interaktive Vorgänge](Interaktive-Vorgaenge),
[Interaktiver Radwechsel](Interaktiver-Radwechsel),
[Mitarbeiter](Mitarbeiter), [Erfolge](Erfolge) und
[PDF-Designer](PDF-Designer).
