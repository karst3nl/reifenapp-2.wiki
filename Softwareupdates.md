# Softwareupdates

Softwareupdates sind für die **systemd-Installation auf dem Raspberry Pi**
vorgesehen. Im Direktstart mit eigenem `--data-dir` ist der geschützte Updater
nicht aktiv; dort wird die Programmdatei manuell ersetzt.

## Update auf dem Raspberry Pi

1. Im Adminbereich **Softwareupdate** öffnen.
2. Das öffentliche GitHub-Repository prüfen. Standard ist
   `karst3nl/reifenapp-2`.
3. Eine neue stabile Version im Format `vMAJOR.MINOR.PATCH` suchen.
4. Update nach dem angezeigten Backup-Hinweis bestätigen.

Der geschützte Systemdienst erledigt anschließend:

- vollständiges Backup auf der SSD,
- Download der ARM64-Datei,
- Prüfung der SHA-256-Prüfsumme,
- Datenbankmigration,
- Prüfung der installierten Version und des Health-Endpunkts,
- Wiederherstellung des vorherigen Stands, wenn der Start fehlschlägt.

Während des Updates ist die App kurz nicht erreichbar. Die Seite lädt nach einem
erfolgreichen Neustart neu.

## Prüfen und Fehler suchen

```bash
sudo systemctl status reifenapp.service --no-pager
sudo systemctl status reifenapp-update.path --no-pager
sudo journalctl -u reifenapp-update.service -n 150 --no-pager
sudo ls -lh /var/backups/reifenapp
```

Die systemd-Programmdatei nicht einfach durch eine neue Datei überschreiben.
Weitere Hinweise: [Raspberry Pi: Produktivbetrieb](Raspberry-Pi-Installation#5-softwareupdates).

## Direktstart ohne systemd

Im Test- oder Direktstart gibt es keinen privilegierten Updater. Die neue
Release-Datei herunterladen, den laufenden Prozess beenden, die alte Datei
ersetzen und mit demselben Datenordner neu starten:

```bash
curl --fail --location \
  https://github.com/karst3nl/reifenapp-2/releases/latest/download/reifenapp-linux-amd64 \
  --output reifenapp.neu
chmod +x reifenapp.neu
# Server mit Strg+C beenden
mv reifenapp.neu reifenapp
./reifenapp --data-dir ./daten
```

Vor einem Update ein Backup aus dem Adminbereich auf einen zweiten Datenträger
kopieren. Details: [Test ohne systemd](Test-ohne-systemd) · [Backups](Backups).
