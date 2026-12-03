# Lagerlogik

Die Lagerlogik verbindet **Lagerplätze**, **Radsätze** und **Vorgänge**. Sie ist
so aufgebaut, dass ein Platz nie doppelt belegt oder reserviert werden kann – auch
nicht bei gleichzeitigen Zugriffen.

## Lagerplätze

Ein Lagerplatz besteht aus **Lagerort** und **Nummer**, zum Beispiel `C1.2`.
Die Ausgangskonfiguration enthält 640 Plätze:

| Bereich | Nummern |
| --- | --- |
| C1 | 1–200 |
| C2 | 201–400 |
| C3 | 1–60 |
| C4 | 1–60 |
| OL | 1–60 |
| OR | 1–60 |

Weitere Lagerorte und Nummernbereiche lassen sich im Adminbereich anlegen und
ändern. Details: [Lagerplätze verwalten](Lagerplaetze).

## Ein aktiver Anspruch pro Platz

Belegungen und Reservierungen verwenden gemeinsame **Lageransprüche**. Ein
eindeutiger Index in der Datenbank erlaubt pro Platz nur einen aktiven Anspruch –
entweder eine Belegung oder eine Reservierung. Auch ein Radsatz darf nur einen
aktiven Anspruch haben.

Damit gilt:

- Ein belegter Platz kann nicht reserviert werden.
- Ein reservierter Platz kann nicht belegt werden.
- Zwei gleichzeitige Einlagerungen auf denselben Platz können nicht beide
  gespeichert werden.

## Vorgänge und ihre Wirkung

| Vorgang | Wirkung auf den Lagerplatz | Historieneintrag |
| --- | --- | --- |
| **Neueinlagerung** | belegt einen freien Platz; eine passende Reservierung wird übernommen | Einlagerung |
| **Reservierung** | sperrt einen freien Platz für Kunde und Kennzeichen | Reservierung |
| **Radwechsel** | tauscht den eingelagerten Satz gegen den anderen Satz desselben Kunden | Radwechsel |
| **Auslagerung** | gibt den Platz wieder frei | Auslagerung |
| **Umlagerung** | verschiebt eine Belegung oder tauscht zwei belegte Plätze | Umlagerung |

## Reservierungen

Eine Reservierung benötigt nur Lagerplatz, Kundenname und Kennzeichen. Eine
Fahrzeugauswahl ist nicht erforderlich.

Bei einer Neueinlagerung wird eine Reservierung nur übernommen, wenn
**Kundenname und Kennzeichen** übereinstimmen. Der Namensvergleich ignoriert
Groß-/Kleinschreibung und verdichtet Leerzeichen; beim Kennzeichen werden
zusätzlich Bindestriche ignoriert. Eine nicht passende Reservierung bleibt
bestehen und blockiert den Platz weiterhin.

Details: [Reservierung](Reservierung) · [Neueinlagerung](Neueinlagerung)

## Radwechsel

Beim Radwechsel bleibt der Lagerplatz dem Kunden zugeordnet. Der bisherige Satz
wird intern abgelöst, der neue Satz wird auf demselben Platz eingelagert.

- Kundenname und Kennzeichen müssen zur bisherigen Belegung passen.
- Es entsteht genau **ein Radwechsel-Eintrag**.
- Es wird **keine zusätzliche Auslagerung** und kein Auslagerungsbeleg erzeugt.
- Alte Reifenangaben und frühere Belege bleiben in der Historie erhalten.

Details: [Radwechsel](Radwechsel)

## Auslagerung

Bei einer Auslagerung wird die aktive Belegung nach ausdrücklicher Bestätigung
freigegeben. Der Platz ist danach wieder frei. Der Vorgang bleibt als
unveränderlicher Schnappschuss in der Historie und die PDF bleibt abrufbar.

Reservierungen können über das Auslagerungsformular nicht storniert werden.

Details: [Auslagerung](Auslagerung)

## Umlagerung

Eine Umlagerung ist nur im angemeldeten Adminbereich möglich:

- Ist der Zielplatz frei, wechselt die Belegung dorthin.
- Ist der Zielplatz belegt, werden die beiden Belegungen getauscht.
- Reservierte und inaktive Plätze sind keine gültigen Ziele.
- Für beide Bewegungen entsteht ein eigener Historieneintrag mit Quell- und
  Ziellagerplatz.

## Nummernbereiche ändern

Beim Verkleinern oder Verschieben eines Nummernbereichs dürfen keine aktiv
belegten oder reservierten Plätze wegfallen. Andernfalls wird die gesamte
Änderung abgewiesen.

Wegfallende Platzkennungen werden **deaktiviert, nicht gelöscht**. Frühere
Vorgänge bleiben suchbar und ihre Belege abrufbar. Wird der Bereich später
erweitert, können die alten Nummern wieder aktiviert werden.

## Saison und Bestand

Die Saisonanzeige betrachtet ausschließlich den **aktuellen Lagerbestand**:

- **Winter:** 1. Oktober bis 31. März
- **Sommer:** 1. April bis 30. September
- Zeitzone: `Europe/Berlin`

Gezählt werden aktive Belegungen. Reservierungen und bereits ausgelagerte
Radsätze gehören nicht dazu. Ganzjahresreifen und unklare Bestände werden separat
genannt. Details: [Saison und Wechselstand](Saison).

## Plätze ohne Bewegung

Die Anzeige **Ohne Bewegung** meldet belegte Plätze, bei denen seit der
eingestellten Frist keine Einlagerung oder kein Radwechsel erfasst wurde.
Standard sind **12 Monate**; die Frist ist zwischen 1 und 120 Monaten einstellbar.

Reservierungen, freie Plätze und CSV-Archivdaten lösen keine Meldung aus.
Details: [Lagerplätze verwalten](Lagerplaetze).
