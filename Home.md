# Reifenapp 2.0

**Reifenlager verwalten. Lokal arbeiten. Daten selbst behalten.**

Reifenapp 2.0 ist eine lokale Webanwendung für Kfz-Werkstätten. Sie verwaltet
Kunden, Fahrzeuge und Radsätze, organisiert den Saisonwechsel und dokumentiert
jeden Vorgang nachvollziehbar – ohne Cloud.

![Startseite mit fiktiven Testdaten](https://raw.githubusercontent.com/karst3nl/reifenapp-2/main/docs/images/startseite.png)

[Repository](https://github.com/karst3nl/reifenapp-2) · [Issues](https://github.com/karst3nl/reifenapp-2/issues) · [README](https://github.com/karst3nl/reifenapp-2#readme)

## Schnellstart

| Ziel | Anleitung |
| --- | --- |
| Werkstattbetrieb auf dem Raspberry Pi | [Installation und SSD einrichten](Raspberry-Pi-Installation) |
| Test auf Linux oder Raspberry Pi | [Test ohne systemd](Test-ohne-systemd) |
| Erste Anmeldung im Adminbereich | [Erste Anmeldung](Erste-Anmeldung) |

## Lagern

- [Lagerlogik](Lagerlogik) – Plätze, Reservierungen, Radwechsel und Regeln
- [Neueinlagerung](Neueinlagerung)
- [Radwechsel](Radwechsel)
- [Auslagerung](Auslagerung)
- [Reservierung](Reservierung)
- [Lagerplätze verwalten](Lagerplaetze)

## Suchen und auswerten

- [Schnellsuche und Historie](Historie)
- [Saison und Wechselstand](Saison)

## Administration

- [Erste Anmeldung](Erste-Anmeldung)
- [Backups](Backups)
- [PDF-Designer](PDF-Designer)
- [Etikettendruck](Etikettendruck)
- [Zubehörlisten](Zubehoer)
- [CSV-Import](CSV-Import)
- [Softwareupdates](Softwareupdates)

## Betrieb und Entwicklung

- [Raspberry Pi: Produktivbetrieb](Raspberry-Pi-Installation)
- [Test ohne systemd](Test-ohne-systemd)
- [Betrieb und HTTP-API](Betrieb-und-API)
- [HTTP-API](Betrieb-und-API#http-api)
- [Technik und Projektstruktur](Technik)
- [Build und Tests](Entwicklung)
- [Kennzeichen-Auswahlliste](Kennzeichen)

## Grundsätze

- Alle Daten bleiben lokal in SQLite.
- Der Server lauscht standardmäßig nur auf `127.0.0.1`.
- Der Adminbereich ist passwortgeschützt; die Werkstattfunktionen benötigen derzeit keinen Login.
- Backups enthalten Kundendaten und gehören nicht in Git oder öffentliche Fehlerberichte.
