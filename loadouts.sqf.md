In *USERSCRIPTS\loadouts.sqf* wird das Standardloadout für die Spieler eingestellt.

## Parteien
Im Eintrag `_loadoutFaction` am Anfang der Datei kann eine der folgenden Parteien ausgewählt werden:  
Beispiel: `_loadoutFaction = "USOCP";`.

| Kürzel      |  Camo                  |  Einheiten-Kategorie |
|-------------|------------------------|----------------------|
| "BWFleck"   | Bundeswehr Flecktarn   | NATO                 |
| "BWTrop"    | Bundeswehr Tropentarn  | NATO                 |
| "USOCP"     | US Army OCP            | NATO                 |
| "USUCP"     | US Army UCP            | NATO                 |
| "USMPT"     | US Marines MARPAT      | NATO                 |
| "RUFlora"   | RUS MSV Flora          | CSAT                 |
| "RUEMR"     | RUS MSV EMR-Summer     | CSAT                 |
| "ModerateRebels" | halbzivile Rebellen | AAF |

Um keine Loadouts zu vergeben, muss der Text zwischen den Anführungszeichen gelöscht werden.  
Beispiel: `_loadoutFaction = "";`.  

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
Eigene Loadouts können im Ordner *loadouts* festgelegt werden - es ist allerdings etwas Vorwissen erforderlich. Mehr dazu auf der Seite [[eigene Loadouts]]. Neu erstellte Loadouts nehmen wir gerne ins Template auf, dann haben alle etwas davon.

***

Jetzt schauen wir uns unser eigenes Init-Skript an.

[![](http://i.imgur.com/G0ZmvsF.png)](userInit.sqf)