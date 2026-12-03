# Reservierung

Eine Reservierung sperrt einen freien Lagerplatz für einen Kunden, bevor der
Radsatz tatsächlich eingelagert wird.

## Ablauf

1. Auf der Startseite **Reservierung** wählen.
2. **Lagerbereich** und **Lagerplatznummer** eingeben.
3. **Kundenname** und **Kennzeichen** erfassen.
4. **Reservierung speichern**.

Eine Fahrzeugauswahl ist nicht erforderlich; Marke und Modell können leer bleiben.

## Regeln

- Der Platz ist danach für andere Belegungen und Reservierungen gesperrt.
- Eine Neueinlagerung übernimmt die Reservierung nur, wenn **Kundenname und
  Kennzeichen** übereinstimmen.
- Der Namensvergleich ignoriert Groß-/Kleinschreibung und verdichtet Leerzeichen;
  beim Kennzeichen werden zusätzlich Bindestriche ignoriert.
- Eine nicht passende Reservierung bleibt bestehen und blockiert den Platz weiter.
- Ein separates Storno ist derzeit nicht in der Oberfläche vorgesehen.

Der reservierte Platz erscheint in der Zählung **Reserviert** oben rechts auf der
Startseite.

Weiter: [Lagerlogik](Lagerlogik) · [Neueinlagerung](Neueinlagerung)
