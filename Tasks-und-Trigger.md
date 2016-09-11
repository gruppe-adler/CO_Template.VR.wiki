Auf der Karte finden wir einige Beispiel-Tasks und -Trigger. Diese dienen nur der Veranschaulichung eines möglichen Aufbaus eines Szenario-Ablaufs und müssen vor Fertigstellung unserer Mission gelöscht werden, um nicht leere Tasks zu erzeugen.

## Verkettete Tasks
Schauen wir uns zunächst die Beispiel-Taskkette an. Task 1 wird am Beginn der Mission durch das erste *Create Task* Modul erzeugt. Sobald Trigger 1 ausgelöst wird, aktiviert er alle Module, die mit ihm synchronisiert sind. Er aktiviert also erstens das erste *Set Task State* Modul und schließt damit Task 1 als *erfüllt* ab. Zweitens aktiviert er das zweite *Create Task* Modul und erstellt damit Task 2. Task 2 wiederum wird als *erfüllt* abgeschlossen, sobald Trigger 2 ausgelöst wird.

Diese Kette kann man beliebig lange fortführen und die Spieler so durch die Mission leiten. Auch können an einem Trigger mehrere *Create Task* Module hängen, sodass bei Erfüllung eines Tasks mehrere neue erstellt werden.

![](http://i.imgur.com/NIjjbpZ.png)

## "Gebiet eingenommen" Trigger
Der "Seized By" Trigger löst aus, sobald BLUFOR das eingeschlossene Gebiet effektiv kontrolliert. Es können also noch Gegner am Leben sein, BLUFOR hat aber die Übermacht. Die Übermacht wird vom Spiel nicht nur nach Anzahl der präsenten Kräfte ausgewertet, sondern auch nach Stärke. BLUFOR kann zum Beispiel das Gebiet mit *einem* Kampfpanzer kontrollieren, wenn noch *fünf* gegnerische Soldaten im Gebiet sind.

## "Gebiet gehalten" Trigger
Funktioniert wie der "Gebiet eingenommen" Trigger, hat aber eine *Timeout* Einstellung. Das Gebiet muss eine Minute (einstellbar über die *Timer Values* Felder) gehalten werden, bevor der Trigger auslöst. Verliert BLUFOR in dieser Zeit die Kontrolle, so wird der Timer zurückgesetzt.

## "Gebiet gesäubert" Trigger
Der "not present" Trigger löst aus, wenn keine OPFOR Einheit mehr im Gebiet am Leben ist. Die Spieler müssen also den gesamten Triggerbereich säubern. Dieser Trigger macht zum Beispiel Sinn, wenn eine Stadt Haus für Haus geklärt werden soll.

## "Objekte zerstört" Trigger
Dieser Trigger löst aus, sobald alle mit ihm synchronisierten Objekte zerstört sind. Weitere Objekte können mit `Rechtsklick --> Connect --> Sync to` mit dem Trigger synchronisiert werden. Dieser Trigger läuft nicht über die Einstellung im *Activation* Feld, sondern über den Code im *Condition* Feld:

`[] call {{if (alive _x) exitWith {false}; !alive _x} forEach (synchronizedObjects thisTrigger)}`

***

Wir wissen jetzt alles, was es über das Template zu wissen gibt. Wenn wir unsere Mission fertig gebaut haben, machen wir uns daran, sie auf den Gruppe-Adler Server zu laden.

[![](http://i.imgur.com/G0ZmvsF.png)](Hochladen)