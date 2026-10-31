# Info

Diese Sammlung enthält optimierte G-Code-Skripte für PrusaSlicer und OctoPrint. Die Skripte sind so aufeinander abgestimmt, dass sie ein materialschonendes Aufheizen garantieren (kein Tropfen der Düse) und den Drucker nach dem Druck oder einem Abbruch vollautomatisch und sicher abkühlen lassen.

---

### GCODE Scripts - Vor dem Start eines Druckjobs

- PrusaSlicer 
```gcode
;Start PrusaSlicer-gCode
G90 ; absolute coordinates
M83 ; extruder relative mode

; --- Nozzle auf Idle-Temp halten, damit nichts tropft ---
M104 S{is_nil(idle_temperature[0]) ? 150 : idle_temperature[0]}

; --- Bett vollständig aufheizen, bevor irgendwas passiert ---
M140 S{first_layer_bed_temperature[0]}
M190 S{first_layer_bed_temperature[0]} ; Warten bis Bett heiß ist

; --- Jetzt erst homing + leveling ---
G28 ; home all axes
G29 ; mesh bed leveling

; --- Nach dem Leveln Kopf wegfahren ---
G1 Z50 F240
G1 X2.0 Y10 F3000

; --- Jetzt erst Nozzle auf Drucktemperatur bringen ---
M104 S{first_layer_temperature[0]}
M109 S{first_layer_temperature[0]} ; warten bis Nozzle heiß ist

; --- Priming Line ---
G1 Z0.28 F240
G92 E0
G1 X2.0 Y140 E10 F1500
G1 X2.3 Y140 F5000
G92 E0
G1 X2.3 Y10 E10 F1200
G92 E0
;Ende PrusaSlicer-gCode
```

- Oktoprint `! Nur wenn ein Tuya SmartPlug, und die dazugehoreges plugin benutzt wird !`
```gcode
; --- Octoprint gCode
; SmartPlug "Drucker" einschalten
M80 Drucker
; 5 Sekunden warten Start
G4 S5
; --- Ende Octoprint gCode
```

---

### GCODE Scripts - Nach Vollendung eines Druckjobs

- PrusaSlicer 
```gcode
;Start PrusaSlicer-gCode
{if max_layer_z < max_print_height}G1 Z{z_offset+min(max_layer_z+2, max_print_height)} F600 ; Move print head up{endif}
G1 X5 Y{print_bed_max[1]*0.85} F{travel_speed*60} ; present print
{if max_layer_z < max_print_height-10}G1 Z{z_offset+min(max_layer_z+70, max_print_height-10)} F600 ; Move print head further up{endif}
{if max_layer_z < max_print_height*0.6}G1 Z{max_print_height*0.6} F600 ; Move print head further up{endif}
M140 S0 ; turn off heatbed
M104 S0 ; turn off temperature
M107 ; turn off fan
M84 X Y E ; disable motors
;Ende PrusaSlicer-gCode
```

- Oktoprint `! Nur wenn ein Tuya SmartPlug, und die dazugehoreges plugin benutzt wird !`
```gcode 
; --- Octoprint gCode Ende
; Warten, bis das Hotend (E0) auf 50°C oder darunter abgekühlt ist
M109 R50
; SmartPlug "Drucker" ausschalten
M81 Drucker
; --- Ende Octoprint gCode
```

---

### GCODE Scripts - Nach dem Abbruch eines Druckjobs

- PrusaSlicer 
```gcode```

- Oktoprint `! den bereich "Strom aus", Nur wenn ein Tuya SmartPlug, und die dazugehoreges plugin benutzt wird !`
```gcode
; --- Octoprint gCode Abbruch START ---

; --- Kopf anheben und Bett freigeben ---
G91 ; Relative Positionierung
G1 Z5 F600 ; Düse 5mm anheben
G90 ; Zurück zu absoluter Positionierung
G1 X5 Y200 F3000 ; Kopf nach links, Bett nach vorne fahren

; --- Heizungen und Lüfter ausschalten ---
{% snippet 'disable_hotends' %}
{% snippet 'disable_bed' %}
M106 S0 ; Bauteillüfter ausschalten

; --- Motoren komplett aus ---
M84 ; Alle Motoren stromlos schalten

; --- Intelligente Abkühlung ---
M109 R50 ; Aktiv warten, bis das Hotend sicher auf 50°C abgekühlt ist

; --- Strom aus ---
M81 Drucker ; SmartPlug "Drucker" ausschalten
; --- Ende Octoprint gCode ---
```