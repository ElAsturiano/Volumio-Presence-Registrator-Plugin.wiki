Die wichtigsten Volumio Plugin Dateien:

* **i18n** (Ordner): enthält alle Übersetzungen, damit die Platzhalter in die entsprechende Sprache des Volumio Systems übersetzt werden
  * **strings_en.json**: enthält die Korrespondenzen Platzhalter - Englisch. Wie diese hier müsste eine strings_de.json aufgebaut sein, nur mit deutschen Wörtern
* **config.json**: enthält alle verwendeten Variablen mit Typ und Standardwert
* **index.js**: Hauptdatei. Enthält alle Funktionen etc., bspw. die Funktionen die bei Aktivierung und Deaktivierung des Systems ausgeführt werden oder bei VOlumio-Start. Hier kommen auch eigene Funktionen rein.
* **package.json**: Hier stehen alle verwendeten npm-Packages drin, die somit bei Installation des Plugins mitinstalliert werden.
* **UIConfig.json**: Hiermit wird die Übersichtsseite der Konfiguration des Plugins aufgebaut.
