# CLI 

* MSML in CLI wrappen:
  * Implementation: execute mitral valve example via /api/clisupport.py (#217) in a framework (e.g. MITK)
  * Discuss: Meta data for Workflows (Changes for CLI support) #226
  * Discuss: Provide CLI compatible script for each operator #180 (discuss if we need it) 
  * => Provide a good practice document: How to Wrap my MSML functionality for CLI
  * Bunny example hat funktioniert, Dokumentation noch einchecken
* CLIs in MSML einbinden
  * Implementation: example for MUP #216 (Add MSML example with 3D reconstruction plugged in as CLI via MUP) -Or demo of mup-niftyreg 
  * => Provide a good practice document: How integrate CLI modules into the MSML
* Wrapping of operators in CLI

# Fixes/Release

* Dokumentation zu Beispiel MUP
* Windows Version wiederherstellen #229 (Fehlerquellen identifizieren (#213, #195)
  * CPack aus windows config werfen, Pfade aufräumen, schauen was bei SWIG nicht geht) 
* Release (#219)

# XNAT
  * Provide a good practice document: How load/store data with SFB XNAT
  * Example use case (including MSML workflow with access to XNAT: load and store data)
  * read/use/write associated RDF data
  * Environment variables
  * Authentication


# Abaqus exporter / new mapper
  * FEBio exporter?
  * HiFlow3 exporter, Mitral valve version?
  * SOFA exporter enhancement / rewrite, contact model compatibility?
  * Extension handling?
  * Contact model in MSML?
  * Tutorial: How to write a new Mapper/exporter?

# Tutorials /Documentation
  *  Examples (XNAT, optimization, ...)
  *  Are done in context of the MedSim lecture
  *  Which tutorials?

# Paperplanung
  * Anwendungsorientiert (Markus)
  * Semantikorientiert, genereller Kontext (Stefan)

# MSML as an image / container
* VirtualBox image?
* Dockerimage available, how to distribute?
* MedKinfu?

# Verschiedenes
* Lizenzwechsel zu LGPL/AGPL, Grenze ?
* Autoren angeben
* MSML in SFB Demonstratoren
   * Workstation im SFB-NewTechIncubator, auf der dann eine MSML, sowie HiFlow3, SOFA, MITK, etc. installiert sind, und ein Xnat-Zugang eingerichtet ist, sodass wir dann Workflows/Pipelines in der MSML ablaufen lassen und deren Ergebnisse vorzeigen können? 

# Web

* Current components
   * Storage service (subset of webdav)
   * Authentication: Draft ready, partially coded, compare to JWT, domain concept
   * Nginx based installation
   * Docker based webservice, gunicorn based
   * Web forms (CLI2Web, MSML2Web)


# Future

* [ ] Proposal (rough sketch) über Action Description Logic (ADL, STRIPS, PDDL) für MSML
   * Erzeugen von Workflows zu Lösung einer Aufgabenstellung
   *  Parameteroptimierung über Maschinelles Lernen
   * Evtl. Bewertung von Workflowergebnissen zur Pflege von Heuristiken zur Verbesserung der Workflowerzeugung
   * -> "Problematisch" ist, dass dies in Richtung CognitiveApps aufgewertet werden kann *hust*. 

* [ ] Erweiterung des Typsystem für Listen 
   * Automatisches "Lifting" von Operatoren für einzelne Dateien auf Listen/Mengen
   * siehe letzten Github Issue (https://github.com/CognitionGuidedSurgery/msml/issues/227)
  
* [ ] Exporter als Operator / Mehrfache Exporter für ein Workflow
  * Vermutlich Erweiterung um Makro-Operatoren 
    * Makro-Operatoren bauen ihre Ein/Ausgabe-Slotw aufgrund der Informationen im Workflow. 

* [ ] Es gibt einen Entwurf von mir zur dezentralen Authentifizierung (dauth.tex)
  * JSON WEB TOKEN 

