[Liste aller Releases](https://github.com/OPUS4/application/releases) 

## Release Checkliste

1. Versionen der Abhängigkeiten in `composer.json` prüfen
2. `RELEASE_NOTES.md` - Hinweise zum Release aktualisiert
3. `CHANGES.md` - Liste der bearbeiteten Tickets aktualisiert
4. `README.md` - Versionsnummer aktualisiert
5. `application/configs/application.ini` - Versionsnummer aktualisiert
6. Merge mit MASTER-Branch durchgeführt
7. Release auf mit neuem Tag entsprechend der Versionsnummer angelegt
8. Benachrichtigung über Mailing-Liste verschicken

## Patch-Releases

Patch-Releases enthalten nur kleine Änderungen und Fehlerbehebungen, die in OPUS 4 Instanzen mit einem einfach `git pull` übernommen werden können ohne das Update-Skript ausführen zu müssen. 