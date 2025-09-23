# Cinema Border (Halo Chapter Title)
<div align="center">
<img src="https://github.com/DartRuffian/21st-test/blob/main/20250923122511_1.jpg?raw=true" width="600"/>
</div>

There's two ways to create the cinema border effect, with a module or from a script. There are two configurable parts of it, the title and the duration.

## Modules
### Eden
You can plan out "chapters" by using the Eden Module, go to the [21st] Modules category and select the "Create Cinema Borders" module. Place the module, double click it, and scroll down to see the parameters. You can set the title, duration, and whether it is global or not. By default, only players within the module's area will receive the effect when the module is activated. Checking "Run Globally" will make all players receive the effect.

**<u>If you make it global, do not forget the make the trigger that activates it Server Only!</u>** By default each player gets their own version of every trigger. Leaving Server Only off means that the first time every player walks into the trigger, every player will get the effect.

<div align="center">
<img src="https://github.com/DartRuffian/21st-test/blob/main/20250923133032_1.jpg?raw=true" width="600"/>
</div>

Once you've set the title and duration, press OK to save your changes. Then go to the Triggers tab (F3) and place a trigger (use the 10x10x10 m one if you haven't used them before). Double click the trigger and set the Activation to "Any Player". Press OK to close the menu. Right click the trigger, hover over "Connect", select "Sync To", and then left click on the module you placed.

Now when the trigger activates, the module will activate and create the effect. If you're more experienced with triggers, any trigger activation will work, meaning you can connect the effect to radio channels, when BLUFOR controls an area, etc.

### Zeus
To create the effect in Zeus, go to the [21st] Modules category and select the "Create Cinema Borders" module. Placing the module will bring up a menu where you enter the title and duration. Pressing OK will create the effect for all players.
<div align="center">
<img src="https://github.com/DartRuffian/21st-test/blob/main/20250923132948_1.jpg?raw=true" width="600"/>
</div>

## Script
Script is easier for people who are experienced with it, to create the effect just run:
```sqf
"Your Title Here" call NCA_core_fnc_cinemaBorder;
```
This will create the effect with the default time of 8 seconds. This function will only create the border on the machine that runs the code.

If you want to create it for all players, use:
```sqf
"Your Title Here" call NCA_core_fnc_cinemaBorderGlobal;
```
**The global version should only run from one machine!**

If you want to adjust the duration, just use `["Your Title Here", 8] call NCA_core_fnc_cinemeBorder`. Both functions can have the duration changed. **8** is the time in seconds for the title to appear for.
