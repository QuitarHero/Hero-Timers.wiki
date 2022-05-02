<h1>Timers</h1>

in editing progress, ignore until this message goes away.

> ### Contents
> 1. [Description]()    
> 1. [Installation]()    
> 1. [Developer Notes]()    
> 1. [Strikes]()    
> 4.1. [Kaineng Overlook]()    
> 1. [Raids]()    
> 5.1. [Sabetha the Saboteur](https://github.com/QuitarHero/Hero-Timers/wiki#sabetha-the-saboteur)    
> 5.2. [Slothasor](https://github.com/QuitarHero/Hero-Timers/wiki#slothasor)    
> 5.3. [Bandit Trio](https://github.com/QuitarHero/Hero-Timers/wiki#bandit-trio)    
> 5.4. [Matthias](https://github.com/QuitarHero/Hero-Timers/wiki#matthias)    
> 5.5. [Xera](https://github.com/QuitarHero/Hero-Timers/wiki#xera)    
> 5.6. [Cairn the Indomitable](https://github.com/QuitarHero/Hero-Timers/wiki#cairn)    
> 5.7. [Mursaat Overseer](https://github.com/QuitarHero/Hero-Timers/wiki#mursaat-overseer)    
> 5.8. [Samarog](https://github.com/QuitarHero/Hero-Timers/wiki#samarog)     
> 5.9. [Dhuum](https://github.com/QuitarHero/Hero-Timers/wiki#dhuum)    
> 5.10. [Twin Largos](https://github.com/QuitarHero/Hero-Timers/wiki#twin-largos)    
> 5.11. [Qadim](https://github.com/QuitarHero/Hero-Timers/wiki#qadim)     

<h2>Description</h2>

Timers are a combination of alerts, warnings, markers, and trails that show up at varying timestamps throughout a combat encounter. They are used by  [Blish HUD](https://github.com/blish-hud)'s Timer Module. Timers can automatically start upon getting into combat, or when entering a specific area.    

- <b>Alerts</b> are notifications that do not have a countdown displayed. They are most commonly used to display an ongoing threat, mechanic, or otherwise relevant information.    
- <b>Warnings</b> are notifications that do have a countdown displayed. They are most commonly used to display how long until a threat or mechanic happens, or how long it takes to complete.    
- <b>Markers</b> are icons that exist within the game space. They are most commonly used to provide locational information that an Alert or Warning can not.    
- <b>Trails</b> are textured lines from the player's dynamic position to another specified position. They are most commonly used to provide a directional aide for relevant mechanics.

<h2>Installation</h2>

1. Download the latest [release](https://github.com/QuitarHero/Hero-Timers/releases).    
2. Place the `.zip` in `Documents/Guild Wars 2/addons/blishhud/timers`.    
By default, there is no need to extract the file; it works as intended in its `.zip` format. If you'd like to change or edit any timer, you can extract the `.zip` in the `/timers` directory.    
3. Reload the Timer Module.

<h2>Developer Notes</h2>

- Some of the more complex timers (Xera, Qadim) may not reset properly. If that happens, simply toggle off/on the timer after a wipe to completely reset it.    
- Some timers are not listed below (like SH Pushing, Deimos, Dhuum Shackles, and AC's Graveling Spawns). These are hot-key timers that are not currently implemented well with the module. They are fully functional and *should* work by pressing `RightAlt` in combat with the respective boss, with the exception of Deimos' Unnatural Signet, which works with `LeftAlt`. If you want to use the timers but don't like the current hotkeys, you'll need to change it in their respective `.bhtimer` files.

<!-- ==================== STRIKES ================================================================= -->
<h1>Strikes</h1>

<!-- ==================== KAINENG OVERLOOK ================================================================= -->
<h2><img src="https://assets.gw2dat.com/2271016.png" width="30" height="30"> Kaineng Overlook</h2>

This is an <b>Automatic</b> timer, beginning when you <i>enter</i> Minister Li's platform. Trio and Duo Phases are activated when Minister Li throws the group back to the main platform, and Minister Li's timers are activated when re-entering his platform. Due to the fact that the timer relies on <i>your entry</i> into an area, Minister Li's timers may be inaccurate if you are either not the first to arrive, or don't go up with the group. The Trio and Duo Phases are unaffected by this, as everyone enters the main platform at the same time.    
This timer details all static information related to the fight.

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

<h4>All Cannons</h4>

- Displays a countdown for the next cannon and to throw during the approximate 5s window.

<h4>Specific Cannons</h4>

- Displays a countdown to the next cannon the cannoneer has to go to, with a pre-emptive trail to aide finding where it is when it's time to go up.

- For 1/3 Cannon (skip south), no South cannon countdowns nor trails will be provided, if your group skips this cannon.

- For 2/4 Cannon (skip east), no East cannon countdowns nor trails will be provided, if your group skips this cannon.



<!-- ==================== SALVATION PASS ============================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Salvation Pass</h2>

<!-- ========== Slothasor ========== -->
<h3>Slothasor</h3>

- Displays a countdown until the next Mushroom becomes available to eat, with a small warning after it spawns.

- Displays a countdown until the next Volatile Poison is put on a player, with a small warning to go put it away from group.

- Displays a countdown for each Slubling group spawn throughout the fight.

<!-- ========== Bandit Trio ========== -->
<h3>Bandit Trio</h3>

- Displays a countdown for each Boss's spawn.

- Displays a warning whenever a Bandit Saboteur is incoming.

- Displays a warning when Mortars are soon.

<!-- ========== Matthias ========== -->
<h3>Matthias</h3>

- Displays a countdown until the next Corruption is put on a player, with a small warning to go to a specific marker.

  - I generally put markers as such: Arrow at SW, Circle at NW, Heart at NE, and Square at SE. Other groups may differ, and since raw directions aren't really used in the fight, if markers differ in your group, treat the warnings as to go where-ever you need to.

- Displays a countdown until the next Sacrifice. Only the first four sacrifices are supported.

- This timer comes in three different flavors; one with trails for corruptions, one with markers for corruptions, and one with neither.



<!-- ==================== STRONGHOLD OF THE FAITHFUL ================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Stronghold of the Faithful</h2>

<!-- ========== Xera ========== -->
<h3>Xera</h3>

<h4>Phase 1</h4>

- Displays a countdown until the next Gravity Well spawn, and where to pre-emptively stand.

- Displays a countdown until the Laser hits the ground, and when it ends.

- Displays the first four tanking positions to go to in Phase 1, when relevant.

<h4>Phase 2</h4>

- Displays a countdown until the next Gravity Well spawn, and where to pre-emptively stand.

- Displays a countdown until the Laser hits the ground, and when it ends.

- Displays the first eight tanking positions to go to in Phase 2, when relevant.

  - *Note: positions may vary after the ~4-5th position depending on CC speed.*



<!-- ==================== BASTION OF THE PENITENT ====================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Bastion of the Penitent</h2>

<!-- ========== Cairn ========== -->
<h3>Cairn</h3>

<h4>All Agonies</h4>

- Displays when the next Agony is applied, and to yell at them to get off group.

<h4>Specific Agonies</h4>

- If you're baiting an agony, displays when the agony you're baiting will happen, a marker for where to stand, and when it ends. If you get ported, the marker will stay so you can find your way back. When you're on top of the marker, it will dissapear.

  - These agonies come in Kiting and No-Kiting strategies, with a specific agony for each. The exact positions I use for the markers can be found in my [Marker Pack](https://github.com/QuitarHero/Heros-Marker-Pack). Agony #1 for Kite strategy has no marker as where they go and how they kite can vary, and they have a large area to kite in.

<!-- ========== Mursaat Overseer ========== -->
<h3>Mursaat Overseer</h3>

<h4>Dispel</h4>

- Displays a countdown until the next Shield spawns (if there's an available scout) and when to Dispel.

<h4>Challenge Mode</h4>

- Displays a countdown until the next Blue Square spawn, and how much time you have to get into one.

<!-- ========== Samarog ========== -->
<h3>Samarog</h3>

<h4>Spear Spawns</h4>

- Displays a countdown until the next set of Spear Spawns in regular Samarog.

<h4>Challenge Mode</h4>

- Displays Spear Spawns as such: two markers will be placed; one where the spear is currently spawning, and another where the next one will spawn at. This will continue indefinitely in a sort of domino-effect throughout the fight. In addition, it will note which spawn out of twelve it is.

- Displays when Spear Return happens and which Spear Return it is out of ten (pre-enrage).

- Displays a countdown for the next Inevitable Betrayal.



<!-- ==================== HALL OF CHAINS =============================================================== -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Hall of Chains</h2>

<!-- ========== Dhuum ========== -->
<h3>Dhuum</h3>

<h4>All Greens</h4>

- Displays a countdown for each green and where to go (via typical marker placements) for each green in advance.

<h4>Specific Greens</h4>

- Displays a countdown until your next green, and where to go in advance (with trail assistance).

- Displays a marker significantly in advance at the next green you need to go to.

- Displays how much time you have remaining to collect 5 orbs.

- For Green 2 (kiter), this simply skips the first Green 2.

<h4>Boss Attacks</h4>

- Displays a countdown for each Dip and when to move.

- Displays a countdown until the next Soul Split, and when to look at the boss.

- Displays an alert when newly afflicted players can stay on the group. The alert will be on screen 9.5s before the Soul Split, meaning if afflicted happens simulotaneously with the alert, it should be safe to stay.

<h4>Golem Spawns</h4>

- Displays approximately when golems should spawn after the main fight begins.



<!-- ==================== MYTHWRIGHT GAMBIT ============================================================ -->
<h2><img src="https://assets.gw2dat.com/1302679.png" width="30" height="30"> Mythwright Gambit</h2>

<!-- ========== Twin Largos ========== -->
<h3>Twin Largos</h3>

- Displays when the next breakbar will happen for the boss you're fighting.

<!-- ========== Qadim ========== -->
<h3>Qadim</h3>

<h4>Lamp</h4>

- Displays where to go each time you go down in the lamp.

- Displays how much time you have until the second Hydra CC, and the second Destroyer CC.

- For Lamp #3 only, it will only display markers relating to Lamp #3.