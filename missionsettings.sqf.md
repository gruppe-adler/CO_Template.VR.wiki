In *USERSCRIPTS\missionsettings.sqf* sind die allgemeinen Missionseinstellungen definiert.

## Über Die Mission
Hier werden Missionsauthor, -name und -beschreibung, sowie das Vorschaubild für den Ladebildschirm festgelegt. Der Name der Mission wird beim Missionsstart erneut zusammen mit dem Gruppe-Adler Logo eingeblendet.
Im Parameter `loadScreen` kann der Pfad zu einem selbsterstellten Ladebild angegeben werden. Für die Auflösung des Bildes sind 512x256 oder 1024x512 Pixel zu empfehlen.

## Briefing
Das Template erstellt automatisch die hier angegebenen Einträge als Briefing für alle Spieler. Soll ein Eintrag nicht erstellt werden, muss der Text zwischen den jeweiligen Anführungszeichen gelöscht werden. Beispiel: `_auftrag = "";`.

## Allgemeine Einstellungen
`_timeMultiplication` stellt den Geschwindigkeitsfaktor der in-Spiel Zeit ein. Betroffen sind hiervon nur die Umweltereignisse wie Tag-/Nachwechsel oder Wetter.  

`_civTraffic` stellt den zufällig generierten Zivilverkehr ein bzw. aus. Ausserhalb der Sichtweite der Spieler spawnen zivile KI-Fahrzeuge mit einer zufällige Fahrtroute. Nach einer gewissen Zeit despawnen sie wieder ausserhalb der Sichtweite der Spieler.  

## Respawn
`respawnDelay` stellt die Respawnzeit ein. Dieser Eintrag ist nur dann wichtig, wenn die *ACE-Medical* Moduleinstellungen im [[3DEN-Editor]] so verändert werden, dass es möglich ist zu sterben. Ein Wert von 99999 ist effektiv Permadeath, erlaubt aber trotzdem noch *Join-In-Progress*.

`_waveRespawn` stellt Wellen-Respawn ein bzw. aus. Wenn Wellen-Respawn ausgeschaltet ist, können die folgenden Einträge vernachlässigt werden. Wenn Wellen-Respawn eingeschaltet ist, ist der Eintrag `respawnDelay` irrelevant.

`_waveRespawnTime` stellt die Respawnzeit für eine Welle ein. Die Zeit läuft los, sobald der erste Spieler der Welle hinzugefügt wurde.

`_respawnTime` stellt die Zeit ein, nach der ein toter Spieler der Welle hinzugefügt wird.

`_bluforWaveSize`, `_opforWaveSize`, `_indepWaveSize` stellen die Wellengröße für die jeweilige Seite ein. Ein Wert von 0 bedeutet, dass die Wellengröße abhängig von der Spieleranzahl automatisch festgelegt wird. Ein Wert von -1 bedeutet, dass der Wellen-Respawn für diese Seite deaktiviert ist.

## AI Caching
Im Template ist ein KI-Caching System enthalten, was über diese Parameter ein-/ausgeschaltet und eingestellt werden kann. Die voreingestellten Werte werden nicht in jeder Mission sinnvoll sein und sollten angepasst werden.  

Caching bringt bessere Performance bei vielen KI-Einheiten, die nicht in direktem Kontakt mit den Spielern stehen. Diese werden vom System unsichtbar gemacht und nur noch unvollständig simuliert, um Leistung zu sparen. Caching macht nur Sinn, wenn ohne Headless Client gespielt wird, da Einheiten auf dem HC nicht gecached werden können.

Mehr Informationen auf der Seite [[Headless vs. Caching]]

***

Weiter geht's mit der Auswahl der Loadouts.

[![](http://i.imgur.com/G0ZmvsF.png)](loadouts.sqf)