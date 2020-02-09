1. brutefir installieren.
nicht originales Plugin für volumio installieren:
https://volumio.github.io/docs/Plugin_System/Plugin_System_Overview.html <br/>
zip-Link für brutefir3 (wget):
https://github.com/balbuze/volumio-plugins/raw/master/plugins/audio_interface/brutefir3/brutefir.zip
2. Plugin aktivieren. Das Plugin nimmt dabei Veränderungen an dem Wiedergabegerät vor. Hier ist die Änderung für die Nutzung eines Hifiberry AMP2 Shields zu sehen:
</br>
![Änderung durch Brutefir](https://github.com/ElAsturiano/MultiroomSpeaker/blob/master/Software/Volumio%20Plugins/Julian/Anderungbrutefir.PNG)
</br>
</br>
3. Erstellen eines Filters: siehe ([hier](https://volumio.github.io/docs/Plugins_User_Manuals/brutefir/Preparing_your_system.html)) und folge den Angaben. <br>

Durch die Aktivierung von DRC for Volumio (das brutefir Plugin) und der Aktivierung eines Equalizers, stellt volumio automatisch die Output-Datei um. Das ist auch gut so. Eine händische Veränderung sollte nicht vorgenommen werden.

Anmerkung: Zur Equalisererstellung besitzt man drei Möglichkeiten. <br/>
a. Die automatische Erstellung durch das brutefir Plugn für volumio. <br/>
b. Die automatische Generierung eines Equalisers durch REW. ([Funktionsweise Equaliser-/ Filtererstellung mit REW](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Funktionsweise-Equaliser--Filtererstellung-mit-REW)) <br/>
c. Die eigene Erstellung eines Filters via rePhase. <br/><br/>
Möglichkeit a halte ich für am wenigsten sinnvoll. Das Ergebnis ist schlecht und ändert sich auch nicht, sollte ein besseres Mikrofon verwendet werden. <br/>
Möglichkeit b wurde in 4. umgesetzt. Man erkennt, dass das gewünschte Ziel gut umgesetzt wurde. Somit ist Möglichkeit b, der Möglichkeit a klar vorzuziehen. <br/>
Möglichkeit c sollte man verwenden, wenn man mit der durch REW kalkulierten Equalisererstellung nicht zufrieden ist. Bei der selbstständigen Filteranpassung verlässt man aber wieder die Raumkorrektur, da man dort nur nach seinem persönlichen Empfinden die Filter anpasst und räumliche Messungen außer acht lässt. Hier wäre es sinnvoller, wenn man die Target-Curve, also das Zielspektrum, nach eigenem Interesse in REW anpasst und dann durch REW einen Equaliser erstellt, der diese Target-Curve versucht zu erreichen. Dadurch werden die räumlichen Begebenheiten wieder berücksichtigt.
<br> 
<br> 
4. Evaluierung der Raumkorrektur: Zur Beurteilung der Raumkorrektur durch REW kann man die Eingangsmessung mit der man die Raumkorrektur usprünglich erstellt hat, mit einer Messung der gleichen Tonsequenz auf die der Filter angewandt wird, vergleichen. Dies könnte zum Beispiel folgendermaßen aussehen: ![Vergleich Frequenzgänge](https://github.com/ElAsturiano/MultiroomSpeaker/blob/master/Software/Volumio%20Plugins/Julian/Messungen.png). Hierbei ist auf der x-Achse die Frequenz in Hz abgetragen und auf der y-Achse die Verstärkung in dB. <br/>
Hier kann auch noch erwähnt werden, dass eine stärkere Glättung des Signals dazu führt, dass sowohl das gemessene Signal mit als auch das ohne Filter einen "schöneren" (glatteren) Verlauf hat. Allerdings liegt das dann nur daran, dass einige Charakterisitka der Signale weggeglättet wurden.
<br> 
<br> 
Man sieht, dass das orangene Spektrum (mit Filter) im Vergleich zu dem blauen Spektrum (ohne Filter) eher auf einer Linie verläuft. Der ungefähre Zielspektrumsverlauf, nach dem das orangene Spektrum angepasst werden sollte, wurde hier in grau dargestellt (der exakte Sollverlauf ist minimal anders). Das Ziel, jede Frequenz mit einer ähnlich hohen Frequenz abzuspielen, wurde bei dem orangenen Spektrum definitv besser erfüllt, was ein Indiz für eine sinnvoll gelungene Raumkorrektur ist. Um das Ergebnis in Zahlen zu betrachten, habe ich die Standardabweichung der beiden Spektren von ihren Mittelwerten berechnet. Diese liegt bei dem orangenen Spektrum bei 5,59 und bei dem blauen Spektrum bei 8,17. Somit ist die Abweichung vom jeweiligen Mittelwert bei dem blauen Spektrum höher. 
<br>
<br> 
