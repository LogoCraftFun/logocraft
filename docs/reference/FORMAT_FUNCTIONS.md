# FORMAT and FORMATTIME

Turn numbers and times into readable text: coordinates to one decimal, a distance with two,
the world's time as `14:30`.

In game: `/lc help FORMAT`, `/lc help FORMATTIME`, and the topic `/lc help neologo extensions`.

## FORMAT

```logo
FORMAT :template :values
```

`:template` is text with placeholders; `:values` is a list with one value per placeholder,
in order. FORMAT outputs the filled-in text.

```logo
PRINT FORMAT "(%d, %d, %d)" LIST 100 64 -200
; (100, 64, -200)
```

### Placeholders

| Placeholder | Takes | Example | Gives |
|---|---|---|---|
| `%d` | a whole number | `FORMAT "%d" [42]` | `42` |
| `%.2f` | any number, 2 decimals | `FORMAT "%.2f" [3.14159]` | `3.14` |
| `%.0f` | any number, rounded | `FORMAT "%.0f" [85.7]` | `86` |
| `%f` | any number, 6 decimals | `FORMAT "%f" [2]` | `2.000000` |
| `%e` | any number, scientific | `FORMAT "%e" [12345.678]` | `1.234568e+04` |
| `%x` `%X` `%o` | a whole number in hex or octal | `FORMAT "%x" [255]` | `ff` |
| `%s` | anything, as PRINT shows it | `FORMAT "%s" LIST 0.1 + 0.2` | `0.3` |
| `%%` | nothing: a percent sign | `FORMAT "100%%" []` | `100%` |

Between the `%` and the letter you can put a width and flags, as in Java: `%5.1f` pads to 5
characters, `%-4d` lines up on the left, `%04d` pads with zeros (`0042`).

### The values

- **A list, one value per placeholder, in order.** `LIST :x :y :z` makes one from variables.
  In LogoCraft a `[ ]` list reads variables too, so `[ :x :y :z ]` works the same, but it
  doesn't work anything out: `[ 0.1 + 0.2 ]` is three items. Use LIST for sums and calls.
- **Several calls in a LIST need parentheses.** LIST reads two inputs that are calls; for more,
  write `(LIST ...)`, as in the `status` example below.
- **A whole number for `%d`.** `2.7` is an error; use `%.2f`, or ROUND it first. A decimal
  that is whole, like `12.0`, is fine. A word of digits, like `"12`, counts as a number.
- **Too few values** is an error. Extra values are ignored.
- **`%s` takes anything**: a word, a list, a POS. Numbers show as PRINT shows them
  (`0.1 + 0.2` gives `0.3`).

### Examples

```logo
; A position to one decimal
MAKE :p POS_AT
PRINT FORMAT "At (%.1f, %.1f, %.1f)" LIST :p.X :p.Y :p.Z
; At (10.3, 64.0, -3.5)

; Mixed types, and a percent sign
PRINT FORMAT "%s - Health: %.0f%%, Level: %d" LIST "Steve 85.7 42
; Steve - Health: 86%, Level: 42

; Hex, padded
PRINT FORMAT "Block: %d (0x%02X)" LIST 255 255
; Block: 255 (0xFF)

; Progress
PRINT FORMAT "Progress: %.1f%% (%d/%d)" LIST 37.5 3 8
; Progress: 37.5% (3/8)

; Distance between two markers
PRINT FORMAT "Distance: %.2f blocks" LIST DIST2 "start "end
```

### Errors

FORMAT stops with a message that says what's wrong:

```text
FORMAT "%d" [2.7]         FORMAT: %d needs a whole number, got 2.7. Use %.2f, or ROUND it
FORMAT "%d %d" [42]       FORMAT: 2 placeholders but 1 value
FORMAT "%.2f" ["abc]      FORMAT: %.2f needs a number, got abc
FORMAT "%q" [1]           FORMAT: %q isn't a placeholder. Use %s %d %.2f, or %% for a %
FORMAT "%1$s" [1]         FORMAT: numbered placeholders like %1$s aren't supported; use them in order
```

## FORMATTIME

```logo
FORMATTIME :pattern :ticks
```

Turns Minecraft time, in ticks, into text. A day is 24000 ticks, and it starts at 6:00 AM.
WORLDTIME gives the world's time; it keeps counting, so FORMATTIME also works out the day.

| Ticks | Time |
|---|---|
| 0 | 6:00 AM, sunrise |
| 6000 | noon |
| 12000 | 6:00 PM, sunset |
| 18000 | midnight |

### Codes

```text
%H  hour, 24-hour (00-23)
%I  hour, 12-hour (01-12)
%M  minute (00-59)
%p  AM or PM
%d  day number (0, 1, 2 ...)
%t  ticks into the day (0-23999)
%%  a percent sign
```

Other text stays as it is. Any other `%` code is an error that lists these.

### Examples

```logo
PRINT FORMATTIME "%H:%M" 8500                       ; 14:30
PRINT FORMATTIME "%I:%M %p" 8500                    ; 02:30 PM
PRINT FORMATTIME "Day %d at %H:%M" 30000            ; Day 1 at 12:00
PRINT FORMATTIME "Day %d: %H:%M (tick %t)" 128500   ; Day 5: 14:30 (tick 8500)
PRINT FORMATTIME "%I:%M %p" WORLDTIME               ; the time now
```

FORMATTIME gives text. For the day as a number, work it out: `INT WORLDTIME / 24000`.

## Both together

```logo
TO status
  ; HELP: the time, and where the turtle is
  MAKE :p POS_AT
  PRINT FORMAT "[%s] Turtle at (%d, %d, %d)" (LIST FORMATTIME "%H:%M" WORLDTIME ROUND :p.X ROUND :p.Y ROUND :p.Z)
END
```

How long something took, in real time (20 ticks a second):

```logo
TO timedBuild
  MAKE :start WORLDTIME
  ; ... your building code ...
  MAKE :ticks WORLDTIME - :start
  PRINT FORMAT "Took %.1f seconds (%d ticks)" LIST :ticks / 20 :ticks
END
```

## See also

- [Commands](COMMANDS.md): FORMAT, FORMATTIME, WORLDTIME, and the `neologo extensions` topic
- [Procedure help](PROCEDURE_HELP.md): `; HELP:` comments, used in `status` above
