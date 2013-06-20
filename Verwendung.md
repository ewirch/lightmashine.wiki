## Einleitung 
Ich gehe hier davon aus, dass die Arduino Software auf deinem Rechner schon läuft und du Programme auf den Arduino laden kannst. Falls nicht, hier: [Arduino Getting Started](http://arduino.cc/en/Guide/HomePage)

## Hardware
Einen Empfänger-Kanal auswählen und die Leitungen folgend verbinden:

<table>
<tr><td><b>Empfänger-Ausgang</b></td><td><b>Arduino</b></td></tr>
<tr><td>Plus</td><td>Vin</td></tr>
<tr><td>Minus</td><td>GND</td></tr>
<tr><td>Signal</td><td>A0</td></tr>
</table>

Falls kein Empfänger-Kanal mehr frei ist, kann man auch ausschließlich die Plus und Minus Leitungen von einem belegten Kanal abgreifen. Ohne die Signal-Leitung geht es auch. Dann kann aber das Licht nicht über die Funke gesteuert werden.

## Software
Lightmashine herunter laden: [lightmashine-1.5](https://github.com/ewirch/lightmashine/archive/lightmashine-v1.5.zip), entpacken und lightmashine.ino mit der Arduino Software öffnen.