# Inhalt

1. [Allgemeines](#allgemeines)
2. [Schnittstellen](#schnittstellen)

# Allgemeines

Der Launcher bietet die Möglichkeit an diverse Module vom Server auszuführen, ohne dass die im Launcher implementiert sein müssen. Dabei erhalten sie eine vereinfachte aber mächtige Schnittstelle auf die Sicht der Dinge. Die Module werden in einem speziellen JavaScript Code geschrieben (kompatibel mit dem ECMA 5.1 Standard).

Jedes Modul wird in einem seperaten Ordner in der `Asset.csf` gepackt. Das Hauptscript lautet dabei immer `main.js`. Es können auch mehr Scripte vorhanden sein, aber die `main.js` dient dabei als Einstiegspunkt.
Die Module haben keinen Zugriff auf den lokalen Computer und können da auch nichts bearbeiten. Ein Modul kann nur Daten (Scripte) aus dem eigenen Modul oder anderen Modulen lesend abfragen.

Ein Modul hat nur folgende Schnittstellen:

| Art | Beschreibung |
|---|---|
| Internet | Abrufen von Webseiten (Http/Https) über GET und POST. Header und Cookies können manipuliert werden. |
| Launcher | Signalisieren von Events, Änderung von Zustandsvariablen (z.B. Spielserver-IP) |
| Module | Abruf von Scripten |
| Daten | Permanente Speicherung von begrenzt Daten. Der Endnutzer kann selbst entscheiden, wie viel maximal möglich ist (maximale Speichermenge) und kann den Pool jederzeit löschen (Standard: 20MB pro Modul bei max. 200MB zusammen) |

# Schnittstellen

Hier werden alle Schnittstellen genau spezifiziert, die einem einzelnen Modul zur Verfügung stehen.

## Basisobjekt $

Alle Schnittstelle befinden sich gekappselt in diesem Objekt.

<table>
<thead><tr><th>Name</th><th>Beschreibung</th></tr></thead>
<tbody>

<tr><td colspan="2"><b>Parameter</b></td></tr>

<tr valign="top"><td><code>Net</code></td><td>
Zugriff auf verschiedene Internetfunktionen <pre lang="js">
var result = $.Net.get("google.de");
</pre>
</td></tr>

<tr valign="top"><td><code>Props</code></td><td>
Liste aller Umgebungswerte vom Launcher <pre lang="js">
$.Props.GameServerIP = "127.0.0.1";
</pre>
</td></tr>

<tr><td colspan="2"><b>Methoden</b></td></tr>

<tr valign="top"><td><code>event(type, key, value)</code></td><td>
Signalisiert ein Event an dem Launcher. Die Oberfläche kann dann dieses Abrufen <ul>
<li><b>type</b>: <i>String</i> - Die Art des Events das nun ausgelöst werden soll</li>
<li><b>key</b>: <i>String</i> - Ein spezieller Schlüssel zu diesem Event</li>
<li><b>value</b>: <i>Int, String, Bool, null</i> - Der Wert zu diesem Event</li>
</ul><pre lang="js">
$.Props.GameServerIP = "127.0.0.1";
</pre>
</td></tr>

<tr valign="top"><td><code>load(file)</code></td><td>
Lädt ein Script aus dem aktuellen Skriptordner und führt dieses sofort aus. <ul>
<li><b>file</b>: <i>String</i> - Der relative Pfad zur Scriptdatei</li>
</ul><pre lang="js">
$.load("utils.js");
</pre>
</td></tr>

<tr valign="top"><td><code>html(code)</code></td><td>
Erstellt aus dem HTML-Code einen durchsuchbaren Baum. Der Baum entspricht der Definition von der MaxLib Bibliothek. <ul>
<li><b>code</b>: <i>String</i> - Der HTML Code der verarbeitet werden soll.</li>
</ul><pre lang="js">
var tree = $.html(htmlCode);
</pre>
</td></tr>

</tbody></table>