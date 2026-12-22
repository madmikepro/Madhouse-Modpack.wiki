# Craft Organizer

Folders, sorting, pictures and craft cards for the game's Load, Save and Save As windows, and folders, pictures, cards, search and sort for the editor's parts and Subassembly lists.

File: `FlyoutCraftFolders.dll` · Version in Release 1.4: 0.3.9

Your craft files never move. They stay in the game's Craft folder with or without the mod. Craft Organizer only changes how the list is shown. The folder list itself is kept in Flyout's `UserData` folder.

## Folders

- **New folder:** the icon in the window's title bar. Type a name and press Enter (Esc cancels).
- **File crafts:** drag a craft onto a folder. Hold **Ctrl** and click to pick several crafts, or **Shift** to pick a range, then drag them all at once.
- **Open or close a folder:** click its name.
- **Rename, Move up, Move down:** right-click the folder.
- **Move a folder:** drag its name to another place in the list.
- **Color a folder:** right-click it and pick **Change color**. Hold the mouse on the color wheel to preview a color on the folder and its crafts; let go on the wheel to take it. **Reset** clears the color.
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

## Subassemblies and the parts list

In the editor's parts list:

- **Folders in the Subassembly list:** a **New folder** row at the top. Drag a subassembly onto a folder to file it, click a folder's name to open or close it, and right-click it for Rename and Change color. Your subassembly files never move.
- **Pictures:** each subassembly gets a picture in place of the "?".
- **A card on hover:** parts, weight, size and size on disk. For a missile it also shows the seeker, warhead and fuse.
- **Search and sort:** a search box and five sort buttons above the list. Search finds parts and subassemblies by name across every tab. Sort by **Default**, **A-Z**, **Z-A**, **Weight** or **Date** (the last two for subassemblies).

Save Optimized (Assembly Assembler) is no longer part of Craft Organizer since Release 1.4.

## Settings

Under the gear: Craft Folders.

| Setting | What it does |
|---|---|
| Pictures | Craft and subassembly pictures on or off |
| Units | km/h and m, kt and ft, or mph and ft, for the card |
| Rescan | Looks through your craft folders again and takes any missing pictures |
| Verbose log | Off by default. More detail in the log, for bug reports. |
