# Main Menu


## Motion

 • (Main)

 • Move Axis

  - (Motion)

  - Move X

  - Move Y

  - Move Z

  - Extruder

• Auto Home

• Level Bed

• Bed Tramming

• Disable Steppers

## Temperature

 • (Main)

 • Nozzle: $0

 • Bed: $0

 • Fan Speed: $0

 • Preheat PLA

  - (Temperature)

  - Preheat PLA

  - Preheat PLA End

  - Preheat PLA Bed

  - Preheat PLA

 • Preheat PETG

  - (Temperature)

  - Preheat PETG

  - Preheat PETG End

  - Preheat PETG Bed

 • Cooldown

## Configuration

 ### Advanced Settings

  #### Temperature

  <details>
<summary> - <b>PID Autotune E1</b></summary>
[Configuration / Advanced Settings / Temperature / PID Autotune E1]

**Anzeige auf dem Display:** `PID Autotune E1   [190]`

* **Funktion:** Startet das automatische Einmessen der Heizwerte für die Düse (Hotend), um Temperaturschwankungen beim Drucken zu verhindern.
* **Bedienung:** Ein Klick auf den Eintrag öffnet ein kleines Unterfenster, in dem du die gewünschte Zieltemperatur (z. B. deine Haupt-Drucktemperatur für PLA oder PETG) über das Drehrad einstellen kannst. Ein weiterer Klick startet den Prozess.
* **Dauer:** Der Vorgang läuft vollautomatisch im Hintergrund und dauert zwischen 5 und 10 Minuten. Der Drucker heizt dabei mehrmals auf und kühlt wieder ab.
* **Wichtig:** Nach erfolgreichem Abschluss musst du unbedingt zurück ins Hauptmenü der `Configuration` gehen und den Befehl `Store Settings` ausführen, da die Werte sonst beim Ausschalten des Druckers verloren gehen!
</details>

  <details>
<summary> - <b>PID Autotune Bed</b></summary>
[Configuration / Advanced Settings / Temperature / PID Autotune Bed]

**Anzeige auf dem Display:** `PID Autotune Bed `

* **Funktion:** Startet das automatische Einmessen der Heizwerte für das Heizbett, um eine konstante Betttemperatur zu halten und wellige Oberflächen im Druck zu vermeiden.
* **Bedienung:** Ein Klick auf den Eintrag öffnet ein kleines Unterfenster, in dem du die gewünschte Zieltemperatur (z. B. deine Standard-Betttemperatur von 60°C für PLA oder 75°C für PETG) über das Drehrad einstellst. Ein weiterer Klick startet den Prozess.
* **Dauer:** Das Tuning des Betts dauert aufgrund der großen Masse etwas länger als bei der Düse. Der Vorgang läuft vollautomatisch im Hintergrund und nimmt etwa 10 bis 15 Minuten in Anspruch.
* **Wichtig:** Sobald das Display wieder normal lesbar ist, wurden die neuen Werte berechnet. Gehe danach im Menü zurück auf `Configuration` und wähle `Store Settings`, um die Werte dauerhaft im EEPROM des Druckers zu sichern!

</details>

## About Printer

 • (Main)

 <details>
<summary> • <b>Printer Info</b></summary>
[About Printer / Printer Info]

**Anzeige auf dem Display:** `Printer Info`

* **Funktion:** Zeigt allgemeine Software-Informationen deines 3D-Druckers an.
* **Inhalt:** Hier siehst du die aktuell installierte Marlin-Firmware-Version (**Marlin 2.0.9.1**), das Kompilierungsdatum sowie die offizielle Website des Marlin-Projekts. Dies hilft dir zu überprüfen, ob das Flashen einer neuen Firmware-Version erfolgreich war.
</details>

<details>
<summary> • <b>Board Info</b></summary>
[About Printer / Board Info]

**Anzeige auf dem Display:** `Board Info`

* **Funktion:** Gibt Auskunft über die elektronischen und hardwareseitigen Eigenschaften des verbauten Steuerungselements.
* **Inhalt:** Zeigt die Details zum installierten **Creality v4.2.2 Mainboard** und dem **GigaDevice GD32F303-RET6** Hauptprozessor (CPU) an, für den diese spezifische Firmware optimiert und angepasst wurde.
</details>