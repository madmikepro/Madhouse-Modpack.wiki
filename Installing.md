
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

If you're coming from a beta pack or from before Release 1.2, delete these from `Flyout\Mods` if they are there: `JimmyRig.dll`, `NextSpawn.dll`, `FlyoutDroneCore.dll`, `FlyoutRcsDiagnostic.dll`, `FlyoutAeroDiagnostic.dll`, `FlyoutEngineDiagnostic.dll` and `GifMeLoading.dll`. They are inside the pack's DLLs now. Since Release 1.4 the mods no longer move old files away for you, and with an old file left in, both copies load.

## Checking your download

Each release has a `.sha256` file. To check a file in PowerShell:

```
Get-FileHash .\MadhouseModsRelease-1.4.zip
```

The number it prints should match the one in the `.sha256` file. If it doesn't, don't use the file. Download it again from the Releases page.

## Antivirus warnings

The DLLs are not code signed yet. Windows Defender, browsers and Discord sometimes flag unsigned mods that use networking. Download only from this repository's Releases page and check the hash as shown above. Never run DLLs someone sends you in a direct message. More on this in [Safety and logging](Madhouse-Mods-Safety-and-Logging-Notice).

## Is it working?

Open `Flyout\MelonLoader\Latest.log` after starting the game. Each mod writes a line with its name and version when it loads.

## The log and Verbose log

Since Release 1.4 every mod has a **Verbose log** switch in its settings, off by default. With it off a mod writes its start line, warnings and faults only. Turn it on when you want to report a problem, repeat what went wrong, and send the log.

## Removing a mod

Close Flyout and delete its DLL from `Flyout\Mods`. Your crafts stay as they are. A craft that used a mod's part loads as a plain stock craft without that mod.
