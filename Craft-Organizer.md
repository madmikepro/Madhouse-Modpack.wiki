# Craft Organizer

Folders, sorting, pictures and craft cards for the game's Load, Save and Save As windows. Also adds **Save Optimized**, which saves a lighter copy of a subassembly.

File: `FlyoutCraftFolders.dll` · Version in Release 1.3: 0.2.2

Your craft files never move. They stay in the game's Craft folder with or without the mod. Craft Organizer only changes how the list is shown. The folder list itself is kept in Flyout's `UserData` folder.

## Folders

- **New folder:** the icon in the window's title bar. Type a name and press Enter (Esc cancels).
- **File crafts:** drag a craft onto a folder. Hold **Ctrl** and click to pick several crafts, or **Shift** to pick a range, then drag them all at once.
- **Open or close a folder:** click its name.
- **Rename, Move up, Move down:** right-click the folder.
- **Remove a folder:** the bin icon at the right of its name. Its crafts go back to the unfiled list. No craft is deleted.

Folders show at the top of the list in every window.

## Sorting and search

The sort buttons sit in the window's title bar: **No sorting**, **by name**, **by newest** and **by size**. Hover over them to see which is which. The game's own search box still works, folders included.

## Pictures and the craft list

Each craft gets a picture, taken the first time the Load window opens. That first opening can take a while if you have a lot of crafts. A loading screen shows the progress and has a Cancel button. After that the pictures are kept.

Each row shows:

- a small picture of the craft
- its size on disk
- **DC** if it has a [Loyal Wingman](Loyal-Wingman) Drone Core

The picture is saved as `snapshot.png` in the craft's folder, so if you share a craft folder, its picture goes with it.

## The craft card

Hover over a craft to see its card. Click to pin the card so it stays while you move the mouse. Click again, or click outside, to unpin it.

| Tab | What's on it |
|---|---|
| Stats | Size, mass, part count and other specs, using the game's own numbers |
| Weapons | Guns (barrels, caliber, rounds), missiles, hardpoints, drop tanks, rocket pods, launchers, dispensers, targeting pods |
| RCS | The craft's radar signature, if it has been scanned with the [Diagnostic Suite](Diagnostic-Suite) |
| Mods | Mods the craft needs that you don't have, like the game's own missing-parts message |
| Notes | The craft's Description from the editor |
| Records | Your flight records in it: top speed, highest altitude, most G, longest flight, number of flights |

In [Madhouse Multiplayer](Madhouse-Multiplayer), players' cards show in the lobby's player list.

## Save Optimized

Select some pieces in the editor and press **Save Optimized**. It's next to the game's own Save Subassembly button. It saves the selection as a subassembly with fewer parts, without changing how it looks:

- small hull pieces are joined into fewer hulls
- wing pieces can be turned into hulls with a real wing inside (**Convert wings**)
- paint is shrunk to the **Paint texture size** you choose

The saved subassembly uses only stock parts, so it works for players who don't have the mod. Fewer parts means lighter crafts, which helps in multiplayer and with many drones.

## Settings

Under the gear: Craft Folders, and Assembly Assembler for Save Optimized.

| Setting | What it does |
|---|---|
| Pictures | Craft pictures on or off |
| Units | km/h and m, kt and ft, or mph and ft, for the card |
| Rescan | Looks through your craft folders again and takes any missing pictures |
| Verbose | More detail in the log, for bug reports |
