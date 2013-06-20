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

Die Idee ist, dass man sich eine Reihenfolge überlegt in der man die LEDs programmieren will. Z.b.: Vorne links: blinker, weiss,  weiss,  Vorne rechts: weiss, weiss, Blinker. 
Und dann angibt an welchen Pins diese LEDs angeschlossen sind. Eine sinnvolle Reihenfolge macht es einem später einfacher. Ich habe in `lightmashine.ino` das Mapping mit einem Kommentar ausgestattet, der es verständlicher machen soll:

<pre>
int led_pin_mapping[PIN_ANZAHL] =
// Vorne links   Vorne rechts
//
// B   w   w       w   w   B
// l   e   e       e   e   l
// i   i   i       i   i   i
// n   s   s       s   s   n
// k   s   s       s   s   k
// e                    e
// r                    r
 { 2,  3,  5,      6, 11, 13};
</pre>

Hier haben wir die vorderen LEDs, 3 links, 3 rechts, von links nach rechts. An der selben Position werden später die Anweisungen für die LEDs in den Licht-Programmen stehen.

## LED Programme erstellen 
Die Idee ist folgende man gibt welche LEDs leuchten sollen, lässt etwas Zeit verstreichen und gibt an wie die LEDs jetzt leuchten sollen, lässt wieder Zeit verstreichen, und so weiter. Hier einfach mal ein einfaches Beispiel, mit der LED-Konfiguration von oben. Erst mal in Klartext:
* Alles aus
* die vier weissen LEDs an
* alles aus
* weisse wieder an
* alles aus
* immer noch aus (macht die pause länger)
* blinker an
* alles aus
* blinker an
* alles aus
* immer noch aus
* immer noch aus

Und nun in Programmcode:
<pre>
/* flash */
 { _, _, _,     _, _, _,},
 { _, X, X,     X, X, _,},
 { _, _, _,     _, _, _,},
 { _, X, X,     X, X, _,},
 { _, _, _,     _, _, _,},
 { _, _, _,     _, _, _,},
 { X, _, _,     _, _, X,},
 { _, _, _,     _, _, _,},
 { X, _, _,     _, _, X,},
 { _, _, _,     _, _, _,},
 { _, _, _,     _, _, _,},
 { _, _, _,     _, _, _,},
 { E, E, E,     E, E, E,},
</pre>