## 1.5

* Alle Pins dimmbar!
* Flackerfreies dimmen
* Unterstützung mehrerer Karosserien durch ein einzigen Arduino
* Viel längere Lichtprogramme möglich (Speicherverwaltung verbessert)
* Lichtprogramme in die Datei `Alichtprogramme.h` verschoben
* Schnelleres Empfänger-Auslesen
* Geschmeidiger Übergang zwischen Dimm-Stufen.
* Natürlicherer Helligkeitsverlauf über den Prozentbereich 0-100%. 50% sehen nun auch wie 50% aus, und nicht wie 90%.

### Alle Pins dimmbar!
An nicht PWM Pins wird die Dimmung nun nun softwareseitig so simuliert, wie die PWM Pins das Hardwareseitig machen. Prozentuelle Helligkeitsangaben können nun also bei allen Pins angegeben werden.

### Flackerfreies dimmen
PWM Pins werden mit einer zu geringen Frequenz vom Arduino aktualisiert. Bei geringen Helligkeiten flackert die LED. Lightmashine löst das Problem, indem nun die Helligkeit an allen Pins softwareseitig simuliert wird. Arduino aktualisiert die LED mit 500Hz, Lightmashine macht es mit 17.000Hz. Die PWM-Funktion des Arduino wird gar nicht mehr verwendet.

### Unterstützung mehrerer Karosserien durch ein einzigen Arduino
Lightmashine kann nun die anderen Eingangspins des Arduino nutzen um einen bestimmten Satz Lichtprogramme auszuwählen. So könnt ihr den Arduino schnell zwischen Karosserien wechseln und unterschiedliche LED/Lichtprogrammkombinationen verwenden. Siehe Abschnitt "Mehrere Karosserien" in der Dokumentation.

### Viel längere Lichtprogramme möglich (Speicherverwaltung verbessert)
Bisher traten komische Probleme auf, wenn Lichtprogramme zu lange wurden. Lightmashine verwendet nun den Falsh-Speicher des Arduino um die Lichtprogramme abzulegen. Dadurch sind nun viel längere Programme möglich. Rund 25KB stehen zur Verfügung, was für rund 14.000 Zeilen reichen dürfte.

### Lichtprogramme in die Datei `Alichtprogramme.h` verschoben
Zum leichteren Aktualisieren von lightmashine sind die Einstellungen und die Lichtprogramme in die Datei `Alichtprogramme.h` gewandert. Bei Aktualisierung von früheren Versionen auf 1.5, kopiert eure Einstellungen und Lichtprogramme in die Datei `Alichtprogramme.h` hinein. Bei zukünftigen Releases könnt ihr die Datei einfach durch eure Datei überschreiben.