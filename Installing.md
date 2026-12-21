
# Installing

## What you need

- Flyout on Steam. Multiplayer needs a copy of the game bought on Steam.
- [MelonLoader](https://github.com/LavaGang/MelonLoader) **0.7.3**.

## First time

1. Run the MelonLoader installer, pick `Flyout.exe` (usually `Steam\steamapps\common\Flyout`) and install MelonLoader 0.7.3.
2. Start Flyout once and close it. This creates the `Mods` folder.
3. Download the release zip from the [Releases](https://github.com/madmikepro/Madhouse-Modpack/releases) page.
4. Copy the DLLs from the zip's `Mods` folder into `Flyout\Mods`.
5. Start Flyout.

You can install all eight mods or only the ones you want. For multiplayer, see the [Madhouse Multiplayer](Madhouse-Multiplayer) page for what everyone in a lobby needs.

## Updating

1. Close Flyout.
2. Copy the new DLLs into `Flyout\Mods`, replacing the old ones.
3. Delete any copy whose name ends in `(1)`, `(2)` and so on. Windows makes these when a download lands next to a file of the same name, and MelonLoader would load both.

If you're coming from an older beta pack, some mods may move the old files they replace into `Mods\OldMods` on the first start. MelonLoader doesn't load that folder. Start the game a second time after that.

## Checking your download

Each release has a `.sha256` file. To check a file in PowerShell:

```
Get-FileHash .\MadhouseModsRelease-1.3.zip
```

The number it prints should match the one in the `.sha256` file. If it doesn't, don't use the file. Download it again from the Releases page.

## Antivirus warnings

The DLLs are not code signed yet. Windows Defender, browsers and Discord sometimes flag unsigned mods that use networking. Download only from this repository's Releases page and check the hash as shown above. Never run DLLs someone sends you in a direct message. More on this in [Safety and logging](Madhouse-Mods-Safety-and-Logging-Notice).

## Is it working?

Open `Flyout\MelonLoader\Latest.log` after starting the game. Each mod writes a line with its name and version when it loads.

## Removing a mod

Close Flyout and delete its DLL from `Flyout\Mods`. Your crafts stay as they are. A craft that used a mod's part loads as a plain stock craft without that mod.
