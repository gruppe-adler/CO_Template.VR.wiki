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

## Einheiten
Um Standardloadouts zu erhalten müssen im Editor Vanillaeinheiten platziert werden, oder die vorplatzierten Einheiten genutzt werden. Dabei sind die folgenden Kategorien zu verwenden:  

* Blufor:         NATO >> Men
* Opfor:          CSAT >> Men
* Independent:    AAF >> Men

Von den angegebenen Kategorien haben die folgenden Einheiten ein Standardloadout:

| Englisch:                                  | Deutsch:                                           | Funktion:                               |
|--------------------------------------------|----------------------------------------------------|-----------------------------------------|
| Asst. Autorifleman                         | Zweiter Automatik Schütze                          | Munitionsträger für LMG                 |
| Asst. Gunner (HMG/GMG)                     | Zweiter Schütze (Mk30/GMG)                         | Munitionsträger für MMG                 |
| Asst. Missile Specialist (AA)              | Zweiter Raketenspezialist (Luftabwehr)             | Munitionsträger für Luftabwehrschütze   |
| Asst. Missile Specialist (AT)              | Zweiter Raketenspezialist (Panzerabwehr)           | Munitionsträger für Panzerabwehrschütze |
| Autorifleman                               | Automatik-Schütze                                  | LMG Schütze                             |
| Combat Life Saver                          | Sanitäter                                          | Sanitäter                               |
| Explosive Specialist                       | Sprengmeister                                      | Sprengmeister                           |
| Grenadier                                  | Grenadier                                          | Grenadier                               |
| Heavy Gunner                               | Schwerer Schütze                                   | MMG Schütze                             |
| Marksman                                   | Scharfschütze (nicht DLC)                          | Gruppenscharfschütze (DMR)              |
| Missile Specialist (AA)                    | Raketenspezialist (Luftabwehr)                     | Luftabwehrschütze                       |
| Missile Specialist (AT)                    | Raketenspezialist (Panzerabwehr)                   | Panzerabwehrschütze                     |
| Repair Specialist                          | Reparaturspezialist                                | Reparaturspezialist                     |
| Rifleman                                   | Schütze                                            | Schütze                                 |
| Rifleman (AT)                              | Schütze (Panzerabwehr)                             | Schütze mit leichter AT-Waffe           |
| Squad Leader                               | Truppführer                                        | Truppführer                             |
| Team Leader                                | Teamleader                                         | Gruppenführer und Zugführer             |

Das bedeutet, um einen Sprengmeister mit US Army OCP Loadout als Spielerslot zur Verfügung zu stellen, platziere ich im Editor aus der Kategorie *NATO >> Men* einen *Explosive Specialist*, nachdem ich `_loadoutFaction = "USOCP";` festgelegt habe.  

## Eigene Loadouts
Eigene Loadouts können im Ordner *loadouts* festgelegt werden. Die Dokumentation zum Loadoutsystem gibt es unter [github/gruppe-adler/grad-loadout](https://github.com/gruppe-adler/grad-loadout). Neu erstellte Loadouts nehmen wir gerne ins Template auf, dann haben alle etwas davon.

***

Jetzt geht's im Missionseditor im Spiel weiter.

[![](http://i.imgur.com/G0ZmvsF.png)](Editor)