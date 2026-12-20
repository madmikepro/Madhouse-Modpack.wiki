# Safety and logging

This page says what the Madhouse mods do on your PC, what Madhouse Multiplayer sends to other players, and what it sent to me in the past. If something here is wrong or unclear, tell me and I will address it.

## Short version

- The public builds send nothing to me. No logs, no usage data, no web requests.
- Multiplayer talks to the other players in your lobby through Steam. There is no server of mine in between.
- The only things that travel between players are flight data, chat and specific craft files. Never a program.
- Release 1.2 was a testers’ build that I published to this repository by mistake, and then linked in Discord. It shared your trimmed mod log with me while we were in a lobby. It was replaced by release 1.3. Details below.
- I was not collecting personal information. Those logs were bug logs: mods, craft names, lobby numbers and error lines. No IP addresses, no passwords, no emails, no chat messages. **No files were copied off your PC.**

## What Madhouse Multiplayer sends, and to whom

- Links between players use Valve’s new relay service, so other players do not get your IP address.
- Steam checks every player’s game ticket before a link is accepted. A player Steam does not confirm is refused.
- While linked, players exchange positions and controls, damage, chat, and the craft they are flying.
- The mod writes no IP address to the log.
- Public builds (release 1.3 and later) do not have log sharing in the build. The mods write their own lines to MelonLoader’s log on your PC, like every MelonLoader mod.

## What went wrong at release 1.2

Madhouse Multiplayer has a testing feature I cheekily called Telemetry Feedback. While a tester is linked with me (and only with me), it sends me their trimmed log files so I can find bugs without asking each tester for files after a run and they can continue playing freely. The Windows user name is taken out before sending, and before distributing I disclosed that a button on the settings page turns it off. Release 1.2 was meant for the private repository my testers have access to, and I published it to the public repository instead. Then I made a second mistake and posted the link to this repository in Discord while the test build was still on it. Its README did say that the log was shared, but a public download should not have had the feature at all. Release 1.3 replaced it, and the public build does not contain the feature.

## What was in those logs, and what happened to them

I was not collecting personal information. The logs were for finding bugs. No file was copied off your PC. The mod sent trimmed text from inside three logs, the same ones a tester would otherwise send by hand: MelonLoader’s log, the end of the game’s own log from the run before, and the mod’s notes on a craft that broke up. That text held the mods you had loaded and their versions, Steam display names, the names of crafts, Steam lobby numbers, your graphics card and Windows version as the game writes them, and status and error lines. It held no IP addresses, no passwords, no emails and no chat messages, and nothing else on your PC was read. The Windows user name was taken out before sending.

While release 1.2 was public, every log I received came from someone I was in a Flyout Discord voice chat with at the time and who had the build from me. None came from someone who had only downloaded it from this repository. Any old logs have been purged.

## Test builds

Builds marked “test” in the version are handed out by me directly to testers who agreed to it. If you have a test build and did not get it from me personally, please delete it and update to the most recent version from the [releases](https://github.com/madmikepro/Madhouse-Modpack/releases) page.

## Other players’ crafts

Loading someone else’s craft is the main risk in any multiplayer mod, so this is where I do the most checks.

- A craft may only hold these file types: .txt, .json, .png, .lua, .obj, .mtl. Anything else is refused. A DLL or program cannot come in with a craft.
- File names are kept inside the craft’s own folder. A craft whose files point at a network path is refused.
- Images must be PNG. Other image types are refused and each PNG's header and size are checked before it is used.
- Lua scripts in other players’ crafts are emptied unless you turn “Lua scripts” on in the settings, with a warning. When on, they run in the game’s own limited script mode using MoonSharp.
- You can set limits for other players’ crafts (size, parts, paint) on the settings page.

## What I can see as the developer

- A dev can see every Madhouse lobby, including private ones, and each lobby keeps one dev seat. This is to help with problems and to inform players on old versions to update.
- A “private” lobby is one of Steam’s invisible lobbies, which keeps other players from dropping in. It is not a security feature and should not be treated as one.
- I cannot see your Steam account: no friends list, library, purchases or email. I see what any other player in your lobby sees.

## Antivirus warnings

- The DLLs are not code signed yet, and unsigned game mods that use networking are often flagged by Windows Defender, browsers and Discord. Signing is planned for the final release.
- Download only from the [releases](https://github.com/madmikepro/Madhouse-Modpack/releases) page of this repository. Each release has a SHA-256 file so you can check the download is the one I published.
- DO NOT download DLLs from untrusted sources or unknown Discord DMs.

## Reporting a problem

- Security problems: use the [Security](https://github.com/madmikepro/Madhouse-Modpack/security) tab of this repository (private report).
- Anything else: open an issue or message me on Discord.