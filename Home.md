# Main Menu

## Motion

### Info Screan (Zurück)
### Move Axis
#### (Motion)
#### Move X
#### Move Y
#### Move Z
#### Extruder

### Auto Home
### Bed Tramming
### Level Bed
### Disable Steppers

---

## Temperature

### Info Screan (Zurück)
 
### Nozzle: $0

### Bed: $0

### Fan Speed: $0

### Preheat PLA

#### Temperature  (Zurück)
#### Preheat PLA

#### Preheat PLA End

#### Preheat PLA Bed

### Preheat PETG

#### Temperature (Zurück)

#### Preheat PETG

#### Preheat PETG End

#### Preheat PETG Bed

### Cooldown

---

## Configuration

### Info Screan (Zurück)

### Advanced Settings

#### Configuration (Zurück)

#### Steps/mm
##### Advanced Settings (Zurück)
##### X Steps/mm
##### Y Steps/mm
##### Z Steps/mm
##### E Steps/mm

#### Acceleration
##### Advanced Settings (Zurück)
##### A-max X
##### A-max Y
##### A-max Z
##### A-max E
#####  A-retract
##### A-travel

#### Velocity
##### Advanced Settings (Zurück)
##### Vmax X
##### Vmax Y
##### Vmax Z
##### max E
##### Vmin
##### Vtravel

#### Jerk
##### Advanced Settings (Zurück)
##### Vx-jerk
##### Vy-jerk
##### Vz-jerk
##### Ve-jerk

#### Linear Advance
##### Advanced Settings (Zurück)
##### K-Factor: 0.22

#### Temperature
 
##### Temperature (Zurück)
##### PID Autotune E1
Startet das automatische Einmessen der Heizwerte für die Düse (Hotend), um Temperaturschwankungen beim Drucken zu verhindern.

<details>
<summary>🔍 <b>Mehr Infos</b></summary>

`[Configuration / Advanced Settings / Temperature / PID Autotune E1]`

**Anzeige auf dem Display:** `PID Autotune E1   [190]`

* **Bedienung:** Ein Klick auf den Eintrag öffnet ein kleines Unterfenster, in dem du die gewünschte Zieltemperatur (z. B. deine Haupt-Drucktemperatur für PLA oder PETG) über das Drehrad einstellen kannst. Ein weiterer Klick startet den Prozess.
* **Dauer:** Der Vorgang läuft vollautomatisch im Hintergrund und dauert zwischen 5 und 10 Minuten. Der Drucker heizt dabei mehrmals auf und kühlt wieder ab.
* **Wichtig:** Nach erfolgreichem Abschluss musst du unbedingt zurück ins Hauptmenü der `Configuration` gehen und den Befehl `Store Settings` ausführen, da die Werte sonst beim Ausschalten des Druckers verloren gehen!
</details>

##### PID Autotune Bed
Startet das automatische Einmessen der Heizwerte für das Heizbett, um eine konstante Betttemperatur zu halten und wellige Oberflächen im Druck zu vermeiden.

<details>
<summary>🔍 <b>Mehr Infos</b></summary>

`[Configuration / Advanced Settings / Temperature / PID Autotune Bed]`

**Anzeige auf dem Display:** `PID Autotune Bed   [60]`

* **Bedienung:** Ein Klick auf den Eintrag öffnet ein kleines Unterfenster, in dem du die gewünschte Zieltemperatur (z. B. deine Standard-Betttemperatur von 60°C für PLA oder 75°C für PETG) über das Drehrad einstellst. Ein weiterer Klick startet den Prozess.
* **Dauer:** Das Tuning des Betts dauert aufgrund der großen Masse etwas länger als bei der Düse. Der Vorgang läuft vollautomatisch im Hintergrund und nimmt etwa 10 bis 15 Minuten in Anspruch.
* **Wichtig:** Sobald das Display wieder normal lesbar ist, wurden die neuen Werte berechnet. Gehe danach im Menü zurück auf `Configuration` und wähle `Store Settings`, um die Werte dauerhaft im EEPROM des Druckers zu sichern!
</details>

### Probe Z-Offset

### Store Settings
### Load Settings
### Restore Defaults
---

## Change Filament

### Info Screan (Zurück)

### Change Filament

### Load Filament

### Unload Filament
---

## About Printer

### Info Screan (Zurück)

### Printer Info
Zeigt allgemeine Software-Informationen deines 3D-Druckers an.

<details>
<summary>🔍 <b>Mehr Infos</b></summary>

`[About Printer / Printer Info]`

**Anzeige auf dem Display:** `Printer Info`

* **Inhalt:** Hier siehst du die aktuell installierte Marlin-Firmware-Version (**Marlin 2.0.9.1**), das Kompilierungsdatum sowie die offizielle Website des Marlin-Projekts. Dies hilft dir zu überprüfen, ob das Flashen einer neuen Firmware-Version erfolgreich war.
</details>

### Board Info
Gibt Auskunft über die elektronischen und hardwareseitigen Eigenschaften des verbauten Steuerungselements.

<details>
<summary>🔍 <b>Mehr Infos</b></summary>

`[About Printer / Board Info]`

**Anzeige auf dem Display:** `Board Info`

* **Inhalt:** Zeigt die Details zum installierten **Creality v4.2.2 Mainboard** und dem **GigaDevice GD32F303-RET6** Hauptprozessor (CPU) an, für den diese spezifische Firmware optimiert und angepasst wurde.
</details>

---

## Change Media

## Print fom Media