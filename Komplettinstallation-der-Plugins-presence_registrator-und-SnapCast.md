# Snapcast und presence_registrator installieren
***
## Einleitung
Um das System mit einer Anwesenheitsregistrierung und mit synchronisiertem Multiroom-Audio zu betreiben, müssen die beiden Plugins "SnapCast" und "presence_registrator" installiert werden. Dabei ist in diesem Repository eine Version [dieses Snapcast Plugins für Volumio](https://github.com/Saiyato/volumio-snapcast-plugin) von Saiyato mit modifiziertem Installationsskript vorhanden, in der ein Berechtigungskonflikt gelöst ist. Die folgenden Schritte sollten dazu befolgt werden.

## Updates und Dependencies installieren
Zuallererst sollten Updates und die Abhängigkeiten der Plugins installiert werden:
1. Updates installieren mit `sudo apt-get update`
2. Build-Essentials installieren mit `sudo apt-get install build-essential -y`
3. Subversion installieren, um später die benötigten Teile des Repository herunterladen zu können: `sudo apt-get install subversion -y`

## presence_registrator und SnapCast Plugin herunterladen und installieren
1. Falls noch nicht geschehen, in das Heimverzeichnis wechseln: `cd /home/volumio`
2. Plugin-Dateien aus diesem Repository herunterladen: `svn checkout https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/trunk/plugins`
3. In das Plugin Verzeichnis von presence_registrator wechseln: `cd /home/volumio/plugins/presence_registrator`
4. presence_registrator Plugin installieren: `volumio plugin install` Nach der Installation des Plugins fragt Volumio, ob dieses aktiviert werden soll oder nicht. Diese Funktion ist leider fehlerhaft. In diesem Fall bitte Strg+C drücken.
5. In das Plugin Verzeichnis von SnapCast wechseln: `cd /home/volumio/plugins/volumio-snapcast-plugin-master`
6. SnapCast Plugin installieren: `volumio plugin install`

Nun können die Plugins eingerichtet werden.
