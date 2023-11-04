# GDT-IDs
Aus acht Zeichen bestehende ID, die unter den in der Praxis verwendeten GDT-Geräten eindeutig sein sollte. Für DosisGDT ist die ID DOSI_GDT voreingestellt. Die Praxis-EDV-ID muss entsprechend den GDT-Einstellungen des Praxisverwaltungssystems (PVS) eingetragen werden. Besteht im PVS keine Möglichkeit, eine GDT-ID einzutragen, kann das Textfeld "Praxis-EDV" leer gelassen werden. DosisGDT prüft dann beim Empfang der GDT-Datei vom PVS nicht auf Übereinstimmung der ID.
# Austauschverzeichnisse
Im- und Exportverzeichnisse für den Austausch der GDT-Dateien
<br />**Wichtiger Hinweis:** Die Austauschverzeichnisse müssen sich vom Programmverzeichnis unterscheiden und dürfen sich nicht innerhalb des Programmverzeichnisses befinden.
# PVS-Kürzel für Austauschdateien
Aus vier Zeichen bestehendes Kürzel, das für die Benennung der GDT-Dateien nach dem folgenden Schema verwendet wird: _<Empfängerkürzel><Senderkürzel>.gdt_
<br />Für DosisGDT ist das Kürzel DOSI voreingestellt. Das Praxis-EDV-Kürzel muss entsprechend den GDT-Einstellungen des Praxisverwaltungssystems eingetragen werden.
# Zeichensatz
Auswahl aus den drei in der GDT-Definition zur Verfügung stehenden Zeichensatzcodierungen. Diese sollte entsprechend der Einstellung im Praxisverwaltungssystem gewählt werden, damit z. B. Umlaute korrekt dargestellt werden.
<br /><br/>**Wichtiger Hinweis:** Damit Änderungen der GDT-Einstellungen zuverlässig wirksam werden, sollte DosisGDT anschließend beendet und neu gestartet werden. Ein entsprechendes Dialogfeld wird gegebenenfalls angezeigt.

# Beispiel
![Unbenannt](https://github.com/retconx/dosisgdt/assets/97043467/f39b8e2a-cba4-4bf6-b00a-30cc3359f811)

