<h1>Timers</h1>

<h3>Raids</h3>

> 1. [**Spirit Vale**](https://github.com/QuitarHero/Hero-Timers/wiki#-spirit-vale)    
> a. [Sabetha the Saboteur](https://github.com/QuitarHero/Hero-Timers/wiki#sabetha-the-saboteur)    
> 2. [**Salvation Pass**](https://github.com/QuitarHero/Hero-Timers/wiki#-salvation-pass)    
> a. [Slothasor](https://github.com/QuitarHero/Hero-Timers/wiki#slothasor)    
> b. [Bandit Trio](https://github.com/QuitarHero/Hero-Timers/wiki#bandit-trio)    
> c. [Matthias](https://github.com/QuitarHero/Hero-Timers/wiki#matthias)    
> 3. [**Stronghold of the Faithful**](https://github.com/QuitarHero/Hero-Timers/wiki#-stronghold-of-the-faithful)    
> a. [Xera](https://github.com/QuitarHero/Hero-Timers/wiki#xera)    
> 4. [**Bastion of the Penitent**](https://github.com/QuitarHero/Hero-Timers/wiki#-bastion-of-the-penitent)    
> a. [Cairn the Indomitable](https://github.com/QuitarHero/Hero-Timers/wiki#cairn)    
> b. [Mursaat Overseer](https://github.com/QuitarHero/Hero-Timers/wiki#mursaat-overseer)    
> c. [Samarog](https://github.com/QuitarHero/Hero-Timers/wiki#samarog)     
> 5. [**Hall of Chains**](https://github.com/QuitarHero/Hero-Timers/wiki#-hall-of-chains)    
> a. [Dhuum](https://github.com/QuitarHero/Hero-Timers/wiki#dhuum)    
> 6. [**Mythwright Gambit**](https://github.com/QuitarHero/Hero-Timers/wiki#-mythwright-gambit)    
> a. [Twin Largos](https://github.com/QuitarHero/Hero-Timers/wiki#twin-largos)    
> b. [Qadim](https://github.com/QuitarHero/Hero-Timers/wiki#qadim)     



<h2>Developer Notes</h2>

- Some of the more complex timers (Xera, Qadim) may not reset properly. If that happens, simply toggle off/on the timer after a wipe to completely reset it.

- Some timers are not listed below (like SH Pushing, Deimos, Dhuum Shackles, and AC's Graveling Spawns). These are hot-key timers that are not currently implemented well with the module. They are fully functional and *should* work by pressing `RightAlt` in combat with the respective boss, with the exception of Deimos' Unnatural Signet, which works with `LeftAlt`. If you want to use the timers but don't like the current hotkeys, you'll need to change it in their respective `.bhtimer` files.




<!-- ==================== SPIRIT VALE ================================================================= -->
<h2><img src="https://wiki.guildwars2.com/images/1/1f/Spirit_Vale_%28achievements%29.png" width="30" height="30"> Spirit Vale</h2>

<h3>Sabetha the Saboteur</h3>

<h4>All Cannons</h4>

- Displays a countdown for the next cannon and to throw during the approximate 5s window.

<h4>Specific Cannons</h4>

- Displays a countdown to the next cannon the cannoneer has to go to, with a pre-emptive trail to aide finding where it is when it's time to go up.

- For 1/3 Cannon (skip south), no South cannon countdowns nor trails will be provided, if your group skips this cannon.

- For 2/4 Cannon (skip east), no East cannon countdowns nor trails will be provided, if your group skips this cannon.



<!-- ==================== SALVATION PASS ============================================================== -->
<h2><img src="https://wiki.guildwars2.com/images/1/1f/Spirit_Vale_%28achievements%29.png" width="30" height="30"> Salvation Pass</h2>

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
<h2><img src="https://wiki.guildwars2.com/images/1/1f/Spirit_Vale_%28achievements%29.png" width="30" height="30"> Stronghold of the Faithful</h2>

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
<h2><img src="https://wiki.guildwars2.com/images/1/1f/Spirit_Vale_%28achievements%29.png" width="30" height="30"> Bastion of the Penitent</h2>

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
<h2><img src="https://wiki.guildwars2.com/images/1/1f/Spirit_Vale_%28achievements%29.png" width="30" height="30"> Hall of Chains</h2>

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
<h2><img src="https://wiki.guildwars2.com/images/1/1f/Spirit_Vale_%28achievements%29.png" width="30" height="30"> Mythwright Gambit</h2>

<!-- ========== Twin Largos ========== -->
<h3>Twin Largos</h3>

- Displays when the next breakbar will happen for the boss you're fighting.

<!-- ========== Qadim ========== -->
<h3>Qadim</h3>

<h4>Lamp</h4>

- Displays where to go each time you go down in the lamp.

- Displays how much time you have until the second Hydra CC, and the second Destroyer CC.

- For Lamp #3 only, it will only display markers relating to Lamp #3.