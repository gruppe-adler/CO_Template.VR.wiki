In *USER\restrictedArsenal.hpp* werden die Gegenstände festgelegt, die in eingeschränkten virtuellen Arsenalen verfügbar sein sollen.

## Arsenal definieren
In dieser Datei können beliebig viele verschiedene Arsenalssortimente definiert werden. Ein Sortiment besteht immer aus einer Klasse, in der Listen von Gegenständen definiert sind, die dann in diesem Sortiment verfügbar sein werden. Der Klassenname des Sortiments ist hierbei egal.

| Eintrag   | Erklärung                                                                                             |
|:----------|:------------------------------------------------------------------------------------------------------|
| backpacks | Array - Liste aller verfügbaren Rucksäcke                                                             |
| items     | Array - Liste aller verfügbaren Inventargegenstände (Bandagen,Maptools,Toolkits,Ferngläser,Uhren,...) |
| magazines | Array - Liste aller verfügbaren Magazine, Hand- und Unterlaufgranaten, Chemlights, ...                |
| weapons   | Array - Liste aller verfügbaren Gewehre, Handfeuerwaffen und Launcher                                 |

### Beispiel

```sqf
class myRestrictedArsenalNumber5 {
    backpacks[] = {
        "B_AssaultPack_khk"
    };

    items[] = {
        "ItemGPS",
        "ItemCompass"
    };

    magazines[] = {
        "30Rnd_65x39_caseless_mag"
    };

    weapons[] = {
        "arifle_MX_F",
        "arifle_MX_SW_F"
    };
};
```

## Arsenalzugang anheften
Um ein definiertes Arsenal einem Objekt anzuheften benötigen wir die Funktion `grad_common_fnc_restrictedArsenal`.

### Syntax

`[Objekt,Sortiment] call grad_common_fnc_restrictedArsenal`

| Parameter | Erklärung                                                                                 |
|:----------|:------------------------------------------------------------------------------------------|
| Objekt    | Object - Das Objekt an dem das Virtual Arsenal aufgerufen werden können soll              |
| Sortiment | String - Der Klassenname des von uns definierten Sortiments, das hier verfügbar sein soll |

### Beispiel
Im Init-Feld eines Objektes würden wir schreiben:

```sqf
[this,"myRestrictedArsenalNumber5"] call grad_common_fnc_restrictedArsenal;
```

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
