Der Launcher ist die Oberfläche, die der Nutzer am Ende sehen wird. Alles andere wird im Hintergrund erledigt.

# Startphasen

1. Die Oberfläche wird so schnell wie nur möglich geöffnet und eine Wartesequenz wird angezeigt.
![Screenshot von der Wartesequenz](https://raw.githubusercontent.com/Garados007/IlarosLauncher/master/Doc/Images/form-idle-screen-1.png)
2. Fast gleichzeitig werden im Hintergrund verschiedene Sachen gestartet:
    - Der lokale eingebaute Webserver auf Port 45789
    - Suche nach Updates
    - Suche nach neuen Hintergründen
    - Autovotemechanismen
3. Sobald der Webserver verfügbar ist ruft die Oberfläche die aktuelle Seite auf und der Launcher wird nutzbar.