Die allgemeinen Einstellungen für das Zivilistenaddon [grad-civs](https://github.com/gruppe-adler/grad-civs) sind im Editor selber zu finden (Addon Settings). Dort kann grad-civs aktiviert werden. In *USER\civSettings.hpp* werden einige zusätzliche, missionsspezifische Einstellungen festgelegt.

## userEquipment
In der Klasse *userEquipment* kann der Benutzer Ausrüstungsgegenstände für die Zivilisten festlegen. Das COOP Template liefert bereits eine Auswahl an Ausrüstung, abhängig vom Kartentyp, für die Zivilisten mit. Der Benutzer kann ihr hier eigene Gegenstände hinzufügen oder sie komplett ersetzen.

| Einstellung | Effekt                                                                                                                                                        |
|:------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| replace     | 0/1 - Legt fest, ob die hier definierte Ausrüstung die vorgegebene Ausrüstung ersetzen soll oder zu ihr hinzugefügt werden soll. (0: hinzufügen, 1: ersetzen) |
| clothes     | Array - Liste von Uniformen / Klamotten                                                                                                                       |
| headgear    | Array - Liste von Helmen / Mützen / ...                                                                                                                       |
| faces       | Array - Liste von Gesichtern (können in Training >> Virtual Arsenal angesehen werden)                                                                         |
| goggles     | Array - Liste von Brillen / Masken / Halstüchern / ...                                                                                                        |
| backpacks   | Array - Liste von Rucksäcken                                                                                                                                  |

### Beispiel

```sqf
class userEquipment {
    replace = 0;

    clothes[] = {
        "U_C_Poloshirt_blue",
        "U_C_Poloshirt_burgundy"
    };

    backpacks[] = {
        "rhs_sidor"
    };
};
```
