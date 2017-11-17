Folgende Ordnerstrukturen werden vom Projekt erzeugt oder genutzt.

# Speicherordner beim Nutzer

- **\Rootverzeichnis**
	- **\Tools** - Hier werden einige Werkzeuge abgelegt, die auch vom Updater genutzt werden
		- **compacthelper.exe** - Diese Anwendung packt Dateien zu einer zusammen
		- **fileinfo.exe** - Diese Anwendung liefert Versionsnummern von Programmen
	- **\Content** - Hier werden Inhalte gespeichert
		- **\Images** - Hier werden die Hintergründe gespeichert
		- **Asset.dat** - Hier sind alle anderen Inhalte zusammengefasst gespeichert
	- **\Temp** - Existiert nur, wenn %TEMP% nicht verwendet werden soll. Hat gleiche Funktionen wie %TEMP%
	- **IlarosLauncher.exe** - Der eigentliche Launcher
	- **IlarosLauncher.Update.exe** - Überprüft ob Updates existieren. Wenn ja kopiert es sich nach %TEMP%
	- **[libs]** - Diverse Bibliotheken

- **%TEMP%** - hier werden Daten nur kurzfristig abgelegt und bald darauf wieder gelöscht
	- **\IlarosLauncher**
		- **\Downloads** - hier wird alles gespeichert, kurz nachdem es heruntergeladen wurde
		- **\Build** - hier werden alle Buildergebnisse gespeichert, kurz bevor es ins Rootverzeichnis kopiert wird
	- **IlarosLauncher.Update.exe** - Das ist ein kleines Programm, welches den UpdateClient herunterlädt und ausführt
	- **IlarosLauncher.UpdateClient.exe** - Das ist der eigentliche Updater bzw. Downloader und Installer
	- **[libs]** - Diverse Bibliotheken

- **%APPDATA%** - Hier werden Nutzereinstellungen dauerhaft abgelegt. Falls nicht gewünscht, dann im Rootverzeichnis
	- **\IlarosLauncher**
		- **settings.ini** - Alle Nutzereinstellungen

# Ordnerstruktur in Asset.dat

- **\Rootverzeichnis**
	- **\web** - Alle Seiten für die Webseitendarstellung
		- **\html** - Alle fertig zusammengebauten HTML Seiten
		- **\css** - Zusätzliche CSS Dateien
		- **\js** - JavaScript Dateien
		- **\img** - Bilder
	- **\modules** - Alle eingebauten und fertig konfigurierten Module (nur vom Server bestimmbar)
	- **settings.ini** - Alle globalen Konfigurationseinstellungen (Server, Module, etc.)Folgende Ordnerstrukturen werden vom Projekt erzeugt oder genutzt.

# Speicherordner beim Nutzer

- **\Rootverzeichnis**
	- \Tools - Hier werden einige Werkzeuge abgelegt, die auch vom Updater genutzt werden
		- compacthelper.exe - Diese Anwendung packt Dateien zu einer zusammen
		- fileinfo.exe - Diese Anwendung liefert Versionsnummern von Programmen
	- \Content - Hier werden Inhalte gespeichert
		- \Images - Hier werden die Hintergründe gespeichert
		- Asset.dat - Hier sind alle anderen Inhalte zusammengefasst gespeichert
	- \Temp - Existiert nur, wenn %TEMP% nicht verwendet werden soll. Hat gleiche Funktionen wie %TEMP%
	- IlarosLauncher.exe - Der eigentliche Launcher
	- IlarosLauncher.Update.exe - Überprüft ob Updates existieren. Wenn ja kopiert es sich nach %TEMP%
	- [libs] - Diverse Bibliotheken

- %TEMP% - hier werden Daten nur kurzfristig abgelegt und bald darauf wieder gelöscht
	- \IlarosLauncher
		- \Downloads - hier wird alles gespeichert, kurz nachdem es heruntergeladen wurde
		- \Build - hier werden alle Buildergebnisse gespeichert, kurz bevor es ins Rootverzeichnis kopiert wird
	- IlarosLauncher.Update.exe - Das ist ein kleines Programm, welches den UpdateClient herunterlädt und ausführt
	- IlarosLauncher.UpdateClient.exe - Das ist der eigentliche Updater bzw. Downloader und Installer
	- [libs] - Diverse Bibliotheken

- %APPDATA% - Hier werden Nutzereinstellungen dauerhaft abgelegt. Falls nicht gewünscht, dann im Rootverzeichnis
	- \IlarosLauncher
		- settings.ini - Alle Nutzereinstellungen

# Ordnerstruktur in Asset.dat

- \Rootverzeichnis
	- \web - Alle Seiten für die Webseitendarstellung
		- \html - Alle fertig zusammengebauten HTML Seiten
		- \css - Zusätzliche CSS Dateien
		- \js - JavaScript Dateien
		- \img - Bilder
	- \modules - Alle eingebauten und fertig konfigurierten Module (nur vom Server bestimmbar)
	- settings.ini - Alle globalen Konfigurationseinstellungen (Server, Module, etc.)