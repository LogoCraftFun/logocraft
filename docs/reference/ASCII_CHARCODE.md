# ASCII and CHAR

Two operations turn characters into codes and back, as in UCB Logo. Both handle all of
Unicode: letters, symbols and emoji.

| | Gives | Example |
|---|---|---|
| `ASCII :char` | the code for a character | `ASCII "A` gives 65 |
| `CHAR :code` | the character for a code | `CHAR 65` gives A |

CHARCODE is another name for ASCII.

In game: `/lc help ASCII`, `/lc help CHAR`, `/lc help logo strings`.

## ASCII

```logo
PRINT ASCII "A               ; 65
PRINT ASCII "a               ; 97
PRINT ASCII "0               ; 48
PRINT ASCII "♥               ; 9829
PRINT ASCII "😀              ; 128512
```

ASCII takes one character. A longer word is an error:

```logo
PRINT ASCII "Hello
; ASCII: needs one character, not Hello. ASCII "A gives 65; for a code to a character,
; use CHAR: CHAR 65 gives A
```

Earlier versions of LogoCraft had ASCII the other way round (`ASCII 65` gave A). Code
written that way now gets this error: change it to CHAR.

## CHAR

```logo
PRINT CHAR 65                ; A
PRINT CHAR 9829              ; ♥
PRINT CHAR 128512            ; 😀
```

The code goes from 0 to 1114111. Outside that is an error:
`CHAR: the code must be 0 to 1114111, not 2000000`.

## Building words

```logo
PRINT WORD "Minecraft\  CHAR 128293            ; Minecraft 🔥
PRINT (WORD CHAR 9733 "\ Minecraft\  CHAR 9733)  ; ★ Minecraft ★
```

A backslash keeps a space inside a word.

Going from a code to a character and back gives the code you started with:

```logo
PRINT ASCII CHAR 128512      ; 128512
```

A character table:

```logo
TO charRef :name :code
  PRINT FORMAT "%-12s %s  %d" LIST :name CHAR :code :code
END
```

```logo
charRef "Heart 9829          ; Heart        ♥  9829
charRef "Rocket 128640       ; Rocket       🚀  128640
```

## Useful codes

| Characters | Codes |
|---|---|
| ↑ ↓ ← → | 8593, 8595, 8592, 8594 |
| ♥ ★ ♪ | 9829, 9733, 9834 |
| ✓ ✗ | 10003, 10007 |
| ┌ ─ │ (box drawing) | 9484, 9472, 9474 |
| ⛏ 🌲 🔥 💎 | 9935, 127794, 128293, 128142 |
| 😀 🚀 | 128512, 128640 |

## See also

- [String formatting](FORMAT_FUNCTIONS.md): FORMAT
- [Commands](COMMANDS.md): WORD, COUNT, and the `logo strings` topic
