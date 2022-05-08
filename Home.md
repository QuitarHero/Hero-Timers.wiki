<h1>Timers</h1>

> ### Contents
> 1. [Description](https://github.com/QuitarHero/Hero-Timers/wiki#description)    
> 1. [Installation](https://github.com/QuitarHero/Hero-Timers/wiki#installation)    
> 1. [Developer Notes](https://github.com/QuitarHero/Hero-Timers/wiki#developer-notes)    
> 1. [Strikes](https://github.com/QuitarHero/Hero-Timers/wiki#strikes)    
> 4.1. [Kaineng Overlook](https://github.com/QuitarHero/Hero-Timers/wiki#-kaineng-overlook)    
> 1. [Raids](https://github.com/QuitarHero/Hero-Timers/wiki#raids)    
> 5.1. [Sabetha the Saboteur](https://github.com/QuitarHero/Hero-Timers/wiki#-sabetha-the-saboteur)    
> 5.2. [Slothasor](https://github.com/QuitarHero/Hero-Timers/wiki#-slothasor)    
> 5.3. [Bandit Trio](https://github.com/QuitarHero/Hero-Timers/wiki#-bandit-trio)    
> 5.4. [Matthias](https://github.com/QuitarHero/Hero-Timers/wiki#-matthias)    
> 5.5. [Xera](https://github.com/QuitarHero/Hero-Timers/wiki#-xera)    
> 5.6. [Cairn the Indomitable](https://github.com/QuitarHero/Hero-Timers/wiki#-cairn-the-indomitable)    
> 5.7. [Mursaat Overseer](https://github.com/QuitarHero/Hero-Timers/wiki#-mursaat-overseer)    
> 5.8. [Samarog](https://github.com/QuitarHero/Hero-Timers/wiki#-samarog)     
> 5.9. [Dhuum](https://github.com/QuitarHero/Hero-Timers/wiki#-dhuum)    
> 5.10. [Twin Largos](https://github.com/QuitarHero/Hero-Timers/wiki#-twin-largos)    
> 5.11. [Qadim](https://github.com/QuitarHero/Hero-Timers/wiki#-qadim)     

<h2>Description</h2>

Timers are a combination of alerts, warnings, markers, and/or trails that show up at varying timestamps throughout a combat encounter. They are used by  [Blish HUD](https://github.com/blish-hud)'s Timer Module. Timers can automatically start upon getting into combat, or when entering a specific area.    

- <b>Alerts</b> are notifications that do not have a countdown displayed. They are most commonly used to display an ongoing threat, mechanic, or otherwise relevant information.    
- <b>Warnings</b> are notifications that do have a countdown displayed. They are most commonly used to display how long until a threat or mechanic happens, or how long it takes to complete.    
- <b>Markers</b> are icons that exist within the game space. They are most commonly used to provide locational information that an Alert or Warning can not.    
- <b>Trails</b> are textured lines from the player's dynamic position to another specified position. They are most commonly used to provide a directional aide for relevant mechanics.

<h2>Installation</h2>

1. Download the latest Timer Module from Blish HUD's Module Repo in-game.    
2. Download the latest [release](https://github.com/QuitarHero/Hero-Timers/releases).    
3. Place the `.zip` in `Documents/Guild Wars 2/addons/blishhud/timers`. If the `/timers` directory does not exist, create one.    
By default, there is no need to extract the file; it works as intended in its `.zip` format. If you'd like to change or edit any timer, you can extract the `.zip` in the `/timers` directory.    
4. Reload the Timer Module.
5. Go to the newly created Timer Tab at the left-hand section of Blish HUD and enable/disable any timer you'd like. Done!

<h2>Developer Notes</h2>

- Some of the more complex timers (Xera, Qadim) may not reset properly. If that happens, simply toggle off/on the timer after a wipe to completely reset it.    
- Some timers are not listed below (like SH Pushing, Deimos, Dhuum Shackles, and AC's Graveling Spawns). These are hot-key timers that are not currently implemented well with the module. They are fully functional and *should* work by pressing `RightAlt` in combat with the respective boss, with the exception of Deimos' Unnatural Signet, which works with `LeftAlt`. If you want to use the timers but don't like the current hotkeys, you'll need to change it in their respective `.bhtimer` files.

<!-- ==================== STRIKES ================================================================= -->
<h1>Strikes</h1>

<!-- ==================== KAINENG OVERLOOK ================================================================= -->
<h2><img src="https://assets.gw2dat.com/2271016.png" width="30" height="30"> Kaineng Overlook</h2>

This is an <b>Automatic</b> timer, beginning when you <i>enter</i> Minister Li's platform. Trio and Duo Phases are activated when Minister Li throws the group back to the main platform, and Minister Li's timers are activated when re-entering his platform. Due to the fact that the timer relies on <i>your entry</i> into an area, Minister Li's timers may be inaccurate if you are either not the first to arrive, or don't go up with the group. The Trio and Duo Phases are unaffected by this, as everyone enters the main platform at the same time.

<h3>Minister Li</h3>

- A Warning for Dragon Slash: Wave.
- A Warning for Dragon Slash: Rush.
- Markers for the next location Minister Li will Rush to in Phases 2 and 3.
- Warnings for Dragon Slash: Burst.
- An Alert before the Spread mechanic.
- A Warning for the Spread mechanic.
- A Warning for the Shared Destruction mechanic.

<h3>Trio Phase</h3>

- A Warning for the initial boss spawns.
- A Warning for The Enforcer's Rushing Justice and its duration.
- A Warning for The Enforcer's Booming Command's duration.
- Markers for The Enforcer's Rushing Justice. These show up 15 seconds before he arrives, with lines and numbers accordingly.
- A Warning for The Enforcer's Heaven's Palm and its duration.
- A Warning for The Mindblade's Storm of Swords and it's charge-up time.
- A Warning for The Ritualist's Volatile Expulsion and it's duration.

<h3>Duo Phase</h3>

- A Warning for the initial boss spawns.
- A Warning for The Mech Rider's Pushback + Mines attack and its duration.
- A Warning for The Mech Rider's Jade Buster Cannon, charge-up time, and it's duration.
- Warnings for The Mech Rider's Explosive Uppercut.
- A Warning for The Sniper's teleports, both to and from the arena.
- A Warning for the Spread mechanic.
- A Warning for Shared Destruction.
- A Warning for The Sniper's Jade Ricochet attack.
- A Warning for The Sniper's Jade Laser Shot attack.

<!-- ==================== RAIDS ================================================================= -->
<h1>Raids</h1>

<!-- ==================== SABETHA THE SABOTEUR ================================================================= -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Sabetha the Saboteur</h2>

These are <b>Automatic</b> timers, beginning when you enter Sabetha's initial threat range. Because this does not start by combat start, make sure that you and your group enter together. Sabetha's initial threat range can be seen with my [Marker Pack](https://github.com/QuitarHero/Heros-Marker-Pack). 

<h3>All Cannons</h3>

- A Warning for each cannon location.    
- An Alert to throw at the cannon launch pad.

<h3>Specific Cannons</h3>

- A Warning for each relevant cannon location.    
- An Alert to go to the cannon launch pad.
- A Trail leading to each relevant cannon location.

<!-- ==================== SLOTHASOR ============================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Slothasor</h2>

This is an <b>Automatic</b> timer, beginning when you enter combat.    

- A Warning for each edible mushroom spawn.    
- An Alert when an edible mushroom has spawned.    
- Warnings for Slubling spawns.    
- Warnings for Volatile Poison.    
- Alerts when someone has Volatile Poison.

<!-- ==================== BANDIT TRIO ============================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Bandit Trio</h2>

This is an <b>Automatic</b> timer, beginning when you enter combat.

- A Warning for each Boss spawn.    
- Warnings when Bandit Saboteurs spawn.    
- Warnings for Mortars.

<!-- ==================== MATTHIAS ============================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Matthias</h2>

This is an <b>Automatic</b> timer, beginning when you enter combat.

- Warnings for Corruption applications.    
- An Alert for Corruption locations.    
  \*Optional: Markers for corruption locations.    
  \*Optional: Trails for corruption locations.    
- Warnings for the first 4 Sacrifices.

<!-- ==================== XERA ================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Xera</h2>

This is an <b>Automatic</b> timer, beginning when you enter combat.

- Warnings for Gravity Wells.    
- An Alert to move out of the Gravity Well beforehand.
- Markers for Gravity Wells and where it's safe.    
- Warnings for Laser spawns and it's duration.    
  \*In Phase 1, if the laser is interrupted by reaching 75% either before or after it's spawned, the timer will be inaccurate. This does not affect Phase 2.
- Markers for tanking locations.    
  \*Since tanking locations vary depending on the group's breakbar speed, these may become inaccurate over time.

<!-- ==================== CAIRN THE INDOMITABLE ====================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Cairn the Indomitable</h2>

These are <b>Automatic</b> timers, beginning when you enter combat. There are two specific agony strategies supported; both can be found in my [Marker Pack](https://github.com/QuitarHero/Heros-Marker-Pack).

<h3>All Agony</h3>

- A Warning for each agony application.    
- An alert for the agonized player to leave the group.

<h3>Specific Agony</h3>

- A Warning for each agony application.    
- An Alert to move to your spot.    
- A Marker for where to stand when agonized.

<!-- ==================== MURSAAT OVERSEER ====================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Mursaat Overseer</h2>

These are <b>Automatic</b> timers, beginning when you enter combat.

<h3>Dispel</h3>

- A warning for the next Shield to dispel.    
- An Alert when it's time to Dispel.

<h3>Challenge Mode</h3>

- A Warning for Blue Square spawns.    
- An Alert to move into your Blue Square.

<!-- ==================== SAMAROG ====================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Samarog</h2>

These are <b>Automatic</b> timers, beginning when you enter combat.

<h3>Spear Spawns</h3>

- A Warning when Spears will spawn.    
- An Alert when Spears are spawning.

<h3>Challenge Mode</h3>

- Warnings for each of the 12 Spear Spawns.    
- Markers for the next Spear Spawn location.    
- Warnings for each of the 10 Spear Returns.    
- Warnings for each Inevitable Betrayal.

<!-- ==================== DHUUM =============================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Dhuum</h2>

These are <b>Automatic</b> timers, beginning when you enter combat.

<h3>Boss Attacks</h3>

- Warnings for Death Mark.    
- An Alert to move out of Death Mark's radius.    
- Warnings for Greater Death Mark and it's duration.    
- An Alert before Greater Death Mark to Look at Dhuum.    
- An Alert when newly afflicted players can stay on group.

<h3>Golem Spawns</h3>

- Warnings for the Golem Spawns after the first 2m 30s of the fight.    
- An Alert when the Golem has spawned.

<h3>All Greens</h3>

- Warnings for each Green spawn and which player it's for.    
- Warnings for the next green location.

<h3>Specific Greens</h3>

- Warnings for each relevant Green spawn and where to go.    
- A Trail, leading to the next green when it's almost time to go.
- Markers where the next green location is.    
- A Warning for the time remaining to collect your orbs.

<!-- ==================== TWIN LARGOS ============================================================ -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Twin Largos</h2>

These are <b>Automatic</b> timers, beginning when you enter combat.

- A Warning for the next breakbar.    
- An Alert to break the bar.

<!-- ==================== QADIM ============================================================ -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Qadim</h2>

These are <b>Automatic</b> timers, beginning when you enter combat.

- Warnings for the time until the next breakbar.    
- Markers for the best path through the Lamp maze for each phase.