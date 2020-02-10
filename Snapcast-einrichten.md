# Snapcast einrichten

***
Nach der Installation soll das SnapCast Plugin eingerichtet werden, um Musik synchron auf mehreren Geräten abzuspielen.

## Voraussetzungen:
* Mehrere Pis mit Volumio und dem Snapcast Plugin installiert, dabei soll auf allen das Gleiche synchron abgespielt werden.
* Ein Pi mit Volumio zur Verwendung als Snapcast-Server 
* Ein oder mehrere zusätzliche Pis mit Volumio zur Verwendung als Snapclient(s)
* Zugriff auf die Weboberfläche aller verwendeten Volumios

## Vorgehensweise:
1. Auf der Volumio Weboberfläche muss auf den Reiter "Plugins" gewechselt werden
2. Hier sollte das eben installierte Plugin "Snapcast" zu sehen sein, welches über den Schiebeschalter aktiviert wird
3. Die Einstellungsübersicht des Plugins kann über den erschienenen Button erreicht werden
4. Die Anleitung auf der [Github Seite von dem Snapcast Plugin](https://github.com/Saiyato/volumio-snapcast-plugin) sollte zur feinen Einstellung des Plugins befolgt werden, zum Schnellstart können jedoch die folgenden Schritte befolgt werden.
5. Beim Snapserver: Enable-Snapserver auf an, der Rest sollte so gelassen werden, wie er voreingestellt ist (außer der Name des Streams, welcher beliebig gewählt werden kann). Wenn der Snapserver auch gleichzeitig das Audiosignal ausgeben soll, muss folgendes folgendes noch gemacht werden: Enable Snapclient sollte auf an sein, bei Volumio-Host sollte localhost ausgewählt werden. Define a Custom Host sollte auf aus stehen. Unter Soundcard for Playback das Gerät wählen, von dem der Snapclient die Audioausgabe stattfinden soll. Schlussendlich auf save drücken.
5. Beim Snapclient: Enable-Snapserver sollte bei den Volumios, die nur Snapclient sind, aus sein und gespeichert werden. Enable Snapclient sollte auf an sein, bei Volumio-Host sollte der gewünschte Snapserver-Volumio ausgewählt werden. Define a Custom Host sollte auf aus stehen. Unter Soundcard for Playback das Gerät wählen, von dem der Snapclient die Audioausgabe stattfinden soll. Schlussendlich auf save drücken.

Nun kann auf der Volumio Weboberfläche des Snapservers etwas abgespielt werden. Es sollte auf allen Snapclients ebenfalls zu hören sein!