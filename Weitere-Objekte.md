In der Vorlage sind noch einige weitere Objekte vorplatziert, die wir für unsere Mission benutzen können. Die hier aufgeführten Objekte können mit `Strg+C` und `Strg+V` beliebig häufig kopiert und beliebig verschoben werden. Benötigen wir sie nicht, können wir sie auch problemlos löschen.

## Virtual Arsenal Kiste
Die Virtual Arsenal (VA) Kiste erlaubt es den Spielern, das virtuelle Arsenal zu öffnen und ihre Ausrüstung frei zu ändern. Welches Objekt hier verwendet wird ist egal. Wenn wir die Kiste doppelklicken finden wir im Feld *Init* eine Zeile Code:

`0 = ["AmmoboxInit",[this,true]] spawn BIS_fnc_arsenal;`

Diesen Code können wir in das Init-Feld jedes beliebigen Objektes kopieren und machen es damit zu einem VA Zugangspunkt.

![](http://i.imgur.com/0BRUicd.png)

## Eingeschränktes Virtual Arsenal
Ein Virtual Arsenal Zugangspunkt mit Whitelist, in der alle Gegenstände aufgezählt werden müssen, die in diesem Arsenal verfügbar sein sollen. Die Funktion der Whitelist wird auf der Seite [[limitedArsenalItems.sqf]] erklärt. Den Code aus dem Init-Feld können wir erneut in jedes beliebige Objekt kopieren:

`0 = [this] execVM "helpers\limitedArsenal.sqf"`

***

Schauen wir uns jetzt die Tasks und Trigger an.

[![](http://i.imgur.com/G0ZmvsF.png)](Tasks und Trigger)