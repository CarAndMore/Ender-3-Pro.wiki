* **Funktion:** Startet das automatische Vermessen des Druckbetts (G29) mittels des BLTouch/CR-Touch-Sensors, um Unebenheiten in der Bettoberfläche digital auszugleichen.

* **Bedienung:** Ein Klick auf den Eintrag lässt den Drucker ein vordefiniertes Messraster (in dieser Firmware 5x5 Punkte) abfahren. An jedem Punkt misst der Sensor die exakte Höhe und erstellt im RAM ein digitales Höhenprofil (Mesh).

* **Wichtig:** Der Ausgleich im Hintergrund funktioniert nur, wenn das automatische Leveling aktiv ist. Nach dem erfolgreichen Vermessen müssen die erstellten Korrekturdaten im Menü unbedingt über `Store Settings` festgeschrieben werden, damit das Profil im EEPROM gesichert bleibt!

***
*Hinweis: Diese Informationstexte wurden mit Hilfe einer künstlichen Intelligenz (KI) erstellt.*
