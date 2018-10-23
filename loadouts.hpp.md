In *USER\loadouts.hpp* werden die Loadouts für die Vanilla Faktionen (NATO,CSAT,AAF) festgelegt. Die Loadouts werden sowohl auf Spieler, als auch auf KI angewandt, die Einheiten dieser Faktionen benutzen.

## Einstellungen

Einstellung       | Effekt
------------------|-----------------------------------------------
loadoutFactionBlu | String - Legt Loadouts für NATO Einheiten fest
loadoutFactionOpf | String - Legt Loadouts für CSAT Einheiten fest
loadoutFactionInd | String - Legt Loadouts für AAF Einheiten fest
loadoutFactionCiv | String - Legt Loadouts für Zivilisten fest (CIV_F)

### Beispiel
NATO Einheiten erhalten US OCP Loadouts, CSAT Einheiten sind irrelevant/unverändert, AAF Einheiten bekommen Bundeswehr Flecktarn Loadouts.

```sqf
loadoutFactionBlu = "USOCP";
loadoutFactionOpf = "";
loadoutFactionInd = "BWFleck";
```

## Verfügbare Loadouts

Die derzeit verfügbaren Loadouts sind hier nachzulesen:  
https://github.com/gruppe-adler/grad-factions#available-loadouts

Achtung, die Medicloadouts sind rangabhängig.  
Achtung, die grad-factions Loadouts sind nicht mit `loadoutFactionCiv` kompatibel.

## Zusatzoptionen
Die darauf folgenden Einträge legen für die oben ausgewählte Partei zusätzliche Loadoutoptionen fest. Sie sind standardmäßig auskommentiert und damit ausgeschaltet. Um eine Option zu benutzen, müssen wir also die beiden Schrägstriche entfernen.

### Beispiel
Ich möchte in meiner Mission Nightvision und Schalldämpfer benutzen. Ich ändere also

```sqf
//#define NIGHTVISION
//#define GUNLIGHTS
//#define LASERS
//#define SUPPRESSORS
```

zu

```sqf
#define NIGHTVISION
//#define GUNLIGHTS
//#define LASERS
#define SUPPRESSORS
```

## Loadouts auf andere Faktionen anwenden
Wie oben beschrieben werden die Loadouts nur auf NATO,CSAT und AAF angewandt. Unterfaktionen wie NATO-Pacific oder CSAT-Pacific bleiben unverändert.

Um trotzdem anderen Einheiten ein Loadout zu geben, müssen wir zunächst die Faktion unserer Einheiten herausfinden. Dazu platzieren wir im Editor eine Einheit der gewünschten Faktion (z.B. `CTRG >> Men (Pacific)`), und gehen über Rechtsklick auf *Find in Config Viewer*. Es öffnet sich der *Splendid Config Viewer* mit dem Config-Eintrag unserer Einheit. Wir scrollen runter zur Eigenschaft *faction*. Dort finden wir für unser Beispiel den Wert `BLU_CTRG_F`.

Dieser Faktion wollen wir jetzt unser Bundeswehrloadout zuweisen. Dafür wechseln wir in die [[userInit.sqf]] und fügen den Eintrag

```sqf
["BLU_CTRG_F", "BWFleck"] call GRAD_Loadout_fnc_FactionSetLoadout;
```

hinzu.
