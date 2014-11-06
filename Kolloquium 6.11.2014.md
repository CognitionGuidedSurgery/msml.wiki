## Verschiedenes

* Mailingliste 
  * Viele Studenten sind nicht auf der Mailingliste eingetragen.
  * Eingreifende Änderungen sollten vorher abgestimmt werden.
 
## First Release of MSML

> Alexander verlässt in absehbarer Zeit die Entwicklung.

* Definition von festem Feature Packet
  * Beendigung von Änderung und Aufnahme von Features
  * Aufräumen von Operatoren
    * Operatoren Konventionen einführen (Name, Typen)
    * Behandlung von outfileName Parametern `stoll` 
    * Auslagerung der Operatoren in OperatorSet
  * Aufräumen von Elementen / Konventionen? 
  * MSML sollte unter win7 auch im Debug-Mode kompilieren. `stoll` 
  * AVCD Intergration, genereller Umgang mit externen Projekten:
    separates CMAKE-root, aber automatisches bauen 'Superbuild' `stoll` 
  * Es existiert ein [Milestone](https://github.com/CognitionGuidedSurgery/msml/milestones/Version%201.0) dafür entsprechende Issues sollten gekennzeichnet werden.

* Robustes Konzept für agile Entwicklung `stoll`
  * Feature-Freezes schwierig/unmöglich 
  * Tests zum sichern bestehender Funktionalität -> Testfälle definieren!
  * Kozept zum stabilisieren der Kernfunktionalität -> Examples ausbauen und als Testfälle nutzen
  * Branch oder Label Konzept für Releases 
  * `weigl`:  MSML muss referenzierbar sein aus Paper ("Beispiel wurde mit Version x.y erzeugt")
    * *Meinung:* Der Kern muss versioniert werden. Operatoren, Exporter getrennt versionieren?

* Parallelität
  * Anforderungen (Ebene, Datenstrukturen)
  * Aktueller Stand & Probleme: Logging
  * Schwerpunkt nach 1.0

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

* Tutorial Anwender / Developer, als Technical Report aufsetzen?
* Github Wiki aufräumen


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

* Erweiterbarkeit `stoll` 
  * Private Funktionalität/Datentypen, simulation environment
  * CLI ->nexport der XML-Datei zu dem CLI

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