# Exhaust FX

Adds an **Effect** part you can place anywhere on a craft to give off afterburner flames, smoke, contrails, sparks and more, driven by any of your craft's inputs. You can also switch off the game's own effects on any engine.

File: `FlyoutExhaustFX.dll` · Version in Release 1.4: 0.1.39

## Add an effect

1. In the editor, open the **Misc** parts list and pick **Effect**. It places a small fixed-size piece.
2. Move and rotate it where you want the effect, for example at the back of a nozzle. It can't be resized, so you don't have to worry about bumping it.
3. Select it and set it up in its panel:

| Row | What it does |
|---|---|
| Effect | Which effect (list below) |
| Input | Which of your craft's inputs drives it: throttle, a custom axis, a custom channel and so on. **None** means always on. |
| Size | How big the effect is (0.1 to 20) |
| Intensity | How strong it is (0 to 5). The input's value is multiplied by this. |
| Hue / Saturation / Brightness | Its color |
| Reverse | Flip which way it points |
| Preview | Show it running in the editor |

Copying, mirroring and saving it as part of a subassembly all keep its settings.

### Effects

Turbine · Afterburner · Rocket flame · Pulsejet flame · Piston smoke · Smoke · Contrail · Sparks · Flare · Heat trail · Heat haze

### Tips

- The effect comes out of the piece's far end along its long side. Use **Reverse** if it points the wrong way.
- Bind **Input** to an axis or channel you've set up in the game's input panel to get effects you can switch on and off yourself, like a smoke trail for display flying.
- Use several pieces to split one engine's exhaust over two nozzles.

## Turn off an engine's own effects

Select an engine and switch its **Effects** row off. The game's own flame, smoke and glow for that engine stop showing. Handy when you're replacing them with your own Effect pieces.

## Where effects show

- In flight, on your craft and on every spawned drone.
- In [Madhouse Multiplayer](Madhouse-Multiplayer), other players see your effects if they also have Exhaust FX. Players without it see your craft without them.
- A player without the mod who loads your craft gets a plain hull piece where the effect was.

## Settings

Under the gear in the editor: Exhaust FX. One switch, **Verbose log** (off by default), for bug reports.

## Where the settings are kept

Effect settings are saved next to the craft, in `ExhaustFX\parts.json` inside the craft's folder. Part names are left as you typed them. To give someone a craft, give them the whole craft folder.
