Auf der Karte finden wir einige Beispiel-Tasks und -Trigger. Diese dienen nur der Veranschaulichung eines möglichen Aufbaus eines Szenario-Ablaufs und müssen vor Fertigstellung unserer Mission gelöscht werden, um nicht leere Tasks zu erzeugen.

## Tasks - Szenarioablauf
Schauen wir uns zunächst die Beispiel-Taskkette an. Task 1 wird am Beginn der Mission durch das erste *Create Task* Modul erzeugt. Sobald Trigger 1 ausgelöst wird, aktiviert er alle Module, die mit ihm synchronisiert sind. Er aktiviert also erstens das erste *Set Task State* Modul und schließt damit Task 1 als *erfüllt* ab. Zweitens aktiviert er das zweite *Create Task* Modul und erstellt damit Task 2. Task 2 wiederum wird als *erfüllt* abgeschlossen, sobald Trigger 2 ausgelöst wird.

Diese Kette kann man beliebig lange fortführen und die Spieler so durch die Mission leiten. Auch können an einem Trigger mehrere *Create Task* Module hängen, sodass bei Erfüllung eines Tasks mehrere neue erstellt werden.

![](http://i.imgur.com/NIjjbpZ.png)

## Trigger
Einige der hier beschriebenen Trigger prüfen den Status der mit ihnen synchronisierten Objekte. Weitere Objekte können mit `Rechtsklick --> Connect --> Sync to` mit den Triggern synchronisiert werden. 

### "Gebiet eingenommen"
Der "Seized By" Trigger löst aus, sobald BLUFOR das eingeschlossene Gebiet effektiv kontrolliert. Es können also noch Gegner am Leben sein, BLUFOR hat aber die Übermacht. Die Übermacht wird vom Spiel nicht nur nach Anzahl der präsenten Kräfte ausgewertet, sondern auch nach Stärke. BLUFOR kann zum Beispiel das Gebiet mit *einem* Kampfpanzer kontrollieren, wenn noch *fünf* gegnerische Soldaten im Gebiet sind.

### "Gebiet gehalten"
Funktioniert wie der "Gebiet eingenommen" Trigger, hat aber eine *Timeout* Einstellung. Das Gebiet muss eine Minute (einstellbar über die *Timer Values* Felder) gehalten werden, bevor der Trigger auslöst. Verliert BLUFOR in dieser Zeit die Kontrolle, so wird der Timer zurückgesetzt.

### "Gebiet gesäubert"
Der "not present" Trigger löst aus, wenn keine OPFOR Einheit mehr im Gebiet am Leben ist. Die Spieler müssen also den gesamten Triggerbereich säubern. Dieser Trigger macht zum Beispiel Sinn, wenn eine Stadt Haus für Haus geklärt werden soll.

### "Objekte zerstört/eingesammelt"
Dieser Trigger löst aus, sobald alle mit ihm synchronisierten Objekte zerstört sind. Objekte, die eingesammelt wurden gelten ebenfalls als "zerstört", sodass dieser Trigger beispielsweise auch für Intelobjekte benutzt werden kann. Der Trigger läuft nicht über die Einstellung im *Activation* Feld, sondern über den Code im *Condition* Feld:

`{alive _x} count (synchronizedObjects thisTrigger) == 0`

### "Einheiten befreit"
Die Beispieleinheiten bei diesem Trigger werden bei Spielstart durch die ACE *Make Unit Handcuffed* Module zu Gefangenen. Der Trigger löst aus, sobald alle mit ihm synchronisierten Einheiten befreit wurden. Da der Gefangenenstatus vor allem am Missionsstart etwas wackelig ist, ist ein 10 Sekunden Timeout gesetzt. Das *Condition* Feld:

`{_x getvariable ["ace_captives_ishandcuffed", false]} count (synchronizedObjects thisTrigger) == 0`

### "Einheiten gefangen genommen..."
Dieser Trigger löst aus, wenn alle synchronisierten Einheiten getötet oder mit ACE gefangen genommen wurden. Das *Condition* Feld:

`{!(_x getvariable ["ace_captives_ishandcuffed", false]) && alive _x} count (synchronizedObjects thisTrigger) == 0`

### "...und weggebracht"
Dieser Trigger löst aus, wenn alle synchronisierten Einheiten getötet oder in den Triggerbereich wurden. In diesem Beispiel werden die gleichen Einheiten wie im "gefangen genommen" Trigger verwendet. Der Trigger funktioniert aber auch eigenständig. Das *Condition* Feld:

`{!(_x in thisList) && alive _x} count (synchronizedObjects thisTrigger) == 0`

***

Wir wissen jetzt alles, was es über das Template zu wissen gibt. Wenn wir unsere Mission fertig gebaut haben, machen wir uns daran, sie auf den Gruppe-Adler Server zu laden.

[![](http://i.imgur.com/G0ZmvsF.png)](Hochladen)