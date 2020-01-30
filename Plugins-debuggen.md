Hier stehen einige Zusatzinfos, die beim Debuggen von Plugins helfen können:

* **Log Datei** von Volumio unter /var/log/volumio.log zu finden, kann wichtige Informationen zu Fehlern enthalten!!
Weiterer Log mit noch mehr Fehlermeldungen: sudo journalctl (und dann ganz nach unten mit Bild runter)

* **Dokumentation zu den NPM Packages** zu finden auf https://docs.npmjs.com/ 
Bsp: npm package onoff (zur Verwendung derGPIO Pins) unter https://www.npmjs.com/package/onoff

* **Vor der Installation des eigenen (inoffiziellen) Plugins** immer empfehlenswert:  
`sudo apt-get update`  
`sudo apt-get install build-essential`

* **Volumio Websocket-API DOkumentation**:  
https://volumio.github.io/docs/API/WebSocket_APIs.html

* **Inhalt der bei getMultiroomDevices zurückgegeben wird**
![Inhalte der Multiroom Data](https://github.com/ElAsturiano/MultiroomSpeaker/blob/master/Software/Volumio%20Plugins/Andres/MISC/multiroom_data.png)