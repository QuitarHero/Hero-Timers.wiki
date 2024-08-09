<h1>Timers</h1>

> ### Contents
> 1. [Description](https://github.com/QuitarHero/Hero-Timers/wiki#description)    
> 1.1. [Types of Timers](https://github.com/QuitarHero/Hero-Timers/wiki#types-of-timers)    
> 1.2. [Definitions](https://github.com/QuitarHero/Hero-Timers/wiki#definitions)    
> 2. [Features](https://github.com/QuitarHero/Hero-Timers/wiki/Home/#features)
> 3. [Installation](https://github.com/QuitarHero/Hero-Timers/wiki#installation)    
> 3.1. [Module Method](https://github.com/QuitarHero/Hero-Timers/wiki#module-method)    
> 3.2. [Manual Method](https://github.com/QuitarHero/Hero-Timers/wiki#manual-method)    
> 4. [Misc Info](https://github.com/QuitarHero/Hero-Timers/wiki#miscellaneous-information)    

<h2>Description</h2>

Timers are a combination of alerts, warnings, markers, and/or trails that show up at varying timestamps throughout a combat encounter. They are used by  [Blish HUD](https://github.com/blish-hud)'s Timer Module. If for any reason a timer doesn't properly reset (such as being resurrected by your group after a wipe), you can either toggle the timer in the timer tab to manually reset it or use the module's reset button.

<h3>Types of Timers</h3>

- <b>Automatic Timers</b> begin on combat start, and end when you either leave the encounter's area of effect, or get out of combat (<i>which includes dying!</i>).    
These timers include: Sabetha, Slothasor, Bandit Trio, Matthias, Xera, Cairn, Mursaat Overseer, Samarog, Dhuum, Twin Largos, Qadim, Aetherblade Hideout, and Kaineng Overlook.  
  - Some timers for encounters with distinct phases that have substantial player movement (such as Xera's 50% gliding phase and Kaineng Overlook's phases) requires said movement to function correctly. This also means that those timers won't progress to the next phase if you are defeated. An example of this is if you die fighting Qadim in phase 1 and you were on Lamp 1/2/3 duty, you will not be able to see the second and third paths (since you can't go back inside the lamp), and won't be able to know precisely how long until the Destroyer's second breakbar.  
  
- <b>Hotkey Timers</b> are timers that either automatically begin and requires pressing a hotkey to advance the timer to the next section, or requires a hotkey to be pressed in order to begin.  
These timers include: Deimos, Soulless Horror, Dhuum's Shackles, Ascalonian Catacombs, Harvest Temple, Old Lion's Court, and the Temple of Febe.

<h3>Definitions</h3>

- <b>Alerts</b> are notifications that do not have a countdown displayed. They are most commonly used to display an ongoing threat, mechanic, or otherwise relevant information.    
- <b>Warnings</b> are notifications that have a countdown displayed. They are most commonly used to display how long until a threat or mechanic happens, and how long it takes to complete.    
- <b>Markers</b> are icons that exist within the game space. They are most commonly used to provide locational information that alerts and warnings can not.    
- <b>Trails</b> are textured lines from the player's position to another position. They are most commonly used to provide a directional aide for relevant mechanics.

<h2>Features</h2>

- [Raid Timers](https://github.com/QuitarHero/Hero-Timers/wiki/Raids)    
- [Strike Timers](https://github.com/QuitarHero/Hero-Timers/wiki/Strikes)    
- [Dungeon Timers](https://github.com/QuitarHero/Hero-Timers/wiki/Dungeons)
- [Simulation Timers](https://github.com/QuitarHero/Hero-Timers/wiki/Simulations)

<h2>Installation</h2>

<h3>Module Method</h3>

1. Download the latest Timer Module from Blish HUD's in-game Module Repo.    
2. Enable the Timer Module.    
3. Download the latest Timer Pack release when prompted by the Timer Module.    
4. Press 'continue.' If there are issues with this prompt, restart Blish HUD or disable/enable the module.

<h3>Manual Method</h3>

1. Download the latest Timer Module from Blish HUD's in-game Module Repo.    
2. Download the latest [Timer Pack](https://github.com/QuitarHero/Hero-Timers/releases/latest) release.
3. Put the `.zip` in `Documents/Guild Wars 2/addons/blishhud/timers`. If the `/timers` folder does not exist, create it.    
<i>Note: This works as intended in it's `.zip` form; there is no need to extract it. If you would like to make edits to any timers, extract the contents of the `.zip` in the same directory, and remove the `.zip`. Then open any `.bhtimer` file in a text editor (they're just `.json` files).</i>    
<i>Note 2: If you previously had `Hero-Timers.zip`, you can delete it. All future releases will use `Hero.Timer.Pack.zip`.</i>
4. Enable the Timer Module in-game.    
5. Press 'skip' when prompted to update. If there are issues with this prompt, restart Blish HUD or disable/enable the module.

<h3>Miscellaneous Information</h3>

You can enable/disable any timer like you would add an achievement to your watchlist in-game. Make sure you assign a hotkey to the first two hotkey options provided by the Timer Module base settings (where you'd enable/disable the module), and properly position your notifications by using the in-module settings (<i>when the module is enabled, go to the tab to the left, then at the bottom there is a 'settings' option. Add a test alert and move where you'd like. Some timers (like KO:CM) put 8-9 notifications on screen simulotaneously!</i>).