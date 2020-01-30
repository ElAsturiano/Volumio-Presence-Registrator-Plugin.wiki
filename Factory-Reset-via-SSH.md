Um den Raspberry zurück auf die Werkseinstellung von Volumio zu bringen, gibt es eine Möglichkeit die nicht das entfernen und formatieren der SD Karte benötigt.

Vorraussetzung: SSH ist aktivert (siehe Wiki Eintrag SSH aktivieren).

In Putty eingeben:   
`touch /boot/factory_reset`    
`sync`   
`reboot`

Der Raspberry führt nun den Reboot von Volumio durch.
Die Ersteinrichtung muss erneut vorgenommen werden -> der Raspberry erstellt wieder seinen eigenen Hotspot.