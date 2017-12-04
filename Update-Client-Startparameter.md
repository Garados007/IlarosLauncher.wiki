Der Update Client kann mit diversen Argumenten gestartet werden, um so sein Verhalten zu steuern. Da durch verschiedene Richtlinien der Update Client nicht direkt gestartet werden kann, sondern durch den Updater gestartet wird, sind alle Argumente an diesen zu übergeben. Der Updater gibt dann alle Argumente an den Update Client weiter.

| Argument | Beschreibung |
|---|---|
|**Erstinstallation**||
| `/use-temp` | Der %TEMP% Ordner wird verwendet. (nur bei Erstinstallation) |
| `/!use-temp` | Der %TEMP% Ordner wird nicht verwendet. (nur bei Erstinstallation) |
| `/app-data` | Der %APPDATA% Ordner wird verwendet. (nur bei Erstinstallation) |
| `/!app-data` | Der %APPDATA$ Ordner wird nicht verwendet. (nur bei Erstinstallation) |
| `/path <path>` | Bestimmt den Speicherort des Launchers. (nur bei Erstinstallation)  |
| `/search-updates` | Der Launcher sucht automatisch nach Updates (nur bei Erstinstallation) |
| `/!search-updates` | Der Launcher wird nicht automatisch nach Updates suchen (nur bei Erstinstallation) |
| `/download-updates` | Der Launcher wird neue Updates schon vorher herunterladen (nur bei Erstinstallation) |
| `/!download-updates` | Der Launcher wird neue Updates nicht vorher herunterladen (nur bei Erstinstallation) |
| `/download-backgrounds` | Der Launcher wird neue Hintergründe automatisch herunterladen (nur bei Erstinstallation) |
| `/!download-backgrounds` | Der Launcher wird neue Hintergründe nicht herunterladen (nur bei Erstinstallation) |
| `/desktop-link` | Es wird eine Desktopverknüpfung angelegt (nur bei Erstinstallation) |
| `/!desktop-link` | Es wird keine Desktopverknüpfung angelegt (nur bei Erstinstallation) |
|**Einstellungen**||
| `/download-backgrounds-now` | Der Update Client wird nun alle vorhandenen Bilder mit runterladen |
| `/!download-backgrounds-now` | Der Update Client wird keine Hintergrundbilder runterladen |
| `/close-window` | Sobald die Installation fertig ist, wird der Update Client geschlossen |
| `/!close-window` | Der Update Client wird nicht automatisch geschlossen |
| `/start-launcher` | Der Launcher wird gestartet, sobald der Update Client geschlossen wird |
| `/!start-launcher` | Der Launcher wird nicht automatisch gestartet. |
|**Steuerung**||
| `/disable-skip` | Die Angabe der Einstellungen wird nicht übersprugnen, wenn es sich um ein Update handelt. |