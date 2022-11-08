# Simulation Features

this is not done pls ignore ty :)

> <h3><b>Contents</b></h3>
> 
> 1. <b>[Harvest Temple (CM)]()</b>

<h2>About</h2>

Simulations are limited, re-creations of encounters for educational purposes. They allow you to view the encounter in real-time, in-game without the risk of failure, to observe, learn, practice, and more.

<h1>Harvest Temple Challenge Mode</h1>

<h2>Summary</h2>

The Harvest Temple Challenge Mode Simulation is a re-creation of the full encounter as it is suppose to progress; it does not include unintended, fast, and/or otherwise bugged scenarios. All Dragons and Purification phases are supported, and can be cycled through at will.

<h2>Features</h2>

<h3>General</h3>

All of the following have the following features in their respective phases, where relevant.

<h4>Dragonvoid Phases</h4>

- When the Dragonvoid spawns (and is attackable).    
- When the Dragonvoid acquires boons.    
- When the 'Share the Void' mechanic happens and how long until completion.    
- When the 'Spread' mechanic happens and how long until detonation.    
- When 'Void Pools' are applied and how much time there is to place them.    
- An expanding Center Orb.    
- Additional Center Orb markers denoting how close to the center you can be for relevant mechanics.    
- An animation for 'Share the Void' circles displaying how long until completion (via inner circle shrinking).    
- Markers before 'Share the Void' happens displaying their location beforehand.    
- Markers during 'Share the Void' displaying where the next set are located.    

<h4>Purification Phases</h4>

- When and where Void Melters, Champions, and the Heart spawn in.    
- When Void Discharges happen and at which discharge Voidwalker loses eligibility.    
- Where each Purification circle spawns.    
- Where the first 'Share the Void' set will be in the following Dragonvoid.    
- All expanding Side Orbs.

<h3>Jormag</h3>

- When both variants of Jormag's "Breath of Jormag" happen and how long they last.    
- When Jormag's "Lightning of Jormag" happens and how long it lasts.    
- When Jormag's "Icy Spikes" attack happens and how long it lasts.    
- An animation for Jormag's three 'Void Pool' Breaths.    
- An animation for Jormag's swirl 'Void Pool' Breath.    
- An animation for Jormag's three 'Spread' Breaths.

<h3>Primordus</h3>

- When "Jaws of Destruction" happens, how long to move out of it's area of effect, and how long until the damaging AoE dissipates.    
- When "Lava Slam" happens.      
- An animation for Primordus's Jaws of Destruction.    
- An animation for Primordus's Lava Slam.

<h3>Kralkatorrik</h3>

- When 'Branding Beams' happen and how long they last.    
- When 'Crystal Barrage' happens and how long they last.    
- An animation for Kralkatorrik's Left Side Beam.    
- An animation for Kralkatorrik's Right Side Beam.    
- An animation for Kralkatorrik's Center Beam.

<h3>Mordremoth</h3>

- When 'Poison Roar' happens and how long until general impact.    
- When 'Shock Waves' happen and how long until each spawn.    
- Markers for each 'Poison Roar' pre-spawn locations, actual spawn locations, and when they're actually impacted.    
- An animated Shock Wave each time it happens, with it's corresponding Attack Indicator.

<h3>Zhaitan</h3>

- When 'Zhaitan's Reach' spawn in.    
- When 'Putrid Deluge' indicator circles spawn, how long to move out of them, and how long it lasts.    
- When 'Claw Slam' happens.    
- When 'Scream of Zhaitan' happens.    
- Markers for Putrid Deluge's attack; before they spawn-in, when they would actually spawn-in in-game, and their lingering circles.    
- Markers for the Claw Slam attack.    
- An animation for the Scream of Zhaitan attack.

<h3>Soo-Won P1 & P2</h3>

- When 'Magic Hail' happens and how long until completion.    
- When 'Tsunami Wave' happens and how long until the wave is approximately at or past the far 'Share the Void'.    
- When 'Claw Slap' happens and how long until it hits.    
- When 'Tail Slam' happens and how long until the wave reaches the edge of the arena.    
- When 'Void Beam' happens and how long it lasts.    
- Markers for Tsunami Wave's slam location and it's Magic Hail circles.    
- An animated Wave for Tsunami and Tail Slam, with their corresponding Attack Indicators.    
- Markers for Claw Slap's conical indicator in-game, the actual safe area not displayed in-game, and it's Magic Hail circles.    
- Markers for Tail Slam's rectangle indicator in-game and it's Magic Hail circles.    
- Markers for Void Beam's attacks and how long their AoE's linger.

<h3>Does not display</h3>

- <u>Jormag's third 'Share the Void' set</u>    
<i>I just don't have a recent log to inspect to acquire the data, and I haven't had the opportunity to get a group to intentionally make Jormag take longer than it should to get it.</i>
- <u>Jormag's Icy Spike Attack Boundary</u>    
<i>Jormag has been the most painful Dragonvoid to simulate and I need a break from it. This will require a lot of manual testing and confirmation which will be difficult considering the nature of the attack.</i>
- <u>All Dragonvoid projectile and beam visuals</u>    
<i>This includes stuff like Jormag's "breath" coming from her mouth to their corresponding AoE's, Mordremoth's Poison Roar projectiles that come from him which impact each circle, etc. There is no good data available to even begin extrapolating the information required to simulate projectiles and even if there were, I have no easy, reproduceable method of creating the sheer amount that are required.</i>
- <u>Heart and Amalgamate movement and attacks</u>    
<i>All data displayed is hardcoded - and as such is static, so any movement/attack simulation would only be a potential example. With that in mind, it'd be useful to know what a bad, mediocre, good, and/or otherwise unique purification phase can be like, and in addition to the sheer amount of work that'd require, there's currently no good way with the module to facilitate this without inconvenient and intrusive timer spam.</i>
- <u>Actual Enemy Spawns</u>    
<i>Same reason given above.</i>
- <u>Dragon Orbs</u>    
<i>This is currently possible and available, but only as a separate timer found in my [Discord](https://discord.gg/rCEuzGz), found in the [#beta-stuff](https://discord.com/channels/436612816468836352/891884590216658964/1039471513151230023) channel (link to message). The reason it's not in the main pack by default is the significant performance degradation it has on Blish HUD, bringing it's framerate down to roughly 40FPS with both Dragon Orb timers enabled and the Main Simulation enabled. It is a sluggish experience (but still usable) that comes with the unexpected issue that as long as the timers are toggled on, even if they are not actively 'running', they will affect Blish HUD's framerate, which itself can cause many false bug reports. In short, for simplicity and due to performance concerns, until the module is optimized to not take such a performance hit, Dragon Orb timers will only be available in my pack discord.</i>

<h2>Addon Timers</h2>

Addon timers are optional timers that have unique features, either requiring separate timers to function correctly, or are variable and for ease of access have been put into separate timers. They can be run alongside the Main Simulation, functioning the same. Some addon timers require the use of 'Hotkey 1'; it's purpose being that some mechanics, such as Skullpiercer spawns and Dragon Orbs, persist over multiple phases, but then are irrelevant afterwards; pressing 'Hotkey 1' will toggle off the feature and the timer will remain "inactive" until reset.

<h3>Enemy Spawns 1</h3>

- Warnings for Void Stormseers spawns during Jormag.    
- Warnings for Void Enemy spawns starting from the beginning of Soo-Won.    
<i>Soo-Won enemy spawns supports a total of 10 minutes of spawns.</i>

<h3>Enemy Spawns 2</h3>

- Warnings for Void Skullpiercer spawns, starting from Purification 2.

<h3>Void Pools</h3>

All Void Pool locations provided are based on what my group performed when we got our kill. If you would like to change any location, here's how you can go about it:

1.) Extract `Hero.Timer.Pack.zip` into the `/timers` directory, so all the `.bhtimer` files are visible. It should look like: `/timers/StrB10 - Simulation - Void Pools 1.bhtimer`. Open the first or second timer up in a text/code editor.    
2.) In the `"phases"` section, you will see several phases for Purifications and Dragonvoids; find the dragon(s) you would like to edit. Here's an example of what you're looking for: Soo-Won P1's [Markers](https://github.com/QuitarHero/Hero-Timers/blob/577bbe7346bf74d26d79ea0c0ec166446a4fb534/timers/StrB10%20-%20Simulation%20-%20Void%20Pools%201.bhtimer#L353-L362) and [Direction](https://github.com/QuitarHero/Hero-Timers/blob/577bbe7346bf74d26d79ea0c0ec166446a4fb534/timers/StrB10%20-%20Simulation%20-%20Void%20Pools%201.bhtimer#L396-L399).    
3.) For Markers, they each have a `"position": [x, z, y],`. All that matters is the `X` and `Z` coordinates, as the `Y` is the vertical coordinate that places markers right above the spot, and the circles on the ground.    
3.1.) In-game, download the Mumble-Link module and enable it.    
3.2.) Enter a Harvest Temple instance, and walk to the spot on the arena you want the center of the Void Pool to be.    
3.3.) Toggle on the Mumble-Link UI, and where it shows `XYZ`, click the coordinates provided, and they will be copied to your clipboard. Since we only care about `X` and `Z` (or first and third numbers), you can ignore the number that roughly corresponds to `391.7##`.    
3.4.) Replace the first two numbers in each `position` with the first and third numbers you got from the Mumble-Link module.    
    Example: The current position is: `"position": [6.66952, -483.507, 392.7156],`, and the coordinates I just got are: `-1.234321234, 391.7167, -523.9878987`. The new position would now be: `"position": [-1.234321234, -523.9878987, 392.7156],`.





<h4>Void Pools 1</h4>



<h4>Void Pools 2</h4>













