# Volumio installieren

Benötigt:
* Volumio aktuelle Version: [Volumio Download von der Homepage](https://volumio.org/get-started/)
* aktuell verwendete Version: [Volumio Version 2.699](http://updates.volumio.org/pi/volumio/2.699/volumio-2.699-2020-01-20-pi.img.zip)
* letze bekannte stabil funktionierende Version: [Volumio Version 2.657](http://updates.volumio.org/pi/volumio/2.657/volumio-2.657-2019-10-18-pi.img.zip)
* **SD Card Formatter**
* SD Flash Tool wie **BalenaEtcher** oder **Win32DiskImager**
* Micro SD Karte mit mindestens 8GB
* SD Kartenleser 

Vorgehensweise:
1. Die Image Datei von Volumio auf die Micro SD Karte mithilfe von BalenaEtcher oder Win32DiskIMager flashen (ggf. zuvor mit SD Card formatter formatieren)
2. SD Karte in RPi stecken und den Pi an den Strom anschließen
3. Volumio erstellt selbstständig einen Hotspot. In den Hotspot (SSID: 'Volumio', PW: 'volumio2') einwählen und die Weboberfläche öffnen (geht entweder von selbst auf oder durch Eingabe von 'msftconnecttest.com' unter Windows)
4. Der Einrichtungsassistent von Volumio startet automatisch. Im Assistenten sollte für jeden RPi ein eindeutiger Namen verwendet und das geeignete Shield auswählt werden sofern vorhanden (für den AMP2 wird der "Hifiberry DAC Plus" und für DAC+ Zero "Hifiberry DAC" gewählt. Treten Problemen mit dem DAC+ Zero auf, kann Adafruit MAX98357A laut einem [Forum](https://support.hifiberry.com/hc/en-us/community/posts/360006276898-What-DAC-setting-is-correct-for-RPi-zero-W-Berri-DAC-zero-and-Volumio-2-580-), dies wurde auch getestet)
5. Wird dies für mehrere Geräte durchgeführt und befinden sich diese im selben Netzwerk, erscheinen alle Teilnemer in der Startoberfläche von Volumio