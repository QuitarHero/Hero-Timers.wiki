<h1>Timers</h1>

> ### Contents
> 1. [Description](https://github.com/QuitarHero/Hero-Timers/wiki#description "https://github.com/QuitarHero/Hero-Timers/wiki#description")    
> 2. [Features](https://github.com/QuitarHero/Hero-Timers/wiki/Home/#features "https://github.com/QuitarHero/Hero-Timers/wiki/Home/#features")
> 3. [Installation](https://github.com/QuitarHero/Hero-Timers/wiki#installation)    
> 3.1. [Blish HUD Method](https://github.com/QuitarHero/Hero-Timers/wiki#blish-hud-method "https://github.com/QuitarHero/Hero-Timers/wiki#blish-hud-method")    
> 3.2. [Nexus Method](https://github.com/QuitarHero/Hero-Timers/wiki#nexus-method "https://github.com/QuitarHero/Hero-Timers/wiki#nexus-method")    
> 3.3. [Manual Method](https://github.com/QuitarHero/Hero-Timers/wiki#manual-method "https://github.com/QuitarHero/Hero-Timers/wiki#manual-method")    
> 4. [Types of Timers](https://github.com/QuitarHero/Hero-Timers/wiki#types-of-timers "https://github.com/QuitarHero/Hero-Timers/wiki#types-of-timers")    
> 4.1. [Automatic](https://github.com/QuitarHero/Hero-Timers/wiki#automatic)    
> 4.2. [Hotkey](https://github.com/QuitarHero/Hero-Timers/wiki#hotkey)    
> 5. [Definitions](https://github.com/QuitarHero/Hero-Timers/wiki#definitions)

<h2>Description</h2>

Timers are a combination of alerts, warnings, markers, and trails that aim to help players in providing static time-related information about encounter mechanics in a visual format to help alleviate information overload so players can put more focus on other mechanics & their rotations. They are used by [Blish HUD](https://blishhud.com/ "https://blishhud.com/")'s [Timer Module](https://blishhud.com/modules/?module=Charr.Timers_BlishHUD "https://blishhud.com/modules/?module=Charr.Timers_BlishHUD") and [Nexus](https://raidcore.gg/Nexus "https://raidcore.gg/Nexus")'s [TaimiHUD addon](https://github.com/TaimiHUD/TaimiHUD "https://github.com/TaimiHUD/TaimiHUD").    

<h3>Features</h3>

- [Heart of Thorns]("WIP"), [Path of Fire]("WIP"), and [Janthir Wilds]("WIP") Raid Timers.    
- [Core]("WIP"), [End of Dragons]("WIP"), [Secrets of the Obscure]("WIP"), and [Visions of Eternity]("WIP") Boss Encounter Timers.
- [Dungeon]("WIP") Path Timers.
- [Harvest Temple CM Simulation]("WIP").

<h2>Installation</h2>

<h3>Blish HUD Method</h3>

1. Log into Guild Wars 2.    
2. Launch Blish HUD.    
3. Open Blish HUD, go to the 'Module Repo,' and download the latest Timer Module.    
4. Find the Timer Module under the 'Manage Modules' section and enable it.    
5. On the left side of the main Blish HUD window, click on the hourglass.    
6. Download the latest Timer Pack release when prompted.    
7. Press continue. If there are issues with this prompt, restart Blish HUD or disable & re-enable the module.    
8. Done!

<h3>Nexus Method</h3>

1. Log into Guild Wars 2.
2. Open Nexus, go to the 'Library' tab, and download TaimiHUD.    
3. Return to the 'Installed' tab and enable the TaimiHUD addon.    
4. Either press the 'Configure' button and scroll down or press `Alt + Shift + M` to open TaimiHUD's primary window.    
5. Navigate to the 'Data Sources' tab.    
6. Find "Hero's Timers ~QuitarHero" under the Remote section.    
7. Go to the right and press 'Download.'    
8. Navigate to the 'Encounter Timers' tab and you're done. Make sure to familiarize yourself with the timer window (`Alt + Shift + K`) and relevant settings.    

<h3>Manual Method</h3>

<h4>Blish HUD</h4>

1. Exit Blish HUD.
2. Download the latest [Timer Pack](https://github.com/QuitarHero/Hero-Timers/releases/latest "https://github.com/QuitarHero/Hero-Timers/releases/latest") release.    
<i>If you want a version inbetween releases, Log into your Github account, go to the [Actions](https://github.com/QuitarHero/Hero-Timers/actions "https://github.com/QuitarHero/Hero-Timers/actions") tab, click on the top-most workflow, and download the artifact. Once the artifact has been downloaded, extract the contents of it so you're left with a `Hero.Timer.Pack.zip`.</i>    
3. Put `Hero.Timer.Pack.zip` at the following directory: `Documents/Guild Wars 2/addons/blishhud/timers`. If the `/timers` folder does not exist, create it.    
<i>Note: This works as intended in its `.zip` form; there is no need to extract it. If you would like to make edits to any timers, extract the contents of the `.zip` in the same directory and remove the `.zip`. Then open any `.bhtimer` file in a text editor (they're just `.json` files).</i>    
4. Launch Blish HUD and you're done.    

<h4>Nexus</h4>

Work in Progress

<h2>Types of Timers</h2>

<h3>Automatic</h3>

<u>Automatic</u> timers are timers that require no hotkeys nor user interaction other than enabling the timer. They activate on combat start (regardless if the encounter actually began or not) and finish when either leaving the encounter's arena or when arriving out of combat (which includes being defeated). Most timers will maintain their features after being defeated so those who are can still aide the group, but it is not perfect; timers are designed to ensure they can be reset over persisting after being defeated.       
Some automatic timers require encounter-wide movement in order to function correctly; examples would be Qadim's Lamps and Xera's Gliding Phase. Due to how these kinds of timers are designed they will not progress to the next phase if said movement does not happen (by whatever means, such as being defeated).    
- These timers include: Sabetha, Slothasor, Bandit Trio, Matthias, Xera, Cairn, Mursaat Overseer, Dhuum <i>(except Shackles)</i>, Twin Largos, Qadim, Kaineng Overlook, Ura <i>(Rising Pressure only)</i>, and Kela <i>(Scalding Waves only)</i>.    

<h3>Hotkey</h3>

<u>Hotkey</u> timers are timers that do require additional user input outside of simply enabling the timer Most timers will activate on combat start (timers that don't will have instructions when hovering over the 'book' icon) and finish when either arriving out of combat, or when pressing the associated hotkey enough times while out of combat. They will require the player to press a hotkey (a 'Trigger Key,' which can be defined in the module's / addon's settings) at notable portions of the fight in order to progress the timer to the next phase. This is because each group has variable amounts of damage & breaking ability and the timer can't know the group's progress in the encounter nor how well the group can perform various mechanics; this is where user input is required in order to bridge this gap. Due to this, all hotkey timers have a delay of `0.5` seconds in an effort to account for user reaction-time.    
- These timers include: Old Lion's Court, Ascalonian Catacombs, Deimos, Dhuum <i>(Shackles only)</i>, Harvest Temple, Temple of Febe, Decima, Greer, Ura <i>(Toxic Geysers only)</i>, Kela <i>(Executors only)</i>, and the HTcm Simulation.    

<h2>Definitions</h2>

- <b>Warnings</b> are notifications that have a countdown displayed. They are most commonly used to display how long until a threat or mechanic happens, and how long it takes to complete.    
- <b>Alerts</b> are notifications that do not have a countdown displayed. They are most commonly used to display a confirmation that the timer has activated in combat and otherwise for immediate, reactionary threats & mechanics.    
- <b>Markers</b> are icons that exist within the game space providing precise, locational information that alerts & warnings can not.    
- <b>Trails</b> (or Directions) are textured lines that dynamically follow the player's position to a static separate position. They are most commonly used to provide an additional directional aide for relevant mechanics.    