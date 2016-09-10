Standardmäßig können die Spieler in unseren Coop-Missionen nicht sterben, sondern nur öhnmächtig werden. Trotzdem müssen wir zumindest die Respawnpositionen festlegen, da *Join-In-Progress* Spieler an diesen starten werden.

## Respawnpositionen
Weiter rechts auf der Karte finden wir vier Marker, die die Respawnpositionen für die vier Seiten festlegen. Wenn unsere Spieler nur eine Seite spielen werden, können wir die drei übrigen Marker löschen. Sie schaden allerdings auch nicht.

| Marker           | Seite  | 
|:------------------|:-------------| 
| respawn_west     | BLUFOR      | 
| respawn_east     | OPFOR       | 
| respawn_guerrila | INDEPENDENT | 
| respawn_civilian | CIV         | 

Wir verschieben die Marker also an die jeweiligen Startpositionen der Spieler und achten darauf, dass keine Objekte in der Nähe sind, an denen man sich beim Spawn verletzen könnte.

![](http://i.imgur.com/zdDcsn1.png)

## Spieler sterblich machen
Der Rest dieser Seite kann übersprungen werden, wenn die Spieler (wie Standard) nicht sterblich sein sollen.

Um unsere Spieler sterblich zu machen öffnen wird das *Medical Settings [ACE]* Modul mit einem Doppelklick und setzen den Wert *Prevent instant death* auf *Disabled*.

![](http://i.imgur.com/Am8TXy2.png)

Dann öffnen wir das Modul *Revive Settings [ACE]* und geben an, wie lange ein Spieler so gut wie tot am Boden liegen und noch gerettet werden kann. 

![](http://i.imgur.com/kUPmOTA.png)

## Wellen Respawn
An dieser Stelle wollen wir uns das Wellen-Respawn System genauer anschauen. Im [[missionsettings.sqf]] Teil haben wir es ja bereits kennengelernt.

Damit eine Welle spawnt müssen zwei Bedingungen erfüllt sein:
* Die Mindestanzahl an Spielern ist erreicht
* Der Wellen-Countdown (`_waveRespawnTime`) ist abgelaufen

Tote Spieler werden erst dann der Welle hinzugefügt, wenn ihr persönlicher Respawn-Countdown (`_respawnTime`) abgelaufen ist. Der Wellen-Countdown läuft los, sobald der erste Spieler der Welle hinzugefügt wurde.

Die kleinstmögliche zeit, die ein Spieler also warten muss, ist seine persönliche Respawn-Zeit. Wenn er Glück hat, ist er der letzte Spieler, der der Welle noch fehlt. Die Welle spawnt dann direkt, wenn er ihr beigetreten ist.

Die größtmögliche Zeit, die ein Spieler warten muss ist seine persönliche Respawn-Zeit + Wellenrespawn-Zeit + die Zeit, bis der letzte Spieler für die Welle stirbt + dessen Respawn-Zeit. Wenn er Pech hat also ziemlich lange. Zum Glück ist aber standardmäßig der Spectatormodus eingeschaltet.

***

Schauen wir uns jetzt an, was es noch auf der Karte zu finden gibt.

[![](http://i.imgur.com/G0ZmvsF.png)](Weitere Objekte)