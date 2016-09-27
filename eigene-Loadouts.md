Im Ordner *loadouts* sind alle Loadouts für alle verfügbaren Parteien gespeichert.  
Im folgenden wird beispielhaft beschrieben, wie man ein *Polizei* Loadout erstellen kann. Alle verwendeten Namen können analog zu den Beispielen für die eigenen Loadouts frei gewählt werden.

## GRAD Loadout
Das verwendete Modul - **Gr**uppe **Ad**ler Loadout - ist ein klassenbasiertes Loadoutsystem, das von [Fusselwurm](https://github.com/Fusselwurm) auf Basis von [A3G Loadout](https://github.com/v-Arma/a3g-loadout) entwickelt wurde.
Die vollständige Dokumentation mit allen Details zum Loadoutsystem gibt es unter [github/gruppe-adler/grad-loadout](https://github.com/gruppe-adler/grad-loadout) auf Englisch. Wir beschäftigen uns auf dieser Seite aber zunächst nur mit unserem speziellen Anwendungsfall, nämlich Loadouts für unsere Mission zu erstellen.

## Vorarbeit
Im Order *loadouts* finden wir eine Datei namens *TEMPLATE.hpp*. Diese Datei kopieren wir und nennen die Kopie um (z.B. *Police.hpp*). Weiterhin im Ordner *loadouts* öffnen wir jetzt die Datei *loadouts.hpp* und tragen in der Klasse *Loadouts* den gerade vergebenen Dateinamen ein (z.B. `#include "Police.hpp"`). Damit sind wir mit der Vorarbeit fertig und können die Datei speichern und schließen.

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
