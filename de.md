```
 __________________________________________________________________
/_____/_____/_____/_____/_____/_____/_____/_____/_____/_____/_____/
   /   | __  __/ /_____
  / /| |/ / / / __/ __ \
 / ___ / /_/ / /_/ /_/ /
/_/  |_\__,_/\__/\____/             ____            __
          _________  ___  ___  ____/ / /____  _____/ /_
         / ___/ __ \/ _ \/ _ \/ __  / __/ _ \/ ___/ __/
        (__  ) /_/ /  __/  __/ /_/ / /_/  __(__  ) /_
       /____/ .___/\___/\___/\__,_/\__/\___/____/\__/
 __________///_____________________________________________________
/_____/_____/_____/_____/_____/_____/_____/_____/_____/_____/_____/

```
Die üblichen Probleme mit dem Internetprovider (was angeboten wird unterscheidet sich grundlegend von dem was tatsächlich bereitgestellt wird, Ihr werdet das Problem kennen...)
haben mich dazu gebracht dieses einfache Programm zu schreiben.  
Es erlaubt das Testen der aktuellen Internetbandbreite vollständig zu automatisieren und alle Resultate in einer csv-Datei zu speichern.

Dazu verwendet das Programm [speedtest-cli von sivel](https://github.com/sivel/speedtest-cli) um die eigentlichen Tests auszuführen.

## Prerequisites

Um dieses Programm auszuführen zu können, müsst Ihr Python und Java auf eurem Computer installiert haben.

* Python Download link: https://www.python.org/downloads/
* Java Download link: https://www.java.com/de/

Das Programm sollte speedtest-cli selbständig installieren, sollten dabei jedoch Fehler auftreten, kann man es auch selbst herunterladen:

* speedtest-cli Download link: https://github.com/sivel/speedtest-cli#installation

## Installation

Es ist ziemlich einfach:
Lade die neueste Version von https://github.com/joblo2213/AutoSpeedtest/releases herunter,
stelle aber sicher, dass du auch die richtige Datei lädtst: `AutoSpeedtest.jar`

Die Datei kann an jeder beliebigen Stelle auf dem Pc platziert und mit Doppelklick ausgeführt werden.

Wenn du dich etwas auskennst kannst du den Test auch von der Kommandozeile aus ausführen.  
Öffne die Konsole, navigiere in das Verzeichnis der jar-Datei und führe den folgenden Befehl aus:

```
java -jar Autospeedtest.jar -gui:false
```

## Einstellungen

Wenn du das Programm mit Doppelclick gestartet hast sollte sich der folgende Dialog öffnen:

![setup](https://raw.githubusercontent.com/wiki/joblo2213/AutoSpeedtest/images/setup.png)

Hier kannst du einige Einstellungen vornehmen:

* **Server Ids:**  
  Gib eine Liste mit IDs von Servern an die für den Test verwendet werden sollen.  
  Eine Liste mit allen verfügbaren Servern und deren ID findest du unter mithttps://speedtestserver.com/  
  **Beispiel:**
  ```
  11547,
  12082,
  11123,
  
  ```
* **Log file:**  
  Wenn du auf dieses Eingabefeld klickst öffnet sich ein "Speichern unter..."-Dialog.  
  Du kannst einfach eine csv Datei erstellen, in die die Testergebnisse gespeichert werden.  
  Du kannst auch eine bereits vorhandene Datei auswählen, dann werden die Ergebnisse ans Ende der Datei angehängt.
* **Interval:**  
  Hier kannst du einstellen wie oft der Test erfolgen soll.  
  Je nachdem ob du an die Zahl ein `s`, ein `m`, ein `h` oder ein `d` anhängst wir die Zahl in Sekunden, Minuten, Stunden oder Tagen interpretiert.  
  Gibst du keine Einheit an geht das Programm von Sekunden aus.  
  **Beispiel:** `220m` (Test wird alle 220 Minuten ausgeführt)
* **Timout:**  
  Die Zeit nach der die http Verbindung eine Zeitüberschreitung meldet und den Vorgang abbricht.  
  Das solltest du nur ändern wenn du dich damit auskennst. :wink:
* **Delimiter:**  
  Ein Zeichen das in der csv Datei mit den Testergebnissen die Spalten voneinander trennt.  
  Um Fehler zu vermeiden verwende eines der folgenden: `;` `|` `^`  
  `,` geht natürlich auch, allerdings solltest du dann darauf achten, dass du ein anderes Dezimaltrennzeichen verwendest!
* **Decimal separator:**  
  Das Dezimaltrennzeichen trennt den ganzzahligen Teil vom gebrochenen Teil der Zahl.  
  Wenn du `.` verwendest werden Zahlen als `3.45`, angezeigt, während `,` die Zahl als `3,45` anzeigt.

Wenn du alle Einstellungen vorgenommen hast klicke auf `Run`.

Du kannst diese Einstellungen natürlich auch von der Kommandozeile aus ändern, verwende dafür diese Parameter:

```
java -jar AutoSpeedtest.jar -gui:false -servers:[list of servers separated by ,] -log:[path to file] -interval:[time in seconds] -timeout:[timout in seconds] -delimiter:[delimiter char] -decimalSeparator:[decimal separator char]
```
Natürlich musst du den text zwischen den Eckigen Klammern durch deine Werte ersetzen.  

## Ergebnisse in [Microsoft Excel](https://products.office.com/en-us/excel) auswerten

Du kannst die Vorlage [results.xltx](https://github.com/joblo2213/AutoSpeedtest/raw/master/resutls.xltx) verwenden um die Ergebnisse mit Excel auszuwerten.  
Lade dafür einfach die Vorlage herunter und öffne sie.

**Beim öffnen der Datei wir ein DataSource.Error gemeldet, das ist so beabsichtigt, also einfach ignorieren.**


![excel1_de.png](https://raw.githubusercontent.com/wiki/joblo2213/AutoSpeedtest/images/excel1_de.png)

Wähle ein Feld der Tabelle aus und klicke auf `Abfrage` und dort auf `Bearbeiten` um die Quelldatei-Einstellungen zu öffnen.  

![excel2_de.png](https://raw.githubusercontent.com/wiki/joblo2213/AutoSpeedtest/images/excel2_de.png)

Wähle `Quelle` in der Liste auf der rechten Seite mit dem Titel `Angewendete Schritte` aus.  
Dann klicke auf `Einstellungen bearbeiten`.  
Jetzt öffnet sich ein Dialog in dem du den Pfad zur Quelldatei ändern kannst. Gib hier den Pfad zu der von AutoSpeedtest generierten csv-Datei an.  
Klicke `Ok` und anschließend auf `Schließen & laden`.  
Nun werden alle Testergebnisse geladen und in den Tabellen auf der rechten Seite angezeigt.  
Mit einem klick auf `Aktualisieren` können nun die neusten Ergebnisse in die Tabelle geladen werden, wann immer du willst.