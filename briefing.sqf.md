In USERSCRIPTS\briefing.sqf wird der Text für die Briefingeinträge, die im Spiel auf der Karte zu lesen sind, festgelegt.

Das Template erstellt automatisch die hier angegebenen Einträge als Briefing für alle Spieler. Soll ein Eintrag nicht erstellt werden, muss der Text zwischen den jeweiligen Anführungszeichen gelöscht werden. Beispiel: `_auftrag = "";`.

## Formatierung
In dieser Datei eingefügte Zeilenumbrüche und Absätze werden im Spiel nicht angezeigt. Stattdessen kann eine Arma-eigene, XML ähnliche Syntax verwendet werden. Die vollständige Dokumentation können wir im [Community Wiki](https://community.bistudio.com/wiki/Structured_Text) finden. Die wichtigsten Operatoren sind hier kurz erklärt:

### Zeilenumbruch
`<br />`

Beispiel:

`Lorem ipsum dolor<br /> sit amet, consetetur <br /><br />sadipscing elitr.`

wird zu:

```
Lorem ipsum dolor
sit amet, consetetur

sadipscing elitr.
```

### Ausrichtung
`<t align='center'>Text</t>`   

Möglichen Parameter: `left` `right` und `center`.

Beispiel:
`<t align='left'>Links</t><br /><t align='center'>Mitte</t><br /><t align='right'>Rechts</t><br />`

wird zu:

```
Links
                                                     Mitte
                                                                                                          Rechts
```

### Markerlinks
`<marker name='MEINMARKER'>Text</marker>`

Erzeugt einen klickbaren Link zu einem Marker. Als Parameter wird hier der Variablenname eines Markers eingegeben. Klickt man auf den Link, so bewegt sich der Kartenausschnitt animiert zur Position des angegebenen Markers.


***

Weiter geht's mit der Auswahl der Loadouts.

[![](http://i.imgur.com/G0ZmvsF.png)](loadouts.sqf)
