# Flyout Refuel & Rearm (R+R)

Refuel, reload your guns and get your fired missiles back without landing. R+R also replaces the game's Weapon Systems window with a map of your craft, where you can swap the missiles on any pylon.

File: `FlyoutRefuelRearm.dll` · Version in Release 1.4: 0.1.69

## What a service does

One service refills your fuel and cannon ammunition and puts back every original missile you've fired. Missiles come back on the hardpoint or missile core they were fired from, whatever parts they're built from, modded parts included. Missile separators and decouplers are not rearm points.

## Where you can be serviced

A service only runs inside a **service zone**:

- the place you spawned
- the game's own refueling ports
- custom zones you add yourself: **Add current location as zone** on R+R's settings page

A zone has a 100 m radius by default, and the radius can go up to 10 km. By default you also have to be stopped (under 0.5 m/s). Set **Max groundspeed** to **0** to be serviced while you fly through a zone.

## Getting serviced

R+R has two modes, set on its settings page:

- **Manual:** press **Service** (or your **service key**) for one service.
- **Auto:** press **Start automatic service**. From then on you're serviced whenever you're in a zone.

Fuel and cannon each take as long as their **duration** setting, after an **initial delay**.

## The weapons map

Open the game's **Weapon Systems** window in flight. R+R shows a top-down map of your craft with every pylon where it really is.

- **Pick a pylon:** click it. Double-click picks it and its mirror twin together. Click a row in the loadout list to pick a whole group.
- **Remove:** takes the stores off what you picked.
- **Replace:** pick a missile in the **Fired missiles** list on the left, then press Replace to put it on the pylon, pair or group you picked. The three small buttons between Remove and Replace line it up at its nose, middle or tail.

The Fired missiles list fills up as you play. Fire a missile and get it rearmed, and it's added to the list. The loadout list shows each weapon system's live and total count and its guidance (radar, anti-radiation, guided).

**Remove / Replace allowed** on the settings page decides whether you can do this anywhere or only inside a service zone.

## Settings

Under the gear: R+R. Press **Save settings** to keep your changes. **Close** throws the changes away.

| Setting | What it does |
|---|---|
| Enabled | R+R on or off |
| Mode | Manual or Auto |
| Fuel / Cannon | Which to refill |
| Remove / Replace allowed | Anywhere, or service zone only (the default) |
| Initial delay | Seconds before a service starts (0 to 600, default 3) |
| Fuel duration / Cannon duration | Seconds each refill takes (defaults 30 and 20) |
| Max groundspeed | The fastest you can be moving to be serviced (0 to 10 m/s, default 0.5). 0 means in flight. |
| Zone radius | The radius of the spawn zone, ports and new custom zones (1 to 10,000 m, default 100) |
| Service key | No key by default. Press **Capture key**, then the key or combination you want. **Clear key** removes it. Shift+F9 and Shift+F10 are taken by Loyal Wingman. |
| Add current location as zone / Remove last custom zone | Your own service zones |
| Verbose log | Off by default. More detail in the log, for bug reports. Set at once, without Save settings. |

## With other mods

- [Loyal Wingman](Loyal-Wingman): Drone Core drones fly home to be refueled and rearmed by R+R. A drone set to **Tanker** levels out and holds steady when you fly in close.
- [Madhouse Multiplayer](Madhouse-Multiplayer): other players see your rearmed missiles, even if they don't have R+R. In a **Guns only** lobby, missile cores don't rearm.
