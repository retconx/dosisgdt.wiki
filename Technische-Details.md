## GDT-Feldkennungen
Zur Übermittlung des Dosierungsplans an das Praxisverwaltungssystem verwendet DosisGDT die folgenden spezifischen GDT-Feldkennungen (GDT-Version 2.1):
* 8402: ALLG01 (gerätespezifisches Kennfeld)
* 6220: &#x003c;Medikamentenname&#x003e;-Dosierungsplan (Befund)
* 6226: Anzahl Zeilen des folgenden formatierten Ergebnistextes (Anzahl Folgezeilen)
* 6228: 1. Zeile des Dosierungsplans (Formatierter Ergebnistabellentext)
* 6228: 2. Zeile des Dosierungsplans (Formatierter Ergebnistabellentext)
* 6228…

## Benutzerspezifische Einstellungen - config.ini
Damit benutzerspezifischen Einstellungen wie beispielsweise die GDT-Schnittstellenkonfiguration durch ein DosisGDT-Update nicht verloren gehen, werden diese in der Datei config.ini außerhalb des Programmordners bzw. des .app-Bundles gesichert:
* Windows: %localappdata%\dosisgdt\config.ini
* MacOS/Linux: /Users/&#x003c;username&#x003e;/.config/dosisgdt/config.ini