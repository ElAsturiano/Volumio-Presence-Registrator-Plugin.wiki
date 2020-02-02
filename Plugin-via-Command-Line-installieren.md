1. [SSH aktivieren](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/wie-aktiviert-man-SSH-auf-dem-Raspberry)
2. Bei eigenen (unoffiziellen) Plugins folgende Befehle eingeben:  
`sudo apt-get update`  
`sudo apt-get install build-essential`
3. Mit [Putty](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Verbindung-mit-Putty-einrichten) zu Raspberry verbinden
4. zu installierendes Plugin downloaden (als .Zip Datei):
`wget https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/tree/master/Software/Volumio%20Plugins/release/presence_registrator` 
5. temporären Ordner erstellen
`mkdir ./presencePlugin`
6. Plugin in den Ordner auspacken mit
`miniunzip presence_registrato.zip -d ./presencePlugin`
7. In den Ornder navigieren:
`cd ./presencePlugin`
8. Plugin installieren und ggf ein paar Minuten warten:
`volumio plugin install`
9. ggf temporäre Dateien entfernen 
`cd .. rm -Rf presencePlugin`
10. Über Browser auf Raspberry zugreifen -> installierte Plugins -> Das installierte Plugin ist nun sichtbar.