# Madhouse Multiplayer

Fly Flyout with other players: host or join a Steam lobby, see each other's craft, fight with guns, missiles and rockets, and chat.

File: `MadhouseMultiplayer.dll` · Version in Release 1.4: 0.6.51

## What everyone in a lobby needs

- Flyout bought on Steam. Steam checks each player's game ticket before a link is made.
- The same Madhouse release as the others, if you can. Release 1.4 still links with 1.3, and you get a notice on screen and in chat when someone links with an older or newer version. Several fixes only work when both players are on 1.4.
- Madhouse Multiplayer works on its own. The other mods are optional. If someone has a mod you don't, the parts of their craft that come from that mod may look plain on your screen. Their craft still flies and fights normally.

## Opening the window

Press **Page Up** in the hangar or in flight. You can change the key on Madhouse's settings page (see [Settings](#settings) below).

## Hosting a lobby

Press **Host public** or **Host private**, fill in the settings and press **Create**.

| Setting | What it does |
|---|---|
| Name | The lobby's name in the list |
| Description | Shown when someone hovers over your lobby |
| Max players | How many can join |
| Teams | Off: every player is an enemy to everyone else |
| No damage | Shots do no damage to players |
| Guns only | Missiles, rockets and bombs do no damage to players |
| Lightweight | Other players get your craft without the parts inside the cockpit and with cockpit screens switched off. You still fly your full craft. This keeps busy lobbies smooth. |

A **private** lobby doesn't show in the lobby list. Press **Copy code** and send the code to your friends. It keeps random players from dropping in, but it isn't a security feature.

**Host mission** is greyed out. It's coming in a later version.

## Joining a lobby

- **From the list:** pick **Near**, **Region** or **Worldwide**, press **Refresh**, then **Join** on a lobby. Hover over a lobby to see its description and rules.
- **With a code:** paste the code under **Join with a code**.

Press **Leave** to leave.

## The player list

Each player's row shows whether they're in the hangar or in the world, their ping and how healthy the link is. Click a name to pin that player's craft card: its stats, weapons and flight records.

Press the arrow on a row for more:

- **Mute:** hide their chat on your PC only.
- **Show craft:** place their craft if your limits turned it into a label (see [Limits](#limits-for-other-players-crafts)).
- **Block:** you won't link with them in any lobby. This is saved, and you can unblock them on the settings page.
- **Kick** (host only): removes them. They can rejoin.
- **Ban** (host only): removes them for good. The host can lift a ban from the **Banned** list.

## Teams

Pick **Team 1** to **Team 4** in the window. Players on your team, and their Friendly drones, are on your side. Everyone else is an enemy. With no team picked, every other player is an enemy. The team buttons aren't shown in a lobby with teams off.

## Combat

- Guns, missiles and rockets work between players. The shooter's PC decides the hit, and the owner's PC applies the damage.
- A part shot down to zero health comes off. A plane that is shot down falls on everyone's screen.
- A hit's damage comes from one table for all players: gun rounds by caliber, warheads by explosive mass and distance, with a missile's own energy added on a direct hit. A craft's health scales with its weight.
- Rockets count for the player who fired them.
- Another player's craft is placed as soon as its craft files arrive, with plain paint. Its paint is put on as the images come in.
- A craft on the ground and slow counts as a ground target, one in the air as an air target. You can only lock it in the matching radar mode, and a lock is let go when it lands and slows or takes off.
- The game's **Radar Soft Lock** key, pressed while you hold a lock, moves the lock to the next contact.
- No face of a craft counts as smaller than 0.001 m², so a craft is never invisible to radar from one side.
- Radar sees other players' craft the way their own PC measures them. With the [Diagnostic Suite](Diagnostic-Suite) installed, crafts with an RCS scan use their real radar signature.
- **Health bars** can be shown over other players' craft, and over your own. Your own bar and Madhouse's notices are part of the flight HUD: they hide with it, and [HUDCycle](HUDCycle) can move them.

## Chat

The chat box is at the bottom of the window. Your keys are locked while you type, so you won't fly into the ground mid-sentence. Messages go through Steam's text filtering, so parental controls apply. You can send up to 5 messages in 10 seconds. The same message twice within 30 seconds is dropped.

## Jimfantry: walking around

Jimfantry (called Jimmy Rig before Release 1.4) swaps your craft's cockpit for a standing Jimmy you can walk around the world with.

1. In the editor, open the **Command** parts list and pick **Jimfantry**.
2. Confirm **Replace Cockpit with Jimfantry?** Your cockpit's name is kept. If the craft has a Drone Core, Jimfantry asks you to revert it to a cockpit first.
3. Launch and walk.

| Key (game default) | Action |
|---|---|
| W / S | Walk forward / back |
| A / D | Turn |
| Q / E | Step sideways |
| Hold Left Shift | Run |
| Left Ctrl | Jump |

Jimmy uses the game's own flight controls, so if you rebound pitch, roll or yaw, those keys are the ones he uses.

With [Loyal Wingman](Loyal-Wingman) installed, the middle-mouse menu gets an **Emotes** section while you're on the ground: Salute, Cheering and Backflip. Walk and run speed can be set on Jimfantry's settings page. The orbit camera follows his head.

To change back, pick Jimfantry again and confirm **Revert to Cockpit?**

## Settings

Under the gear: Madhouse Multiplayer.

| Setting | What it does |
|---|---|
| Menu key | The key that opens the window. Press the button, then press a key (Esc keeps the old one). |
| Lua scripts | Off at every game start. When on, Lua scripts in other players' crafts run on your PC in the game's limited script mode. You have to press it twice to turn it on, and it stays on until you close the game. |
| Health bars | Bars over other players' craft |
| Your health bar | Your own bar |
| Blocked | Players you blocked. Press a name to unblock them. |
| Verbose log | Off by default. More detail in the log, for bug reports. |

### Limits for other players' crafts

These protect your PC from very large crafts. Press a button to step through its choices. **Auto** picks a value at each load-in from your PC's frame time, graphics memory and connection.

| Limit | Choices | Recommended |
|---|---|---|
| Craft size | Unlimited, 2 to 50 MB, Auto | 10 MB |
| Paint | Off, 512 to 2048 px, Unlimited, Auto | 1024 px |
| Upload | Unlimited, 256 KB/s to 4 MB/s, Auto | 1 MB/s |
| Download | Unlimited, 256 KB/s to 4 MB/s, Auto | |
| Part limit | Unlimited, 300 to 1000, Labels only, Auto | 500 |
| Missile limit | Unlimited, 6 to 48, Auto | 12 |

A craft over your part limit is shown as a label instead. **Show craft** on that player's row places it anyway.

### Warnings for your own craft

**Craft Part warning** (default: over 700) and **Craft Size warning** (default: over 20 MB) show a warning in the editor when your craft is likely to be heavy for other players.

## Good to know

- Craft files sent to you can only contain craft data and PNG pictures. Programs and DLLs can't come in with a craft. Details are in [Safety and logging](Madhouse-Mods-Safety-and-Logging-Notice).
- Links go through Valve's relay, so other players don't get your IP address.
- Restarting your flight or going back to the hangar doesn't disconnect you.
