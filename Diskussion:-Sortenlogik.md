### Sollen Parameter überhaupt ein Format haben?

> Parameter sind bis jetzt Eingaben aus der XML-Datei, damit würde Type-Sorte ausreichen.

### Konvertierung von Type/Format-Sorten.

> Wie soll eine (automatische) Konvertierung zwischen Format/Type von statten gehen?
> Format ist eine Konvertierung auf Festplatte. Type-Konvertierung passiert im Hauptspeicher. 

Beispiele:

```
  (meshfilename, file.vtk) => (meshfilename, file.vtu) # klarer Fall 
  (filename, file.vtk)     => (meshfilename, file.vtk) # schwierige 
  (mesh, None)             => (meshfilename, file.vtk) # schreiben auf die Festplatte
```
  
### Wie sollen mehrdeutige Konvertierungspfade aufgelöst werden? 

> Angabe von von Reihenfolge, Kapazität oder Kosten?
> Auswertung über Dijkstra oder Max-Flow? Auswertung von Alternativen?

### Wie kann der Benutzer in der MSML-Datei eine Konvertierung explizit angeben?

> Erweiterung der Attributangabe: 
> > ${id.slot as (meshfilename, file.vtk)}
>
> > ${convert( id.slot , meshfilename, file.vtk)} # <- Vorteile für weitere Funktionen

### Wie stark soll ein Benutzer durch XML-Dateien Einfluss auf die Sortenlogik nehmen dürfen?

> Neue Sorten (Type/Format), neue Konvertierungsfunktionen in XML oder Zwang für Python?

### Sind Konvertierungen Aufgabe des Exekutors oder des Graphenbauers. 

> **Graphbauer:** fügt die Kanten zusammen (kennt damit beide Seiten), führt zum einfacheren Executor aber komplexeren Build-Graphen + neue Variablen (Konvertierungen müssen zu Knoten werden)
> **Executor** einfacher Build-Graphen, komplexerer Executor, Konvertierung on-the-fly

### Type-Checking nur beim Validieren des Build-Graphens oder auch während der Ausführung?

**PRO** Sicherheit, Überprüfung von evtl. Operatoren-Fehler ; 
**CON** Performance, 
**=> ** Option des Executors?

### Erkennt Boost.Python automatisch Konvertierungen bei Unterklassen?

### Handhabung von InMemory-Datentypen?

> Sollen InMemory in Dateien ausgelagert werden für Exporter oder können Exporter diese einbetten?
> Bzw. sind NamedPipes eine Alternative (see man mkfifo)