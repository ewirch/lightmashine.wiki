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

Der Signal-Pin und GND sollte mit einem 150kOhm Widerstand verbunden werden, um die Signalqualität zu erhöhen. Sonst können Störungen auftreten, und Lightmashine diese als Befehl misinterpretieren.

## Software
Lightmashine herunter laden: [lightmashine-1.5](https://github.com/ewirch/lightmashine/archive/lightmashine-v1.5.zip), entpacken und `lightmashine.ino` (im Ordner lightmashine) mit der Arduino Software öffnen.

## Schnellstart
Versuche gleich lightmashine auf deinen Arduino zu laden. Wenn er an Strom und LEDs angeschlossen ist, sollte gleich schon was blinken. 

## Konfiguration 
Lightmashine muss man mindestens vier Dinge mitteilen: 
* wie viele Pins sollen benutzt werden
* Geschwindigkeit mit der die LEDs blinken sollen
* an welchen Pins sind LEDs angeschlossen
* die Lichtprogramme

**Bevor** Du in den Inhalt der Dateien abtauchst, eine ganz kurze Einführung zur Syntax, die in den Arduino-Dateien verwendet wird. In den Dateien werden an etlichen Stellen Kommentare verwendet. Kommentare sind nur für den Betrachter. Arduino ignoriert sie komplett. Einzeilige Kommentare werden mit zwei Slashes eingeleitet: `//`. Alles was dahinter kommt, bis Ende der Zeile ist ein Kommentar und wird ignoriert. Beispiel:
```
#define EINE_EINSTELLUNG 7 // dies ist ein Kommentar zur Verdeutlichung
// ich bin auch ein Kommentar
```
Mehrzeilige Kommentare beginnen mit `/*` und erstrecken sich bis zum nächsten `*/`. Beispiel:
```
#define EINE_EINSTELLUNG 7 /* dies ist ein Kommentar zur Verdeutlichung
ich bin auch ein Kommentar */
```
Häufig werden Mehrzeilige Kommentare verwendet um einen Textblock zu schreiben. Etwa so:
```
/*
** Hier kommt ein erklärender Text,
** der genau beschreibt, wie das
** Nachfolgende verwendet werden soll.
*/
#define NACHFOLGENDE 3
```
So, nun ab zum Code:

Alle drei Einstellungen finden sich in `Lichtprogramme.h` im Oberen Bereich “Grundeinstellungen”. Die Anzahl der Pins stellst Du über diese Zeile ein:

<pre>#define PIN_ANZAHL 14</pre>

Wenn man alle Ausgänge des UNO verwendet, dann sind es 12 Pins. 
Die Geschwindigkeit wird darüber gesteuert:

<pre>#define FRAME_PAUSE 100</pre>

Einheit ist Millisekunden. Somit: je kleiner, desto schneller. Erstmal kannst Du den Wert so lassen. Du kannst ihn später anpassen.
Nun die Pin-Zuordnung:

<pre>
byte led_pin_mapping[PIN_ANZAHL] =
 { 0, 1, 2, 3,      4, 5, 6, 7,    8, 9,10,         11,12,13,};
</pre>

Die Idee ist, dass man sich eine Reihenfolge überlegt in der man die LEDs programmieren will. Z.b.: Vorne links: blinker, weiss,  weiss,  Vorne rechts: weiss, weiss, Blinker. 
Und dann angibt an welchen Pins diese LEDs angeschlossen sind. Eine sinnvolle Reihenfolge macht es einem später einfacher. Ich habe in `Lichtprogramme.h` das Mapping mit einem Kommentar ausgestattet, der es verständlicher machen soll:

<pre>
byte led_pin_mapping[PIN_ANZAHL] =
// Vorne links      Vorne rechts   Hinten Links    Hinten Rechts
// 
// B  B  w  w       w  w  B  B     A  B  I           I  B  A
// l  l  e  e       e  e  l  l     u  l  n           n  l  u
// i  a  i  i       i  i  a  i     s  i  n           n  i  s
// n  u  s  s       s  s  u  n     s  n  e           e  n  s
// k     s  s       s  s     k     e  k  n           n  k  e
// e                         e     n  e                 e  n
// r                         r        r                 r
 { 0, 1, 2, 3,      4, 5, 6, 7,    8, 9,10,         11,12,13,};
</pre>

Und noch mal in einer nicht technischen Ansicht:
<table>
 <tr>
  <td colSpan="4">Vorne links</td>
  <td colSpan="4">Vorne rechs</td>
  <td colSpan="3">Hinten links</td>
  <td colSpan="3">Hinten rechts</td>
 </tr>
 <tr>
   <td>Blinker</td> <td>Blau</td> <td>Weiss</td> <td>Weiss</td>
   <td>Weiss</td> <td>Weiss</td> <td>Blau</td> <td>Blinker</td>
   <td>Aussen</td> <td>Blinker</td> <td>Innen</td>
   <td>Innen</td> <td>Blinker</td> <td>Aussen</td>
 </tr>
 <tr>
   <td>0</td> <td>1</td> <td>2</td> <td>3</td> 
   <td>4</td> <td>5</td> <td>6</td> <td>7</td> 
   <td>8</td> <td>9</td> <td>10</td> 
   <td>11</td> <td>12</td> <td>13</td> 
 </tr>
</table>

Hier haben wir die vorderen LEDs (4 links, 4 rechts) von links nach rechts und die hinteren LEDs (3 links, 3 rechts). An der selben Position werden später die Anweisungen für die LEDs in den Licht-Programmen stehen. Der Arduino "weiss" nicht welche LED vorne welche LED hinten ist. Ihm ist es auch egal. Er muss nur wissen welchen PIN er jetzt einschalten soll. D.h. die ganze Festlegung der Reihenfolge ist nur für Dich, damit es Dir leichter fällt die Lichtprogramme zu schreiben.
Dass die Pin-Nummern hier aufsteigend sind, ist rein zufällig. Du trägst die Pin-Nummern ein, an denen die gewünschten LEDs angeschlossen sind. Soll Blinker-Links-Vorne in der ersten Spalte stehen, und ist Blinker-Links-Vorne an Pin 7 angeschlossen, dann trägst Du da 7 ein.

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
 { _, _, _, _,     _, _, _, _,    _, _, _,    _, _, _,},
 { _, _, X, X,     X, X, _, _,    _, _, _,    _, _, _,},
 { _, _, _, _,     _, _, _, _,    _, _, _,    _, _, _,},
 { _, _, X, X,     X, X, _, _,    _, _, _,    _, _, _,},
 { _, _, _, _,     _, _, _, _,    _, _, _,    _, _, _,},
 { _, _, _, _,     _, _, _, _,    _, _, _,    _, _, _,},
 { X, _, _, _,     _, _, _, X,    _, _, _,    _, _, _,},
 { _, _, _, _,     _, _, _, _,    _, _, _,    _, _, _,},
 { X, _, _, _,     _, _, _, X,    _, _, _,    _, _, _,},
 { _, _, _, _,     _, _, _, _,    _, _, _,    _, _, _,},
 { _, _, _, _,     _, _, _, _,    _, _, _,    _, _, _,},
 { _, _, _, _,     _, _, _, _,    _, _, _,    _, _, _,},
 {PROGRAM_ENDE}, 
</pre>

Erinnere Dich an das LED-Mapping von oben. Ganz links Blinker, dann Weiss, Weiss, rechte seite Weiss, Weiss, und der rechte Blinker. Der Arduino arbeitet diesen Block von oben nach unten ab. Kommt er unten an, fängt er wieder oben an. Zwischen jeder Zeile wartet er die `FRAME_PAUSE` Millisekunden ab, die Du vorher eingestellt hast. Den Block für das Lichtprogramm findest Du in `Lichtprogramme.h` ab der Zeile `prog_uchar leds[][PIN_ANZAHL] PROGMEM = {`.

Nun zur Syntax. Die geschweiften Klammern und die Kommas müssen Dich nicht kümmern. Kopiere einfach eine Zeile und verändert sie. Den Unterstrich verwendet man um ein leicht zu erkennendes “LED aus” anzugeben. Das X verwendet man, leicht zu erraten, “LED an”. Die letzte Zeile mit `{PROGRAM_ENDE},` ist extrem wichtig um das Programmende zu markieren.

### Mehrere Lichtprogramme
Mehrere Programme werden einfach hintereinander angegeben. Daher ist die `PROGRAM_ENDE`-Zeile wichtig. Durch sie weiss lightmashine wann das nächste Programm beginnt. Hier zwei Programme:

<pre>
prog_uchar leds[][PIN_ANZAHL] PROGMEM = {
/* party */
 {  X,  _,  _,  _,      _,  X,  _,  _,       _,  _,  _,      X,  _,  _,},
 {  X,  _,  X,  _,      _,  _,  X,  _,       X,  _,  _,      _,  _,  X,},
 {  _,  X,  _,  _,      _,  X,  X,  _,       _,  X,  _,      X,  _,  _,},
 {  _,  _,  _,  X,      _,  _,  X,  _,       X,  _,  X,      _,  X,  _,},
 {  X,  X,  _,  X,      X,  X,  _,  _,       X,  _,  _,      X,  _,  _,},
 {  X,  _,  _,  _,      X,  _,  _,  _,       _,  _,  X,      _,  X,  X,},
 {  _,  _,  X,  _,      _,  X,  _,  X,       X,  _,  _,      X,  X,  X,},
 {  X,  X,  _,  X,      X,  _,  _,  _,       _,  _,  X,      _,  _,  _,},
 {  _,  X,  X,  X,      _,  X,  _,  X,       _,  X,  X,      X,  _,  _,},
 {  PROGRAM_ENDE},
 
/* flash */
 {  X,  _,  X,  X,      X,  X,  _,  X,       X,  X,  X,      X,  X,  X,},
 {  X,  _, 50, 50,     50, 50,  _,  X,       X,  X,  X,      X,  X,  X,},
 {  _,  _,  X,  X,      X,  X,  _,  _,       X,  _,  X,      X,  _,  X,},
 {  _,  _, 50, 50,     50, 50,  _,  _,       X,  _,  X,      X,  _,  X,},
 {  _,  _, 30, 30,     30, 30,  _,  _,       X,  _,  X,      X,  _,  X,},
 {  X,  _, 10, 10,     10, 10,  _,  X,       X,  X,  X,      X,  X,  X,},
 {  X,  _,  _,  _,      _,  _,  _,  X,       X,  X,  X,      X,  X,  X,},
 {  _,  _,  _,  _,      _,  _,  _,  _,       X,  _,  X,      X,  _,  X,},
 {  _,  _,  _,  _,      _,  _,  _,  _,       X,  _,  X,      X,  _,  X,},
 {  _,  _,  _,  _,      _,  _,  _,  _,       X,  _,  X,      X,  _,  X,}, 
 {  PROGRAM_ENDE},

 {FIN}
};
</pre>

Die FIN-Zeile markiert das endgültige Ende der Program-Liste. Die Zeile darf nicht fehlen, sonst läuft gar nichts.

Hier könntest Du zum Kapitel "Einstellung der Funke" springen, wenn Du jetzt gleich etwas experementieren möchtest. Oder Du liest das nächste Kapitel, wenn Dich die Zahlen im obigen Programm gewundert haben.

### LEDs dimmen
Lightmashine unterstützt nicht nur LED an/aus. Die Helligkeit aller LEDs kann in Prozent angegeben werden. Die Syntax mit dem Unterstrich `_` und dem `X` entsprechen dabei 0% und 100% Helligkeit. Genau so könntest Du 0 und 100 angeben. Unterstrich und `X` sind einfach lesbarer.

### Weicher Dimm-Verlauf
Lightmashine optimiert den Helligkeitsverlauf zwischen zwei Frames. Soll eine LED von 20% Helligkeit auf 80% Helligkeit umgeschaltet werden, dann wird sie nicht einfach hart auf 80% gestellt, sondern lightmashine blendet die LED sanft von 20% auf 80% hoch. Dieses einfache Licht-Programm steuert eine LED, die langsam hell und dunkel wird:
<pre>
#define PIN_ANZAHL 1

#define FRAME_PAUSE 1000 // 1 Sekunde

byte led_pin_mapping[PIN_ANZAHL] =
  { 3, };

prog_uchar leds[][PIN_ANZAHL] PROGMEM = {
 {   0,}
 { 100,}
 { PROGRAM_ENDE},

 { FIN},
};
</pre>

In dem Programm sind mit Absicht nicht der Unterstrich und das X verwendet worden. Manchmal möchte man doch nicht einen weichen Verlauf haben. Manchmal möchte man harte Schaltvorgänge. Hier macht lightmashine enie Unterscheidung zwischen `_` / `0` und `X` / `100`. Ist der nächste Wert in einem Frame eine Prozentangabe (Zahl) wird die LED sanft überblendet. Ist der nächste Wert ein Unterstrich oder eine X wird die LED sofort aus bzw. an gemacht. Hier, z.B. wird eine LED sanft heller und geht abrupt aus:

```
 {   0,}
 {  50,}  // <-- von 0 auf 50 überblenden
 { 100,}  // <-- von 50 auf 100 überblenden
 {   _,}  // <-- abrupt aus
 { PROGRAM_ENDE},
```

Hier das selbe nochmal, nur dass die LED zum Schluss ausgeblendet wird:
```
 {   0,}
 {  50,}
 { 100,}
 {   0,}
 { PROGRAM_ENDE},
```

Das selbe mit dem X. Sofort an, weich ausblenden:
<pre>
 {  0,}
 {  X,}
 { PROGRAM_ENDE},
</pre>

Weich einblenden, weich ausblenden:
<pre>
 {  0,}
 {  X,}
 { PROGRAM_ENDE},
</pre>

Sofort an, sofort aus:
<pre>
 {  _,}
 {  X,}
 { PROGRAM_ENDE},
</pre>


### Beispiel: Lauflicht Vorne/Hinten synchron, 12 LEDs
<pre>
#define PIN_ANZAHL 12

#define FRAME_PAUSE 100

// LEDs sind sind in aufsteigender Reihenfolge an
// die Pins gelötet. Säulen sind: Vorne Links, 
// Vorne Rechts, Hinten Links, Hinten Rechts
int led_pin_mapping[PIN_ANZAHL] =
 { 2, 3, 4,   5, 6, 7,   8, 9, 10,   11, 12, 13};

int leds[][PIN_ANZAHL] = {
/* lauflicht synchron */
 { X, _, _,     _, _, _,   X, _, _,   _, _, _,},
 { _, X, _,     _, _, _,   _, X, _,   _, _, _,},
 { _, _, X,     _, _, _,   _, _, X,   _, _, _,},
 { _, _, _,     X, _, _,   _, _, _,   X, _, _,},
 { _, _, _,     _, X, _,   _, _, _,   _, X, _,},
 { _, _, _,     _, _, X,   _, _, _,   _, _, X,},
 { _, _, _,     _, X, _,   _, _, _,   _, X, _,},
 { _, _, _,     X, _, _,   _, _, _,   X, _, _,},
 { _, _, X,     _, _, _,   _, _, X,   _, _, _,},
 { _, X, _,     _, _, _,   _, X, _,   _, _, _,},
 { PROGRAM_ENDE,},

 {FIN,}
};
</pre>

Das selbe nochmal, nur mit einem leichten Verwisch-Effekt:
<pre>
#define PIN_ANZAHL 12

#define FRAME_PAUSE 100

// LEDs sind sind in aufsteigender Reihenfolge an
// die Pins gelötet. Säulen sind: Vorne Links, 
// Vorne Rechts, Hinten Links, Hinten Rechts
int led_pin_mapping[PIN_ANZAHL] =
 { 2, 3, 4,   5, 6, 7,   8, 9, 10,   11, 12, 13};

int leds[][PIN_ANZAHL] = {
/* lauflicht synchron */
 { 100,   0,   0,       0,   0,   0,     100,   0,   0,       0,   0,   0,},
 {   0, 100,   0,       0,   0,   0,       0, 100,   0,       0,   0,   0,},
 {   0,   0, 100,       0,   0,   0,       0,   0, 100,       0,   0,   0,},
 {   0,   0,   0,     100,   0,   0,       0,   0,   0,     100,   0,   0,},
 {   0,   0,   0,       0, 100,   0,       0,   0,   0,       0, 100,   0,},
 {   0,   0,   0,       0,   0, 100,       0,   0,   0,       0,   0, 100,},
 {   0,   0,   0,       0, 100,   0,       0,   0,   0,       0, 100,   0,},
 {   0,   0,   0,     100,   0,   0,       0,   0,   0,     100,   0,   0,},
 {   0,   0, 100,       0,   0,   0,       0,   0, 100,       0,   0,   0,},
 {   0, 100,   0,       0,   0,   0,       0, 100,   0,       0,   0,   0,},
 { PROGRAM_ENDE,},

 {FIN,}
};
</pre>

### Steuerung von Lightmashine über die Funke
Falls Du das Signal-Kabel an den Arduino angebunden hast, kannst Du Lichtprogramme umschalten und Lightmashine an/aus schalten. Lightmashine unterstützt dabei zwei mögliche Steuerungsmodi:
* Steuerung per Hebel (Funke überträgt je nach Hebelposition -100%-0%-100% an den Empfänger)
* Steuerung per Knopf (Funke überträgt bei Knopf gedrückt 100%, bei Knopf losgelassen 0%)

In beiden Fällen muss man Lightmashine den Pin mitteilen, an dem die Signalleitung des Empfängers angeschlossen ist:
```
// Der Pin, an dem der Empfaenger angeschlossen ist.
#define SIG_PIN A0
```




## Einstellung der Funke
### Sanwa MT-4
Aktuell wird als Schalter nur der kleine Hebel hinten unterstützt. Als nächstes Feature kommt die Knopf-Unterstützung rein.

Im Menü unter AUX1 (vorausgesetzt Du verwendest AUX1), sicherstellen, dass der Wert auf 0 steht. Dann, unter System -> Key Assign -> Lever, den Wert Funtion auf den gewünschten Kanal stellen (AUX1).

Hebel in Mittelposition bringen. Arduino einschalten.
**Licht an/aus**: Hebel runter, kurz warten, Hebel zurück in Mittelposition.
**Nächstes Licht-Programm**: Hebel hoch, kurz warten, zurück in Mittelposition.



##Fehlersuche
### error: too many initializers for 'int [X]'
Die Pin-Anzahl, die bei PIN_ANZAHL angegeben wurde, stimmt nicht mit der Anzahl Spalten von `led_pin_mapping` und `leds` (Licht-Programme) überein.

### error: expected `}' before '{' token
Eine Zeile vorher fehlt ein Komma.

### error: expected `}' before numeric constant
In der Zeile fehlt ein Komma.



## Erweiterte Einstellungen 
Unter dem Kommentar “Erweiterte Einstellungen” findet sich:

Eingang an dem das Empfänger-Signal reinkommt: SIG_PIN




TODO:
* Mehrere Modelle
* Unterschiedliche Schaltmodi: Hebel, Knopf
* RECIEVER_MIN, RECIEVER_MAX
* ACTIVATE_PERIOD
