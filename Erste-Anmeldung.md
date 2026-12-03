# Erste Anmeldung

Die Administration ist passwortgeschützt. Die normalen Werkstattfunktionen auf
der Startseite benötigen derzeit keinen Login.

## Anmelden

1. Startseite öffnen und **Administration** wählen.
2. Benutzername `admin` und das Startpasswort `Reifenapp-Start2026!` eingeben.
3. Beim ersten Login ein eigenes Passwort festlegen.

Das neue Passwort muss mindestens **12 Zeichen** haben und darf höchstens
**72 Bytes** lang sein (bei Umlauten können das weniger als 72 Zeichen sein).
Das Startpasswort und das bisherige Passwort dürfen nicht erneut gewählt werden.

Danach wird das Passwort ausschließlich als gesalzener bcrypt-Hash in der lokalen
SQLite-Datenbank gespeichert. Das Startpasswort wird nach der Änderung nicht mehr
akzeptiert. Alle alten Sitzungen werden beendet.

## Bereiche

Nach der Anmeldung stehen zur Verfügung:

- **Lagerplätze** – Lagerorte, Nummernbereiche und Fristen verwalten
- **Umlagerung** – aktive Belegungen verschieben oder tauschen
- **PDF-Editor** – A4-Vorlagen für Belege gestalten
- **Backup** – Datenbank sichern und wiederherstellen
- **CSV-Import** – Altbestand übernehmen
- **Zubehör** – Aufbewahrungsorte pflegen
- **Fahrzeuge** – Herstellerliste pflegen
- **Softwareupdate** – stabile Releases prüfen und installieren
- **Etikettendrucker** – Vorlage, Drucker und Aufträge verwalten

Weiter: [Lagerplätze verwalten](Lagerplaetze) · [Backups](Backups) ·
[PDF-Designer](PDF-Designer)
