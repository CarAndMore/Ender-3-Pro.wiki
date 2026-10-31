* **Funktion:** Ein interaktiver Kalibrierungs-Assistent, der das manuelle Ausrichten (Leveln) der vier Bettschrauben mithilfe des BLTouch-Sensors extrem präzise und werkzeuglos ermöglicht. Im Vergleich zum ständigen Prüfen via OctoPrint *Bed Visualizer* spart dieser Ablauf enorm viel Zeit.

* **Bedienung:** 
  1. **Vorbereitung:** Nach dem Starten des Befehls heizt der Drucker das Heizbett automatisch auf eine Grundtemperatur von **40°C** auf, um die Wärmeausdehnung zu berücksichtigen. Anschließend führt er selbstständig ein **Auto Home (Homing XYZ)** durch.
  2. **Eck-Auswahl:** Danach öffnet sich das Menü `Select Origin`. Hier wählst du die gewünschte Ecke aus (z. B. `Front-Left`).
  3. **Messung:** Im folgenden Untermenü `Level Corners` siehst du den letzten gemessenen Wert (`Last value`). Ein Klick auf **`Measure`** fährt den Druckkopf exakt über diese Schraube und misst den aktuellen Abstand mit dem BLTouch.
  4. **Justierung:** 
     * Zeigt das Display einen **negativen Wert** (z. B. `-0.30`), steht das Bett dort zu hoch -> Die Rändelmutter muss **fester angezogen** werden.
     * Zeigt das Display einen **positiven Wert** (z. B. `0.10`), steht das Bett dort zu tief -> Die Rändelmutter muss **gelöst** werden.
  5. **Abschluss:** Sobald an der Schraube ein Wert von **`0.00`** erreicht ist, klickst du auf **`Done`** und wiederholst den Vorgang für die verbleibenden Ecken.

* **Wichtig:** Da sich das Drehen an einer Schraube immer minimal auf die gegenüberliegenden Ecken auswirkt, sollte nach dem ersten Durchgang unbedingt eine finale Kontrollrunde über alle vier Ecken gedreht werden, bis überall eine Abweichung von möglichst `0.00` steht!

***
*Hinweis: Diese Informationstexte wurden mit Hilfe einer künstlichen Intelligenz (KI) erstellt.*
