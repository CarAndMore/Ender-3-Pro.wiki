Dieses Informationsmenü gibt eine Übersicht über die grundlegenden Identifikationsdaten, die Softwareversion und die Hardware-Bezeichnung des 3D-Druckers. Da es sich um eine reine Informationsseite handelt, können hier keine Werte verändert werden.

---

### Marlin (Firmware-Typ)

* **Funktion:** Zeigt den Namen des verwendeten Open-Source-Firmware-Projekts an, das auf dem Drucker-Mainboard läuft.

* **Wichtig:** Bestätigt dem Benutzer grundlegend, nach welchem Software-Standard das System arbeitet und G-Code-Befehle interpretiert.

***

### 2.0.9.1 (Firmware-Version)

* **Funktion:** Gibt die exakte Versionsnummer des installierten Marlin-Releases an.

* **Wichtig:** Eine essenzielle Information für die Fehlersuche und das Zusammenspiel mit Slicern oder Erweiterungen. Diese Version basiert auf dem Marlin 2.0.x-Zweig, der speziell für die Unterstützung moderner 32-Bit-Mainboards entwickelt wurde.

***

### 2021-06-27 (Release-Datum der Firmware-Basis)

* **Funktion:** Zeigt das offizielle Veröffentlichungsdatum dieses spezifischen Marlin-Software-Releases seitens der Entwickler-Community.

* **Wichtig:** Dieses Datum gibt an, wann der zugrundeliegende Quellcode von den Marlin-Entwicklern finalisiert wurde.

***

### Ender-3 Pro, BMG, BLTouch (Maschinen-Name)

* **Funktion:** Zeigt die im Quellcode über die Variable `CUSTOM_MACHINE_NAME` definierte Bezeichnung des Druckers an.

* **Wichtig:** Dient der schnellen Identifikation der aktivierten Hardware-Komponenten. Dieser String signalisiert, dass die Firmware speziell auf einen Creality Ender-3 Pro mit verbautem Bondtech BMG-Extruder (bzw. Klon) und einem automatischen BLTouch-Nivellierungssensor angepasst wurde.

***

### marlinfw.org (Hersteller-Webseite)

* **Funktion:** Verweist auf die offizielle Webseite des Marlin-Entwicklerteams.

* **Wichtig:** Dient als direkter Bezugsquellennachweis für Dokumentationen, den originalen Quellcode, G-Code-Referenzlisten und die weltweite Support-Community der Firmware.


***

### Extruders: 1 (Anzahl der Extruder)

* **Funktion:** Gibt die Gesamtzahl der in der Firmware konfigurierten und ansteuerbaren Extrudermotoren (Feeder) an.

* **Wichtig:** Bestätigt, dass das System für den Betrieb als Single-Extruder-Drucker eingerichtet ist. G-Code-Befehle für Mehrfarb- oder Multiextrusionssysteme (wie z. B. Werkzeugwechsel mit `T1`, `T2` etc.) werden von dieser Firmware ignoriert.

***

### Bilinear Leveling (Nivellierungs-Modus)

* **Funktion:** Zeigt das in der Firmware aktive Berechnungsverfahren für die automatische Bettnivellierung (ABL) an. In dieser Konfiguration ist das *Bilineare Bett-Leveling* aktiv.

* **Wichtig:** Informiert darüber, nach welcher Methode Marlin die Unebenheiten des Druckbetts korrigiert. Beim bilinearen Verfahren vermisst der Sensor ein vordefiniertes Messraster (z. B. 5x5 Punkte) und berechnet ein mathematisches Höhennetz (Mesh). Während des Drucks gleicht die Z-Achse diese Höhenunterschiede in Echtzeit dynamisch aus, um eine perfekte erste Schicht zu gewährleisten.

***
*Hinweis: Diese Informationstexte wurden mit Hilfe einer künstlichen Intelligenz (KI) erstellt.*
