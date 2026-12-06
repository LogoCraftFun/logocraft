# Help for Your Procedures

Give your procedures help pages, like the built-in ones. Players see them with
`/lc help <name>`, and `/lc help user` lists your procedures.

## Writing it

Put `; HELP:` on the line right after `TO`, with a one-line title. Comment lines after it
are the page.

```logo
TO square :size
; HELP: draw a square
; USAGE:
;   square :size
; :size  side length, in blocks
; EXAMPLES:
;   square 5
REPEAT 4 [ FD :size RT 90 ]
END
```

`/lc help square` shows:

```text
=== SQUARE - draw a square ===
USAGE:
  square :size
:size  side length, in blocks
EXAMPLES:
  square 5
---
Defined in: examples/libs/shapes.logo:12
```

### The rules

- **`; HELP:` comes first**, on the line right after `TO`. Anywhere else, the procedure has
  no help. Upper or lower case both work.
- **The page is the comment lines after it**, up to the first line that isn't a comment. A
  blank line ends it too, so a comment after one is just a comment.
- **One space after `;` is dropped**; any more is kept, so you can indent. Where the `;` sits
  on the line doesn't matter.
- **`; USAGE:` is a section header, not a marker.** It used to start the help; now `; HELP:`
  does, and USAGE: is a heading inside the page like EXAMPLES: or NOTES:. A procedure whose
  first comment is `; USAGE:` has no help.

### How lines look

The page follows the same rules as the built-in help:

| Line | Shows as |
|---|---|
| ends with `:` and isn't indented, e.g. `USAGE:` | a yellow header |
| starts with `:`, e.g. `:size  side length` | an input, in aqua |
| starts with two spaces | details, in gray |
| anything else | plain text |

Under an `EXAMPLES:` header, an indented line you can run as typed is clickable: a click
puts it in the chat box.

Chat is narrow, so keep lines short.

### Links

Tags work in help lines, as in PRINT:

```logo
TO cannonHints
; HELP: hints for launching the cannon
; run <h>setupCannon</h> first
; then <a>/lc boom</a> to launch
; marker name: <c>bullseye</c>
...
END
```

- `<h>name</h>` shows name; a click opens its help (a command, a topic, or your procedure)
- `<a>/lc cmd</a>` shows the command; a click puts it in the chat box
- `<c>text</c>` shows text; a click copies it

`/lc help PRINT` has the details.

## Finding procedures

- `/lc help user` lists the procedures of the nearest engine: the ones in its books and
  top-level files, and in the files those INCLUDE directly.
- Procedures from deeper INCLUDEs are listed by folder: `/lc help user libs`. The first list
  ends with a `more:` line for each folder.
- A name starting with `_` (e.g. `_aim`) is a helper: it's left out of both lists.
  `/lc help user all` lists everything, helpers too, and `/lc help _aim` still shows its help.
- `/lc help sq` lists the commands and procedures whose names start with sq; `/lc help *sq*`
  finds sq anywhere in a name, and `/lc help *sq` at the end. Helpers show only when the search
  starts with `_`.
- Click a name for its help; shift-click puts `/lc name ` in the chat box.
- `/lc @golf help user` asks the engine named golf.

A procedure with no `; HELP:` still shows in the list. Its page says it has no help yet.

If your procedure has the same name as a help group (logo, neologo, turtle, world, user),
`/lc help <name>` shows the group.

## See also

- [Commands](COMMANDS.md): `logo variables` (procedures and comments), PRINT (tags), TO
- [String formatting](FORMAT_FUNCTIONS.md)
