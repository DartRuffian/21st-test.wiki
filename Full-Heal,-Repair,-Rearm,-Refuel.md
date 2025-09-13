If using this in a trigger, make sure to **set the interval to a higher value, e.g. 5 seconds**. Set the activation to `Any player` and make it repeatable

## Heal players:
```sqf
{
    _x call ace_medical_fnc_fullHeal;
    hint "You have been successfully healed!";
} forEach (thisList select { alive _x && local _x });
```

## Repair, refuel, and rearm:
`setDamage 0` (to heal the vehicle) doesn't work on vehicles that have already been destroyed.
```sqf
{
    _x setDamage 0;
    _x setFuel 1;
    _x setVehicleAmmo 1;
    hint "Vehicle repaired, refueled, and rearmed";
} forEach (thisList select { alive _x && local _x });
```