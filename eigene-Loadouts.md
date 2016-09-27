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
