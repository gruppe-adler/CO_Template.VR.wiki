In *USER\userNotifications.hpp* werden eigene [Notifications](https://community.bistudio.com/wiki/Notification) definiert.

Ist in `CfgNotifications`inkludiert.

## Notification erstellen
Erklärungen für alle Einträge gibt es im Community Wiki. Alle Einträge, die einen String wollen können auch ein `%1`, `%2`, usw. bekommen, um diesen Eintrag als Parameter beim Aufruf der Notification zu bestimmen.

Die Wichtigsten sind:

| Eintrag     | Erklärung                                                                                                                      |
|:------------|:-------------------------------------------------------------------------------------------------------------------------------|
| title       | String - Überschrift der Notification                                                                                          |
| iconPicture | String - Pfad zum Bild der Notification. Alle Vanilla Bilder sind in \steamapps\common\Arma 3\Addons\ui_f_data.pbo` zu finden. |
| descrition  | String - Text der Notification                                                                                                 |

### Beispiel

```sqf
class myNotification1 {
		title = "ACHTUNG ACHTUNG!";
		iconPicture = "\A3\ui_f\data\map\markers\military\warning_CA.paa";
		description = "%1";
};
```

## Notification aufrufen
Mit `bis_fnc_showNotification` kann die Notification aufgerufen werden. Die Funktion hat lokalen Effekt, muss also auf allen Clients ausgeführt werden. In unserem Beispiel oben haben wir die Description als ersten Parameter definiert und könnten die Notification wie folgt aufrufen:

```sqf
["myNotification1",["Dies ist ein Notification Test."]] call bis_fnc_showNotification;
```

Im Template ist bereits eine Standardnotification enthalten, die Überschrift und Text als Parameter nimmt:

```sqf
["grad_notification1",["Titel der Notification","Text der Notification"]] call bis_fnc_showNotification;
```
