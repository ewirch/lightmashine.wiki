## 1.5

* Unterstützung aller 14 Pins des Arduino UNO
* Alle Pins dimmbar!
* Flackerfreies dimmen
* Unterstützung mehrerer Karosserien durch ein einzigen Arduino
* Viel längere Lichtprogramme möglich (Speicherverwaltung verbessert)
* Lichtprogramme in die Datei `Lichtprogramme.h` verschoben
* Geschmeidiger Übergang zwischen Dimm-Stufen.

Bitte [[Umstellung 1.3 nach 1.5]] beachten.

### Unterstützung aller 14 Pins des Arduino UNO
Die Pins 0 und 1 sind ebenfalls als Ausgänge nutzbar. Ihr könnt sie ganz normal in der Pin-Map verwenden.

### Alle Pins dimmbar!
An nicht PWM Pins wird die Dimmung nun nun softwareseitig so simuliert, wie die PWM Pins das Hardwareseitig machen. Prozentuelle Helligkeitsangaben können nun also bei allen Pins angegeben werden.

### Flackerfreies dimmen
PWM Pins werden mit einer zu geringen Frequenz vom Arduino aktualisiert. Bei geringen Helligkeiten flackert die LED. Lightmashine löst das Problem, indem nun die Helligkeit an allen Pins softwareseitig simuliert wird. Arduino aktualisiert die LED mit 500Hz, Lightmashine macht es mit 10.000Hz. Die PWM-Funktion des Arduino wird gar nicht mehr verwendet.

### Unterstützung mehrerer Karosserien durch ein einzigen Arduino
Lightmashine kann nun die anderen Eingangspins des Arduino nutzen um einen bestimmten Satz Lichtprogramme auszuwählen. So könnt ihr den Arduino schnell zwischen Karosserien wechseln und unterschiedliche LED/Lichtprogrammkombinationen verwenden. Siehe Abschnitt "Mehrere Karosserien" in der Dokumentation.

### Viel längere Lichtprogramme möglich (Speicherverwaltung verbessert)
Bisher traten komische Probleme auf, wenn Lichtprogramme zu lange wurden. Lightmashine verwendet nun den Falsh-Speicher des Arduino um die Lichtprogramme abzulegen. Dadurch sind nun viel längere Programme möglich. Rund 25KB stehen zur Verfügung, was für rund 14.000 Zeilen reichen dürfte.

### Lichtprogramme in die Datei `Lichtprogramme.h` verschoben
Zum leichteren Aktualisieren von lightmashine sind die Einstellungen und die Lichtprogramme in die Datei `Lichtprogramme.h` gewandert. Bei Aktualisierung von früheren Versionen auf 1.5, kopiert eure Einstellungen und Lichtprogramme in die Datei `Lichtprogramme.h` hinein. Bei zukünftigen Releases könnt ihr die Datei einfach durch eure Datei überschreiben.

## 1.6 (in Entwicklung)
* Steuerung über Rädchen
