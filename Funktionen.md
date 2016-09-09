Das Gruppe Adler Coop Template kommt mit einer [Funktionsbibliothek](https://github.com/gruppe-adler/CO_Template.VR/tree/master/functions) unter dem Präfix *GRAD*. Beispiel:

`GRAD_client_fnc_initClient`

## Funktionen

#### client
* [[fn_initClient.sqf]] : (WIP) soll dafür dienen, dass alles was für den Client vorgesehen ist dort ausgeführt wird
* [[fn_setClientAction.sqf]] : Setzt ein ACE Self InteractionMenü für das SatPhone

#### conview (ConfigView - Scripte SERVER/HC only)
* [[fn_getFactionClasses.sqf]] : liest alle Classnames der angegebenen Fraktion aus
* [[fn_getFactions.sqf]] : sucht nach allen vorhandenen Fraktionen
* [[fn_getWeaponMagazines.sqf]] : sucht nach den Magazinklassen einer Waffe

#### creating (Spawn Scripte - WIP SERVER/HC only)
* [[fn_setUnits.sqf]] : SpawnScript für Soldaten (funktioniert nur, wenn mission\[[fn_setWorkClasses.sqf]] ausgeführt wurde)

#### dial (Funktionen für Dialoge/ GUI)
* [[fn_ProBar.sqf]] : farbiger Ladebalken (CLIENT only)
* [[fn_SatPhone.sqf]] : sendet Text an das SatPhone (SERVER only)

#### geometry (CLIENT/SERVER/HC)
* [[fn_getCircleBorderPos.sqf]] : Zufallsposition am Rand eines Kreises (mit Check auf Häuser,Wände,Fhz, Slope & auf Map usw)
* [[fn_getCirclePos.sqf]] : Zufallsposition innerhalb eines Kreises (mit Check auf Häuser,Wände,Fhz, Slope & auf Map usw)
* [[fn_getImpactPos.sqf]] : Zufallsposition innerhalb eines Kreises für Artillerie zBsp (ohne Check)
* [[fn_getNumPosLine.sqf]] : findet je nach Abstand, Anzahl & Richtung die Positionen auf einer Linie
* [[fn_getSafePos.sqf]] : findet eine sichere Position auf einer Kreisgrenze oder innerhalb eines Kreises

#### hc (Funktionen für HC und Server -> HC Kommunikation)
* [[fn_getHClients.sqf]] : stellt die CLientOwner ID der HC´s zur Verfügung (HC only - sollte beim Start der Mission ausgeführt werden)
* [[fn_statusHClients.sqf]] : aktualisiert die Anzahl der Einheiten auf dem HC und stellt sie für Abfrage zur Verfügung (HC only)
* [[fn_workHClients.sqf]] : fragt nach HC und der darauf befindlichen Einheiten und gibt entsprechend der verteilung die CLientOwner ID zurück auf der die Einheiten ausgelagert werden können ( SERVER only)

#### mission (WIP - SERVER / HC only)
* [[fn_getWorkClasses.sqf]] : stellt die Anzahl der angefragten Classnames verschiedener Kategorien zur Verfügung (funktioniert nur, wenn mission\[[fn_setWorkClasses.sqf]] ausgeführt wurde)
* [[fn_setWorkClasses.sqf]] : sortiert die Klassennamen je nach Typ einer Fraktion in verschiedene Arrays ein ( sollte zu beginn einer Mission ausgeführt werden)

#### spawnhelp (CLIENT/SERVER/HC)
* [[fn_checkEntities.sqf]] : sucht nach Entitäten in einem angegebenen Bereich
* [[fn_checkHousePos.sqf]] : gibt alle verfügbaren Positionen in einem Haus an
* [[fn_checkHouses.sqf]] : sucht nach Häusern in einem definierten Gebiet (Sortierung für Häuser mit Positionen möglich)
* [[fn_checkObjects.sqf]] : sucht nach Objekten/Typen innerhalb eines definierten Bereiches
* [[fn_checkTerrainOb.sqf]] : sucht nach Terrain Objekten innerhaln eines definierten Bereiches
* [[fn_getJungleTrails.sqf]] : (WIP)
* [[fn_getMapLocations.sqf]] : sucht je nach Bedingungen auf der Karte nach Städten/Ortschaften
* [[fn_getSlope.sqf]] : checkt den Slope einer Fläche
* [[fn_getStreetDir.sqf]] : versucht je nach Bedingung die Richtung der Strasse auszulesen
* [[fn_getStreetLine.sqf]] : sucht je nach Bedingung hintereinander liegende Strassenblöcke (f. Convoy zBsp)
* [[fn_getStreets.sqf]] : sucht alle zur Verfügung stehende Strassen in einem Bereich
* [[fn_isOnMap.sqf]] : checkt ob eine Position innerhalb der Karte ist
* [[fn_nearestStreet.sqf]] : sucht den unmittelbar nächsten Strassenblock von einer bestimmten Position
* [[fn_setDebugMarker.sqf]] : erstellt Pfeile als Debug Funktion zum prüfen von Spawnpositionen

#### system (SERVER / HC only)
* [[fn_addToSystem.sqf]] : speichert unter einer Position verschiedene Kategorien von Einheiten für weitere Verwendung
* [[fn_delFromSystem.sqf]] : löscht die Einheiten die unter einer Position gespeichert wurden
* [[fn_getForcesCalc.sqf]] : versucht nach Anzahl der Spieler /Bedingung die Anzahl der Feinde zu kalkulieren
* [[fn_setUnitSkill.sqf]] : setzt den Skill einer Gruppe je nach Einstellungen in den Missionsparametern

#### usage (CLIENT/SERVER/HC)
* [[fn_checkNight.sqf]] : prüft ob es dunkel ist
* [[fn_checkParachute.sqf]] : prüft Einheit auf einen Fallschirm und fügt diesen ggf. zu
* [[fn_doService.sqf]] : führt einen Service bei Fahrzeugen aus (Munition,Benzin,Damage)
* [[fn_getLayout.sqf]] : speichert das aktuelle Loadout einer Einheit
* [[fn_getLoadoutPart.sqf]] : speichert einen bestimmten Teil eines Loadouts (Backpack,Vest,Uniform )
* [[fn_setGear.sqf]] : fügt einer Einheit eine Weste,Uniform,Backpack hinzu ohne den Inhalt zu verlieren ( WIP verbessern)
* [[fn_setLayout.sqf]] : fügt der Einheit das gespeicherte Layout hinzu
* [[fn_setLoadoutPart.sqf]] : fügt der Einheit den gespeicherten Teil des Layouts hinzu (Backpack,Vest,Uniform)