Der Launcher wird auf dem Port 45789 gestartet, also ist die URL für den Zugriff: http://localhost:45789/. Eine verschlüsselte Verbindung über SSH wird nicht bereitgestellt, da es nur für den lokalen Computer gedacht ist. Eine Verbindung nach außen zu anderen Computern über diese Schnittstelle wird nicht unterstützt oder erlaubt. Theoretisch können aber mehrere Web-Clients eine Verbindung zu dieser API aufnehmen.

## /web/...

Hier werden 1:1 alle Einträge aus Asset.dat/web übertragen. Diese Inhalte können nur durch den Serverbetreiber über Updates bespielt werden.

## /ready/

Sobald der Webserver bereit ist, wird eine kurze Meldung "1" komplett unformatiert ausgegeben. Ist er noch nicht bereit, so schlägt allein der Zugriff auf diese URL fehl. Diese Funktion wird nur von der Ladeanzeige beim Start des Launchers genutzt.

## /news/

Hier wird ein JSON Dokument zurückgegeben, der alle Änderungen am Zustand des Servers seit dem letzten Aufruf von /news/ zurückgibt. Hier wird explizit entschieden welcher Client genau diese Funktion aufruft, damit auch wirklich alle von dieser Funktion profitieren können.

Der Aufbau des JSONs folgt nach folgendem Muster:

```json
{
  "events": [
    {
      "id": 71,
      "type": "update",
      "key": null,
      "date": "2011-10-10T14:48:00",
      "value": true
    }
  ]
}
```

Hierbei wird die ID von Eintrag zu Eintrag immer um 1 inkrementiert. Sollte ein Eintrag eintreffen mit dem gleichem Typ und Key wie ein bestehender Eintrag, so wird der Alte gelöscht. So hat man immer nur die neusten Events zu jeder Kategorie und nicht den kompletten Verlauf.
