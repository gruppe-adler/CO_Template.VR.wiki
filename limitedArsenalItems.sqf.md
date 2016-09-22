In USERSCRIPTS\limitedArsenalItems.sqf werden die Gegenstände festgelegt, die im eingeschränkten virtuellen Arsenal verfügbar sein sollen. Wenn wir in unserer Mission kein virtuelles Arsenal verwenden möchten, können wir diese Seite komplett überspringen und die bereits in der Datei vorhandenen Einträge ignorieren.

Wie man das Virtual Arsenal einem Objekt anheftet, sehen wir später auf der Seite [[weitere Objekte]].

## Gegenstände hinzufügen
Wie wir sehen sind die Gegenstände in vier Kategorien aufgeteilt: `_backpacks`, `_items`, `_magazines` und `_weapons`. Nach dem Schema der vorhandenen Gegenstände können wir nun weitere hinzufügen. Dabei ist es wichtig, dass sie in der richtigen Kategorie eingefügt werden. Über einen kleinen Umweg können wir uns sparen, sämtliche Klassennamen aller Gegenstände rauszusuchen:  

***
Zunächst spawnen wir uns mit Zeus ein beliebiges Objekt mit Inventar, zum Beispiel *Metal Case (Large)*.

![](http://i.imgur.com/cJGdffr.png)

***
Dann gehen wir auf *Module --> Arsenal --> Add full*, und setzen das Modul auf unserer Kiste ab. Damit können wir als Spieler an der Kiste ein uneingeschränktes Arsenal öffnen. Jetzt können wir das Zeus Interface schließen.

![](http://i.imgur.com/agDv8IG.png)

***
Aus dem Arsenal holen wir uns jetzt alles, was den Spielern später im eingeschränkten Arsenal zur Verfügung stehen soll und stecken es in das Inventar der Kiste. Sobald wir zufrieden sind, wechseln wir wieder in den Zeus, wählen *Module --> Arsenal --> Copy to Clipboard* und setzen es auf der Kiste ab.

![](http://i.imgur.com/lxfuNtR.png)

***
Daraufhin wird uns ein Array ausgegeben, aus dem wir alle Items, sortiert nach Kategorie, entnehmen können. Wichtig sind aus den Zeilen 5,6,7,8 die Klassennamen in den ersten, inneren eckigen Klammern. Für die Items nehmen wir also beispielsweise `"ItemCompass", "ItemGPS"` und fügen sie hier in unserer Datei ein: `_items = [HIER EINFÜGEN];`.

```
[["%ALL"],
["%ALL"],
["%ALL"],
["%ALL"],
[["ARC_GER_Backpack_compact_Flecktarn"],[1]],  //Backpacks
[["ItemCompass", "ItemGPS"],[1]],              //Items
[["11Rnd_45ACP_Mag"],[1]],                     //Magazine
[["hgun_Pistol_heavy_01_F"],[1]]]              //Waffen
```

***

Weiter geht's mit den Einstellungen für die persönliche Ausrüstung.

[![](http://i.imgur.com/G0ZmvsF.png)](customGear.hpp)