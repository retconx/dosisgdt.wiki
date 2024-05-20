# Name der Einrichtung
In diesem Textfeld kann der Name der den Dosierungsplan erstellenden Einrichtung eingetragen werden. Dieser Name erscheint optional auf dem Dosierungsplan (siehe unten).

# PDF-Erstellung<sup>1)</sup>
## PDF erstellen und per GDT übertragen
Bei gesetztem Häkchen erstellt DosisGDT ein A4-seitiges PDF-Dokument des Dosierungsplans und übergibt dieses per GDT mit dem Standardnamen „Dosierungsplan“ (GDT-Feldkennung 6204) an das Praxisverwaltungssystem (PVS).

## Einrichtungsname übernehmen
Bei gesetztem Häkchen wird der oben angegebene Einrichtungsname auf das PDF-Dokument übernommen.

## PDF-Bezeichnung in Karteikarte
In diesem Textfeld kann die Bezeichnung, unter der das von DosisGDT erstellte PDF-Dokument in der Karteikarte gespeichert wird, festgelegt werden. Standardmäßig wird die Bezeichnung "Dosierungsplan" verwendet.

# Dosierungsplan-Vorlagen
## Vorlagen-Verzeichnis
Verzeichnis, in dem die Dosierungsplan-Vorlagen gespeichert werden. Bei Verwendung von DosisGDT auf mehreren PCs innerhalb eines Netzwerkes empfiehlt sich die Auswahl einer Netzwerkfreigabe, so dass von allen PCs auf die Vorlagen zugegriffen werden kann.
Wichtiger Hinweis: Das Vorlagen-Verzeichnis muss sich vom Programmverzeichnis unterscheiden und darf sich nicht innerhalb des Programmverzeichnisses befinden. Bei jedem Programmstart wird das Verzeichnis nach Vorlagendateien (*.dgv) durchsucht, die dann im Menü "Vorlagen" erscheinen.

# Update

## Updater-Pfad
Hier kann der Pfad zur Programmdatei/zum App-Bundle des GDT-Tools Updaters eingetragen werden: gdttoolsupdater.exe (Windows), GdtToolsUpdater.app (MacOS) bzw. gdttoolsupdater (Linux). Nähere Informationen hierzu finden Sie im [GDT-Tools Updater Wiki](https://github.com/retconx/gdttoolsupdater/wiki).

## Automatisch auf Update prüfen
Ist dieses Häkchen gesetzt, prüft DosisGDT bei jedem Programmstart, ob eine neuere Version auf GitHub zur Verfügung steht und weist gegebenenfalls darauf hin.

> <sup>1)</sup> Für die Nutzung dieser Funktion ist eine gültige LANR/Lizenzschlüsselkombination erforderlich, die im Einstellungsmenüpunkt "LANR/Lizenzschlüssel" eingetragen werden kann (siehe auch [Kosten](https://github.com/retconx/dosisgdt/wiki/Kosten)).
 
# Beispiel
![einstellungenAllgemein](https://github.com/retconx/dosisgdt/assets/97043467/79173ccc-3071-49f1-809c-7ef4a8b26634)
