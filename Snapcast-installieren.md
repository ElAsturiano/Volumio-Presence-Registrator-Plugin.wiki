# Snapcast installieren und einrichten

***

## Snapcast installieren
Leider funktioniert das offizielle Snapcast Plugin (Stand Ende November 2019) nicht, wenn dieses über die Volumio Weboberfläche installiert wird. Deshalb muss das Plugin über die Kommandozeile des Pis installert werden.
Dazu muss wie im FOlgenden beschrieben vorgegangen werden.

### Voraussetzungen:
* Aktiviertes SSH auf dem Raspberry Pi mit einer Volumio Installation
* Pi und PC müssen im gleichen Netzwerk sein
* IP-Adresse vom Pi im Netzwerk (beispielsweise über ein Netzwerkscanprogramm oder das Routermenü)
* PC Programm Putty

### Vorgehensweise:
1. Putty starten und die IP-Adresse des Pis eingeben (Port 22)
2. SSH Verbindung zum Pi aufbauen und auf der Kommandozeile anmelden (Benutzername: volumio ; PW: volumio)
3. Git repository klonen: `git clone https://github.com/Saiyato/volumio-snapcast-plugin.git`
4. In das gerade geklonte Verzeichnis wechseln: `cd volumio-snapcast-plugin`
5. Die .zip Datei löschen, damit bei der Installation keine Konlikte entstehen: `rm volumio-snapcast-plugin.zip`
6. Snapcast Plugin installieren: `volumio plugin install`

***

## Snapcast einrichten
Nun muss das Plugin noch eingerichtet werden.

### Voraussetzungen:
* Mehrere Pis mit Volumio installiert, dabei soll auf allen das Gleiche synchron abgespielt werden.
* Ein Pi mit Volumio zur Verwednung als Snapcast-Server 
* Ein oder mehrere zusätzliche Pis mit Volumio zur Verwendung als Snapclient(s)
* Zugriff auf die Weboberfläche aller verwendeten Volumios

### Vorgehensweise:
1. Auf der Volumio Weboberfläche muss auf den Reiter "Plugins" gewechselt werden
2. Hier sollte das eben installierte Plugin "Snapcast" zu sehen sein, welches über den Schiebeschalter aktiviert wird
3. Die Einstellungsübersicht des Plugins kann über den erschienenen Button erreicht werden

**WICHTIG:** NUR die im Folgenden aufgelisteten Einstellungen sollen verändert werden, unter KEINEN Umständen darf "mpd.conf" gepatched werden!

4. Beim Snapserver: Enable-Snapserver auf an, der Rest sollte so gelassen werden, wie er voreingestellt ist (außer der Name des Streams, welcher beliebig gewählt werden kann). Wenn der Snapserver auch gleichzeitig das Audiosignal ausgeben soll, muss folgendes folgendes noch gemacht werden: Enable Snapclient sollte auf an sein, bei Volumio-Host sollte localhost ausgewählt werden. Define a Custom Host sollte auf aus stehen. Unter Soundcard for Playback das Gerät wählen, von dem der Snapclient die Audioausgabe stattfinden soll. Schlussendlich auf save drücken.

5. Beim Snapclient: Enable-Snapserver sollte bei den Volumios, die nur Snapclient sind, aus sein und gespeichert werden. Enable Snapclient sollte auf an sein, bei Volumio-Host sollte der gewünschte Snapserver-Volumio ausgewählt werden. Define a Custom Host sollte auf aus stehen. Unter Soundcard for Playback das Gerät wählen, von dem der Snapclient die Audioausgabe stattfinden soll. Schlussendlich auf save drücken.

Nun kann auf der Volumio Weboberfläche des SNapservers etwas abgespielt werden. Es sollte auf allen Snapclients ebenfalls zu hören sein!
