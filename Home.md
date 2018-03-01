# Overview

This is for a [roll20](https://roll20.net/) game using the [5e OGL Sheet](https://github.com/Roll20/roll20-character-sheets/tree/master/5th%20Edition%20OGL%20by%20Roll20)

API Scripts and Macros are listed.

# API Scripts
### Scripts not in the roll20 library (you have to add them yourself) are sourcelinked.

**CharacterSheet** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/Charsheet)) - !charsheet is a great command. Easy for players to set up their own sheets. 

**EasyExperience** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/EasyExperience)) - Easiest way to set up auto exp. 

**5th Ed OGL Companion** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/5th%20Edition%20OGL%20by%20Roll20%20Companion)) - Auto ammo tracking, death save tracking, spell tracking, and long rests. Extremely simple and effective.

[**Bloodied Dead**](https://github.com/Roll20/roll20-api-scripts/tree/master/Bloodied%20and%20Dead%20Status%20Markers) - Great immersion tool, and way for other players to see damage.

**TokenMod** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/TokenMod)) - No reason to ever not have this. Easy to automatically set up macros for bars and modify tokens.

**GroupInitiative** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/GroupInitiative)) - Perfect for battles with a lot of NPCs

**GroupCheck** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/GroupCheck)) - See Group Initiative

[**Token Action**](https://pastebin.com/gwUzkDmf) ([Source](https://raw.githubusercontent.com/git-kor-av/TokenAction/master/TokenAction.js)) - First version is a slight modification of mine to add emojis. Extremely useful for creating token actions for everyone.

**Aura/Tint HealthColors** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/HealthColors)) - Amazing all around script for NPCs and PCs. 

[**Turn Marker**](https://github.com/Roll20/roll20-api-scripts/tree/master/TurnMarker1) - Best turn tracker, and looks good too.

### I do not use the following scripts anymore, but have in the past

**It's a Trap! 5e Generic** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/ItsATrap_theme_5E_Generic)) - Good for traps, but I don't use it anymore.

**Torch** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/Torch)) - Amazing script, but it lags me out.

**Marching Order** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/MarchingOrder)) - Easier just to use a handout, IMO.

**Areas of Effect** ([Source](https://github.com/Roll20/roll20-api-scripts/tree/master/AreasOfEffect)) - /fx works just as well.

[**AlterBars**](https://gist.github.com/Sky-Captain-13/a503c35914644e6f885f170eaeedc705) - TokenMod has a lot of functionality this has.

# Macros


**Group Initiative**

Setup:
> !group-init --add-group --Stat-DnD dexterity
> !group-init --del-group 1

Group Initiative Roll
> !group-init

Clear Group Init
> !group-init --clear

**Easy EXP**

*Remember to do !xp config first to set up the system!*

Custom EXP
> !xp challenge ?{Modifier|0}

EXP From Token
> !xp challenge @{selected|npc_xp}

Session EXP (Distributes to xp tab of player sheets)
> !xp session

**Turn Marker**

Reset Turn

> !tm reset

**Token Action**

Setup token
> !ta

**FX**

FX with queries and selection
> /fx ?{type}-?{color} @{selected|token_id} @{target|token_id}

Use the FX Table below

| Type of FX  | FX Effect |
| ------------- | ------------- |
|Beam|Acid|
|Bomb|Blood|
|Breath|Charm|
|Bubbling|Death|
|Burn|Fire|
|Burst|Frost|
|Explosion|Holy|
|Glow|Magic|
|Missile|Slime|
|Nova|Smoke|
|Splatter|Water|

Choose one from the first and one from the second category.

Example Manual Command

> /fx glow-holy (parameters: starting token, ending token)

Selected Token:
@{selected|token_id} 

Select Target:
@{target|token_id}