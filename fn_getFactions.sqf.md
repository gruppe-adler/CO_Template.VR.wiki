## GRAD_conview_fnc_getFactions

Sucht nach allen vorhandenen Fraktionen.

```
Function: GRAD_conview_fnc_getFactions
Description: Find all available Factions.
Parameters: [(Optional:FactionName)]
            Optional: FactionName - Find FactionName in Config
Returns: Array with FactionNames / Bool
Examples:
            _factionlist = [] call GRAD_conview_fnc_getFactions;
            _isFactionavailable = ["OPF_F"] call GRAD_conview_fnc_getFactions;
Author: Fry
```