In *USERSCRIPTS\groupSettings.sqf* werden Einstellungen für alle spielbaren Gruppen festgelegt.

## Gruppeneinstellungen
Wir finden in dieser Datei zunächst ein leeres Array. In dieses Array können wir die Gruppeneinstellungen für unsere Spieler eintragen. Eingestellt werden Gruppenname, voreingestellter Shortrange Kanal und voreingestellter Longrange Kanal. Ist das Array leer, so werden keine Gruppennamen und Kanäle vergeben.Die hier verwendete Reihenfolge muss der Reihenfolge der Slotliste entsprechen. Benutzt eine Gruppe keine Longrange, so muss der Kanal trotzdem definiert sein. Achtung: Wie immer bei Arrays, kommt hinter dem letzten Eintrag kein Komma.

Syntax:

`[Gruppenname, Shortrange Kanal, Longrange Kanal]`

Beispiel:

```
//Gruppe 1 bekommt den Namen "Command", den Kanal 7 auf der Shortrange 
//und den Kanal 1 auf der Longrange voreingestellt.
[
  ["Command",7,1],
  ["Alpha",1,1],
  ["Alpha 1",2,1],
  ["Alpha 2",3,1],
  ["Bravo",4,1],
  ["Bravo 1",5,1],
  ["Bravo 2",6,1]
]
```

![](http://i.imgur.com/eFis4G5.png)

***

Weiter geht's mit der Auswahl der Loadouts.

[![](http://i.imgur.com/G0ZmvsF.png)](loadouts.sqf)
