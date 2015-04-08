# CLI 

* MSML in CLI wrappen:
  * Implementation: execute mitral valve example via /api/clisupport.py (#217) in a framework (e.g. MITK)
  * Discuss: Meta data for Workflows (Changes for CLI support) #226
  * Discuss: Provide CLI compatible script for each operator #180 (discuss if we need it) => Provide a good practice document: How to Wrap my MSML functionality for CLI
* CLIs in MSML einbinden
  * Implementation: example for MUP #216 (Add MSML example with 3D reconstruction plugged in as CLI via MUP) -Or demo of mup-niftyreg 
  * => Provide a good practice document: How integrate CLI modules into the MSML

* Erstes Beispiel mit CLI in MITK hat funktioniert (Bunny)
   * Fuckup war bei mir die Mischung aus compilierten 12.04 und 14.04 Distro mit Python-Abhängigkeiten
   * Ich habe den wirklichen Vorteil noch nicht verstanden. 
   * Für eine bessere Generierung fehlen Metadaten für Variablen

# Fixes/Release

* Windows Version wiederherstellen #229 (Fehlerquellen identifizieren (#213, #195)
  * CPack aus windows config werfen, Pfade aufräumen, schauen was bei SWIG nicht geht) -Release (#219)

# XNAT
  * Provide a good practice document: How load/store data with SFB XNAT

# Web

* Bei Webservices gibt es soweit stillstand. 
  * Docker Container funktionieren, allgemeiner Standard/Repository fehlt
  * Medkinfu ist ein bisschen komplizierter zu Dockerizieren, (NVIDIA Grafikkarten-Treiber) 
    * Abhängigkeiten achen dort 2 GB aus.
 

# Future

* [ ] Proposal (rough sketch) über Action Description Logic (ADL, STRIPS, PDDL) für MSML
   * Erzeugen von Workflows zu Lösung einer Aufgabenstellung
   *  Parameteroptimierung über Maschinelles Lernen
   * Evtl. Bewertung von Workflowergebnissen zur Pflege von Heuristiken zur Verbesserung der Workflowerzeugung
   * -> "Problematisch" ist, dass dies in Richtung CognitiveApps aufgewertet werden kann *hust*. 

* [ ] Erweiterung des Typsystem für Listen 
   * Automatisches "Lifting" von Operatoren für einzelne Dateien auf Listen/Mengen
   * siehe letzten Github Issue (https://github.com/CognitionGuidedSurgery/msml/issues/227)
  
* [ ] Mehrfache Exporter für ein Workflow
  * Vermutlich Erweiterung um Makro-Operatoren 
    * Makro-Operatoren bauen ihre Ein/Ausgabe-Slotw aufgrund der Informationen im Workflow. 

* [ ] Es gibt einen Entwurf von mir zur dezentralen Authentifizierung (dauth.tex)
  * JSON WEB TOKEN 

