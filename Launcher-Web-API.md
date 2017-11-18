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

Für den Type der Einträge gilt folgende Liste:

| type | key | value | Beschreibung |
|----------|--------------|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| "update" | null | false,  version | Es gibt eine Rückmeldung, ob neue Updates verfügbar sind. Falls ein Update verfügbar ist, so wird auch dessen Versionsnummer zurückgegeben. |
| "ip" | null | false, ip | Die aktuelle IP des Spielservers wurde gefunden. Falls der Server online ist, so wird dessen IP angegeben, falls nicht, so steht da einfach false. |
| "vote" | plattform-id | false, true | Ein Vote wurde über das jeweilige System abgegeben. Falls es Fehler gab, so steht dort false. |
| "bgup" | null | int | Es wurden neue Hintergründe auf dem Server gefunden. Zudem wird mitgeliefert, wie viele neue es gibt. |
| "bgdl" | id | false, true | Ein Hintergrund wurde heruntergeladen. Die ID gibt an, welcher Hintergrund das genau ist. Wenn es bei dem Download Probleme gab, so wird einfach false angegeben. |