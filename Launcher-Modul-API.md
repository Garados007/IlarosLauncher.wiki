# Inhalt

1. [Allgemeines](#allgemeines)
2. [Schnittstellen](#schnittstellen)
    1. [Basisobjekt $](#basisobjekt-)
        1. [$.Net](#root-net)
        2. [$.Props](#root-props)
        3. [$.Event(type, key, value)](#root-event)
        4. [$.Load(file)](#root-load)
        5. [$.Html(code)](#root-html)
        6. [$.Log(text)](#root-log)
        7. [$.Server(group, name)](#root-server)
        8. [$.User(group, name)](#root-server)
    2. [Netzwerkobjekt Net](#netzwerkobjekt-net)
        1. [$.Net.Cookie](#root-net-cookie)
        2. [$.Net.Error](#root-net-error)
        3. [$.Net.Request](#root-net-request)
        4. [$.Net.Response](#root-net-response)
        5. [$.Net.Status](#root-net-status)
        6. [$.Net.Timeout](#root-net-timeout)
        7. [$.Net.Get(url)](#root-net-get)
        8. [$.Net.Ping(url)](#root-net-ping)
        9. [$.Net.Post(url, values)](#root-net-post)
    3. [Umgebungsvariablen Props](#umgebungsvariablen-props)
        1. [$.Props.GameServerIP](#root-props-gameserverip)
        2. [$.Props.Version](#root-props-version)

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

<tr valign="top"><td><code>Net</code><a id="root-net"></a></td><td>
Zugriff auf verschiedene Internetfunktionen <pre lang="js">
var result = $.Net.Get("google.de");
</pre>
</td></tr>

<tr valign="top"><td><code>Props</code><a id="root-props"></a></td><td>
Liste aller Umgebungswerte vom Launcher <pre lang="js">
$.Props.GameServerIP = "127.0.0.1";
</pre>
</td></tr>

<tr><td colspan="2"><b>Methoden</b></td></tr>

<tr valign="top"><td><code>Event(type, key, value)</code><a id="root-event"></a></td><td>
Signalisiert ein Event an dem Launcher. Die Oberfläche kann dann dieses Abrufen <ul>
<li><b>type</b>: <i>String</i> - Die Art des Events das nun ausgelöst werden soll</li>
<li><b>key</b>: <i>String</i> - Ein spezieller Schlüssel zu diesem Event</li>
<li><b>value</b>: <i>Int, String, Bool, null</i> - Der Wert zu diesem Event</li>
</ul><pre lang="js">
$.Event("my-event1", newCount, 218);
$.Event("my-event2", newInfo, "apple");
</pre>
</td></tr>

<tr valign="top"><td><code>Load(file)</code><a id="root-load"></a></td><td>
Lädt ein Script aus dem aktuellen Skriptordner und führt dieses sofort aus. <ul>
<li><b>file</b>: <i>String</i> - Der relative Pfad zur Scriptdatei</li>
</ul><pre lang="js">
$.Load("utils.js");
</pre>
</td></tr>

<tr valign="top"><td><code>Html(code)</code><a id="root-html"></a></td><td>
Erstellt aus dem HTML-Code einen durchsuchbaren Baum. Der Baum entspricht der Definition von der MaxLib Bibliothek. <ul>
<li><b>code</b>: <i>String</i> - Der HTML Code der verarbeitet werden soll.</li>
</ul><pre lang="js">
var tree = $.Html(htmlCode);
</pre>
</td></tr>

<tr valign="top"><td><code>Log(text)</code><a id="root-log"></a></td><td>
Protokolliert den angegebenen Text in der Logdatei unter <code>Logs\Modules</code> . Jedes Modul hat seine eigene Logdatei. Vor jedem Log wird automatisch ein Datumspräfix davor gesetzt und in einer neuen Zeile geschrieben.<br/>
Diese Methode funktioniert nur, wenn der Launcher in der Debug-Konfiguration erstellt wurde. Ansonsten macht diese Methode einfach nichts.
<ul>
<li><b>text</b>: <i>String</i> - Der auszugebende Text.</li>
</ul><pre lang="js">
var ping = $.Net.Ping("google.de");
$.Log("Ping to Google: " + ping + "ms");
</pre>
</td></tr>

<tr valign="top"><td><code>Server(group, name)</code><a id="root-server"></a></td><td>
Ruft eine fest definierte Variable vom Server ab und gibt deren Wert zurück. Ein Schreibzugriff ist nicht möglich. Die Werte für diese Funktion stammen vom Updateserver.
<ul>
<li><b>group</b>: <i>String</i> - Die Gruppe in der die Variable liegt.</li>
<li><b>name</b>: <i>String</i> - Der Name in der die Variable liegt.</li>
</ul><pre lang="js">
if ($.Server("events", "activate-easter-event"))
  //do some stuff
</pre>
</td></tr>

<tr valign="top"><td><code>User(group, name)</code><a id="root-user"></a></td><td>
Ruft eine benutzerdefinierte Variable ab und gibt deren Wert zurück. Ein Schreibzugriff ist nicht möglich. Die Werte für diese Funktion werden durch die Oberfläche des Launchers definiert.
<ul>
<li><b>group</b>: <i>String</i> - Die Gruppe in der die Variable liegt.</li>
<li><b>name</b>: <i>String</i> - Der Name in der die Variable liegt.</li>
</ul><pre lang="js">
var name = $.User("names", "default-user-name");
</pre>
</td></tr>

</tbody></table>

## Netzwerkobjekt Net

Die Schnittstelle für den Internetzugriff. Alle Einstellungen, die hier vorgenommen werden, gelten nur für das aktuelle Modul. Andere Module werden davon nicht beeinflusst.

<table>
<thead><tr><th>Name</th><th>Beschreibung</th></tr></thead>
<tbody>

<tr><td colspan="2"><b>Parameter</b></td></tr>

<tr valign="top"><td><code>Cookie</code><a id="root-net-cookie"></a></td><td>
Dies ist eine Liste aller Cookies, die bei der nächsten Abfrage mit abgesendet werden. Dabei wird nicht unterschieden, welcher Host das nun genau ist, sondern es werden alle Cookies zu jedem Host übermittelt.<br/>
Neu vom Server gesetzte Cookies werden hier automatisch auch mit übernommen, dabei werden aber alle Restriktionen (Lebensdauer, Gültigkeitsbereich, etc.) ignoriert. Die Cookies bleiben solange erhalten wie das Modul arbeitet. Nach einem Neustart gehen alle verloren. <br/>
Diese Liste ist ein <code>Dictionary&lt;string, string&gt;</code> nach <a href="https://msdn.microsoft.com/de-de/library/xfhwa508(v=vs.110).aspx" title="MSDN">.NET</a>. <pre lang="js">
$.Net.Cookie.Clear();
$.Net.Cookie["Access-Token"] = "0123456789abdef";
</pre>
</td></tr>

<tr valign="top"><td><code>Error</code><a id="root-net-error"></a></td><td>
Bei einem Fehler, der durch einem Aufruf von <code>get</code> oder <code>post</code> ausgelöst wurde, steht hier die Nachricht (String) dazu drin. Wenn kein Fehler ausgelöst wird, so steht hier einfach <code>null</code>. Achtung: Ein erneuter Aufruf von <code>get</code> oder <code>post</code> setzt diesen Wert zurück auf den neuen Wert.
<pre lang="js">
var result = $.Net.Get("google.de/not-existing-page");
if (result == null)
  handleException($.Net.Error);
</pre>
</td></tr>

<tr valign="top"><td><code>Request</code><a id="root-net-request"></a></td><td>
Die Liste aller Header, die für die Anfrage genutzt wird. Die angegebenen Header werden zu den Standard-Headern hinzugefügt und überschreibt diese gegebenfalls. Diese Liste ist ein <code>Dictionary&lt;string, string&gt;</code> nach <a href="https://msdn.microsoft.com/de-de/library/xfhwa508(v=vs.110).aspx" title="MSDN">.NET</a>. <pre lang="js">
if (!$.Net.Request.Contains("Pragma")) 
  $.Net.Request.Add("Pragma", "no-cache");
</pre>
</td></tr>

<tr valign="top"><td><code>Response</code><a id="root-net-response"></a></td><td>
Die Liste aller Header, die der Server zurückgeschickt hat. Sie wird bei jedem Aufruf überschrieben und neu angelegt. Diese Liste ist ein <code>Dictionary&lt;string, string&gt;</code> nach <a href="https://msdn.microsoft.com/de-de/library/xfhwa508(v=vs.110).aspx" title="MSDN">.NET</a>. <pre lang="js">
var expires = $.Net.Response.Contains("Expires") ? 
  new Date($.Net.Response.Expires) : null;
</pre>
</td></tr>

<tr valign="top"><td><code>Status</code><a id="root-net-status"></a></td><td>
Der aktuelle Statuswert, der beim letzten Aufruf von <code>get</code> oder <code>set</code> vom Server zurückgegeben wurde. Es wird nur der Statuswert als <code>int</code> angegeben. Gab es einen Fehler, der aber nicht vom Server geliefert wurde, so steht der Wert auf <code>0</code>. <pre lang="js">
var result = $.Net.Get("google.de/not-existing-page");
if (result == null && $.Net.Status == 404)
  //do something
</pre>
</td></tr>

<tr valign="top"><td><code>Timeout</code><a id="root-net-timeout"></a></td><td>
Die Dauer in Millisekunden (int) bis ein Timeout bei einer Anfrage ausgelöst wird. Der Standardwert ist 100 Sekunden.<br/>
Im Normalfall wird die gesamte Zeitspanne abgewartet, bis ein Server als nicht erreichbar markiert wird.
<pre lang="js">
$.Net.Timeout = 300 * 1000;
var result = $.Net.Get("slow-server.net");
</pre>
</td></tr>

<tr><td colspan="2"><b>Methoden</b></td></tr>

<tr valign="top"><td><code>Get(url)</code><a id="root-net-get"></a></td><td>
Ruft den Quellcode unter der angegebenen URL mit den aktuellen Einstellungen als GET Aufruf auf. Bei Fehlern wird <code>null</code> zurückgegeben. <ul>
<li><b>url</b>: <i>String</i> - Die aufzurufende URL</li>
</ul><pre lang="js">
var result = $.Net.Get("google.de");
</pre>
</td></tr>

<tr valign="top"><td><code>Ping(url)</code><a id="root-net-ping"></a></td><td>
Sendet einen Ping zu dem angegebenen Server über ICMP (Internet Control Message Protocol) und misst die Dauer in Millisekunden, bis es wieder zurückkommt. Im Fehlerfall und/oder eines Timeouts wird <code>null</code> zurückgegeben.
<ul>
<li><b>url</b>: <i>String</i> - Die aufzurufende URL</li>
</ul><pre lang="js">
if ($.Net.Ping("myserver.com") != null)
  handleOnlineServer();
</pre>
</td></tr>

<tr valign="top"><td><code>Post(url, values)</code><a id="root-net-post"></a></td><td>
Ruft den Quellcode unter der angegebenen URL mit den aktuellen Einstellungen als POST Aufruf auf. Bei Fehlern wird <code>null</code> zurückgegeben. <ul>
<li><b>url</b>: <i>String</i> - Die aufzurufende URL</li>
<li><b>values</b>: <i>Object</i> - Eine Liste mit zusätzlichen Werten</li>
</ul><pre lang="js">
var result = $.Net.Post("example.com/login", {
  user: username,
  pw: password
});
</pre>
</td></tr>

</tbody></table>

## Umgebungsvariablen Props

Die Schnittstelle für bestimmte Werte des Launchers.

<table>
<thead><tr><th>Name</th><th>Beschreibung</th></tr></thead>
<tbody>

<tr><td colspan="2"><b>Parameter</b></td></tr>

<tr valign="top"><td><code>GameServerIP</code><a id="root-props-gameserverip"></a></td><td>
Ein String, welcher die aktuelle IP des Spielservers angibt. Wenn der Spielserver noch nicht abgerufen wurde, dann ist der Wert <code>null</code>, ist er aber aktuell verfügbar (offline, oder IP lässt sich nicht abrufen) so ist der Wert <code>""</code> (leerer String).<br/>
Wenn der Wert geändert wird, so wird auch gleichzeitig das passende Event ausgelöst.
<pre lang="js">
if ($.Net.Ping(ip))
  $.Props.GameServerIP = ip;
else $.Props.GameServerIP = "";
</pre>
</td></tr>

<tr valign="top"><td><code>Version</code><a id="root-props-version"></a></td><td>
Liefert einem die aktuelle Versionsnummer des gesamten Pakets als String im Format x.x.x. Diese Property ist nur lesbar.
<pre lang="js">
var version = $.Props.Version; //z.B. "1.0.0"
</pre>
</td></tr>

<tr><td colspan="2"><b>Methoden</b></td></tr>

</tbody></table>