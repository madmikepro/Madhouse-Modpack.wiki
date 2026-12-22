# HUDCycle

Move, resize and hide the parts of the flight HUD, change the weather readout's units, and play GIFs on the game's loading screens.

File: `FlyoutHudCycle.dll` · Version in Release 1.4: 0.3.13 (with GifMeLoading 0.1.2 inside)

## Edit your HUD layout

Open HUDCycle's page under the gear. It shows a preview of your HUD.

1. Click a widget in the preview, or press **Widgets** and pick it from the list.
2. Drag it, or type its **X**, **Y** and **Size** in percent of the screen.
3. Set **Show** to **No** to hide it (a few widgets can't be hidden).
4. Press **Save**. **Cancel** throws your changes away.

Widgets you can move: Horizon, Compass, Engines, Throttle, Input, Trims, RWR, Radar, Time and Weather, and since Release 1.4 the other parts of the flight HUD too, such as the missile crosshair, the warnings panel, and what other mods add ([Madhouse Multiplayer](Madhouse-Multiplayer)'s notices and health bar). Each part moves and hides as one piece.

- A part the game isn't showing right now is drawn dim, with "(not shown now)" under its name.
- **Ignore in editor** takes a widget's box out of the preview so it doesn't cover the others. It changes nothing in flight.

- **Snap to grid** lines things up. Set the **Grid spacing** from 0.1 to 10 percent.
- **Reset selected** puts one widget back where the game had it. **Reset All** resets the whole layout.
- The radar preview can be shown small or large.
- **Verbose log** on the window's top bar (off by default) is for bug reports.

## Weather units

The weather readout can show:

- **Temperature:** °C or °F
- **Pressure:** kPa, Pa or bar
- **Wind speed:** m/s, km/h, mph or knots

## Hiding the HUD

**P** hides and shows the HUD, as in the plain game. With HUDCycle installed, P also hides the Mod Settings gear, so your screenshots are clean.

## GIFs on the loading screen (GifMeLoading)

Put `.gif` files in the game's own loading screen folder:

```
%USERPROFILE%\AppData\LocalLow\Stonext Games\Flyout\Loading Screens
```

Each time a loading screen comes up, one picture is picked at random from the game's own pictures and your GIFs. A GIF plays at its own speed and keeps its shape, with black bars at the sides or top and bottom. See-through parts show as black. Very large GIFs are cut short, so keep them reasonably small.
