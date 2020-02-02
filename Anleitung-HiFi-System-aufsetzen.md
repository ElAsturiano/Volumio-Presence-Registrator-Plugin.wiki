Durch das befolgen dieser Anleitung soll am Ende ein funktionsfähiges Multiroom System in Deiner Wohnung installiert sein.

### 1. Hardware  
Für jeden Raum in dem das Multiroom System nutzbar sein soll, wird ein Raspberry mit gewünschtem Audio Ausgang benötigt.
Folgende Kombinationen wurden in unserem Prototyp Multiroom System für 3 Räume verwendet:  
* Raspberry 3, Audio über HifiBerry Amp2 Shield (für das betreiben von Passivboxen)   
* Raspberry 3, Audio über Klinken Anschluss  
* Raspberry Zero Wh, Audio über USB Soundkarte   

Es sind prinzipiell beliebige Kombinationen an Pi's und Shields möglich, je nach gewünschter Audioqualität und Budget. 
Eine zusammenstellung der gesamten benötigten Hardware findest du [hier](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Hardware-&-Preisliste).  

### 2. Vorbereiten der Raspberries
Da unser HiFi System auf Volumio basiert, muss jeder Raspberry im System mit dem Open Source Betriebssystem ausgestattet sein. Aktuell (14.01.2020) läuft das System mit der Volumio [Version 2.657](https://www.dropbox.com/sh/taj49goum4pkukg/AAC3TTTpBEXREGs1MJZ8E4ata?dl=0)
Wie Volumio installiert wird steht [hier](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Volumio-installieren). Um im folgenden Plugins über Kommandozeile installieren zu können muss zunächst [SSH aktiviert](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/wie-aktiviert-man-SSH-auf-dem-Raspberry) werden und die Verbindung mit [Putty eingerichtet](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Verbindung-mit-Putty-einrichten) werden (Programm um dem Raspberry Befehle per Kommandozeile geben zu können). Zugriff auf die einzelnen Raspberrys erhält man über die IP Adresse. Diese kann man sich durch diverse [Wireless Network Watcher](https://downloads.zdnet.de/3574/wireless-network-watcher/) ausgeben lassen. 

### 3. Snapcast und Presence registrator Plugins installieren  
[Snapcast](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Snapcast-installieren) kann entweder über die Volumio Oberfläche direkt, oder über die Kommandozeile installiert werden. Nachdem Snapcast auf allen Pi's [installiert und eingerichtet](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Snapcast-installieren) ist, ist nun die Installation von unserem [Presence Registrator Plugin](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/tree/master/Software/Volumio%20Plugins/release/presence_registrator) nötig. Lade die .zip Datei runter oder clone das git Repository auf alle Raspberry Pi's und folge den Schritten zur [Installation eines Plugins via Command Line](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Plugin-via-Command-Line-installieren).

### 4. Einrichten des Presence Registrator Plugins
In der Volumio Übersicht (im Browser die IP des Raspberry eingeben), in den Reiter installierte Plugins navigieren. Presence Registrator aktivieren, und in den Einstellungen nach den persönlichen Vorlieben konfigurieren:  
<a href="https://ibb.co/BfDdMKg"><img src="https://i.ibb.co/YN9YsTt/Settings-Presence-Registrator.jpg" alt="Settings-Presence-Registrator" border="0"></a>  
Durch den anschließenden Klick auf "Save" werden die Einstellungen gespeichert.   

### 5. Zusammenbau Tür und Raum Bewegungssensoren & Pins 
Die Sensoren müssen nun mit den Pins den Einstellungen des Presence Registrator Plugins entsprechend verbunden werden. Dafür können zum Beispiel [Jumper Kabel](https://www.amazon.de/Female-Female-Male-Female-Male-Male-Steckbr%C3%BCcken-Drahtbr%C3%BCcken-bunt/dp/B01EV70C78/ref=asc_df_B01EV70C78/?tag=googshopde-21&linkCode=df0&hvadid=310491639325&hvpos=1o1&hvnetw=g&hvrand=10044612848852186026&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9044483&hvtargid=pla-362913641420&psc=1&th=1&psc=1&tag=&ref=&adgrpid=59900935617&hvpone=&hvptwo=&hvadid=310491639325&hvpos=1o1&hvnetw=g&hvrand=10044612848852186026&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9044483&hvtargid=pla-362913641420) verwendet werden. Die [Sensoren](http://www.linkerkit.de/index.php?title=LK-PIR) sind folgendermaßen zu verbinden:
* VCC mit GPIO Pin für 3,3V oder 5V Spannung (z.B. Pin Nr 1) 
* GND mit GPIO Pin für GND (z.B. Pin Nr 6)
* SIG mit GPIO Pin der auf Signal hört, vorgegeben in den Plugin Einstellungen (im Beispiel GPIO Pin Nr 17 für Door Sensor, Pin Nr. 27 für Room Sensor)   

Die [Belegung der GPIO Pins](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/GPIO-Pin-Belegung-Raspberry-Hifiberry) eines Raspberry Pi 3b kann [hier](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/GPIO-Pin-Belegung-Raspberry-Hifiberry) eingesehen werden.   

### 6. 3D Case drucken dass über der Tür angebracht werden kann

Für die Türsensoren wurden [3D Drucker Vorlagen](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/tree/master/3D%20Modelle) erstellt, mit der die Pi's und die jeweils 2 Sensoren an den Eingangstüren jedes Multi Room Raumes angebracht werden können. Die Cases werden mit Doppelseitigem Klebeband oder Schrauben über den Türen befestigen und die Sensoren eingesetzt. 