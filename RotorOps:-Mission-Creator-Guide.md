# RotorOps: Conflict mission design the easy way!
The easiest way to get started is to download one of the demo missions.  Open a template in the mission editor and you can see how everything works and start creating your mission right away. Important bits are the triggers, trigger zones, and advanced waypoint actions (for AI troop drops). These missions are much more simple than you might expect, and that's the goal of this project!  

# Advanced Usage for RotorOps: Conflict
If you'd like to set up a Conflict mission from scratch or add to your existing missions, you'll need to:
1) Download this repository: https://github.com/spencershepard/RotorOps/archive/refs/heads/main.zip  
2) Create a new mission with at least two trigger zones.  Call one 'STAGING' and the other 'ALPHA'.  
3) Put attacking ground units in the staging zone, and defending units in the conflict zones (ie 'ALPHA', 'BRAVO', etc)
2) Add 'SOUND TO COUNTRY' actions to load all of the sound effect files from the 'sounds/embedded/' folder.
3) Add 'DO SCRIPT FILE' trigger actions to load MIST, Splash Damage 2, CTLD, and RotorOps scripts. 
4) Add 'DO SCRIPT' trigger action to initiate the RotorOps: Conflict game mode with the trigger zones you created.

**Defensive mode: The player side can either be the aggressors or defensive.  The coalition of the units you place in the Staging zone will be the aggressors.  So to make the AI enemy attack players, put red units in the staging area and blue units in the other zones.  This affects voiceovers and game flags. **

## Sound file setup
Add 'SOUND TO COUNTRY' actions for a trigger action as in the image below. Add every sound file from the sounds/embedded folder. This is a bit of a hacky way to get the files to embed in the .miz file so that our script can use them.  

![](https://github.com/spencershepard/RotorOps/blob/develop/documentation/images/trigger%20sounds.PNG?raw=true)

## Script setup
Add a 'DO SCRIPT FILE' for each of the script files as in the image below.  

![](https://github.com/spencershepard/RotorOps/blob/develop/documentation/images/trigger%20load.PNG?raw=true)

In the same trigger, you can add another 'DO SCRIPT' action to paste the following code:
```
RotorOps.stagingZone('STAGING')
RotorOps.addZone('ALPHA', 101)
RotorOps.addZone('BRAVO', 102)
RotorOps.addZone('CHARLIE', 103)
RotorOps.setupConflict(100)
RotorOps.startConflict()
```
Here's what these functions are doing:

_**RotorOps.addZone(zone_name, defenders_flag)**_

Where defenders_flag is your DCS user flag that you can use to trigger events.  If you read this flag, it will give you the percentage of defending units in the conflict zone. This flag is useful to trigger events like enemy reinforcements.

_**RotorOps.setupConflict(game_state_flag)**_

Where game_state_flag is your DCS user flag that will reflect the state of the Conflict game.  States are as follows:  not_started = 0, alpha_active = 1, bravo_active = 2, charlie_active = 3, delta_active = 4, lost= 98, won = 99

Note: If players are defensive, the game is won when all enemy units from the staging zone are eliminated.  The defensive game is lost when the enemy has cleared all player zones.  If players are aggressors, the game is won when all zones are cleared. There is no 'lost' flag when players are the aggressors. 

**_RotorOps.startConflict()_**

This can be called at any point to kick off the Conflict game, so you can move this to another trigger function if you wish.  When this function runs, all ground units currently in the staging area will be sent to the first conflict zone. 

**_Script loading timing: You must load the RotorOps.lua script immediately after the CTLD script. You may need to _**

# Mission Editor code snippets
Copy and paste these codes snippets into your waypoint actions.


## Troop Drops
### Drop troops from AI planes, helicopters, or ground vehicles. 
Copy and paste this into a Run Script command (advanced waypoint actions) to drop 8 troops from a ground vehicle or aircraft. Works with both friendly and enemy craft.

```
local this_group = ...
RotorOps.deployTroops(8, this_group)
```


This is handy to add friendly or enemy reinforcements in combination with mission triggers. Demo missions will include at least one example of this usage.  If you deploy troops into a Conflict Zone using this method, they will be controlled with the RotorOps AI.

## Zone Status Triggers
Here's an example of triggering an action with the 'defender status' flags we setup with the addZone() function.  When we read these flags we will get the percentage of defending forces in the zone relative to their original force.

![](https://github.com/spencershepard/RotorOps/blob/develop/documentation/images/zone%20status%20trigger.PNG?raw=true)

Here, we're reading the flag for the 'ALPHA' zone and checking if it's between 0 and 90.  So if the defending units in the zone are less that 90%, it will trigger our action.  Here we are using it to activate a convoy that will ultimately drop more troops into the conflict zone.

## Disable AI control for select units in a zone
If you don't want infantry to move from a rooftop, or support vehicles to move from a staging zone,  you can name the group including the string 
`noai` .  This is not case sensitive, and the string is configurable in the script options as well.  So you could name a group 'Ground-1noai' or 'Ground-3 NOAI' and it would prevent the script from controlling their movement.

# Options
At the beginning of the script file you will find the available dynamic and static options.  The dynamic options can be changed at any time from a DO SCRIPT in the mission editor.  The static options must be changed after the RotorOps.lua script has loaded, and BEFORE the startConflict() function.  For example, if you want to override the default setting and turn on CTLD crates, you would type add the following line to a DO SCRIPT before startConflict() 

```RotorOps.CTLD_crates = true```

