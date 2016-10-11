In *USERSCRIPTS\groupNames.sqf* werden die dynamischen Gruppennamen festgelegt. Diese werden im Blue Force Tracking angezeigt.

## Gruppennamen
Wir finden in dieser Datei zunächst ein leeres Array. In dieses Array können wir die Gruppennamen für unsere Spieler eintragen. Die eingetragenen Gruppennamen werden auf alle spielbaren Gruppen angewandt (also auch auf KI-belegte Slots). Die Namen werden in der Reihenfolge wie die Gruppen in der Slotliste aufgeführt sind vergeben. 

Gibt es mehr Gruppen als Namen, so werden die Gruppen ohne Namen nicht im dynamische-Gruppen-System erstellt.  
Das Namen-Array wird für jede Seite von Anfang durchlaufen. Gibt es sechs Namen, zwei spielbare Blufor Gruppen und eine spielbare Opfor Gruppe, so heißen die erste Blufor Gruppe und die Opfor Gruppe gleich.

Beispiel:

```
[
  "Alpha",
  "Bravo",
  "Charlie",
  "Delta"
]
```

***

Weiter geht's mit der Auswahl der Loadouts.

[![](http://i.imgur.com/G0ZmvsF.png)](loadouts.sqf)