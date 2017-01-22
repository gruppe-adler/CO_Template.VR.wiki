In *USERSCRIPTS\radioSettings.sqf* werden Funkfrequenzen und Kanalnamen festgelegt.

## Frequenzen
Im ersten Array werden die Shortrange Frequenzen, im zweiten die Longrange Frequenzen festgelegt. Frequenzen werden als Zahlen mit maximal einer Nachkommastelle gelistet. Als Dezimaltrennzeichen wird der Punkt `.` verwendet.

Shortrange Frequenzen können zwischen 30 und 512 liegen.

Longrange Frequenzen können zwischen 30 und 87 liegen.

## Kanalnamen auf der Karte
Den eingestellten Frequenzen können Kanalnamen gegeben werden. Um einen Kanalnamen zu vergeben, wird statt der Frequenz (Beispiel: `50`) ein Array mit Frequenz und Kanalnamen eingetragen (Beispiel: `[50, "Offtopic-Kanal"]`). Wird ein Kanalname vergeben, so wird dieser bei Spielstart oben rechts neben der Karte als Marker erstellt. Um diese Position zu verändern können wir einen Marker vom Tpy "leer" erstellen und ihm den Variablennamen `radiofrequencies` geben. Die Position des Markers wird dann statt des Kartenrandes verwendet.

## Weitere Kanäle
Es werden nur die ersten 8 Shortrange und die ersten 9 Longrange Frequenzen voreingestellt. Es können aber trotzdem mehr als 8 bzw. 9 Frequenzen festgelegt werden. Das ist dann nützlich, wenn man einige zusätzliche Funkkanäle am Kartenrand stehen haben will.

Beispiel:

```
[
  [50, "Gruppenkanal Alpha"],    //Funkkanal 1
  [60, "Truppkanal Alpha 1"],    //Funkkanal 2
  [70, "Truppkanal Alpha 2"],    //Funkkanal 3
  [80, "Gruppenkanal Bravo"],    //...
  [90, "Truppkanal Bravo 1"],
  [100, "Truppkanal Bravo 2"],
  110,
  120
]
```

Im Spiel sieht das ganze dann so aus:

![](http://i.imgur.com/eFis4G5.png)

***

Weiter geht's mit den Gruppennamen.

[![](http://i.imgur.com/G0ZmvsF.png)](groupSettings.sqf)
