In *USERSCRIPTS\customGear.hpp* werden die Regeln für das [grad-customGear](https://github.com/gruppe-adler/grad-customGear) Modul festgelegt.

## Einstellungen
0 bedeutet nicht erlaubt, 1 bedeutet erlaubt.

`allowHelmet` legt fest, ob Kopfbedeckungen geladen werden dürfen. Diese Einstellung ist sinnvoll, wenn keine festen Uniformen verwendet werden (die Spieler z.B. Rebellen spielen). Ein Armeetrupp mit verschiedenen Helmen sieht seltsam aus.

`allowGoggles` lest fest, ob Gesichtsbekleidung geladen werden darf. Dazu gehören Brillen, Bärte, Balaclavas, etc.

`allowSimpleScopes` left fest, ob nichtvergrößernde Visiere geladen werden dürfen.

`allowMagnifyingScopes` legt fest, ob Visiere bis ausschließlich 4x Vergrößerung geladen werden dürfen.

`allowMarksmanScopes` legt fest, ob Visiere ab 4x Vergrößerung geladen werden dürfen.

## Funktion
Es wird automatisch das zur Waffe passende Visier geladen (russisch / NATO). Selbst wenn eine Visierkategorie hier erlaubt wird, kann ein Spieler sein persönliches Visier nur laden, wenn für ihn im Missionsloadout ein Visier aus der gleichen Kategorie vorgegeben ist.

Beispiel1: Nicht- und mehrfachvergrößernde Visiere sind erlaubt. Im Missionsloadout ist für einen Spieler ein Rotpunktvisier vorgesehen. Bei Missionsstart wird er deshalb trotzdem nur das nichtvergrößernde Visier laden können.

Beispiel2: Nur Scharfschützenvisiere sind erlaubt. Bei Missionsstart wird nur der Marksman sein persönliches Visier laden können.

Beispiel3: Alles ist erlaubt. Im Missionsloadout ist einem Spieler kein Visier zugewiesen. Er wird deshalb auch sein persönliches Visier nicht laden können.


***

Weiter geht's mit den Funkeinstellungen.

[![](http://i.imgur.com/G0ZmvsF.png)](radioSettings.sqf)
