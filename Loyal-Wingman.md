# Loyal Wingman

Spawn your own saved crafts in flight as drones that fly with you or against you, in formation, with their own weapons. Loyal Wingman is NextSpawn (the spawning) and Drone Core (the drone pilot) in one file.

File: `LoyalWingman.dll` · Versions in Release 1.4: NextSpawn 0.7.34, Drone Core 0.3.86

## 1. Make a drone in the editor

A drone is any saved craft whose cockpit is a **Drone Core**.

1. Open your craft in the editor.
2. In the **Command** parts list, pick **Drone Core** and confirm **Replace Cockpit with Drone Core?**. Your cockpit's name and its place on the craft stay the same.
3. Open the Mod Settings tab and open the Drone Core Settings tab:
   - **Behavior:** how it flies (see below).
   - **Navigation:** altitude, speed, turn rate and direction.
   - **Flight tuning:** climb pitch, climb speed, maximum bank and a few more. You can leave these alone. The drone tunes itself.
4. Adjust the settings and then press save settings.
5. Save the craft.

To turn it back into a normal craft, select the part and press **Revert to Cockpit**.

### Behaviors

| Behavior | What the drone does |
|---|---|
| Trainer | Flies, uses no weapons. Good for formation practice. |
| Lvl1 | Flies and fights with its weapons |
| Epic | Flies and fights with more skill |
| Tanker | Flies as a tanker and uses no weapons. It levels out and holds steady when you fly in close. |

You can also change the behavior in flight, in Drone Core's settings.

### Auto tune

On a craft's first flight as a drone, Drone Core measures how the craft handles and saves its own tuning. Every drone of that craft flies with it from then on. Change the craft and it tunes again on its next flight. **Retune** in Drone Core's settings makes it measure again.

## 2. Spawn it in flight

Open the game's own **Spawn** menu. Loyal Wingman's window takes its place.

1. Pick a craft under **Crafts**. Your saved crafts are listed, plus the game's stock drone, SAM, tank and SAM radar. With [Craft Organizer](Craft-Organizer) installed, the list shows your folders and pictures.
2. Set where it appears:
   - **Place: Player** puts it near you, in the air, using **Distance (m)**, **Direction (°)**, **Speed (m/s)** and **Altitude (m)**.
   - **Place: Runway** puts it on the runway, and it takes off on its own.
3. Pick **Spawn as: Friendly** or **Enemy**.
4. Press **Spawn**.

### Crafts already in the world

Spawned crafts are listed under **In the world**. Select one, then:

| Button | What it does |
|---|---|
| View | Moves your camera to it |
| Take control | You fly it. Drone Core gives you the stick. |
| Return | Back to your own craft |
| Despawn | Removes it |
| Side: Friendly / Enemy | Changes which side it's on |

### Formations

Friendly and enemy drones each fly their own formation. Set **Friendly formation** and **Enemy formation**, each with its own spacing:

Off · Echelon R · Echelon L · Vic · Line abreast · Trail

**Labels** shows a name tag over each spawned craft: blue for friendly, red for enemy.

## 3. Give orders

Press the **middle mouse button** in flight to open the order ring.

- **Wingmen:** Form up · Formation › (pick a shape) · Weapons free · Weapons hold · Break (fly free)
- **Camera reset:** puts the camera on the current craft back to its start view

## Flying a drone yourself

- Move your camera to a drone and its HUD and readouts switch to it. Drone Core keeps flying it.
- Press the **autopilot hotkey** (default **Shift+F9**) to take the stick. Press it again to hand the drone back to Drone Core.
- Move the camera back to your own craft to return. Your own craft keeps flying on its autopilot while you're away.

You can change the autopilot hotkey in Drone Core's settings.

## Settings

Under the gear: NextSpawn and Drone Core.

| Setting | What it does |
|---|---|
| Wreck removal (s) | How long wrecks stay before they're removed. 0 means never. Up to 600. |
| World smoothing | Smooths the motion of spawned crafts |
| Steady hinges | Off by default. Makes the hinged parts of crafts you spawn hold steadier. |
| Verbose log | Off by default. More detail in the log, for bug reports. NextSpawn and Drone Core each have their own switch. |

A spawned craft whose physics goes wrong is put back to its last good moment. If it goes wrong again right away it is frozen in place.

## With other mods

- [Madhouse Multiplayer](Madhouse-Multiplayer): drones you spawn show on every player's screen. A Friendly drone is on your team.
- [Flyout Refuel & Rearm](Refuel-and-Rearm): drones can go home to be refueled and rearmed.
- [Diagnostic Suite](Diagnostic-Suite): drones use their crafts' real radar signatures.
- Without Loyal Wingman, Madhouse uses a basic spawner of its own.
