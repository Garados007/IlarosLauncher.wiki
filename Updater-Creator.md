## Zweck

Der Endnutzer lädt nur eine ausführbare Datei herunter. Diese lädt dann den Rest herunter. Doch irgendwie muss dieses Programm wissen, auf welchem Server sich alle Daten befinden und wie man mit diesem kommuniziert. Da gäbe es die Variante, dass man diese Informationen hart im Quellcode verankert. Doch das müsste dann der Serverbetreiber vornehmen und bei jeder Änderung der Servereinstellungne müsste dieser das neu machen. Aus Sicherheitsgründen soll aber der Serverbetreiber nicht am Quellcode rumfuschen und die Informationen sollen auch nicht auf GitHub erscheinen.

Dann gäbe es eine Variante, dass man dies als extra Datei mitliefert, damit das Downloadprogramm dies runterladen kann. Dafür müsste man aber wieder ZIP-Archive verwenden, was aber auch wieder einen Nachteil hat. Die meisten Nutzer packen diese ZIP-Archive nicht aus, sondern starten einfach das Programm daraus. Die meisten ZIP-Programm entpacken da nur die Programmdatei und der Rest bleibt unberüht, was zu Fehlern führt. Von daher ist das auch nicht die richtige Wahl.

Bei dieser Lösung gibt es ein Programm, den Updater Creator, in welchem man alle Servereinstellungen einträgt. Diese werden dann zusammengefasst, überprüft und schließlich wird eine einzelne Datei erzeugt. Diese Datei ist dann der eigentliche Updater/ Installer und kann somit direkt an den Endnutzer weitergegeben werden. Dieser muss dann nur noch die Datei starten und der Rest startet von selbst.

## Aufbau

![Überblick über das Programm](https://raw.githubusercontent.com/Garados007/IlarosLauncher/master/Doc/Images/update-creator-form.png)

### Servertyp

Im Oberen Teil kann man den Servertyp auswählen. Je nach Servertyp wird intern eine andere Schnittstelle erweitert. Je nach gewählter Art varieren die Art der anderen Angaben. Aktuell gibt es nur eine Variante.

| Servertyp | Beschreibung |
|---|---|
| Apache PHP Server mit ilweb.php Version 1.0 | (Standard) Bei dieser Variante befindet sich ein spezielles Script auf einem Apache-Webserver. Das Script kann in einem beliebigen Ordner gesteckt sein, aber alle anderen Pfade sind relativ dazu angelegt. Vorteile an dieser Variante sind die automatische Versionsverwaltung und ein eingebauter Bilddienst. Außerdem stellt es die Daten für Launcher und Updater bereit. |

### Scripturl

Hier wird der komplett Pfad zum Script angegeben. Das Präfix `http:\\` ist nicht zwingermaßen notwendig, da es standardmäßig verwendet wird. Außerdem dürfen keine GET-Parameter über `?` angegeben sein.

Zur Überprüfung kann man den Link überprüfen lassen. Da wird auch gleich ermittelt, ob nicht nur das Script erreichbar ist, sondern auch mit dem Updater Creator kompatibel.

### Hintergrundquelle

Bei dem Launcher gibt es ständig wechselnde Hintergründe. Diese werden alle aus einer zentralen Bildquelle bezogen und beim Endnutzer zwischengespeichert.

| Quelltyp | Beschreibung
|---|---|
| Direkt am Serverscript | Alle Bilder befinden sich direkt beim Serverscript und werden auch direkt darüber bezogen. Vorteil: Man hat alle Daten für den Launcher zusammen und die Namensgebung der Bilder ist irrelevant. |
| Externe Quelle (Zugriffe über Anzahl) | Hier werden die Bilder von einer anderen Quelle als der des Serverscripts bezogen. Für die Namen der Bilder wird ein spezielles Format verlangt. Vorteil: Saubere Trennung zwischen Launcherdaten und Hintergründen |

### Anzahllink

Wird nur bei der externen Bildquelle verwendet.

Hier gibt man den kompletten Link an, der nur eine Zahl zurückliefert, wie viele Bilder verfügbar sind. Der Launcher vergleicht diese Zahl mit seiner eigenen und entscheidet dann danach, ob es noch weitere Bider existieren. Der Link kann GET-Parameter über ´?´ enthalten

### 