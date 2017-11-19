# Inhalt

1. [GET /web/...](#get-web)
2. [GET /ready/](#get-ready)
3. [GET /news/](#get-news)
4. [GET /settings/](#get-settings)
5. [POST /settings/](#post-settings)

# Launcher Web API

Der Launcher wird auf dem Port 45789 gestartet, also ist die URL für den Zugriff: http://localhost:45789/. Eine verschlüsselte Verbindung über SSH wird nicht bereitgestellt, da es nur für den lokalen Computer gedacht ist. Eine Verbindung nach außen zu anderen Computern über diese Schnittstelle wird nicht unterstützt oder erlaubt. Theoretisch können aber mehrere Web-Clients eine Verbindung zu dieser API aufnehmen.

## GET /web/...

Hier werden 1:1 alle Einträge aus Asset.dat/csf übertragen. Diese Inhalte können nur durch den Serverbetreiber über Updates bespielt werden.

## GET /ready/

Sobald der Webserver bereit ist, wird eine kurze Meldung "1" komplett unformatiert ausgegeben. Ist er noch nicht bereit, so schlägt allein der Zugriff auf diese URL fehl. Diese Funktion wird nur von der Ladeanzeige beim Start des Launchers genutzt.

## GET /news/

Hier wird ein JSON Dokument zurückgegeben, der alle Änderungen am Zustand des Servers seit dem letzten Aufruf von /news/ zurückgibt. Hier wird explizit entschieden welcher Client genau diese Funktion aufruft, damit auch wirklich alle von dieser Funktion profitieren können.

Der Aufbau des JSONs folgt nach folgendem Muster:

```json
{
  "token": "2380023892389ae2",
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

Zusätzlich wird ein Token mitgeliefert. Beim nächsten Aufruf muss man den Token wie folgt mitgeben: `/news/?token=tokencode` (`tokencode` entspricht hier dem Wert des Tokens). Dann bekommt man nur noch die Liste an Einträgen, die sich seit dem letzten Aufruf geändert haben. Der Token wird dann wieder unverändert mitgeschickt. Sollte man einen ungültigen Token verwenden, so wird dieser einfach erstellt und man erhält die komplette Liste. Wird ein Token seit 30 Sekunden nicht mehr abgefragt, so wird dieser gelöscht.

Für den Type der Einträge gilt folgende Liste:

| type | key | value | Beschreibung |
|----------|--------------|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `update` | null | false,  version | Es gibt eine Rückmeldung, ob neue Updates verfügbar sind. Falls ein Update verfügbar ist, so wird auch dessen Versionsnummer zurückgegeben. |
| `ip` | null | false, ip | Die aktuelle IP des Spielservers wurde gefunden. Falls der Server online ist, so wird dessen IP angegeben, falls nicht, so steht da einfach false. |
| `vote` | plattform-id | false, true | Ein Vote wurde über das jeweilige System abgegeben. Falls es Fehler gab, so steht dort false. |
| `bgup` | null | int | Es wurden neue Hintergründe auf dem Server gefunden. Zudem wird mitgeliefert, wie viele neue es gibt. |
| `bgdl` | id | false, true | Ein Hintergrund wurde heruntergeladen. Die ID gibt an, welcher Hintergrund das genau ist. Wenn es bei dem Download Probleme gab, so wird einfach false angegeben. |

## GET /settings/

Hierüber werden alle vom Benutzer festgelegten Einstellungen abgerufen. Diese werden als JSON formatiert übergeben. Grob ist diese Datei so aufgebaut:

```json
{
  "Gruppe": {
    "Einstellung": "Wert"
  }
}
```
Der Wert kann hierbei Int, Float, String oder Bool sein. Bei den Einstellungen selbst ist nur folgendes vorgegeben. Es können jederzeit weitere hinzugefügt werden:

| Gruppe | Einstellung | Wertetyp | Standartwert | Bescheibung |
|----------|------------------------|----------|--------------|--------------------------------------------------------------|
| `update` | `search-backgrounds` | bool | true | Sucht automatisch nach Hintergrundbildern |
| `update` | `download-backgrounds` | bool | true | Downloadet automatisch neue Hintergrundbilder |
| `update` | `search-for-updates` | bool | true | Sucht automatisch nach neuen Updates |
| `user` | `username` | string | null | Der aktuelle Nutzername, der für das Autovoting genutzt wird |
| `wow` | `path` | string | null | Der Pfad der aktuellen WoW Installation |

## POST /settings/

Hier können Einstellungen gespeichert werde. Jedoch immer nur eine Einstellung auf einmal. Folgendes muss immer in den Post-Daten vorhanden sein:
```ini
group=Gruppenname
setting=Einstellungsname
value=Neuer Wert
type=Der Typ des neuen Werts (nur int, float, bool, string)
```