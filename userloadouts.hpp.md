# SEITE IST NICHT AKTUELL!

In *USERSCRIPTS\userloadouts.hpp* können wir eigene Loadouts definieren, die dann in der [loadouts.sqf] auswählbar sind. Wenn man vorher nie [Klassen](https://community.bistudio.com/wiki/Class_Inheritance) benutzt hat, ist das nicht ganz einfach. Brauchen wir keine eigenen Loadouts, so können wir diese Seite komplett überspringen.

***

Im Ordner *loadouts* sind alle Loadouts für alle verfügbaren Parteien gespeichert.  
Im folgenden wird beispielhaft beschrieben, wie man ein *Polizei* Loadout erstellen kann. Alle verwendeten Namen können analog zu den Beispielen für die eigenen Loadouts frei gewählt werden.

## GRAD Loadout
Das verwendete Modul - **Gr**uppe **Ad**ler Loadout - ist ein klassenbasiertes Loadoutsystem, das von [Fusselwurm](https://github.com/Fusselwurm) auf Basis von [A3G Loadout](https://github.com/v-Arma/a3g-loadout) entwickelt wurde.
Die vollständige Dokumentation mit allen Details zum Loadoutsystem gibt es unter [github/gruppe-adler/grad-loadout](https://github.com/gruppe-adler/grad-loadout) auf Englisch. Wir beschäftigen uns auf dieser Seite aber zunächst nur mit unserem speziellen Anwendungsfall, nämlich Loadouts für unsere Mission zu erstellen.

## Vorarbeit
Im Order *loadouts* finden wir mehrere Dateien *TEMPLATE_XXX.hpp*. Um Blufor Loadouts zu erstellen, brauchen wir die Datei *TEMPLATE_BLU.hpp* - die anderen zwei Dateien sind für die anderen zwei Seiten zuständig. Diese Datei kopieren wir und nennen die Kopie um (z.B. *Police.hpp*). Weiterhin im Ordner *loadouts* öffnen wir jetzt die Datei *loadouts.hpp* und tragen in der Klasse *Loadouts* den gerade vergebenen Dateinamen ein (z.B. `#include "Police.hpp"`). Damit sind wir mit der Vorarbeit fertig und können die Datei speichern und schließen.

```
class Loadouts {
    baseDelay = 1;
    handleRadios = 1;

    #include "BW.hpp"
    #include "US.hpp"
    #include "RUS.hpp"
    #include "Rebels.hpp"
    #include "Police.hpp"
};
```

## Optionale Gegenstände
Jetzt öffnen wir unsere *Police.hpp* Datei und legen zunächst die optionalen Gegenstände fest, die der Benutzer des Loadouts über die [loadouts.sqf](https://github.com/gruppe-adler/CO_Template.VR/wiki/loadouts.sqf#zusatzoptionen) auswählen kann. Die Einträge *CLASSNAME* müssen durch die Klassennamen der gewählten Gegenstände ersetzt werden. Festgelegt werden:

|             |                  | 
|-------------|------------------| 
| NIGHTVISION |  Nachtsichtgerät | 
| LASERS      | Waffenlaser      | 
| GUNLIGHTS   | Waffenlampen     | 
| SUPPRESSORS | Schalldämpfer    | 

Es geht hier nicht darum, ob wir diese Gegenstände selbst verwenden wollen, sondern nur darum, dass wir sie der Vollständigkeit halber festlegen damit zumindest die Option gegeben ist.

Für Vanilla Nightvision würden wir also das Folgende schreiben:

```
#ifdef NIGHTVISION
  #define NVITEM "NVGoggles"
#else
  #define NVITEM ""
#endif
```

## Loadoutkürzel
In Zeile 26 verändern wir jetzt den Eintrag *LOADOUTNAME* zu einem Kürzel, das zu unserer Loadoutkategorie passt (z.B. Police). Dieser Name ist der, der in der [loadouts.sqf](https://github.com/gruppe-adler/CO_Template.VR/wiki/loadouts.sqf#parteien) von Benutzer ausgewählt wird.

```
class Police {
```

## AllPlayable
Direkt darunter finden wir die Klasse *AllPlayable*. In dieser Klasse ist festgelegt, welche Ausrüstung zunächst *alle* spielbaren Einheiten erhalten sollen. Die Klassennamen der einzelnen Gegenstände tragen wir zwischen den Anführungszeichen ein, oder lassen Sie leer, wenn dieser Typ Gegenstand nicht vergeben werden soll. Achtung, die großgeschriebenen Einträge *LLITEM, SUPPRESSORITEM, NVITEM* lassen wir unberührt.

|                          |                         | 
|--------------------------|-------------------------| 
| uniform                  | Uniform                 | 
| vest                     | Weste                   | 
| backpack                 | Rucksack                | 
| headgear                 | Helm / Hut              | 
| primaryWeapon            | Primärwaffe / Gewehr    | 
| primaryWeaponAttachments | Primärwaffen-Anbauteile | 
| handgunWeapon            | Sekundärwaffe / Pistole | 
| binoculars               | Fernglass               | 
| map                      | Karte                   | 
| compass                  | Kompass                 | 
| watch                    | Armbanduhr              | 
| gps                      | GPS                     | 
| radio                    | Funkgerät               | 

Beispiel:
```
  class AllPlayable {
    uniform = "ARC_GER_Flecktarn_Uniform";
    vest = "ARC_GER_Flecktarn_Plate_Carrier";
    ...
```

## Type
In der Klasse *Type* werden jetzt die Feinheiten für die einzelnen Soldatenklassen definiert. Jeder hier gelistete Einheitentyp hat bereits *alle* Gegenstände, die wir ihm in der *AllPlayable* Klasse gegeben haben. Weiterhin erben alle Einheiten vom normalen Rifleman *B_Soldier_F*. Das bedeutet alles, was wir dem Rifleman geben, erhalten auch alle anderen Einheiten sofern wir die Einträge nicht überschreiben.

Beispiel: Der Autorifleman überschreibt die Primärwaffe, die er aus der Klasse *AllPlayable* erbt, mit dem MG *arifle_SPAR_02_blk_F*. Außerdem überschreibt er den Rucksack, den er vom Rifleman erbt mit dem *ARC_GER_Backpack_Flecktarn*. Er hat aber weiterhin die gleiche Uniform, Weste, etc. wie alle anderen spielbaren Einheiten.
 
```
//Rifleman
class B_Soldier_F {
  backpack = "ARC_GER_Kitbag_compact_Flecktarn";
};

//Autorifleman
class B_soldier_AR_F: B_Soldier_F {
  primaryWeapon = "arifle_SPAR_02_blk_F";
  backpack = "ARC_GER_Backpack_Flecktarn";
};
```

## Rank
In der Klasse *Rank* wird Sonderloadout abhängig vom Rang der Einheit festgelegt. In den im Template enthaltenen Loadouts erhält hier der Rang der Zugführer, *Lieutenant*, eine Fieldcap statt dem normalen Helm, um ihn besser erkennen zu können. Wenn wir in unserem Loadout keine Extrawurst vergeben wollen, dann können wir diese Klasse einfach ignorieren.

## Gegenstände hinzufügen
In den Einträgen `addItemsToUniform`, `addItemsToVest` und `addItemsToBackpack` werden die Gegenstände definiert, die in das Inventar des jeweiligen Kleidungsstückes gesteckt werden. Über das Makro *LIST_N* können mehrere Gegenstände des gleichen Typs hinzugefügt werden. Achtung: Das Makro geht nur von 2 bis 20. Die Einträge werden durch Kommata getrennt. Hinter dem letzten Eintrag steht kein Komma.

Beispiel: Wir fügen dem Backpack eine Rauchgranate und 30 Bandagen hinzu.
```
addItemsToBackpack[] = {
  "SmokeShell",
  LIST_20("ACE_fieldDressing"),
  LIST_10("ACE_fieldDressing")
};
```


***

Jetzt schauen wir uns unser eigenes Init-Skript an.

[![](http://i.imgur.com/G0ZmvsF.png)](userInit.sqf)
