In USERSCRIPTS\limitedArsenalItems.sqf werden die Gegenstände festgelegt, die im eingeschränkten virtuellen Arsenal verfügbar sein sollen. Wenn wir in unserer Mission kein virtuelles Arsenal verwenden möchten, können wir diese Seite komplett überspringen und die bereits in der Datei vorhandenen Einträge ignorieren.

Wie man das Virtual Arsenal einem Objekt anheftet, sehen wir später auf der Seite [[weitere Objekte]].

## Whitelist
Wie wir sehen sind die Gegenstände in vier Kategorien aufgeteilt: `_backpacks`, `_items`, `_magazines` und `_weapons`. In diese Kategorien werden jetzt die Klassennamen der Gegenstände eingetragen, die unsere Spieler im Virtuellen Arsenal auswählen können. Dabei ist es wichtig, dass sie in der *richtigen* Kategorie eingefügt werden. Backpacks sind Rucksäche. Magazine sind Magazine, Unterlaufgranaten und alle werfbaren Gegenstände (Granaten, Chemlights, ...). Waffen sind Primärwaffen, Sekundärwaffen und Launcher. Items sind alles andere (auch Waffenanbauteile).

Beispiel:

```
_backpacks = [
  "B_AssaultPack_khk"
];

_items = [
  "ItemGPS",
  "ItemCompass"
];

_magazines = [
  "30Rnd_65x39_caseless_mag"
];

_weapons = [
  "arifle_MX_F",
  "arifle_MX_SW_F"
];
```

## Klassenspezifische Whitelist
Weiter unten sehen wir die klassenspezifische Whitelist. Hier können wir Gegenstände eintragen, die nur Spieler der passenden Rolle auswählen können. Alles was wir beispielsweise unter Rifleman eintragen, können später nur Schützen im Arsenal auswählen.

Falls wir eine nichtgelistete Rolle hinzufügen wollen, übernehmen wir die Syntax des Riflemans und ändern in der Zeile `case ("B_Soldier_F"): {` das `B_Soldier_F` zum Klassennamen unserer neuen Rolle. Um den Klassennamen einer Einheit rauszufinden, kann man im Eden Editor auf die Einheit rechtsklicken, auf *Log* gehen und *Log Classes to Clipboard* auswählen.


## Klassennamen der Gegenstände herausfinden
Über einen kleinen Umweg können wir uns sparen, sämtliche Klassennamen aller Gegenstände rauszusuchen:  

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
