In *USERSCRIPTS\groupSettings.sqf* werden Einstellungen für alle spielbaren Gruppen festgelegt.

## Gruppeneinstellungen
Wir finden in dieser Datei zunächst ein leeres Array. In dieses Array können wir die Gruppeneinstellungen für unsere Spieler eintragen. Eingestellt werden Gruppenname, voreingestellter Shortrange Kanal und voreingestellter Longrange Kanal. Ist das Array leer, so werden keine Gruppennamen und Kanäle vergeben. Die hier verwendete Reihenfolge muss der Reihenfolge der Slotliste entsprechen. Benutzt eine Gruppe keine Longrange, so muss der Kanal trotzdem definiert sein. Achtung: Wie immer bei Arrays, kommt hinter dem letzten Eintrag kein Komma.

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

## Weitere Möglichkeiten
Falls uns die oben beschriebenen Einstellungen nicht detailliert genug sind, gibt es ein paar optionale Parameter, die wir einer Gruppe zuweisen können. Dafür müssen wir dort, wo oben die Kanalnummer steht, ein Array aufmachen. (Gilt sowohl für Shortrange, als auch für Longrange). In dieses Array tragen wir die folgenden Einstellungen ein:

`[Kanalnummer, Kanalnummer Zweitkanals, Zweitkanal nur Gruppenführer,[gruppenspezifische Frequenzen]]`

`Kanalnummer` - legt den voreingestellten Kanal fest.

`Kanalnummer Zweitkanal` - legt den voreingestellten Zweitkanal fest. Wenn kein Zweitkanal voreingestellt werden soll, können wir hier eine -1 eingeben.

`Zweitkanal nur Gruppenführer` - legt fest, ob nur der Gruppenführer den Zweitkanal voreingestellt bekommen soll.

`gruppenspezifische Frequenzen` - Legt Frequenzen für diese Gruppe fest, die die in [[radiosettings.sqf]] festgelegten Frequenzen überschreiben. Soll eine Frequenz nicht überschrieben werden, so können wir eine -1 eingeben. Es müssen nicht alle Kanäle definiert sein. Beispiel: `[-1,-1,99.5]` würde nur den dritten Kanal auf 99.5 MHz voreinstellen.

Beispiel:
```
[
  ["Command",7,1],
  ["Alpha",[1,2,true,[-1,117]],1],
  ["Bravo",4,[1,-1,false,[37.5,37.6,-1,37.8]]]
]
```

Dem Gruppenführer der Gruppe Alpha wird hier also auf der Shortrange der Kanal 2 auf 117 MHz als Zweitkanal voreingestellt.
Der Gruppe Bravo wird auf der Longrange zwar kein Zweitkanal voreingestellt, allerdings werden die Kanäle 1, 2 und 4 auf 37.5, 37.6 und 37.8 MHz eingestellt.

***

Weiter geht's mit der Auswahl der Loadouts.

[![](http://i.imgur.com/G0ZmvsF.png)](loadouts.sqf)
