# LogoCraft for UCB Logo Users

LogoCraft's Logo began from Apple Logo (1983). The usual reference today is UCB Logo
(Berkeley Logo), which added a lot since. This page is for anyone who knows UCB Logo: what
works the same, what's different, what's missing, and what LogoCraft adds.

Every example here was run in LogoCraft. The full command list, as the game's help shows it,
is in [Commands](../reference/COMMANDS.md).

## What's the same

- **Words, lists and procedures**: `"word`, `[ list ]`, `:name`, `TO ... END` with inputs,
  OUTPUT (OP), STOP, MAKE, LOCAL, THING.
- **Lists and words**: FIRST, LAST, BUTFIRST (BF), BUTLAST (BL), COUNT, EMPTY?, REVERSE,
  SENTENCE (SE), WORD, LIST, and the `?` predicates (WORD?, LIST?, NUMBER?, MEMBER?).
- **Characters**: `ASCII "A` gives 65 and `CHAR 65` gives A, for all of Unicode, emoji
  included: [ASCII and CHAR](../reference/ASCII_CHARCODE.md).
- **Arithmetic**: `+ - * / ^`, SUM, DIFFERENCE, PRODUCT, QUOTIENT, REMAINDER, INT, ROUND, SQRT,
  POWER, ABS, and trigonometry in degrees (SIN, COS, TAN, ASIN, ACOS, ATAN). `(ATAN :x :y)` is
  the angle of the point, as in UCB.
- **Logic**: `= < > <= >= <>`, AND, OR, NOT, TRUE, FALSE.
- **Control**: REPEAT with REPCOUNT, WHILE, UNTIL, FOR, FOREACH, TEST with IFTRUE and IFFALSE.
- **Parentheses** for extra inputs: `(SUM 1 2 3)`, `(WORD "a "b "c)`, `(SE "a "b "c)`.
- **Turtle**: FD, BK, LT, RT, SETHEADING, HEADING, HOME, PU, PD.
- Names aren't case-sensitive, comments start with `;`, and RANDOM 6 gives 0 to 5.

## What's different

### Commands and operations

LogoCraft's help calls every primitive a command. In Logo terms, the ones that output a value
(SUM, FIRST, LIST, IPUT) are operations; the ones run for what they do (FD, PRINT, MAKE) are
commands. Procedures you write can be either: one with OUTPUT is an operation.

### The list goes first

ITEM, FPUT, LPUT and MEMBER? take the list first, then the item. UCB puts the list last.

```logo
PRINT ITEM [a b c] 2         ; b      (UCB: ITEM 2 [a b c])
PRINT FPUT [b c] "a          ; a b c  (UCB: FPUT "a [b c])
PRINT LPUT [a b] "c          ; a b c  (UCB: LPUT "c [a b])
PRINT MEMBER? [a b c] "b     ; true   (UCB: MEMBER? "b [a b c])
```

The UCB order gives an error that says so: `ITEM: the list goes first: ITEM :list :n`.

This order fits LogoCraft's method form, where the list comes before the dot:

```logo
MAKE "L [a b c]
PRINT :L.ITEM 2              ; b
PRINT :L.LPUT "d             ; a b c d
```

IPUT, a LogoCraft addition, works the same way: `IPUT [a b c] 2 "x` gives `a x c`.

### Words in quotes

A closing quote ends a word, so a word can hold spaces:

```logo
PRINT "hello"                ; hello  (UCB prints hello")
PRINT "hello world"          ; hello world
```

### `[ ]` lists read variables

Inside `[ ]`, LogoCraft swaps each `:name` for its value, but works nothing out:

```logo
MAKE "x 5
PRINT [ :x :x + 1 ]          ; 5 5 + 1  (UCB prints :x :x + 1)
```

For a sum or a call in a list, use LIST.

### LIST and calls

Lists nest, as in UCB: `[[1 2] 3]` has two items, and its FIRST is `[1 2]`.

LIST itself is different. UCB's LIST takes two inputs; LogoCraft's takes every plain value
that follows. So a LIST inside a LIST takes the rest of the line:

```logo
PRINT LIST 1 2 3                              ; 1 2 3
PRINT LIST LIST 1 2 3                         ; [1 2 3]
PRINT LIST (LIST 1 2) 3                       ; [1 2] 3
```

Parentheses give the inner LIST its own inputs, as in the last line, which gives what UCB's
`LIST LIST 1 2 3` does.

LIST takes only two inputs that are calls. For more, put the whole thing in parentheses:

```logo
PRINT LIST SUM 1 2 SUM 3 4                    ; 3 7
PRINT (LIST SUM 1 2 SUM 3 4 SUM 5 6)          ; 3 7 11
```

An optional input given as a call needs parentheses too: `(RANDOM 1 COUNT :L)`.

Lists have value semantics, like Swift arrays: FPUT, LPUT and IPUT output a new list and leave
the old one as it was. UCB's lists act the same way unless you use its `.SETFIRST`-style
mutators; its ARRAYs, changed in place by SETITEM, have reference semantics.

### MAKE

`MAKE "x 5` works as in UCB, and so does `MAKE :x 5`.

### IF and ELSE

There's no IFELSE. Use IF with ELSE, or the UCB form of IF with two lists:

```logo
MAKE "x 3
IF :x > 5 [ PRINT "big ] ELSE [ PRINT "small ]       ; small
IF :x > 5 [ PRINT "big ] [ PRINT "small ]            ; small
```

IF doesn't output a value, so for `PRINT IFELSE ...` write a procedure that OUTPUTs it.

### FOR

Both forms work:

```logo
FOR [i 1 3] [ PRINT :i ]          ; 1 2 3, the UCB form
FOR :i [ 1 9 4 ] [ PRINT :i ]     ; 1 5 9: start, end, step
```

### Numbers

- Numbers print to 15 significant digits, with no `.0` on whole numbers: `1 / 3` gives
  `0.333333333333333`, `10 / 2` gives `5`, `0.1 + 0.2` gives `0.3`.
- As in UCB, very large and very small numbers print with an exponent: `100000000000000000`
  gives `1e+17`, and `0.00001` gives `1e-05`.
- `REPEAT 2.6` rounds to 3, with a warning. A word that isn't a number is an error.
- `(RANDOM 1 6)` gives 1 to 6, both included.

### Printing

PRINT (PR) is the only way to print. As UCB's PRINT does, it leaves off a list's outer
brackets: `PRINT [a [b c] d]` prints `a [b c] d`. There's no UCB-style SHOW (SHOW shows the
turtle, as SHOWTURTLE does), and no TYPE.

### Procedures live in files

TO can't be typed on a `/lc` line. Procedures go in a Book and Quill in a Logo Engine, or in
`.logo` files that a book INCLUDEs or LOADs. A `; HELP:` comment gives a procedure its own
help page: [Procedure help](../reference/PROCEDURE_HELP.md).

### Optional inputs

`TO TWO :a [:b 2] [:c 3]` works as in UCB, and the inputs fill in order: `TWO 1 20` makes `:b`
20 and leaves `:c` 3. A call can't skip one, so to set any of them, pass a DICT instead.
Unlike UCB, parentheses aren't needed: a call takes an optional input whenever the next thing
is a value (a number, a quoted word, a variable, a list or a DICT). For no value, give `[]` or
`"` as the default and test it with EMPTY?.

### The turtle is in 3D

The turtle flies in Minecraft's world. Besides LT and RT it pitches (PUP, PDN) and rolls
(RLT, RRT). Its trail is blocks: PD (TRAILON, or TRON) lays the TRAILBLOCK as it moves, and
PU (TRAILOFF, or TROFF) stops. `/lc help turtle` lists the topics.

### Old UCB names give hints

The UCB names that LogoCraft does another way say what to use:

| UCB | In LogoCraft |
|---|---|
| XCOR, YCOR | `POS_X POS_AT`, `POS_Y POS_AT` (positions are POS values) |
| SETX, SETY, SETXY, SETPOS | MOVE_TO or SLIDE_TO a POS or a marker |
| TOWARDS | HEADING_TO a marker |
| CLEARSCREEN, CS, CLEAN | UNDOALL removes what the turtle drew |
| SETPENCOLOR, SETPC | TC, e.g. `TC .blue` |
| WAIT | SLEEP, in ticks (20 a second) |
| HT, ST | HIDE, SHOW |

## UCB features LogoCraft doesn't have

| UCB | In LogoCraft |
|---|---|
| IFELSE (as an operation), CASE, COND | IF and ELSE |
| FOREVER, DO.WHILE, DO.UNTIL | WHILE, UNTIL |
| MAP, FILTER, REDUCE, FIND | FOREACH, building the result with LPUT |
| RUN, RUNRESULT, APPLY, INVOKE | none |
| CATCH, THROW, ERROR | none |
| MAX, MIN | IF |
| MINUS | `- :x` |
| EXP, LN, LOG10 | POWER for powers; no logarithms |
| BITAND, BITOR, XOR, LSHIFT | none |
| UPPERCASE, LOWERCASE, SUBSTRING?, BEFORE? | none |
| TYPE, SHOW (printing) | PRINT |
| READWORD, READLIST, READCHAR | none; input comes from events |
| DEFINE, TEXT, ERASE, PO, EDIT, SAVE | none; procedures are in books and `.logo` files |
| PPROP, GPROP, REMPROP, PLIST | a DICT: PUT, GET, REMOVE |
| ARRAY, SETITEM, MDITEM | lists; IPUT outputs a new list with one item replaced |
| PICK | `ITEM :L (RANDOM 1 COUNT :L)` |
| ISEQ, RSEQ, COMBINE, BUTFIRSTS, GENSYM | none |
| LOCALMAKE | LOCAL, then MAKE |
| NAME, NAMEP | MAKE; no NAMEP |
| LABEL | none (ACTIONBAR shows text on screen) |

PROP, PROPSET, PROPLIST and PROPREMOVE aren't property lists: they store values on the Logo
Engine itself, kept until the world closes.

Mapping without MAP, by recursion (FPUT takes the list first):

```logo
TO squares :nums
  IF EMPTY? :nums [ OUTPUT [] ]
  OUTPUT FPUT (squares BF :nums) (FIRST :nums) * (FIRST :nums)
END

PRINT squares [1 2 3]        ; 1 4 9
```

Or by building the list with FOREACH:

```logo
MAKE "L []
FOREACH :n [1 2 3] [ MAKE "L LPUT :L :n * :n ]
PRINT :L                     ; 1 4 9
```

A DICT in place of a property list:

```logo
MAKE "d {}
MAKE "d PUT :d "color "red
PRINT GET :d "color          ; red
```

## What LogoCraft adds

| Area | What | In game |
|---|---|---|
| 3D turtle | pitch and roll, slides along world or turtle axes, turtle stack | `/lc help turtle` |
| Positions and vectors | POS and VEC values, VEC math, POS_AT, DIST2, AIM2 | `/lc help neologo vector` |
| Dictionaries | `{ }` literals, GET, PUT, KEYS, JSON files | `/lc help neologo dictionary` |
| Methods | `:list.ITEM 2`, `:d.GET "a`, `:p.X` | `/lc help neologo methods` |
| Formatting | FORMAT, FORMATTIME, ACTIONBAR | `/lc help neologo extensions` |
| Events | ONEVENT, EVENTQUEUE, redstone sensors, entity collisions | `/lc help world events` |
| Markers | named points to measure, aim and draw to | `/lc help world markers` |
| Blocks | draw modes, FILL2D, BLOCKAT, BLOCKPLACE, BLOCKRAY, undo | `/lc help world` |
| Physics | Frisbee, SimpleBall and Marble entities | [Frisbee](../reference/frisbee-physics.md), [SimpleBall](../reference/simpleball-physics.md), [Marble](../reference/marble-physics.md) |
| Clipboard | copy, paste and export regions of blocks | `/lc help turtle clipboard` |

## See also

- [Commands](../reference/COMMANDS.md): every topic and command
- [Procedure help](../reference/PROCEDURE_HELP.md)
- [String formatting](../reference/FORMAT_FUNCTIONS.md)
