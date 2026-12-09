# LogoCraft

**Program Minecraft with Logo.** Place a Logo Engine, write code in a Book and Quill, and a
turtle builds what you describe: shapes, bridges, castles, games and experiments.

- Minecraft Java Edition **1.20.1**, **Forge** 47.x
- Website: [logocraft.fun](https://logocraft.fun)
- Download: [CurseForge](https://www.curseforge.com/minecraft/mc-mods/logocraft) or [Releases](https://github.com/LogoCraftFun/logocraft/releases)
- Examples: [LogoCraftFun/logocraft-examples](https://github.com/LogoCraftFun/logocraft-examples)
- Bugs and ideas: [Issues](https://github.com/LogoCraftFun/logocraft/issues)

This repository holds the documentation and the issue tracker. The mod's source isn't public;
the jar is released on the mod sites and here under Releases.

---

## What is it?

Logo is a programming language made for learning, famous for its **turtle**: you tell the turtle
to move and turn, and it draws as it goes. In LogoCraft the turtle lives in your world and leaves a
trail of blocks, in 3D. It turns, pitches up and down, and rolls.

LogoCraft runs most of classic Logo (variables, procedures, recursion, lists, IF, REPEAT, WHILE)
and adds what a Minecraft world needs:

- **Building:** trail any block, fill shapes, project onto the ground, copy and paste regions,
  and undo with checkpoints.
- **Places in the world:** name Survey Markers and build between them, with no coordinates to
  write down.
- **Redstone and events:** Redstone Sensors set and read signals, and your procedures can run when
  something happens.
- **Things that move:** throw balls, marbles and frisbees with real physics, spawn mobs, play
  sounds and show particles.
- **Displays:** LED and terminal digits, letters, dice and control buttons that your code drives.
- **Dictionaries, vectors and JSON files** for bigger programs.
- **Help in the game:** `/lc help`, with clickable links and examples.

It's for players who want to build with code, students meeting programming for the first time,
teachers, parents playing along, and programmers curious about Logo.

---

## Install

1. Install **Minecraft Java Edition 1.20.1** and **Forge** for 1.20.1 (47.x) from
   [files.minecraftforge.net](https://files.minecraftforge.net/). Run the Forge installer and
   choose "Install client".
2. Download `logocraft-1.20.1-1.1.0.jar` from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/logocraft), Modrinth or this repo's Releases.
   Download it only from those places.
3. Put the jar in the `mods` folder of your Minecraft folder (create `mods` if it isn't there):
   - Windows: `%APPDATA%\.minecraft\mods`
   - macOS: `~/Library/Application Support/minecraft/mods`
   - Linux: `~/.minecraft/mods`
4. Start Minecraft with the Forge profile. **Mods** on the title screen should list LogoCraft.

**On a server:** put the same jar in the server's `mods` folder. Every player needs it too.

---

## Your first program

The LogoCraft blocks are in their own tab of the **Creative** inventory. They have no crafting
recipes yet, so use a Creative world (or `/give`).

1. Place a **Logo Engine**. The turtle starts on top of it.
2. Write in a **Book and Quill**:

   ```logo
   TO square :size
     REPEAT 4 [ FD :size RT 90 ]
   END
   ```

3. Open the engine, put the book in it, and close the engine. LogoCraft reads the book when you
   close it and tells you in chat if something's wrong.
4. In chat, type:

   ```text
   /lc TRAILON
   /lc TB "stone
   /lc square 10
   ```

   The turtle draws a 10-block stone square. `/lc` sends Logo to the nearest engine.

Next, try `/lc REPEAT 36 [ square 10 RT 10 ]`, or `/lc help turtle` to see what else the turtle
can do.

---

## The starter examples

The first time Minecraft starts with LogoCraft, it copies its examples to
`config/logocraft/examples` in your Minecraft folder (on a server, in the server's folder). It
never overwrites that folder, so your changes stay. To get a fresh copy, rename or delete the
folder and restart.

To run one, paste its `.bnq` file's text into a Book and Quill, put the book in an engine, and
type `/lc main`. For example, `beginner/hello.bnq`:

```logo
INCLUDE "examples/beginner
```

The newest examples are in the
[examples repository](https://github.com/LogoCraftFun/logocraft-examples), which also takes
contributions.

## Your own files

| Folder (inside your Minecraft folder) | What goes there |
|---|---|
| `config/logocraft/` | your `.logo` files and folders, for `INCLUDE "myfolder/myfile` |
| `config/logocraft/examples/` | the starter examples |
| `config/logocraft/data/` | files that SAVEJSON and CLIPEXPORT write; LOADJSON and CLIPIMPORT read from here, then from `config/logocraft/` |

---

## Help in the game

| Command | What it does |
|---|---|
| `/lc help` | the help groups: logo, neologo, turtle, world |
| `/lc help turtle` | a group's topics |
| `/lc help turtle movement` | one topic |
| `/lc help FORWARD` | one command |
| `/lc help *mob*` | search |
| `/lc help user` | your own procedures (their `; HELP:` comments) |

Underlined words in help are links. Click one to open that help, put a command in the chat box,
or copy text.

Other commands:

| Command | What it does |
|---|---|
| `/lc <logo code>` | run code on the nearest engine |
| `/lc @name <logo code>` | run code on a named engine |
| `/lc name engine <name>` | name the nearest engine (also `marker`, `sensor`, `digit`) |
| `/lc list` | list engines (also `list marker`, `sensor`, `digit`, `undo`, `props`, `events`) |
| `/lc stop` | stop the nearest engine |
| `/lc undo` | undo the nearest engine's last checkpoint |

## Documentation

- [Commands](docs/reference/COMMANDS.md): every help topic and command, as the game shows them
- [Procedure help](docs/reference/PROCEDURE_HELP.md): `; HELP:` comments for your own procedures
- [String formatting](docs/reference/FORMAT_FUNCTIONS.md) and [ASCII and CHAR](docs/reference/ASCII_CHARCODE.md)
- [Entity types](docs/reference/entity-types.md): what MOBSPAWN can spawn
- Physics: [Frisbee](docs/reference/frisbee-physics.md),
  [SimpleBall](docs/reference/simpleball-physics.md), [Marble](docs/reference/marble-physics.md)
- [LogoCraft for UCB Logo users](docs/advanced/LOGO_LANGUAGE_COMPARISON.md)
- [Best practices](docs/advanced/BestPractices.md) for organizing bigger programs

---

## Multiplayer and servers

- Any player can use `/lc`, and code builds wherever its turtle goes. On a public server, keep
  that in mind before adding LogoCraft.
- Engines keep their books and names, and named Survey Markers are saved with the world.
- Files (`INCLUDE`, LOADJSON, SAVEJSON) are read and written on the server, under its
  `config/logocraft` folder.

---

## Report a bug

Open an [issue](https://github.com/LogoCraftFun/logocraft/issues/new/choose). Please include:

- the LogoCraft, Forge and Minecraft versions, and your other mods;
- single player, LAN or a server;
- the Logo code that causes it (as small as you can make it) and what you expected;
- the chat messages, and `logs/latest.log` from your Minecraft folder if it crashed.

Check the open issues first; someone may have reported it already.

---

## License

LogoCraft is © 2026 M. Sean Bonner, all rights reserved. You may play it, put the unmodified jar
in modpacks, and show it in videos, streams and classes. See [LICENSE](LICENSE).

The examples are [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

Logo, the language, is by Wally Feurzeig, Seymour Papert and Cynthia Solomon. LogoCraft isn't an
official Minecraft product and isn't approved by or associated with Mojang or Microsoft.
