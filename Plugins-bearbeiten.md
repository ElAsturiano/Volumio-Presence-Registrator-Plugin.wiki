Wenn ein eigenes Plugin erstellt wurde oder ein bestehendes Plugin bearbeitet werden soll, beispielsweise um Funktionalitäten hinzuzufügen oder Probleme zu beheben, gibt es hier einige Hinweise und Tipps zur Vorgehensweise.

Zu Beginn sollte ein Plugin mit der korrekten Ordnerstruktur bestehen. Diese Struktur wird in Tiefe auf der Volumio Docs Seite [Writing A Plugin](https://volumio.github.io/docs/Plugin_System/Writing_A_Plugin.html) unter dem Titel **Volumio plugin files description** erklärt. Eine kurze Auflistung der wichtigsten Dateien ist [hier](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Wichtige-Volumio-Plugin-Dateien) zu finden.
 
Voraussetzungen:
1. Eine SFTP Verbindung zum Pi, beispielsweise über Swish (Erweiterung für den Windows-Explorer) oder über Filezilla.
2. Eine SSH Verbindung zum Pi, beispielsweise über Putty.
3. Das zu bearbeitende Plugin, entpackt als Ordner auf dem PC.
4. Ein Code-Editor, beispielsweise Notepad++.
5. Den Pi mit Volumio und den PC, beide im gleichen Netzwerk.

Vorgehensweise:
1. Dateien auf dem PC bearbeiten (bspw. mit Notepad++) und speichern.
2. Über Swish die Dateien auf den Pi ziehen.
3. Über Putty mit `cd` in das Verzeichnis des kopierten Plugins wechseln.
4. Falls noch nicht installiert, sollte das Plugin installiert werden. Dies wird mit `volumio plugin install` getan.
5. Wenn Änderungen an einem bereits installierten Plugin vorgenommen wurden, dann über Putty `volumio plugin refresh` eingeben.
6. Nun das Volumio System mit `volumio vrestart` neustarten (wesentlich schneller als das komplette System neu zu booten, erhält den Workflow aufrecht).
7. Auf der Weboberfläche die neuen Funktionen testen.
8. Auf Fehler und andere Log-Ausgaben überprüfen (siehe [Plugins debuggen](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Plugins-debuggen)).
9. Bei Punkt 1 weitermachen bis das Ergebnis zufriedenstellend ist.