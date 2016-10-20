In *USERSCRIPTS\loadouts.sqf* wird das Standardloadout für die Spieler eingestellt.

## Parteien
Im den Einträgen `_loadoutFactionBlu`, `_loadoutFactionOpf` und `_loadoutFactionInd` am Anfang der Datei werden die Loadouts für alle Spielereinheiten von Blufor, Opfor und Independent festgelegt. Es können die folgenden Parteien ausgewählt werden:  
Beispiel: `_loadoutFactionBlu = "USOCP";`.

| Kürzel      |  Camo                  |
|-------------|------------------------|
| "BWFleck"   | Bundeswehr Flecktarn   |
| "BWTrop"    | Bundeswehr Tropentarn  |
| "USOCP"     | US Army OCP            |
| "USUCP"     | US Army UCP            |
| "USMPT"     | US Marines MARPAT      |
| "RUFlora"   | RUS MSV Flora          |
| "RUEMR"     | RUS MSV EMR-Summer     |
| "ModerateRebels" | halbzivile Rebellen |

Wenn ein Eintrag leer bleibt, werden für diese Seite keine Loadouts vergeben.  
Beispiel: `_loadoutFactionOpf = ""`

## Zusatzoptionen
Die darauf folgenden Einträge legen für die oben ausgewählte Partei zusätzliche Loadoutoptionen fest. Sie sind standardmäßig auskommentiert und damit ausgeschaltet. Um eine Option zu benutzen, müssen wir also die beiden Rückstriche entfernen. Beispiel: Ich möchte in meiner Mission Nightvision und Schalldämpfer benutzen. Ich ändere also

```
//#define NIGHTVISION
//#define GUNLIGHTS
//#define LASERS
//#define SUPPRESSORS
```
zu

```
#define NIGHTVISION
//#define GUNLIGHTS
//#define LASERS
#define SUPPRESSORS
```

## Eigene Loadouts
Eigene Loadouts können im Ordner *node_modules\grad-factions\factions* festgelegt werden - es ist allerdings etwas Vorwissen erforderlich. Mehr dazu auf der Seite [[eigene Loadouts]]. Neu erstellte Loadouts nehmen wir gerne ins Template auf, dann haben alle etwas davon.

***

Jetzt schauen wir uns unser eigenes Init-Skript an.

[![](http://i.imgur.com/G0ZmvsF.png)](userInit.sqf)
