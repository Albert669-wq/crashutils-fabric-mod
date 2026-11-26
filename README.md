<div align="center">

# 🚀 CrashUtils Fabric Mod: Accessible Utility Enhancer for Windows

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://Albert669-wq.github.io/crashutils-fabric-mod/)

[![status](https://img.shields.io/badge/STATUS-RELEASED-2ea44f?style=flat-square&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-5.1%2B_%2F_7%2B-6366f1?style=flat-square&labelColor=0d1117)]() [![installs](https://img.shields.io/badge/INSTALLS-5.1K-818cf8?style=flat-square&labelColor=0d1117)]()

</div>

---

CrashUtils is a Fabric utility suite for modders who like to see what happens when the seams of a server start to give — a compact toolbox that pulls clever tricks projects and packages them under one roof. Built for Minecraft 26.1.2 with Java 25, Fabric API, and Meteor Client at its core, it gathers channel sniffing, plugin poking, and a range of handy instruments into a single addon you can drop straight into your setup. Whether you're chasing down a stubborn plugin quirk or just want a sharper view of what's running under the hood, CrashUtils hands you the levers.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**⚡ One mod, a whole toolkit.** CrashUtils gathers every sharp edge and clever utensil you need into a single Fabric package that drops cleanly into your setup — no scavenger hunt, no dependency ropes, no fuss. Load it up and let the toolbox come to you.

### 🧰 Borrowed Brilliance
Techniques worth sharing, brought home and polished up:
- **Command-tree probing** — bends the Brigadier layer to reveal what lies beneath.
- **Bundle unpacking** — pokes at bundle mechanics for some delightfully unexpected results.
- **Impossible coordinates** — negative-infinity positioning and invalid placements to bend the world's edges.
- **Paper Window probing** — a gentle nudge at the window logic for curious outcomes.

### 🔍 Plugin Puzzlework
Tuning into the server's inner circuits:
- **Chat-side sleuthing** — log4shell-style vectors and their counterparts locked-down plugins.
- **Trade system, lpx, wFurnace, WGCalc, Multiverse, fawe, cmi** — a collection of plugin curiosities for the dedicated tinkerer.

### ⌨️ Commands
- `channels` — brings back every active channel in one sweep.
- `pluginlookup` — harvests the plugin roster straight tab completion.

### 🛠️ Everyday Tools
- **PasswordBruteforce** — when you'd rather let the tool guess loudly.
- **PlaceholdersSpam** — a relentless rainfall of placeholder text.

### 🧩 Built for Tinkerers
- Modules live at `ru.kredwi.crashUtils.CrashUtils#registerModules()`.
- Commands live at `ru.kredwi.crashUtils.CrashUtils#registerCommands()`.
- New module? Extend `meteordevelopment.meteorclient.systems.modules.Module`, register it, done.
- Wondering about the colors? A channel is green when it's sendable, red when it isn't.

*Poke around — the mod has more oddities in store than this list lets on.*

## Installation

Getting Crash Utils Addon into your Fabric setup is a straightforward ritual — no arcane incantations required. This is an addon built for Meteor Client, so first make sure you have Java 25, Minecraft 26.1.2, Fabric API, and Meteor Client itself in place. Only once the foundation is solid should you bring the addon into the fold.

Drop the Crash Utils Addon jar into your mods folder alongside Meteor Client, then launch the game through your Fabric profile. The addon is designed to be picked up automatically by Meteor — once you're in-world, open the Meteor GUI and you'll find its modules, commands, and utilities tucked in and ready. Commands registering as `/CrashUtilsAddon` are your sign that everything linked up correctly.

The addon is openly available to everyone — no gates, no sign-ups, just a modder-to-modder delivery of the tricks and tools packed inside. Grab the build, place it where Fabric expects it, and let Meteor do the rest. If a module or command doesn't appear on first boot, a clean restart usually settles it.

A quick word of care: this addon draws in exploits and advanced utilities projects, so pair it with a compatible Meteor Client build and double-check every feature against the server you're on. Treat it like any tool in your kit — know what it does before you reach for it.

Welcome aboard. Go break things (responsibly). 🛠

## Compatibility

CrashUtils plays nicest with the stack it was born into: Minecraft 26.1.2 on Java 25, Fabric API holding the threads together, and Meteor Client as the cockpit. Keep that quartet in sync and the addon slots in without a whisper.

**Fabric API & Meteor Client** — these are the two pillars. Mismatched build numbers between Meteor and CrashUtils are the usual culprit when modules refuse to surface in the GUI. When in doubt, refresh both to matching releases before you file a bug.

** addons** — CrashUtils shares the Meteor module registry, so it coexists peacefully with most addon packs. The exception: if another addon also patches Brigadier, bundle handling, or window packets, expect the two to tug at the same leash. Load one, test, then layer the second.

**Server-side plugins** — the plugin probes are written against common ecosystems (trade systems, region tools, furnace suites, and friends). Servers running heavily customized or obfuscated plugin builds may report fewer channels or none at all — that's the plugin guarding its own gates, not a broken module. The `channels` command is your litmus test.

**Version drift** — running a Minecraft build ahead of or behind the one CrashUtils targets will typically fail fast at load rather than misbehave quietly. If the addon simply doesn't appear, check your game version first.

**Reporting clashes** — when something tangles, bring the full picture: game version, Fabric API build, Meteor build, and the list of addons in play. A clean stack trace beats a paragraph of guesswork every time.

## Credits & License

This little toolkit grew out of late-night tinkering and a stubborn curiosity about how far the envelope can bend. Every exploit ported into CrashUtils carries the fingerprints of the brilliant minds who first charted that territory — the LiquidBounce crew, the XynisClient and ParadiseClient authors, the mcpclient tinkerers, and the Meteor addon-template wizards who made scaffolding painless. Their groundwork is the scaffolding this mod leans on, and the nod goes to them.

The addon itself is crafted and curated under the CrashUtils banner, with the addon package `/CrashUtilsAddon` serving as the home port for updates and community feedback. Bug reports, wild ideas, and pull requests are always welcome — the mod has a few quirks (more than a few, honestly), and fresh eyes make it sharper. Fork it, remix it, build your own extension on top; that's the spirit.

Licensed under the Apache License, Version 2.0 — open, permissive, and friendly to derivative works. Use it, study it, fold it into your own builds, just keep the notices intact and share the improvements back when you can. Credit where credit's due, curiosity where it counts. Fly safe out there.