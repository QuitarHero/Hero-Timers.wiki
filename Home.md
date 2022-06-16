<h1>Timers</h1>

> ### Contents
> 1. [Description](https://github.com/QuitarHero/Hero-Timers/wiki#description)    
> 1.1. [Types of Timers](https://github.com/QuitarHero/Hero-Timers/wiki#types-of-timers)    
> 1.2. [Definitions](https://github.com/QuitarHero/Hero-Timers/wiki#definitions)    
> 2. [Installation](https://github.com/QuitarHero/Hero-Timers/wiki#installation)    
> 2.1. [Module Method](https://github.com/QuitarHero/Hero-Timers/wiki#module-method)    
> 2.2. [Manual Method](https://github.com/QuitarHero/Hero-Timers/wiki#manual-method)    
> 2.3. [Others](https://github.com/QuitarHero/Hero-Timers/wiki#others)    
> 3. [Strikes](https://github.com/QuitarHero/Hero-Timers/wiki#strikes)    
> 4.1. [KO: Normal Mode](https://github.com/QuitarHero/Hero-Timers/wiki#-kaineng-overlook-normal-mode)    
> 4.2. [KO: Challenge Mode](https://github.com/QuitarHero/Hero-Timers/wiki#-kaineng-overlook-challenge-mode)    
> 4. [Raids](https://github.com/QuitarHero/Hero-Timers/wiki#raids)    
> 4.1. [Sabetha the Saboteur](https://github.com/QuitarHero/Hero-Timers/wiki#-sabetha-the-saboteur)    
> 4.2. [Slothasor](https://github.com/QuitarHero/Hero-Timers/wiki#-slothasor)    
> 4.3. [Bandit Trio](https://github.com/QuitarHero/Hero-Timers/wiki#-bandit-trio)    
> 4.4. [Matthias](https://github.com/QuitarHero/Hero-Timers/wiki#-matthias)    
> 4.5. [Xera](https://github.com/QuitarHero/Hero-Timers/wiki#-xera)    
> 4.6. [Cairn the Indomitable](https://github.com/QuitarHero/Hero-Timers/wiki#-cairn-the-indomitable)    
> 4.7. [Mursaat Overseer](https://github.com/QuitarHero/Hero-Timers/wiki#-mursaat-overseer)    
> 4.8. [Samarog](https://github.com/QuitarHero/Hero-Timers/wiki#-samarog)     
> 4.9. [Deimos](https://github.com/QuitarHero/Hero-Timers/wiki#-deimos)    
> 4.10. [Soulless Horror](https://github.com/QuitarHero/Hero-Timers/wiki#-soulless-horror)    
> 4.11. [Dhuum](https://github.com/QuitarHero/Hero-Timers/wiki#-dhuum)    
> 4.12. [Twin Largos](https://github.com/QuitarHero/Hero-Timers/wiki#-twin-largos)    
> 4.13. [Qadim](https://github.com/QuitarHero/Hero-Timers/wiki#-qadim)     
> 5. [Dungeons](https://github.com/QuitarHero/Hero-Timers/wiki#dungeons)    
> 5.1. [AC: P3 Gravelings](https://github.com/QuitarHero/Hero-Timers/wiki#-ascalonian-catacombs-p3-gravelings)

<h2>Description</h2>

Timers are a combination of alerts, warnings, markers, and/or trails that show up at varying timestamps throughout a combat encounter. They are used by  [Blish HUD](https://github.com/blish-hud)'s Timer Module. If for any reason a timer doesn't properly reset (such as being resurrected by your group after a wipe), you can toggle the timer in the timer tab to manually reset it.

<h3>Types of Timers</h3>

- <b>Single-Phase Timers</b> are less complex timers that begin upon combat start, and end when you leave the encounter's area of effect. This means that if you were to die mid-fight, the timer would still provide notifications.    
These timers include: Sabetha, Slothasor, Trio, Matthias, Cairn, Mursaat Overseer, Samarog, Dhuum.

- <b>Multi-Phase Timers</b> are more complex timers that begin upon combat start, and end when you either leave the encounter's area of effect, or you exit combat (which includes dying!).    
These timers include: Xera, Nikare, Kenut, Qadim, Kaineng Overlook: Normal Mode, Kaineng Overlook: Challenge Mode.    
    - For example: if you die fighting Qadim in phase 1 and you were on Lamp1/2/3 duty, you will not be able to see the second and third paths, nor precisely how long until the Destroyer's second breakbar.    
    - Another example: if you die early on in Kaineng Overlook's Duo phase, the timers for that phase will persist indefinitely, even if the rest of the group completes the phase and moves onto Minister Li's Phase 3.    

- <b>Hotkey Timers</b> are timers that begin when you press a hotkey, and end when you press the same hotkey again.    
These timers include: Deimos: Unnatural Signet, Deimos: Oils, Soulless Horror, Dhuum: Shackles, AC: Gravelings.

<h3>Definitions</h3>

- <b>Alerts</b> are notifications that do not have a countdown displayed. They are most commonly used to display an ongoing threat, mechanic, or otherwise relevant information.    
- <b>Warnings</b> are notifications that do have a countdown displayed. They are most commonly used to display how long until a threat or mechanic happens, or how long it takes to complete.    
- <b>Markers</b> are icons that exist within the game space. They are most commonly used to provide locational information that an Alert or Warning can not.    
- <b>Trails</b> are textured lines from the player's dynamic position to another specified position. They are most commonly used to provide a directional aide for relevant mechanics.

<h2>Installation</h2>

<h3>Module Method</h3>

1. Download the latest Timer Module from Blish HUD's in-game Module Repo.    
2. Enable the Timer Module.    
3. Download the latest Timer Pack release when prompted by the Timer Module.    
4. Press 'continue', restart Blish HUD, or disable/enable the module.

<h3>Manual Method</h3>

1. Download the latest Timer Module from Blish HUD's in-game Module Repo.    
2. Download the latest [Timer Pack](https://github.com/QuitarHero/Hero-Timers/releases/latest) release.
3. Put the `.zip` in `Documents/Guild Wars 2/addons/blishhud/timers`. If the `/timers` folder does not exist, feel free and create it.    
<i>Note: This works as intended in it's `.zip` form; there is no need to extract it. If you would like to make edits to any timers, extract the contents of the `.zip` in the same directory, and remove the `.zip`. Open any `.bhtimer` file in a text editor (they're just `.json` files).</i>    
<i>Note 2: If you previously had `Hero-Timers.zip`, you can delete it. All future releases will use `Hero.Timer.Pack.zip`.</i>
4. Enable the Timer Module in-game.    
5. Press 'skip' when prompted to update.

<h3>Others</h3>

You can enable/disable any timer like you would add an achievement to your watchlist in-game. Make sure you assign a hotkey to the first two hotkey options provided by the Timer Module base settings (where you'd enable/disable the module), and properly position your notifications by using the in-module settings <i>(when the module is enabled, go to the tab to the left, then at the bottom there is a 'settings' option. Add a test alert and move where you'd like. Some timers (like KO:CM) put 8-9 notifications on screen simulotaneously!)</i>.

<!-- ==================== STRIKES ================================================================= -->
<h1>Strikes</h1>

<!-- ==================== KO: NORMAL MODE ================================================================= -->
<h2><img src="https://assets.gw2dat.com/2271016.png" width="30" height="30"> Kaineng Overlook: Normal Mode</h2>

This is a <b>Multi-Phase timer</b>, activating when you enter Minister Li's platform once combat has begun, and ends on instance leave or a wipe. Trio and Duo Phases are activated when Minister Li throws the group back to the main platform, and Minister Li's timers are activated when re-entering his platform. Due to the fact that the timer relies on <i>your entry</i> into an area, Minister Li's timers may be inaccurate if you are either not the first to arrive, or don't go up with the group. The Trio and Duo Phases are unaffected by this, as everyone enters the main platform at the same time.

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

<!-- ==================== KO: CHALLENGE MODE ================================================================= -->
<h2><img src="https://assets.gw2dat.com/2271016.png" width="30" height="30"> Kaineng Overlook: Challenge Mode</h2>

This is a <b>Multi-Phase timer</b>, activating when entering Minister Li's platform once combat has begun, and ends on instance leave or a wipe. This timer has the same disclaimers that Normal Mode has.

<b><i>In addition to all of Normal Mode's features,</b></i> this timer provides:

- Warnings for Minister Li's Dragon Slash - Wave Twitches in Phase 1.    
- Increased mechanic count for Dragon Slash - Burst, Jade Ricochet Shot, Explosive Uppercut, Shared Destruction, and Spread.    
- Warnings for The Ritualist's Lightning Storm.    
- Warnings for The Mindblade's Rain of Blades.    
- Additional Warnings, detailing incoming mechanic sets.    
- Different timings to adapt to Challenge Mode's changes.

<!-- ==================== RAIDS ================================================================= -->
<h1>Raids</h1>

<!-- ==================== SABETHA THE SABOTEUR ================================================================= -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Sabetha the Saboteur</h2>

These are <b>Single-Phase timers</b>, activating when combat begins, and ending on instance leave, a wipe, or when entering the post-fight bridge to the prisoner area.

<h3>All Cannons</h3>

- A Warning for each cannon location.    
- An Alert to throw at the cannon launch pad.

<h3>Specific Cannons</h3>

- A Warning for each relevant cannon location.    
- An Alert to go to the cannon launch pad.
- A Trail leading to each relevant cannon location.

<!-- ==================== SLOTHASOR ============================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Slothasor</h2>

This is a <b>Single-Phase timer</b>, activating when combat begins, and ending on instance leave, a wipe, or when using the jumping mushroom / ley-rifting to Trio's ley-rift.

- A Warning for each edible mushroom spawn.    
- An Alert when an edible mushroom has spawned.    
- Warnings for Slubling spawns.    
- Warnings for Volatile Poison.    
- Alerts when someone has Volatile Poison.

<!-- ==================== BANDIT TRIO ============================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Bandit Trio</h2>

This is a <b>Single-Phase timer</b>, activating when combat begins, and ending on instance leave, a wipe, or entering the area by Trio's post-fight ley-rift.

- A Warning for each Boss spawn.    
- Warnings when Bandit Saboteurs spawn.    
- Warnings for Mortars.

<!-- ==================== MATTHIAS ============================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Matthias</h2>

This is a <b>Single-Phase timer</b>, activating when combat begins, and ending on instance leave, a wipe, or leaving Matt's arena.

- Warnings for Corruption applications.    
- An Alert for Corruption locations.    
  \*Optional: Markers for corruption locations.    
  \*Optional: Trails for corruption locations.    
- Warnings for the first 4 Sacrifices.

<!-- ==================== XERA ================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Xera</h2>

This is a <b>Multi-Phase timer</b>, activating when combat begins and entering Xera's large middle platform, and ending on instance leave, a wipe, or falling too far down.

- Warnings for Gravity Wells.    
- An Alert to move out of the Gravity Well beforehand.
- Markers for Gravity Wells and where it's safe.    
- Warnings for Laser spawns and it's duration.    
  \*In Phase 1, if the laser is interrupted by reaching 75% either before or after it's spawned, the timer will be inaccurate. This does not affect Phase 2.
- Markers for tanking locations.    
  \*Since tanking locations vary depending on the group's breakbar speed, these may become inaccurate over time.

<!-- ==================== CAIRN THE INDOMITABLE ====================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Cairn the Indomitable</h2>

These are <b>Single-Phase timers</b>, activating when combat begins, end ending on instance leave, a wipe, or leaving the arena. There are two specific agony strategies supported; both can be found in my [Marker Pack](https://github.com/QuitarHero/Heros-Marker-Pack).

<h3>All Agony</h3>

- A Warning for each agony application.    
- An alert for the agonized player to leave the group.

<h3>Specific Agony</h3>

- A Warning for each agony application.    
- An Alert to move to your spot.    
- A Marker for where to stand when agonized.

<!-- ==================== MURSAAT OVERSEER ====================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Mursaat Overseer</h2>

These are <b>Single-Phase timers</b>, activating when combat begins, and ending on instance leave, a wipe, or leaving the arena.

<h3>Dispel</h3>

- A warning for the next Shield to dispel.    
- An Alert when it's time to Dispel.

<h3>Challenge Mode</h3>

- A Warning for Blue Square spawns.    
- An Alert to move into your Blue Square.

<!-- ==================== SAMAROG ====================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Samarog</h2>

These are <b>Single-Phase timers</b>, activating when combat begins, and ending on instance leave, a wipe, or leaving the arena (there is a bit of wiggle room for timers to persist if thrown into the instant-kill spikes).

<h3>Spear Spawns</h3>

- A Warning when Spears will spawn.    
- An Alert when Spears are spawning.

<h3>Challenge Mode</h3>

- Warnings for each of the 12 Spear Spawns.    
- Markers for the next Spear Spawn location.    
- Warnings for each of the 10 Spear Returns.    
- Warnings for each Inevitable Betrayal.

<!-- ==================== DEIMOS ====================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Deimos</h2>

These are <b>Hotkey timers</b>, which are activated by pressing their respective hotkeys once combat has begun, and end when you leave the instance, a wipe, or press their respective hotkeys again.

<h3>Unnatural Signet</h3>

<i>Note: This assumes 0% Alacrity on Saul!</i>

- A Warning until Saul does his next Unnatural Signet.    
- An Alert when the burst window is active.

<h3>Oils</h3>

- A Warning for each Oil spawn.    
- An Alert when to move out of a spawned oil.

<!-- ==================== SOULLESS HORROR ====================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Soulless Horror</h2>

This is a <b>Hotkey timer</b>, activating when its hotkey is pressed once combat has begun, and ending when you leave the instance, a wipe, or by pressing the hotkey again.

- A Warning for each Golem Spawn.
- An Alert when a Golem has spawned.

<!-- ==================== DHUUM =============================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Dhuum</h2>

Most are <b>Single-Phase timers</b>, activating when combat begins, and ending on instance leave, a wipe, or leaving the arena.    
Dhuum's Shackles is a <b>Hotkey timer</b>, activating when pressing its hotkey once combat has begun, and ending on instance leave, a wipe, or pressing the hotkey again.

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

<h3>Shackles</h3>

- A Warning until the next set of Shackles are applied.    
- An Alert when Shackles need to move away from one another.

<!-- ==================== TWIN LARGOS ============================================================ -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Twin Largos</h2>

These are <b>Multi-Phase timers</b>, activating when combat begins, and ending on instance leave, a wipe, or moving too far away from the active platform.

- A Warning for the next breakbar.    
- An Alert to break the bar.

<!-- ==================== QADIM ============================================================ -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Qadim</h2>

Lamp1/2/3 is a <b>Multi-Phase timer</b>, activating when entering the Lamp for the first time once combat begins, and ending on instance leave, a wipe, or leaving the arena.    
Lamp3 only is a <b>Single-Phase timer</b>, activating when entering the Lamp for the first time once combat begins, and ending on instance leave, a wipe, or leaving the lamp's area.

- Warnings for the time until the next breakbar.    
- Markers for the best path through the Lamp maze for each phase.

<!-- ==================== DUNGEONS ================================================================= -->
<h1>Dungeons</h1>

<!-- ==================== AC: GRAVELINGS ============================================================ -->
<h2><img src="https://assets.gw2dat.com/602776.png" width="30" height="30"> Ascalonian Catacombs: P3 Gravelings</h2>

This is a <b>Hotkey timer</b>, activating when its hotkey is pressed, and ending when leaving the area / waypointing away, or by pressing the hotkey again.

- Warnings for each Graveling Tunnel spawn.    
- Markers where the next Graveling Tunnel will spawn.