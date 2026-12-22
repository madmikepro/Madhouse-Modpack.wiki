# Diagnostic Suite

Three editor tools in one file, to help you build stealthier, better-flying and better-tuned crafts.

File: `MadhouseDiagnosticSuite.dll` · Version in Release 1.4: 1.0.9 (RCS Diagnostic 1.0.44, Aero Diagnostics 0.1.21, Engine Diagnostics 0.2.1)

Each tool has its own settings page under the gear, with a **Verbose log** switch (off by default) for bug reports. A fourth section, Thermal Diagnostics, is listed there too. It's coming in a later version.

---

## RCS Diagnostics: your radar signature

Shows how big your craft looks to radar from every direction, and where on the craft the radar return comes from.

**Open it:** press the game's own **RCS** button in the editor.

### Scans

| Button | What it measures |
|---|---|
| Quickscan | The six main directions: front, rear, left, right, top and bottom |
| Full Scan (360°) | Those six plus a full ring of directions around the craft |
| Scan 3D | Directions all over a sphere around the craft |
| Scan polar | A ring of directions for the polar plot |

The window shows each direction's value next to the one from your last scan, so you can see whether a change helped. Lower is better. The **Stealth rating** sums it up in one number, with a rough **range estimate** of how far away a radar could see you.

### Overlays

- **Heatmap:** colors the craft's surface by how much it reflects. The hot spots are what to fix.
- **Raycast:** shows where the radar rays hit.
- **3D Plot** and **Polar Plot:** the signature around the craft as a shape or a ring graph.
- **Direction:** shows the camera from one direction so you can see what radar sees.

Units can be m² or dBsm. The plots' rings, sizes and colors can be adjusted, and **Fit to Scan** fits them to your latest results.

### Your scan is saved with the craft

The six main values are saved as `rcs.txt` in the craft's folder. In flight, with **Realistic radar signatures** on (the default), radars see your craft by those values instead of the game's own estimate. The Doppler notch works too: a craft flying across a radar's beam is hard to see.

In [Madhouse Multiplayer](Madhouse-Multiplayer), other players' crafts always use their real signatures.

---

## Aero Diagnostics: a wind tunnel in the editor

Draws smoke lines and force arrows around your craft so you can see how the air flows over it.

**Open it:** open the game's **Joint Preview** pane and press the Aero Diagnostics button there. A small panel opens next to it.

**Point the wind:** use the pane's **Alpha** (angle of attack) and **Slip** sliders. The lines follow as you change them, and they speed up with airspeed.

| Panel control | What it does |
|---|---|
| Smoke lines | Lines of air flowing around the craft |
| Force arrows | Arrows for the forces on each part |
| Lift / Stall / Mach / Air speed | What the colors show |
| Lines | How many lines, from 20 to 1000 |
| Line width | Thinner or wider lines |
| Animation | Turn the motion off to look at a still picture |
| Props moving | Work out props as if they're turning |
| Color bar | Its two end numbers can be edited to tune the colors |

Jet engines are part of the picture: air is drawn into the intake and blown out of the nozzle, following the Joint Preview's throttle. An engine at zero throttle is off. Missile engines are left out.

Bay doors and other parts the game's physics can't hit still count: the lines go around them. The panel remembers its settings and where you dragged it.

---

## Engine Diagnostics: a test stand for every engine

Gives piston engines, ramjets and solid rocket motors the same live test view the game gives turbines.

**Open it:** select the engine in the editor and press **Test Run** in its panel.

- Set **Speed** (m/s or Mach), **Altitude** and **Throttle**. Piston engines get an **RPM** slider too.
- The graph updates live as you move the engine's own sliders. Good for tuning high-altitude piston engines.
- **Test Run** runs the engine. **Stop** stops it.
- **Done** closes the view and keeps your changes, on the engine and its mirror twin.

Each engine gets its own graph, separate from the rest of the craft. If Airframe Excelence is installed, its rocket gets a Test Run button as well. Turbines use the game's own engine editor.
