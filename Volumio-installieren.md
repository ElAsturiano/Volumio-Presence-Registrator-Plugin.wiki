# Volumio installieren

Benötigt:
* Volumio aktuelle Version: [Volumio Download von der Homepage](https://volumio.org/get-started/)
* Volumio verwendete Version: [Volumio Version 2.657](https://github.com/ElAsturiano/MultiroomSpeaker/blob/master/GrosseDateien/VolumioOS/volumio-2_657-2019-10-18-pi.rar)
* SD Flash Tool wie BalenaEtcher oder Win32DiskImager
* Micro SD Karte mit mind. 8GB
* SD Kartenleser und Windows Gerät

Vorgehensweise:
1. Komprimierten Ordner entpacken
2. Image Datei von Volumio 2.657 auf Micro SD Karte flashen mithilfe von dem SD Flash Tool
3. SD Karte in RPi stecken und den Pi an den Strom stecken
4. In den Hotspot (SSID: 'Volumio', PW: 'volumio2') einwählen und die Weboberfläche öffnen (geht entweder von selbst auf oder durch Eingabe von 'msftconnecttest.com' unter Windows)
5. Volumio über Weboberfläche einrichten, im Assistenten einen eindeutigen Namen wählen und das geeignete Shield auswählen (für den AMP2 wird der "Hifiberry DAC Plus" und für DAC+ Zero "Hifiberry DAC" gewählt. Treten Problemen mit dem DAC+ Zero auf, kann Adafruit MAX98357A laut einem [Forum](https://support.hifiberry.com/hc/en-us/community/posts/360006276898-What-DAC-setting-is-correct-for-RPi-zero-W-Berri-DAC-zero-and-Volumio-2-580-), dies wurde auch getestet)
6. Alle Volumios müssen im gleichen Netzwerk sein