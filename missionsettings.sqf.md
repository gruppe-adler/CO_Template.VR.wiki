In *USERSCRIPTS\missionsettings.sqf* sind die allgemeinen Missionseinstellungen definiert.

## Über Die Mission
Hier werden Missionsauthor, -name und -beschreibung, sowie das Vorschaubild für den Ladebildschirm festgelegt. Der Name der Mission wird beim Missionsstart erneut zusammen mit dem Gruppe-Adler Logo eingeblendet.
Im Parameter `loadScreen` kann der Pfad zu einem selbsterstellten Ladebild angegeben werden. Für die Auflösung des Bildes sind 512x256 oder 1024x512 Pixel zu empfehlen. Als Format eignen sich .paa, .png oder .jpg.

## Allgemeine Einstellungen
`_timeMultiplication` stellt den Geschwindigkeitsfaktor der in-Spiel Zeit ein. Betroffen sind hiervon nur die Umweltereignisse wie Tag-/Nachwechsel oder Wetter.  

`_civTraffic` stellt den zufällig generierten Zivilverkehr ein bzw. aus. Ausserhalb der Sichtweite der Spieler spawnen zivile KI-Fahrzeuge mit einer zufällige Fahrtroute. Nach einer gewissen Zeit despawnen sie wieder ausserhalb der Sichtweite der Spieler.  

## Respawn
Mehr zum Thema Respawn kommt später in der Anleitung auf der Seite [[Respawning]].

`respawnDelay` stellt die Respawnzeit ein. Dieser Eintrag ist nur dann wichtig, wenn die *ACE-Medical* Moduleinstellungen im [[3DEN-Editor]] so verändert werden, dass es möglich ist zu sterben. Ein Wert von 99999 ist effektiv Permadeath, erlaubt aber trotzdem noch *Join-In-Progress*.

`_waveRespawn` stellt Wellen-Respawn ein bzw. aus. Wenn Wellen-Respawn ausgeschaltet ist, können die folgenden Einträge vernachlässigt werden. Wenn Wellen-Respawn eingeschaltet ist, ist der Eintrag `respawnDelay` irrelevant.

`_waveRespawnTime` stellt die Respawnzeit für eine Welle ein. Die Zeit läuft los, sobald der erste Spieler der Welle hinzugefügt wurde.

`_respawnTime` stellt die Zeit ein, nach der ein toter Spieler der Welle hinzugefügt wird.

`_bluforWaveSize`, `_opforWaveSize`, `_indepWaveSize` stellen die Wellengröße für die jeweilige Seite ein. Ein Wert von 0 bedeutet, dass die Wellengröße abhängig von der Spieleranzahl automatisch festgelegt wird. Ein Wert von -1 bedeutet, dass der Wellen-Respawn für diese Seite deaktiviert ist.

`_bluMaxWaves`, `_opfMaxWaves`, `_indepMaxWaves` stellen die maximale Anzahl an Wellen für die jeweilige Seite ein, die respawnen können.

`_waitSpectator` stellt ein, ob während der Wellen-Respawn-Wartezeit eine Spectator-Kamera zur Verfügung steht. Wenn dieser Wert auf *false* steht, können die folgenden Einträge vernachlässigt werden.

`_waitSpecSides` stellt die Seiten ein, die im Spectator-Interface zur Verfügung stehen.

`_waitSpecAI` stellt ein, ob KI-Einheiten im Spectator-Interface zur Verfügung stehen.

`_waitSpecFreecam` stellt ein, ob die freie Kamera im Spectator Modus benutzt werden kann.

`_waitSpec3PP` stellt ein, ob die Schulterkamera im Spectator Modus benutzt werden kann.

## AI Caching
Im Template ist ein KI-Caching System enthalten, was über diese Parameter ein-/ausgeschaltet und eingestellt werden kann. Die voreingestellten Werte werden nicht in jeder Mission sinnvoll sein und sollten angepasst werden.  

Caching macht nur Sinn, wenn ohne Headless Client gespielt wird, da Einheiten auf dem HC nicht gecached werden können. Mehr Informationen dazu auf der Seite [[Headless vs. Caching]]

`_useCaching` stellt das Caching System ein/aus. Wenn ausgeschaltet, können alle folgenden Einstellungen übersprungen werden.

`_cachingDebug` schaltet den Debug-Modus ein/aus. Im Debug-Modus werden die Aktivitäten des Systems in den Serverlog geschrieben.

`_cachingRange` bestimmt die Mindestentfernung, die KI-Einheiten zu allen Spielern haben müssen, damit sie gecached werden können. Dieser Wert sollte zu jeder Zeit größer sein als die effektive Sichtweite der Spieler, da gecachte Einheiten nicht sichtbar sind.

`_cachingAggressiveness` bestimmt welche KI-Einheiten gecached werden können.  
1 - nur nicht-Gruppenführer und nicht-Fahrer (dies ist die richtige Einstellung für Zeus-Missionen, da auch gecachte Gruppen kontrollierbar bleiben!)  
2 - alle statischen Einheiten exklusive Fahrer (dies ist die richtige Einstellung für fast alle anderen Missionen)  
3 - alle Einheiten inklusive Fahrer und Gruppenführer

`_uncacheForZeus` bestimmt, ob Einheiten auch aus dem Cache geholt werden, wenn eine virtuelle Zeus Einheit in der *_cachingRange* ist.

***

Weiter geht's mit dem Briefing.

[![](http://i.imgur.com/G0ZmvsF.png)](briefing.sqf)