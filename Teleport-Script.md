Author: DartRuffian

This script adds an action to an object to teleport them to a position. It plays a sound effect and fades in and out to black during the teleport. The sound plays locally for each player (i.e. other players don't hear the sound when someone goes through). To make it play for everyone, replace the `playSound3D` lines with: `_door say3D "ls_door1_open"` and `_this say3D "ls_door1_close"` respectively.

Change `_target` to the name of the object to teleport players to. E.g. changing it to `private _target = gate1`. This should be the object's variable name in Eden.
The `2` and `1` values for the CBA_fnc_waitAndExecute functions is the delay in seconds. The `5` at the very end is how close (in meters) the player needs to be to the object to see the action.

Can be placed into an object's init box in Eden.
```sqf
this addAction ["Open Door", {
    params ["_door", "_caller"];

    private _target = door1_exit;

    titleText [nil, "BLACK OUT"];
    playSound3D ["\ls\core\addons\sounds\props\door_open.wss", _door];
    [{
        params ["_caller", "_target"];
        _caller setDir (getDir _target);
        _caller setPosASL (getPosASL _target);

        [{
            playSound3D ["\ls\core\addons\sounds\props\door_close.wss", _this];
            titleText [nil, "BLACK IN"];
        }, _target, 1] call CBA_fnc_waitAndExecute;
    }, [_caller, _target], 2] call CBA_fnc_waitAndExecute;
}, nil, 0, true, true, "", "true", 5];
```