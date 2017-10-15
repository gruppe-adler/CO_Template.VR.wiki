In *USER\customGear.hpp* werden die Regeln für das [grad-customGear](https://github.com/gruppe-adler/grad-customGear) Modul festgelegt.

## Einstellungen

Einstellung | Effekt
--|--
allowHelmet | 0/1 - legt fest, ob Kopfbedeckungen geladen werden dürfen. Diese Einstellung ist sinnvoll, wenn keine festen Uniformen verwendet werden (die Spieler z.B. Rebellen spielen). Ein Armeetrupp mit verschiedenen Helmen sieht seltsam aus.
allowGoggles | 0/1 - legt fest, ob Gesichtsbekleidung geladen werden darf. Dazu gehören Brillen, Bärte, Balaclavas, etc.
allowSimpleScopes | 0/1 - legt fest, ob nichtvergrößernde Visiere geladen werden dürfen.
allowMagnifyingScopes | 0/1 - legt fest, ob Visiere bis ausschließlich 4x Vergrößerung geladen werden dürfen.
allowMarksmanScopes | 0/1 - legt fest, ob Visiere ab 4x Vergrößerung geladen werden dürfen.

## Funktion
Es wird automatisch das zur Waffe passende Visier geladen (russisch / NATO). Selbst wenn eine Visierkategorie hier erlaubt wird, kann ein Spieler sein persönliches Visier nur laden, wenn für ihn im Missionsloadout ein Visier aus der gleichen Kategorie vorgegeben ist.

Beispiel 1: Nicht- und mehrfachvergrößernde Visiere sind erlaubt. Im Missionsloadout ist für einen Spieler ein Rotpunktvisier vorgesehen. Bei Missionsstart wird er deshalb trotzdem nur das nichtvergrößernde Visier laden können.

Beispiel 2: Nur Scharfschützenvisiere sind erlaubt. Bei Missionsstart wird nur der Marksman sein persönliches Visier laden können.

Beispiel 3: Alles ist erlaubt. Im Missionsloadout ist einem Spieler kein Visier zugewiesen. Er wird deshalb auch sein persönliches Visier nicht laden können.
