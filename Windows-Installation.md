# Windows Installation

Die aktuellen Downloads stehen unter [AirDeck Releases](https://github.com/ricorewioriginal-collab/airdeck/releases). Die README nennt den veröffentlichten Beta-Build. Funktionen im Entwicklungsbranch sind erst nach einem neuen Release im Installer enthalten.

## Installer

1. `AirDeck-Setup.exe` starten und „nur für mich“ oder „für alle Benutzer“ wählen.
2. Betriebsart und AirDeck-Port wählen. Standard ist der lokale Betrieb. LAN-Zugriff nur einschalten, wenn andere Geräte AirDeck erreichen sollen. Bei einer Installation für alle Benutzer kann der Installer eine Firewallregel für genau diesen TCP-Port im privaten Netzwerk setzen. Bei „nur für mich“ muss die Regel bei Bedarf selbst eingerichtet werden.
3. Optional lokales Monitoring auswählen. Dafür wird die mitgelieferte ffmpeg-Komponente benötigt. AirDeck bereitet AirDeckCast-HLS für den ersten Sender vor; der Stream ist erst bei laufender Automation hörbar. Ein eigener Icecast-Dienst oder Port 8000 ist dafür nicht nötig.
4. Optional einen Admin-Benutzer anlegen. Das Kennwort wird während der Installation in den AirDeck-Benutzerspeicher übernommen und gehasht. Ohne diese Auswahl kann der Admin im Studio-Setup angelegt werden.
5. Einstellungen prüfen und installieren. Beim ersten Öffnen zeigt das Studio eine einmalige Einrichtungsübersicht.

Der Installer prüft, ob der gewählte Port frei ist. Eine bestehende Datenbank oder Konfiguration erkennt er als Update/Reparatur: Sender, Benutzer und Streamziele werden dabei nicht neu eingerichtet. Vor Updates trotzdem ein Backup erstellen.

Der Windows-Autostart beginnt erst nach der Benutzeranmeldung. Der Installer richtet keinen Windows-Dienst für Betrieb ohne Anmeldung ein. Dafür die dokumentierte Linux-/Docker-Serverinstallation nutzen.

## Portable-Version

`AirDeck-Windows-Portable.zip` vollständig entpacken und `AirDeck.exe` aus dem entpackten Ordner starten. Auch hier führt das Studio bei Bedarf durch die Ersteinrichtung.

## Bei Problemen

- „Port belegt“: Einen anderen freien Port wählen oder die Anwendung beenden, die ihn verwendet.
- Kein Ton beim Monitoring: Prüfen, ob ffmpeg installiert, die Automation gestartet und ein abspielbarer Titel vorhanden ist.
- Zugriff vom Handy fehlt: LAN-Bindung, privaten Netzwerktyp und Firewallregel für den gewählten AirDeck-Port prüfen.

Weitere technische Details: [Installationsdokumentation im Repository](https://github.com/ricorewioriginal-collab/airdeck/blob/AirDeck-Radio-Automation-%26-Broadcast/docs/architecture/INSTALLATION.md).
