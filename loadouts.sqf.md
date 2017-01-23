In *USERSCRIPTS\loadouts.sqf* wird das Standardloadout für die Spieler eingestellt.

## Parteien
Im den Einträgen `_loadoutFactionBlu`, `_loadoutFactionOpf` und `_loadoutFactionInd` am Anfang der Datei werden die Loadouts für unsere Spielereinheiten, sowie die meisten zeusgespawnten Einheiten von NATO, CSAT und AAF festgelegt. Es können die folgenden Parteien ausgewählt werden:

Beispiel: `_loadoutFactionBlu = "USOCP";`.

| Kürzel           | Camo                  |
|------------------|-----------------------|
| "BWFleck"        | Bundeswehr Flecktarn  |
| "BWTrop"         | Bundeswehr Tropentarn |
| "ModerateRebels" | halbzivile Rebellen   |
| "Peshmerga"      | Peschmerga            |
| "RUFlora"        | RUS MSV Flora         |
| "RUEMR"          | RUS MSV EMR-Summer    |
| "RuMedit"        | RUS mediterran        |
| "Tabliban"       | Taliban (LOP)         |
| "USOCP"          | US Army OCP           |
| "USUCP"          | US Army UCP           |
| "USMPT"          | US Marines MARPAT     |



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

***

Wie man eigene loadouts erstellt sehen wir im nächsten Schritt.

[![](http://i.imgur.com/G0ZmvsF.png)](userloadouts.hpp)
