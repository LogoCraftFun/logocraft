# Best Practices

How to organize LogoCraft code: where it lives, one engine for each feature, names, help, and
setup.

## Where code lives

| Where | Who loads it |
|---|---|
| a Book and Quill in a Logo Engine | that engine |
| `.logo` files at the top of `config/logocraft` | every engine |
| `.logo` files in a folder under `config/logocraft` | an engine whose book or files INCLUDE them |

- **INCLUDE** loads a folder's `.logo` files, in name order (not its subfolders), or one file:
  `INCLUDE "examples/demos/golf` or `INCLUDE "examples/libs/shapes2D`. Names are relative
  to `config/logocraft`. Each file loads once, however many INCLUDEs name it.
- **Loading only reads code.** LOAD, or closing the engine, re-reads it all; nothing runs. Only
  TO ... END and INCLUDE may be outside a procedure. Run code with `/lc`, e.g. `/lc main`.
- **A procedure can be called before its definition**, or from another file. One defined
  twice is an error that names both places.

`/lc help neologo include` and `/lc help LOAD` have the details.

## One engine for each feature

A good way to set up code in a world: one Logo Engine for each feature, each with one book. The
book INCLUDEs that feature's folder and has a `main` that gets it ready:

```logo
; physics lab
INCLUDE "examples/lab/physics

TO main
; HELP: physics lab: show each test's hints
ftHints
btHints
mtHints
mbHints
END
```

Put the code itself in `.logo` files, edited outside the game, and keep the book short. Each
file INCLUDEs the libraries it calls (`INCLUDE "examples/libs/shapes2D`), so the book
doesn't need to.

Each engine has its own:

- procedures and variables, so two engines can both have a `main`;
- event handlers (`/lc list events all` shows every engine's);
- undo history, clipboard, and property lists (PPROP);
- chat history, 200 lines: `/lc dumpchat` saves it to a file in `config/logocraft/data`.

`/lc` runs code on the nearest engine. Name an engine with `/lc name engine golf`, then reach
it from anywhere with `/lc @golf main`.

Keep the top-level files in `config/logocraft` to shared libraries. Every engine loads them, so
a `main` there clashes with every book's `main`.

## Names

All the procedures an engine loads share one set of names, so give each feature's procedures
a short prefix: the physics tests use `ft`, `bt`, `mt` and `mb` (`ftHints`, `btHints`).

Start a helper's name with `_`, e.g. `_mtPlacePin`. A procedure a player runs often leans on
helpers; with `_` they stay out of the way, and `/lc help user` lists only the procedures meant
to be run: the feature's API. A helper still works like any other procedure:

- `/lc help user all` lists everything, helpers too.
- `/lc help _mtPlacePin` still shows its help.

## Help for your procedures

Give every procedure a player runs a help page: `; HELP:` and a title on the line right after
TO, then comment lines for the page. A helper gets one too, as a note for whoever reads the
code.

```logo
TO square :size
; HELP: draw a square
; :size  side length, in blocks
REPEAT 4 [ FD :size RT 90 ]
END
```

For a feature, write a hints procedure that says what to do, with links, and have `main` call
it:

```logo
TO mtHints
; HELP: marble tests
; <h>mtSetup</h> once: the handlers and the pin
; <h>mtAll</h> every throw and drop
; <h>mtCleanup</h> removes the handlers and the pin
PRINT "help: <h>mtHints</h>"
END
```

`<h>name</h>` opens that help when clicked, and `<a>/lc cmd</a>` puts the command in the chat box.
The rules: [Procedure help](../reference/PROCEDURE_HELP.md).

## Setup

LOAD clears an engine's variables, and a file can't set them at its top. So keep set-up in a
procedure, and run it again after each LOAD:

- `xSetup` registers the event handlers (ONEVENT) and makes the variables, markers and blocks
  the feature needs.
- `xCleanup` takes them away again: EVENTREMOVE, MOBREMOVE, BLOCKBREAK.

For a value that should outlast a LOAD, use a property list: `PPROP "game "best 42`, then
`GPROP "game "best`. Property lists belong to the engine, not the code, so LOAD keeps them.
They aren't saved with the world: they're gone when it closes (`/lc help logo properties`).

Keep event handlers short. For long work, a handler can EVENTQUEUE an event for another
handler, and return at once (`/lc help world collision`).

## See also

- [Procedure help](../reference/PROCEDURE_HELP.md)
- [LogoCraft for UCB Logo users](LOGO_LANGUAGE_COMPARISON.md)
- The physics tests in the examples' `lab/physics`, which follow these patterns
