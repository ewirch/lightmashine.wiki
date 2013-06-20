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
Lightmashine herunter laden: [lightmashine-1.5](https://github.com/ewirch/lightmashine/archive/lightmashine-v1.5.zip), entpacken und lightmashine.ino (im Ordner lightmashine) mit der Arduino Software öffnen.

## Schnellstart
Versuche gleich lightmashine auf deinen Arduino zu laden. Wenn er an Strom und LEDs angeschlossen ist, sollte gleich schon was blinken. 

## Konfiguration 
Lightmashine muss man mindestens vier Dinge mitteilen: 
* wie viele Pins sollen benutzt werden
* Geschwindigkeit mit der die LEDs blinken sollen
* an welchen Pins sind LEDs angeschlossen
* die Lichtprogramme

Alle drei Einstellungen finden sich in `lightmashine.ino` im Oberen Bereich “Grundeinstellungen”. Die Anzahl der Pins stellst Du über diese Zeile ein:

<pre>#define PIN_ANZAHL 6</pre>

Wenn man alle Ausgänge des UNO verwendet, dann sind es 12 Pins. 
Die Geschwindigkeit wird darüber gesteuert:

<pre>#define FRAME_PAUSE 100</pre>

Einheit ist Millisekunden. Somit: je kleiner, desto schneller. Erstmal kannst Du den Wert so lassen. Du kannst ihn später anpassen.
Nun die Pin-Zuordnung:

<pre>
int led_pin_mapping[PIN_ANZAHL] =
 { 2,  3,  5,      6, 11, 13};
</pre>