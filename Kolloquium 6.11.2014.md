## Verschiedenes

* Mailingliste 
  * Viele Studenten sind nicht auf der Mailingliste eingetragen.
  * Eingreifende Änderungen sollten vorher abgestimmt werden.
 
## First Release of MSML

> Alexander verlässt in absehbarer Zeit die Entwicklung.

* Feature-Freeze
  * Beendigung von Änderung und Aufnahme von Features
  * Aufräumen von Operatoren, Element
    * Operatoren, Element Konventionen einführen (Name, Typen)
    * Behandlung von outfileName Parametern
  * MSML sollte unter win7 auch im Debug-Mode kompilieren.
  * AVCD Intergration
  * Es existiert ein [Milestone](https://github.com/CognitionGuidedSurgery/msml/milestones/Version%201.0) dafür entsprechende Issues sollten gekennzeichnet werden.

* Robustes Konzept für agile Entwicklung
  * Feature-Freezes schwierig/unmöglich
  * Tests zum sichern bestehender Funktionalität
  * Kozept zum stabilisieren der Kernfunktionalität
  * Branch oder Label Konzept für Releases

* Parallelität
  * Aktueller Stand & Probleme

* Dokumentation 
  * Aktuell alles bisschen gefrickel
    * Dokumentation für Operatoren, Elementen werden aus XML extrahiert.
    * C++ Dokumentation wird aus den Header-Dateien extrahiert. 
      * Bei großen/aufwendiger Kommentaren wäre allerdings besser diese in rST seperat aufzuschreiben
    * Automatische Generierung von API-Dokumentation *fehlerhaft*.
  * Sphinx generiert aus rST HTML, LATEX/PDF, manpages, epub
    * Automatisch bei jedem commit (http://msml.rtfd.org)
  * Einführung von Standards
    * Python -> Sphinx/Docutils
    * C++ -> Sphinx
  * Dokumentation der Kernfunktionalitäten

* Tutorial als Technical Report aufsetzen?
* Github Wiki aufräumen
* 

## Nebenläufige Projekte und Interdependenzen 

* Projekte ruhen
  * [restflow](http://github.com/CognitionGuidedSurgery/restflow)
  * [msml-wizard](http://github.com/CognitionGuidedSurgery/msml-wizard)
  * [msml-gui](http://github.com/CognitionGuidedSurgery/msml-gui)
* Neu kommt `msml-optimize`
  * Anforderungen/API
  * Anforderungen/ABI 
* UseCases für MSML  
* Webservices im SFB?
  * steht Schnittstelle und Benutzerauthentifizierung
* RDF und Logik
 

## Future and Beyond

* Erweiterbarkeit 
  * Private Funktionalität/Datenypen
  * CLI

* Neue Features oder Ideen
  * Exporter (Simulation) als regulären Operator
    * Simulationen können hintereinander/nebeneinander geschaltet werden
```
<simulate exporter="sofa" iterations="20" dt="0.05">
  <scene> ... </scene>
  <environment> ... </environment>
</simulate>
```
  * Besseres Typsystem:
    * Liste als *first-citizen* 
    * Casting
  * XML beibehalten/Python-Only?