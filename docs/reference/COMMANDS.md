# LogoCraft Commands

Every help topic and every command, as `/lc help` shows them in game.


In game: `/lc help` lists the groups, `/lc help world` a group's topics,
`/lc help world markers` a topic, and `/lc help FORWARD` a command.

## Contents

- **logo**: [boolean](#topic-logo-boolean), [flow](#topic-logo-flow), [lists](#topic-logo-lists), [math](#topic-logo-math), [properties](#topic-logo-properties), [strings](#topic-logo-strings), [variables](#topic-logo-variables)
- **neologo**: [advanced](#topic-neologo-advanced), [conventions](#topic-neologo-conventions), [dictionary](#topic-neologo-dictionary), [extensions](#topic-neologo-extensions), [include](#topic-neologo-include), [methods](#topic-neologo-methods), [vector](#topic-neologo-vector), [vectorops](#topic-neologo-vectorops)
- **turtle**: [alphablocks](#topic-turtle-alphablocks), [blocks](#topic-turtle-blocks), [clipboard](#topic-turtle-clipboard), [colors](#topic-turtle-colors), [drawing](#topic-turtle-drawing), [fill2d](#topic-turtle-fill2d), [movement](#topic-turtle-movement), [solids](#topic-turtle-solids), [turtle](#topic-turtle-turtle), [undo](#topic-turtle-undo)
- **world**: [collision](#topic-world-collision), [commands](#topic-world-commands), [events](#topic-world-events), [hitdata](#topic-world-hitdata), [interaction](#topic-world-interaction), [markers](#topic-world-markers), [particlenames](#topic-world-particlenames), [particles](#topic-world-particles), [physics](#topic-world-physics), [placing](#topic-world-placing), [raycast](#topic-world-raycast), [redstone](#topic-world-redstone), [sound](#topic-world-sound), [spawn](#topic-world-spawn)
- **Commands A-Z**: [ABS](#cmd-abs), [ACOS](#cmd-acos), [ACTIONBAR](#cmd-actionbar), [AIM_TO](#cmd-aim-to), [AND](#cmd-and), [ASCII](#cmd-ascii), [ASIN](#cmd-asin), [ATAN](#cmd-atan), [BACK](#cmd-back), [BLOCKAT](#cmd-blockat), [BLOCKBREAK](#cmd-blockbreak), [BLOCKPLACE](#cmd-blockplace), [BLOCKPOS](#cmd-blockpos), [BLOCKRAY](#cmd-blockray), [BUTFIRST](#cmd-butfirst), [BUTLAST](#cmd-butlast), [CHAR](#cmd-char), [CLIPCOPY](#cmd-clipcopy), [CLIPCUT](#cmd-clipcut), [CLIPEXPORT](#cmd-clipexport), [CLIPIMPORT](#cmd-clipimport), [CLIPPASTE](#cmd-clippaste), [CLIPREGION](#cmd-clipregion), [CLIPSHOW](#cmd-clipshow), [COS](#cmd-cos), [COUNT](#cmd-count), [DICT](#cmd-dict), [DICTP](#cmd-dictp), [DIEVALUE](#cmd-dievalue), [DISTANCE_TO](#cmd-distance-to), [DIVIDE](#cmd-divide), [DRAW_TO](#cmd-draw-to), [DRAWINFO](#cmd-drawinfo), [DRAWLAG](#cmd-drawlag), [DRAWMODE](#cmd-drawmode), [DRAWSAFE](#cmd-drawsafe), [DUMPCHAT](#cmd-dumpchat), [DUMPSCOPE](#cmd-dumpscope), [ELSE](#cmd-else), [EMPTYP](#cmd-emptyp), [END](#cmd-end), [EQUALP](#cmd-equalp), [EVENTLIST](#cmd-eventlist), [EVENTQUEUE](#cmd-eventqueue), [EVENTREMOVE](#cmd-eventremove), [FILL2D](#cmd-fill2d), [FIRST](#cmd-first), [FOR](#cmd-for), [FOREACH](#cmd-foreach), [FORMAT](#cmd-format), [FORMATTIME](#cmd-formattime), [FORWARD](#cmd-forward), [FPUT](#cmd-fput), [GET](#cmd-get), [GPROP](#cmd-gprop), [GREATEREQUALP](#cmd-greaterequalp), [GREATERP](#cmd-greaterp), [HASKEYP](#cmd-haskeyp), [HEADING](#cmd-heading), [HEADING_TO](#cmd-heading-to), [HIDETURTLE](#cmd-hideturtle), [HOME](#cmd-home), [IF](#cmd-if), [IFFALSE](#cmd-iffalse), [IFTRUE](#cmd-iftrue), [INT](#cmd-int), [IPUT](#cmd-iput), [ITEM](#cmd-item), [KEYS](#cmd-keys), [LAST](#cmd-last), [LEFT](#cmd-left), [LESSEQUALP](#cmd-lessequalp), [LESSP](#cmd-lessp), [LIST](#cmd-list), [LISTOF](#cmd-listof), [LISTP](#cmd-listp), [LISTUNDO](#cmd-listundo), [LOAD](#cmd-load), [LOADJSON](#cmd-loadjson), [LOCAL](#cmd-local), [LPUT](#cmd-lput), [MAKE](#cmd-make), [MARKTURTLE](#cmd-markturtle), [MASKBLOCK](#cmd-maskblock), [MASKINFO](#cmd-maskinfo), [MASKMODE](#cmd-maskmode), [MEMBERP](#cmd-memberp), [MOBINFO](#cmd-mobinfo), [MOBLIST](#cmd-moblist), [MOBPOS](#cmd-mobpos), [MOBPROP](#cmd-mobprop), [MOBREMOVE](#cmd-mobremove), [MOBSETVELOCITY](#cmd-mobsetvelocity), [MOBSPAWN](#cmd-mobspawn), [MOBVELOCITY](#cmd-mobvelocity), [MOVE_TO](#cmd-move-to), [MULTIPLY](#cmd-multiply), [NOT](#cmd-not), [NOTEQUALP](#cmd-notequalp), [NUMBERP](#cmd-numberp), [ONEVENT](#cmd-onevent), [OR](#cmd-or), [OUTPUT](#cmd-output), [PING](#cmd-ping), [PING2D](#cmd-ping2d), [PING2DPLANE](#cmd-ping2dplane), [PINGINFO](#cmd-pinginfo), [PINGMAX](#cmd-pingmax), [PINGSTOP](#cmd-pingstop), [PITCH](#cmd-pitch), [PITCH_DOWN](#cmd-pitch-down), [PITCH_TO](#cmd-pitch-to), [PITCH_UP](#cmd-pitch-up), [PLAYSOUND](#cmd-playsound), [PLIST](#cmd-plist), [POPTURTLE](#cmd-popturtle), [POPUNDO](#cmd-popundo), [POS](#cmd-pos), [POS_AT](#cmd-pos-at), [POS_LERP](#cmd-pos-lerp), [POS_TRANSLATE](#cmd-pos-translate), [POS_X](#cmd-pos-x), [POS_Y](#cmd-pos-y), [POS_Z](#cmd-pos-z), [POWER](#cmd-power), [PPROP](#cmd-pprop), [PRINT](#cmd-print), [PUSHTURTLE](#cmd-pushturtle), [PUSHUNDO](#cmd-pushundo), [PUT](#cmd-put), [QUOTIENT](#cmd-quotient), [RANDOM](#cmd-random), [REDSTONEPULSE](#cmd-redstonepulse), [REDSTONESET](#cmd-redstoneset), [REFLIST](#cmd-reflist), [REFPLACE](#cmd-refplace), [REMAINDER](#cmd-remainder), [REMOVE](#cmd-remove), [REMOVEKEY](#cmd-removekey), [REMPROP](#cmd-remprop), [REPCOUNT](#cmd-repcount), [REPEAT](#cmd-repeat), [REVERSE](#cmd-reverse), [RIGHT](#cmd-right), [ROLL_LEFT](#cmd-roll-left), [ROLL_RIGHT](#cmd-roll-right), [ROLLDIE](#cmd-rolldie), [ROUND](#cmd-round), [SAVEJSON](#cmd-savejson), [SENSORP](#cmd-sensorp), [SENTENCE](#cmd-sentence), [SETCHATLEVEL](#cmd-setchatlevel), [SETHEADING](#cmd-setheading), [SETORIENT](#cmd-setorient), [SETPITCH](#cmd-setpitch), [SHOWTURTLE](#cmd-showturtle), [SIN](#cmd-sin), [SLEEP](#cmd-sleep), [SLIDE_BACKWARD](#cmd-slide-backward), [SLIDE_DOWN](#cmd-slide-down), [SLIDE_FORWARD](#cmd-slide-forward), [SLIDE_LEFT](#cmd-slide-left), [SLIDE_RIGHT](#cmd-slide-right), [SLIDE_TO](#cmd-slide-to), [SLIDE_UP](#cmd-slide-up), [SLIDEX](#cmd-slidex), [SLIDEY](#cmd-slidey), [SLIDEZ](#cmd-slidez), [SNAPTURTLE](#cmd-snapturtle), [SPAWNPARTICLE](#cmd-spawnparticle), [SQRT](#cmd-sqrt), [STOP](#cmd-stop), [SUBTRACT](#cmd-subtract), [SUM](#cmd-sum), [TAN](#cmd-tan), [TEST](#cmd-test), [THING](#cmd-thing), [TO](#cmd-to), [TRAIL_BLOCK](#cmd-trail-block), [TRAIL_BLOCK_COLOR](#cmd-trail-block-color), [TRAILALPHA](#cmd-trailalpha), [TRAILALPHASTYLE](#cmd-trailalphastyle), [TRAILOFF](#cmd-trailoff), [TRAILON](#cmd-trailon), [TURTLEBEAM](#cmd-turtlebeam), [TURTLECOLOR](#cmd-turtlecolor), [TURTLEINFO](#cmd-turtleinfo), [TURTLEMODE](#cmd-turtlemode), [TURTLENAME](#cmd-turtlename), [TURTLEPOS](#cmd-turtlepos), [UNDOALL](#cmd-undoall), [UNTIL](#cmd-until), [VALUES](#cmd-values), [VEC](#cmd-vec), [VEC_ADD](#cmd-vec-add), [VEC_ANGLE_BETWEEN](#cmd-vec-angle-between), [VEC_CROSS](#cmd-vec-cross), [VEC_DOMINANT_AXIS](#cmd-vec-dominant-axis), [VEC_DOT](#cmd-vec-dot), [VEC_DX](#cmd-vec-dx), [VEC_DY](#cmd-vec-dy), [VEC_DZ](#cmd-vec-dz), [VEC_FROM_ANGLES](#cmd-vec-from-angles), [VEC_FROM_HEADING](#cmd-vec-from-heading), [VEC_FROM_UP](#cmd-vec-from-up), [VEC_HEADING](#cmd-vec-heading), [VEC_LENGTH](#cmd-vec-length), [VEC_LERP](#cmd-vec-lerp), [VEC_MULTIPLY](#cmd-vec-multiply), [VEC_NEGATE](#cmd-vec-negate), [VEC_NORMALIZE](#cmd-vec-normalize), [VEC_PITCH](#cmd-vec-pitch), [VEC_SCALE](#cmd-vec-scale), [VEC_SUBTRACT](#cmd-vec-subtract), [VEC_TO](#cmd-vec-to), [VECTOR_TO](#cmd-vector-to), [WHILE](#cmd-while), [WORD](#cmd-word), [WORDP](#cmd-wordp), [WORLDTIME](#cmd-worldtime)

## Topics

### logo

<a id="topic-logo-boolean"></a>

#### logo boolean: Comparison & Logic

```text
TRUE / FALSE tests for IF, WHILE and UNTIL.

Compare:
=  <>  <  <=  >  >=     e.g. :a < :b
  named forms: EQUAL?  NOTEQUAL?  LESS?  LESSEQUAL?
  GREATER?  GREATEREQUAL?, e.g. LESS? :a :b

Logic:
AND :a :b  OR :a :b  NOT :a

Tests:
NUMBER? :value  WORD? :value  LIST? :value  DICT? :value
EMPTY? :value     - empty list, word or dict
MEMBER? :list :item

SEE: logo flow
```

See: [logo flow](#topic-logo-flow)

<a id="topic-logo-flow"></a>

#### logo flow: Control Flow

```text
Decide and repeat. A body is a [ list ] of commands.

Decide:
IF :cond [ body ]
IF :cond [ body ] ELSE [ body ]

Loops:
REPEAT :n [ body ]       - :n times
REPCOUNT                 - this time through, from 1
WHILE :cond [ body ]     - while :cond is TRUE
UNTIL :cond [ body ]     - until :cond is TRUE
FOR :var [ start end step ] [ body ]
  start and end included; step is optional
FOREACH :var :list [ body ]
  :list can be a list, a dict (its keys) or a word

Stop:
STOP                     - leave this procedure

Old style:
TEST :cond  then  IFTRUE [ body ]  IFFALSE [ body ]

SEE: logo boolean, REPEAT, FOR
```

See: [logo boolean](#topic-logo-boolean), [REPEAT](#cmd-repeat), [FOR](#cmd-for)

<a id="topic-logo-lists"></a>

#### logo lists: List Operations

```text
Lists are 1-based. A command returns a new list:
the old one doesn't change.

Make:
[ a b c ]  LIST :a :b ...  - a list
LISTOF :n :value           - :n copies of :value

Ask:
COUNT :list                - number of items
MEMBER? :item :list        - TRUE if :item is in :list
EMPTY? :list  LIST? :list
FIRST :list  LAST :list
ITEM :n :list              - the :n-th item

New list:
REVERSE :list
BUTFIRST | BF :list        - all but the first
BUTLAST | BL :list         - all but the last
FPUT :item :list           - :item added at the front
LPUT :item :list           - :item added at the end
IPUT :n :list :item        - :item replaces the :n-th
REMOVE :item :list         - without :item

As in UCB Logo, the list goes last.
The method form puts it first: neologo methods

SEE: neologo dictionary
```

See: [neologo methods](#topic-neologo-methods), [neologo dictionary](#topic-neologo-dictionary)

<a id="topic-logo-math"></a>

#### logo math: Math Operations

```text
Numbers are decimals; angles are in degrees.

Arithmetic:
+  -  *  /  ^  e.g. :a * 2, :a ^ 2
  named forms: SUM SUBTRACT MULTIPLY DIVIDE (QUOTIENT)
POWER :base :exp  SQRT :n  ABS :n
REMAINDER :n :divisor  - what's left after dividing
INT :n                 - drops the fraction (-2.5 gives -2)
ROUND :n               - nearest whole number
RANDOM :max            - whole number 0 to :max - 1
RANDOM :min :max       - whole number :min to :max

Trigonometry (x, y, r):
SIN :deg  COS :deg  TAN :deg
ASIN :y/r  ACOS :x/r  ATAN :y/x  - give degrees
(ATAN :x :y)  - the angle of point x y, -180 to 180

SEE: :pi in neologo extensions, neologo vector
```

See: [neologo extensions](#topic-neologo-extensions), [neologo vector](#topic-neologo-vector)

<a id="topic-logo-properties"></a>

#### logo properties: Property Lists

```text
UCB Logo's property lists: values stored under
a name, shared by every procedure in the engine.
They last until the world closes, even when the
code is loaded again (MAKE's globals don't).

PPROP :name :prop :value  - set
GPROP :name :prop         - get; [ ] if not set
(GPROP :name :prop :default)     - or :default
REMPROP :name :prop       - remove
PLIST :name               - [ prop value ... ]
/lc list props             - all of them

To a DICT and JSON:
  SAVEJSON (DICT PLIST "game) "game
Back from one:
  MAKE :d LOADJSON "game
  FOREACH :k :d [ PPROP "game :k GET :d :k ]
```

See: [PPROP](#cmd-pprop), [GPROP](#cmd-gprop), [REMPROP](#cmd-remprop), [PLIST](#cmd-plist)

<a id="topic-logo-strings"></a>

#### logo strings: Words & Strings

```text
Show:
PRINT | PR :value

Build:
WORD :a :b                 - join two words
SENTENCE | SE :a :b ...    - one list; lists flatten one level
COUNT :word                - number of characters

Characters:
ASCII | CHARCODE :char     - the code for a character
CHAR :code                 - the character for a code

SEE: PRINT, FORMAT in neologo extensions
```

See: [PRINT](#cmd-print), [neologo extensions](#topic-neologo-extensions)

<a id="topic-logo-variables"></a>

#### logo variables: Variables & Procedures

```text
Variables:
MAKE :var :value     - set a variable
  LogoCraft writes :var, not "var
:var                 - its value
THING "var           - its value, by name
LOCAL :var           - only inside this procedure; then MAKE it

Procedures:
TO name :input ...   - start a procedure
  [ :input default ] is optional: TO hi [ :who "friend ]
END                  - end it
OUTPUT | OP :value   - return a value from it

Comments:
  ; at the start of a line, or after code
  a space before ; after code

Help for your procedures:
  ; HELP: one line, right after the TO line
  more ; lines after it show in help too
  tags work there: <h>topic</h> <a>/lc cmd</a> <c>text</c>
  what each does: PRINT
/lc help user          - your procedures
/lc help <name>        - one procedure's help
A name starting with _ (e.g. _aim) is a helper:
/lc help user all lists helpers too

SEE: TO, MAKE
```

See: [PRINT](#cmd-print), [TO](#cmd-to), [MAKE](#cmd-make)

### neologo

<a id="topic-neologo-advanced"></a>

#### neologo advanced: Advanced Features

```text
Code files:
LOAD                 - re-read the code: .logo files, books,
                       and what they INCLUDE
  files live under <minecraft>/config/logocraft
  see neologo include

Data files:
LOADJSON :file       - read a JSON file: a DICT or LIST
SAVEJSON :data :file - write a DICT or LIST as JSON
  files live under <minecraft>/config/logocraft/data

Pause:
SLEEP :ticks         - pause (20 ticks = 1 second)

Debugging:
DUMPSCOPE            - the variables in scope, with values
DUMPCHAT             - recent chat, for a spreadsheet
/lc debug             - turn on debug logging
  details go to <minecraft>/logs/latest.log
```

See: [LOAD](#cmd-load), [neologo include](#topic-neologo-include), [LOADJSON](#cmd-loadjson), [SAVEJSON](#cmd-savejson), [SLEEP](#cmd-sleep), [DUMPSCOPE](#cmd-dumpscope), [DUMPCHAT](#cmd-dumpchat)

<a id="topic-neologo-conventions"></a>

#### neologo conventions: LogoCraft Conventions

```text
What LogoCraft adds to classic Logo.

Types:
DICT, VEC and POS, next to words and lists
  see neologo dictionary, neologo vector

Method syntax:
:list.FPUT :item is the same as FPUT :item :list
  all methods: neologo methods

Enum inputs:
Settings with a few fixed choices start with a dot,
e.g. DRAWMODE .fill, TC .red (Minecraft's names)

Also:
Property lists outlast reloads: logo properties
INCLUDE brings in other files: neologo include
Events run procedures when things happen: world events
JSON files hold DICTs and LISTs: neologo advanced
Text, time and :pi: neologo extensions
```

See: [neologo dictionary](#topic-neologo-dictionary), [neologo vector](#topic-neologo-vector), [neologo methods](#topic-neologo-methods), [logo properties](#topic-logo-properties), [neologo include](#topic-neologo-include), [world events](#topic-world-events), [neologo advanced](#topic-neologo-advanced), [neologo extensions](#topic-neologo-extensions)

<a id="topic-neologo-dictionary"></a>

#### neologo dictionary: Dictionary Operations

```text
A DICT maps keys to values. A command returns a new
DICT: the old one doesn't change. Keys ignore case.

Make:
{ "name" "Steve" , "fav" 42 }  - a DICT
DICT :key :value ...           - same, from pairs

Ask:
GET :dict :key [ :default ]      - the value, or :default
HASKEY? :dict :key             - TRUE if the key is there
KEYS :dict                     - sorted list of keys
VALUES :dict                   - values, in key order
COUNT :dict                    - number of entries
DICT? :value  EMPTY? :dict

New DICT:
PUT :dict :key :value          - with the key set
REMOVEKEY :dict :key           - without the key

Loops and files:
FOREACH :key :dict [ body ]
LOADJSON :file  SAVEJSON :data :file

SEE: GET, neologo advanced
```

See: [GET](#cmd-get), [neologo advanced](#topic-neologo-advanced)

<a id="topic-neologo-extensions"></a>

#### neologo extensions: Extensions

```text
Text, time and constants LogoCraft adds to Logo.

Text:
FORMAT :template :values     - fill %s %d %.2f from a list
ACTIONBAR :text              - above the hotbar, for 3 s

Time:
WORLDTIME                    - the world's time, in ticks
FORMATTIME :pattern :ticks   - e.g. "%H:%M gives 14:30

Constants:
:pi                          - 3.14159...

SEE: FORMAT, FORMATTIME, neologo conventions
```

See: [FORMAT](#cmd-format), [FORMATTIME](#cmd-formattime), [neologo conventions](#topic-neologo-conventions)

<a id="topic-neologo-include"></a>

#### neologo include: Including Code Files

```text
Code lives in the books in an engine and in .logo files
under <minecraft>/config/logocraft.

INCLUDE "folder  or  INCLUDE "folder/file
  loads that folder's .logo files, or one file
  names are relative to config/logocraft, e.g.
    INCLUDE "examples/demos/golf
    INCLUDE "examples/libs/shapes2D
  a book INCLUDEs its folder; a file INCLUDEs the libs it calls
  only at the top of a book or file, not inside TO ... END
  each file loads once, however many INCLUDEs name it

Loading:
LOAD, or closing the engine, re-reads the top-level
.logo files, the books in the engine, and what
they INCLUDE. Nothing runs then: run code
with /lc, e.g. /lc main.
A procedure can be called before its definition,
or from another file.
```

<a id="topic-neologo-methods"></a>

#### neologo methods: Method syntax

```text
A command that takes a LIST, DICT, VEC or POS
can follow that value, after a dot:
  GET :player "name
  :player.GET "name
  ITEM 2 :list
  :list.ITEM 2

LIST:
  .COUNT .FIRST .LAST .BF .BL .REVERSE .EMPTY? .LIST?
  .ITEM :index  .MEMBER? :item  .FPUT :item  .LPUT :item
  .IPUT :index :value
DICT:
  .COUNT .KEYS .VALUES .EMPTY? .DICT?
  .GET :key [ :default ]  .HASKEY? :key  .REMOVE :key
  .PUT :key :value
VEC:
  .DX .DY .DZ .LENGTH .MAG .NORMALIZE .NEGATE
  .HEADING .PITCH .DOMINANT_AXIS .SCALE :n
  .ADD :vec .SUBTRACT :vec .MULTIPLY :vec
  .DOT :vec .CROSS :vec .ANGLE_BETWEEN :vec .LERP :vec :t
POS:
  .X .Y .Z .TRANSLATE :vec .LERP :pos :t .VEC_TO :pos

Methods return a new value; the original doesn't change.
A command's help shows its method form on an "or" line.

SEE: neologo conventions, neologo dictionary, neologo vector
```

See: [neologo conventions](#topic-neologo-conventions), [neologo dictionary](#topic-neologo-dictionary), [neologo vector](#topic-neologo-vector)

<a id="topic-neologo-vector"></a>

#### neologo vector: Points and Vectors

```text
A POS is a place; a VEC is a direction and length.
Operations on them: neologo vectorops

Points (POS):
POS :x :y :z               - a POS
POS_X | POS_Y | POS_Z :pos  - one part
POS_AT [ :ref ]              - a marker's or checkpoint's POS
                             (default: the turtle), no particles
POS_TRANSLATE :pos :vec    - the POS at the end of :vec
POS_LERP :pos1 :pos2 :t    - :t (0 to 1) of the way

Vectors (VEC):
VEC :dx :dy :dz            - a VEC
VEC_TO [ :pos1 ] :pos2       - to :pos2, from :pos1
                             or the turtle
VEC_FROM_ANGLES :heading :pitch :length
VEC_FROM_HEADING :length   - along the turtle's FD direction
VEC_FROM_UP :length        - along the turtle's UP direction

SEE: world markers
```

See: [neologo vectorops](#topic-neologo-vectorops), [world markers](#topic-world-markers)

<a id="topic-neologo-vectorops"></a>

#### neologo vectorops: Vector Operations

```text
Each takes a VEC first, so method syntax works too:
VEC_LENGTH :v  is  :v.LENGTH

Ask:
VEC_DX :v  VEC_DY :v  VEC_DZ :v
VEC_LENGTH :v              - its length
VEC_HEADING :v             - heading, in the xz plane
VEC_PITCH :v               - pitch, up from the xz plane
VEC_DOMINANT_AXIS :v         - biggest part: xplus, yminus ...
VEC_ANGLE_BETWEEN :v1 :v2  - degrees
VEC_DOT :v1 :v2            - a number

New VEC:
VEC_ADD :v1 :v2  VEC_SUBTRACT :v1 :v2
VEC_SCALE :v :n            - times a number
VEC_MULTIPLY :v1 :v2       - part by part
VEC_CROSS :v1 :v2
VEC_NEGATE :v              - flipped
VEC_NORMALIZE :v           - length 1, same direction
VEC_LERP :v1 :v2 :t        - :t (0 to 1) of the way from :v1 to :v2

SEE: neologo vector
```

See: [VEC_DX](#cmd-vec-dx), [VEC_DY](#cmd-vec-dy), [VEC_DZ](#cmd-vec-dz), [VEC_LENGTH](#cmd-vec-length), [VEC_HEADING](#cmd-vec-heading), [VEC_PITCH](#cmd-vec-pitch), [VEC_DOMINANT_AXIS](#cmd-vec-dominant-axis), [VEC_ANGLE_BETWEEN](#cmd-vec-angle-between), [VEC_DOT](#cmd-vec-dot), [VEC_ADD](#cmd-vec-add), [VEC_SUBTRACT](#cmd-vec-subtract), [VEC_SCALE](#cmd-vec-scale), [VEC_MULTIPLY](#cmd-vec-multiply), [VEC_CROSS](#cmd-vec-cross), [VEC_NEGATE](#cmd-vec-negate), [VEC_NORMALIZE](#cmd-vec-normalize), [VEC_LERP](#cmd-vec-lerp), [neologo vector](#topic-neologo-vector)

### turtle

<a id="topic-turtle-alphablocks"></a>

#### turtle alphablocks: AlphaBlocks

```text
Full-size blocks for letters and digits.
  .blocks    toy wooden letters, can be colored
             a-z 0-9 & space
  .terminal  green-screen terminal digits, glow
             0-9 : . - + ; , space
  .led       7-segment digits, glow, can be colored
             0-9 a-f : . - + ; , space
  .dice      dice, can be colored: 1-6 on top

Drawing:
TRAILALPHASTYLE | TAS :style   - .blocks .terminal .led .dice
TRAILALPHA | TA :char          - draw with the block for :char

Placing a named digit, control or die:
REFPLACE .digit :name [ :pos ] { char :c }
  controls: play pause stop step record rewind
  rotate arrow die
  a named block reacts when a player clicks it:
  world interaction
Dice: ROLLDIE :name, DIEVALUE :name

In the examples: beginner (hello), libs/typeText
```

See: [TRAILALPHASTYLE](#cmd-trailalphastyle), [TRAILALPHA](#cmd-trailalpha), [REFPLACE](#cmd-refplace), [world interaction](#topic-world-interaction), [ROLLDIE](#cmd-rolldie), [DIEVALUE](#cmd-dievalue)

<a id="topic-turtle-blocks"></a>

#### turtle blocks: Blocks and Predicates

```text
Block names for drawing, and the predicates that match blocks.

Block names:
  Minecraft's names, e.g. "stone "bricks "oak_fence "glass
  "minecraft: is optional
Used by TRAILBLOCK, BLOCKPLACE

Block predicates:
  .solid .any .opaque .trailblock
  .air .water .any_fluid
  .logs .leaves .wool .planks .stone
  .dirt .sand .flowers .saplings .replaceable
The last two rows are Minecraft block tags.
Used by FILL2D, PINGSTOP, MASKBLOCK

SEE: turtle colors, turtle fill2d
```

See: [TRAILBLOCK](#cmd-trail-block), [BLOCKPLACE](#cmd-blockplace), [FILL2D](#cmd-fill2d), [PINGSTOP](#cmd-pingstop), [MASKBLOCK](#cmd-maskblock), [turtle colors](#topic-turtle-colors), [turtle fill2d](#topic-turtle-fill2d)

<a id="topic-turtle-clipboard"></a>

#### turtle clipboard: Clipboard - Copy and Paste Regions

```text
Region:
CLIPREGION :ref1 :ref2 [ :ref3 ]
  :ref1 :ref2  diagonal corners (markers or checkpoints)
  :ref3  (Opt) only its Y counts: the top
CLIPSHOW                      - show the region, or the paste

Copy:
CLIPCOPY                      - copy all but air
CLIPCUT                       - copy, then erase (undoable)
  either one clears the region; the clipboard stays

Paste:
CLIPPASTE                     - at the turtle, turned its way
  +Z (south) goes FORWARD, +X (east) goes LEFT
  empty spots become air; undoable

Files:
CLIPEXPORT :file [ :format ]    - "json (default) or "stl
  json keeps every block; stl only the solid ones
CLIPIMPORT :file              - read <file>.json
  files live in config/logocraft/data

Engines, markers, sensors: never copied or overwritten.

In the examples: demos/clipboard
```

See: [CLIPREGION](#cmd-clipregion), [CLIPSHOW](#cmd-clipshow), [CLIPCOPY](#cmd-clipcopy), [CLIPCUT](#cmd-clipcut), [CLIPPASTE](#cmd-clippaste), [CLIPEXPORT](#cmd-clipexport), [CLIPIMPORT](#cmd-clipimport)

<a id="topic-turtle-colors"></a>

#### turtle colors: Colors

```text
The 16 colors, with Minecraft's names.

Colors:
  .white .orange .magenta .light_blue
  .yellow .lime .pink .gray
  .light_gray .cyan .purple .blue
  .brown .green .red .black

Used by TRAILCOLOR and TURTLECOLOR.
These trail blocks take the TRAILCOLOR: wool, carpet,
concrete, concrete_powder, terracotta, glazed_terracotta,
glass, glass_pane and shulker_box.

SEE: turtle blocks, turtle drawing
```

See: [TRAILCOLOR](#cmd-trail-block-color), [TURTLECOLOR](#cmd-turtlecolor), [turtle blocks](#topic-turtle-blocks), [turtle drawing](#topic-turtle-drawing)

<a id="topic-turtle-drawing"></a>

#### turtle drawing: Turtle Drawing

```text
Trail:
TRAILON | TRON  TRAILOFF | TROFF
  with the trail off, moving shows particles
TRAILBLOCK | TB :block         - e.g. TB "stone
TRAILCOLOR | TC :color         - e.g. TC .red
  names: turtle blocks, turtle colors

Settings:
DRAWSAFE :on                   - TRUE (default): skip mobs
  engines and markers are never drawn over
DRAWLAG :ticks                 - pause after each line

Draw modes:
DRAWMODE | SDM :mode
  .default          place the trail block at the turtle
  .fill .cut        fill down to the ground, or cut up to air
  .surface .embed   on top of, or into, the ground below
  .place .break     place or break, as a player would

SEE: DRAWMODE, turtle solids
```

See: [turtle blocks](#topic-turtle-blocks), [turtle colors](#topic-turtle-colors), [DRAWMODE](#cmd-drawmode), [turtle solids](#topic-turtle-solids)

<a id="topic-turtle-fill2d"></a>

#### turtle fill2d: FILL2D

```text
Fills a flat area of blocks, out from the turtle, until the
boundary. Tip: PUSHUNDO first, or preview it.

FILL2D [ :opts ]               - fill from the turtle
FILL2D { mode .preview }       - show the area with particles
FILL2D { mode .count }         - just count the blocks

Options:
plane .auto .xz .xy .yz        - .auto: FD is the plane's normal
stop :predicate                - what stops it (default .solid)
replace :predicate             - what it fills (default .air)
  predicates: turtle blocks
maxdist :blocks                - reach per axis (default 50)
mode .fill .preview .count     - .fill is the default
Leave out any option for its default.

In the examples: intermediate/dams, demos/golf/landscape
SEE: FILL2D
```

See: [turtle blocks](#topic-turtle-blocks), [FILL2D](#cmd-fill2d)

<a id="topic-turtle-movement"></a>

#### turtle movement: Turtle Movement

```text
Move and turn:
FORWARD | FD :blocks  BACK | BK :blocks
  draws if the trail is on, else particles
RIGHT | RT :deg  LEFT | LT :deg
PITCHUP | PUP :deg  PITCHDOWN | PDN :deg
ROLLLEFT | RLT :deg  ROLLRIGHT | RRT :deg
HOME [ :ref ]                    - to the engine, facing north

To a place (a marker, checkpoint or POS):
AIM_TO :ref                    - turn to face it
DRAW_TO :ref                   - turn to it and go, like FD
MOVE_TO :ref                   - go, with particles; same facing
SLIDE_TO :ref                  - go, showing nothing

Slide (no trail, no particles):
SLIDE.FD :n  SLIDE.BK :n       - the way it faces
SLIDE.R :n  SLIDE.L :n         - to its side
SLIDE.UP :n  SLIDE.DN :n       - along its own up
SLIDE.X :n  SLIDE.Y :n  SLIDE.Z :n  - along world axes

Facing:
SETHEADING :deg                - 0 north, 90 east, 180 south, 270 west
  levels it too: pitch and roll go to 0
SETPITCH :deg                  - -90 (down) to 90 (up)
SETORIENT :dir                 - face a direction:
  .north .south .east .west .up .down
  or .zminus .zplus .xplus .xminus .yplus .yminus

SEE: turtle turtle, world markers
```

See: [turtle turtle](#topic-turtle-turtle), [world markers](#topic-world-markers)

<a id="topic-turtle-solids"></a>

#### turtle solids: Solid Geometry

```text
Draw only where blocks already are, or aren't.

MASKMODE :mode                 - .none (default) .intersect .xor
MASKBLOCK :block               - a block, or a predicate

  .none       draw as usual (TB "air cuts)
  .intersect  draw only where the mask block is
  .xor        draw only where it isn't
The turtle still draws with TRAILBLOCK.
Predicates: turtle blocks

SEE: turtle drawing, MASKINFO
```

See: [MASKMODE](#cmd-maskmode), [MASKBLOCK](#cmd-maskblock), [TRAILBLOCK](#cmd-trail-block), [turtle blocks](#topic-turtle-blocks), [turtle drawing](#topic-turtle-drawing), [MASKINFO](#cmd-maskinfo)

<a id="topic-turtle-turtle"></a>

#### turtle turtle: Turtle State

```text
Looks:
TURTLEMODE :mode               - .mob .beam (default) .both
TURTLENAME :name               - default Leo, Donnie, Raph, Mikey
TURTLECOLOR :color             - names: turtle colors
TURTLEBEAM :particle           - default "end_rod
SHOWTURTLE | SHOW  HIDETURTLE | HIDE

Where:
POS_AT                         - the turtle's POS
HEADING                        - 0 up to 360, 0 is north
PITCH                          - -90 (down) to 90 (up)
  note: Minecraft's own pitch is the other way round

All at once, as a DICT:
TURTLEINFO  DRAWINFO

SEE: turtle movement
```

See: [TURTLEMODE](#cmd-turtlemode), [TURTLENAME](#cmd-turtlename), [turtle colors](#topic-turtle-colors), [TURTLEBEAM](#cmd-turtlebeam), [SHOWTURTLE](#cmd-showturtle), [HIDETURTLE](#cmd-hideturtle), [POS_AT](#cmd-pos-at), [HEADING](#cmd-heading), [PITCH](#cmd-pitch), [TURTLEINFO](#cmd-turtleinfo), [DRAWINFO](#cmd-drawinfo), [turtle movement](#topic-turtle-movement)

<a id="topic-turtle-undo"></a>

#### turtle undo: Undo

```text
Each engine keeps its own undo stack, last in first out.
It's lost when the world closes.

Blocks:
PUSHUNDO | PUSH                - save a checkpoint
POPUNDO | UNDO [ :n ]            - undo to the last checkpoint, or to :n
  or undo
UNDOALL                        - undo everything; forget the names
LISTUNDO                       - list the checkpoints
  or list undo

Turtle:
PUSHTURTLE | PUSHT             - save the turtle
POPTURTLE | POPT               - go back to it
MARKTURTLE | MARKT :name       - save it by name
SNAPTURTLE | SNAPT :name       - go back to a name
A save holds position, facing and the pen: trail
on/off, trail block and color, draw mode. Going
back puts all of it back. (Not the mask or alpha
style.)

Turtle moved but didn't draw?
PRINT DRAWINFO: look for trail "off". A SNAPT
or POPT may have put back an old TROFF.
To see what a named save holds, paste into a book
INCLUDE "examples/libs/debug
load in engine; then /lc help MARKINFO

SEE: POPUNDO, world markers
```

See: [POPUNDO](#cmd-popundo), [world markers](#topic-world-markers)

### world

<a id="topic-world-collision"></a>

#### world collision: Collision Events

```text
Handlers for hits, stops and strays of spawned entities.

Events, per class (SIMPLEBALL, FRISBEE, MARBLE, MOB):
  ENTITY.<CLASS>.COLLISION  a real hit
  ENTITY.<CLASS>.AT_REST  stopped on the ground,
    (a simpleball with gravity off: or in the air)
  ENTITY.<CLASS>.OUT_OF_BOUNDS  past maxdist
MOB is any other entity you spawn (slime, cow ...);
it only gets COLLISION.
Only the engine that spawned the entity gets its
events, so players with their own engines don't
get each other's.
  ONEVENT "ENTITY.SIMPLEBALL.COLLISION "handleHit
  ENTITY.SIMPLEBALL.* takes all three; :data.GET "event
  says which one fired

COLLISION data: world hitdata

type:
  ground ceiling wall  the block face it hit
  entity               another entity
  pin                  end rod, lightning rod or chain
  .ground and "ground are equal, in any case

normal:
  block: the face's normal; pin: the rod's surface;
  entity: away from the other entity
  MOB: no face from Minecraft, so a short ray;
  if it finds no block, block is minecraft:air

AT_REST keys:
  entity position velocity in_water spin_axis spin_rate
  block      the block it rests on

OUT_OF_BOUNDS keys:
  entity position velocity
  distance   from its spawn point (maxdist: 300)

Keep handlers short. For long drawing, EVENTQUEUE an
event for another handler; it returns at once.
Bounce (not MOB; Minecraft moves those):
  With no handler, it bounces off at once.
  A handler may MOBSETVELOCITY; if it doesn't,
  it bounces when the handler ends (or after 5 s).
  bounce in :data is it: the mirror, x restitution,
  x the surface's bounce (simpleball surfaces).

In the examples: demos/billiards, demos/racquetball
SEE: world hitdata, world spawn, world physics
```

See: [world hitdata](#topic-world-hitdata), [world spawn](#topic-world-spawn), [world physics](#topic-world-physics)

<a id="topic-world-commands"></a>

#### world commands: Chat Commands

```text
Type these in chat. PRINT shows there too.

Run Logo:
/lc <logo code>               - on the nearest engine
/lc @<engine> <logo code>     - on a named engine
/lc stop                      - stop running code, pause
                                      events until LOAD
/lc @<engine> stop             - the same, on a named engine
/lc undo                      - undo the last drawing (POPUNDO)
/lc SETCHATLEVEL .debug   - or .info (default) .warn .error

Help:
/lc help                      - the help groups
/lc help <topic>              - a group, topic or command
/lc help user                 - your procedures
/lc help user <folder>        - procedures from a nested INCLUDE
/lc help user all             - all, _helpers included
/lc help <procedure>          - its HELP comments
/lc help mob                  - names starting with mob
/lc help *mob*                - names with mob in them
Click a link to run help or copy a command to the prompt.
Shift-click a procedure name to copy it.

Blocks:
/lc list <type>               - engine marker sensor digit
                                 also undo props events
/lc list events all          - every engine's handlers
/lc name <type> <name>        - name the nearest engine marker
                                 sensor digit
/lc marker unname <name>      - remove a marker's name
/lc marker prune              - forget unnamed markers
  (the blocks stay; they're just not active)

Debug:
/lc debug                     - <area|all> [on|off]; logs/debug.log
```

<a id="topic-world-events"></a>

#### world events: Events

```text
An engine registers a procedure for a named event.
When the event fires, each engine's handler runs.

Fired by:
  redstone sensors and engines: world redstone
  named blocks a player clicks: world interaction
  spawned entities: world collision
    (only to the engine that spawned them)
  your code: EVENTQUEUE

ONEVENT :event :proc [ :force ]  - run :proc on :event
  names go general to specific: "REDSTONE.door1
  a * at the end takes a family: "PLAYER.DIGIT.*
  an engine runs only its most specific handler
  :data.GET "event is the full name that fired
EVENTQUEUE :event :data        - send it (next tick)
  :data is usually a DICT. It doesn't wait.
EVENTLIST                      - DICT of { event handler }
  in chat: /lc list events
EVENTREMOVE :event             - stop handling it

In the examples: demos/events_blocks, advanced/traps
SEE: ONEVENT
```

See: [world redstone](#topic-world-redstone), [world interaction](#topic-world-interaction), [world collision](#topic-world-collision), [ONEVENT](#cmd-onevent), [EVENTQUEUE](#cmd-eventqueue), [EVENTLIST](#cmd-eventlist), [EVENTREMOVE](#cmd-eventremove)

<a id="topic-world-hitdata"></a>

#### world hitdata: Collision Data

```text
The :data DICT an ENTITY.COLLISION handler gets.

COLLISION keys, every hit:
  entity     word    the entity's name
  type       word    ground ceiling wall pin entity
  position   POS     its centre, after it's pushed back out
  velocity   VEC     just before the hit
  normal     VEC     away from the surface: world collision
  in_water   bool
  spin_axis  VEC     not MOB
  spin_rate  number  rad/tick, not MOB
  jitter     number  Marble only
  bounce     VEC     its bounce, unless you set one;
                     not MOB or ball on ball

Block hits also:
  face       word    up down north south east west
  hit_point  POS     where it touched
  block      word    e.g. minecraft:stone

Entity hits also:
  hit_point     POS   nearest point of the other entity
  other_entity  word  its name, or its type (minecraft:cow)
  SimpleBall on SimpleBall (billiards) also:
  new_velocity     VEC   its bounce (no bounce key);
                   MOBSETVELOCITY sets it
  other_velocity  VEC
  other_mass      number

SEE: world collision
```

See: [world collision](#topic-world-collision)

<a id="topic-world-interaction"></a>

#### world interaction: Block-Player Interaction

```text
Named blocks send events when a player clicks them.
In Creative, a named block breaks only with SHIFT-click.

Events, on punch (left-click) or use (right-click):
  "PLAYER.DIGIT.<name>    a digit block
  "PLAYER.SENSOR.<name>   a RedstoneSensor
  "PLAYER.DIGIT.*         every digit block

Data (a DICT):
  event     the full name, e.g. PLAYER.DIGIT.CONTROL_PLUS
  action    "punch or "use
  player    the player's name
  location  POS of the block
  digit, char   for a DigitBlock (char: the
                character, or the control word)
  facing        for an arrow
  value         for a die: the face on top
  sensor        for a RedstoneSensor

Named blocks:
REFPLACE .digit :name [ :pos ] { char :c }
  a digit, a control (play pause ... arrow), a die
REFPLACE .sensor :name [ :pos ]  - a RedstoneSensor
  players can name them too: world commands
  :pos defaults to the turtle

EXAMPLES:
  REFPLACE .digit "control_minus { char "- }
  SLIDE.FD 1
  REFPLACE .digit "control_plus { char "+ }
  ONEVENT "PLAYER.DIGIT.control_plus "handleControl

SEE: world redstone, world events
```

See: [REFPLACE](#cmd-refplace), [world commands](#topic-world-commands), [world redstone](#topic-world-redstone), [world events](#topic-world-events)

<a id="topic-world-markers"></a>

#### world markers: Survey Markers

```text
Named places for your code. A reference (:ref) is
a marker or a MARKTURTLE checkpoint. A marker's
place is the block above it.
Name markers with /lc name marker <name>: world commands
or place named ones from code: REFPLACE .marker

Each :from and :to can also be a POS, or a VEC from
the turtle (HOME takes a ref only).

Where:
POS_AT [ :ref ]                - its POS (default: the turtle)
REFLIST                        - the names :ref takes

From the turtle (or :from) to :to:
DIST2 [ :from ] :to            - distance in blocks
VECT2 [ :from ] :to            - VEC[ dx, dy, dz ]
PITCH2 [ :from ] :to           - degrees, + up / - down
HEADING2 [ :from ] :to         - degrees, 0 up to 360

Move the turtle:
AIM2 :to                     - face it
DRAW2 :to                    - face it, draw a line to it
MOVE2 :to                    - go there, same facing, a beam
SLIDE2 :to                   - go there, same facing, no beam
HOME :ref                    - go there, facing north

SEE: DISTANCE_TO, neologo vector
```

See: [world commands](#topic-world-commands), [REFPLACE](#cmd-refplace), [DISTANCE_TO](#cmd-distance-to), [neologo vector](#topic-neologo-vector)

<a id="topic-world-particlenames"></a>

#### world particlenames: Particle names

```text
Every particle SPAWNPARTICLE knows (Minecraft's names).

Glowing and magic:
  end_rod glow soul_fire_flame soul electric_spark flame
  enchant portal reverse_portal witch dragon_breath
  firework crit enchanted_hit flash totem_of_undying
Smoke and fire:
  smoke large_smoke cloud campfire_cosy_smoke
  campfire_signal_smoke white_ash small_flame
Mobs and moods:
  happy_villager heart angry_villager note
Water and drips:
  snowflake dripping_water dripping_lava dripping_honey
  falling_water falling_lava falling_honey landing_lava
  bubble bubble_pop splash underwater nautilus dolphin
Plants and ground:
  composter mycelium

SEE: world particles, SPAWNPARTICLE
```

See: [world particles](#topic-world-particles), [SPAWNPARTICLE](#cmd-spawnparticle)

<a id="topic-world-particles"></a>

#### world particles: Particles

```text
SPAWNPARTICLE :options       - a burst of particles
Options (a DICT):
  type      word    particle name (required), e.g. "end_rod
  pos       POS     (Opt) default: the turtle
  count     number  (Opt) default 10
  spread    VEC     (Opt) default VEC 0.1 0.1 0.1
  velocity  VEC     (Opt) default VEC 0 0 0
  speed     number  (Opt) default 0.02

Good ones:
  glow              green-blue
  firework          stars
  soul_fire_flame   blue flames
  cloud             big white flakes
  large_smoke       big black flakes
  campfire_signal_smoke   dark gray puffs, 10-15 secs
  reverse_portal    purple, up and out
  totem_of_undying  green, bursting out
  end_rod           white sparkles that drift
  electric_spark    small yellow-white sparks
  flame             small flames
  enchant           letters, floating in
  snowflake         falling snow
  dragon_breath     purple, hangs in the air
  dripping_honey    honey drops
  heart             hearts
  note              music notes
  happy_villager    green sparkles

An unknown name is an error.
All 43 names: world particlenames

In the examples: demos/particles
SEE: SPAWNPARTICLE
```

See: [world particlenames](#topic-world-particlenames), [SPAWNPARTICLE](#cmd-spawnparticle)

<a id="topic-world-physics"></a>

#### world physics: Entity Physics

```text
SimpleBall, Frisbee and Marble: drag in flight,
friction on the ground, restitution in a bounce.

MOBSPAWN "simpleball "ball1 [ :pos ] :options
MOBSPAWN "frisbee "disc1 [ :pos ] :options

Options, besides those in world spawn:
  size         1 to 4 (default 1)
  maxdist      blocks (default 300); then OUT_OF_BOUNDS
  restitution  0 to 1 (default 0.7), speed kept in a bounce
  friction     0 to 1 (default 0.05), ground slowdown
  spin         DICT { axis VEC  rate number (+ or -) }
  physics      DICT, how it flies, below
  features     DICT, frisbee only, below
  jitter       marble only, bounce scatter (0-0.2)
  showname     TRUE: show its name tag (simpleball)
  stepup       simpleball: tallest lip it climbs
               (blocks, default 0), below
  surfaces     simpleball: DICT per block, below

physics (in flight only):
  mass         simpleball 0.046, frisbee 0.175,
               marble 0.005
  drag         0 none (default), 0.02-0.05 air;
               frisbee 0.08, at 1/100 the strength
  lift         frisbee 0.15
  liftscale    frisbee 0.01
  magnus       frisbee 0.10
  magnusscale  frisbee 0.005

Each key has one place: friction in physics,
or drag at the top level, is an error.

features (TRUE or FALSE, default FALSE):
  lift        lift from spin
  magnus      Magnus effect (discs)
  precession  spin axis tips during flight

stepup: a ball meeting the side of a block no
taller than stepup goes up onto it, if it is fast
enough, and keeps going. No wall bounce, no event.
Stairs take it up a whole block.
A lip lower than the ball's middle (a slab edge)
is a wall too: bounce, or step up with stepup.
Lips under 0.15 (carpet, one snow layer) roll over.

surfaces: friction and bounce for each block,
by name, by tag (#) or "default", e.g.
  { "minecraft:sand" { friction 0.6 ,
      bounce VEC 0.3 0.3 0.3 } ,
    "#minecraft:wool" { friction 0.15 } }
bounce scales the bounce: along, into, along
the face hit. On a floor, y is up. A name wins
over a tag. Without an entry, the ball's own.

Read them back: MOBINFO

In the examples:
  demos/frisbee, educational/gauss, lab/physics
SEE: world collision
```

See: [world spawn](#topic-world-spawn), [MOBINFO](#cmd-mobinfo), [world collision](#topic-world-collision)

<a id="topic-world-placing"></a>

#### world placing: Placing Single Blocks

```text
Place, break and look at blocks at a POS, without moving the
turtle: for event handlers, where the turtle isn't at the hit.

BLOCKPLACE :block :pos [ :withUndo ]  - undo: TRUE
BLOCKBREAK :pos [ :withUndo ]  - undo: TRUE
BLOCKAT [ :pos ]  - name (default turtle)
BLOCKPOS :pos  - the block's centre
BLOCKRAY [ :pos :vec ]  - first block on a ray

Named blocks (markers, sensors, digits):
REFPLACE :type :name [ :pos ] [ :options ]
  see world interaction

SEE: world raycast
```

See: [BLOCKPLACE](#cmd-blockplace), [BLOCKBREAK](#cmd-blockbreak), [BLOCKAT](#cmd-blockat), [BLOCKPOS](#cmd-blockpos), [BLOCKRAY](#cmd-blockray), [REFPLACE](#cmd-refplace), [world interaction](#topic-world-interaction), [world raycast](#topic-world-raycast)

<a id="topic-world-raycast"></a>

#### world raycast: Raycasting

```text
Look ahead from the turtle for blocks.

PING                 - distance to the first matching block ahead
  (-1 if none); it sees through your trail block
PINGSTOP :mode       - what counts: .any (default) .solid .opaque ...
  all predicates: turtle blocks
PINGMAX :blocks      - how far they look (default 50)
PINGINFO             - these settings, as a DICT

In a plane:
PING2DPLANE :plane   - .xz (default) .xy .yz
PING2D               - PING with FD flattened into that plane

BLOCKRAY [ :pos :vec ] - the first block along a ray, as a DICT
  from the turtle, or from :pos along :vec
  keys: hit position hit_point face block tags distance

In the examples: advanced/traps
SEE: BLOCKRAY, world placing
```

See: [PING](#cmd-ping), [PINGSTOP](#cmd-pingstop), [turtle blocks](#topic-turtle-blocks), [PINGMAX](#cmd-pingmax), [PINGINFO](#cmd-pinginfo), [PING2DPLANE](#cmd-ping2dplane), [PING2D](#cmd-ping2d), [BLOCKRAY](#cmd-blockray), [world placing](#topic-world-placing)

<a id="topic-world-redstone"></a>

#### world redstone: Redstone

```text
A RedstoneSensor connects redstone and Logo, both ways.
Name it with /lc name sensor <name> (or REFPLACE).
REFLIST .sensor lists the names. A sensor far away
(its chunk not loaded) is an error for REDSTONESET;
SENSORP says if it is near enough to use.

Logo to redstone:
REDSTONESET :sensor :power     - hold :power (0-15)
REDSTONEPULSE :sensor :power   - a one-tick pulse

Redstone to Logo:
  ONEVENT "REDSTONE.<sensor> "handler
  fired when the input turns on or off
  data: { sensor location isOn power }

A player clicking a named sensor:
  ONEVENT "PLAYER.SENSOR.<sensor> "handler
  data: { action player sensor location }
  see world interaction

An engine's own input:
A named engine fires its event when a redstone signal on it
turns on or off (button, lever, plate, wire). It runs no code
by itself. Name it with /lc name engine <name>.
  ONEVENT "ENGINE.<engine> "handler
  data: { engine location isOn power }

In the examples: advanced/traps, demos/events_blocks
SEE: world events
```

See: [REFLIST](#cmd-reflist), [SENSORP](#cmd-sensorp), [REDSTONESET](#cmd-redstoneset), [REDSTONEPULSE](#cmd-redstonepulse), [world interaction](#topic-world-interaction), [world events](#topic-world-events)

<a id="topic-world-sound"></a>

#### world sound: Sounds

```text
PLAYSOUND :sound [ :options ]   - play a Minecraft sound
  :sound  e.g. "minecraft:block.note_block.harp
  "minecraft: is optional
Options (a DICT):
  pos         POS to play at (first choice)
  markerName  marker or checkpoint to play at
  volume      0-10 (default 1.0)
  pitch       0.5-2.0 (default 1.0)
  default place: the turtle
Musical pitch: 2 ^ (semitones / 12)

Some sounds:
  entity.experience_orb.pickup   ding
  block.note_block.harp          a note
  ui.toast.challenge_complete    success chime
  entity.player.levelup          level up
  block.note_block.bell          bell note
  block.note_block.pling         bright note
  block.bell.use                 village bell
  block.amethyst_block.chime     crystal chime
  entity.firework_rocket.blast   firework bang
  entity.generic.explode         explosion

EXAMPLES:
  PLAYSOUND "minecraft:entity.experience_orb.pickup
  PLAYSOUND "block.note_block.harp { markerName "stage }
  PLAYSOUND "block.note_block.harp { pitch 1.5 }

In the examples: demos/piano, demos/particles
SEE: PLAYSOUND
```

See: [PLAYSOUND](#cmd-playsound)

<a id="topic-world-spawn"></a>

#### world spawn: Spawning Entities

```text
Create entities, set them moving, and handle their collisions.

MOBSPAWN | SPAWN :type :name [ :pos ] [ :options ]
  :type  "simpleball "frisbee "marble, or a Minecraft one:
    slime pig chicken cow sheep zombie skeleton
    arrow snowball egg enderpearl potion xp_bottle
    trident falling_block tnt boat item
  :pos   default: the turtle
Options (a DICT):
  velocity      VEC
  noai          TRUE: no AI, and no gravity
  gravity       TRUE or FALSE
  invulnerable  TRUE or FALSE
  ball options: world physics

MOBPROP :name :key :value       - change an option
MOBPOS :name                    - its POS
MOBVELOCITY :name               - its VEC
MOBINFO :name                   - its settings
MOBSETVELOCITY :name :vec
MOBLIST                         - your entities
MOBREMOVE :name

Events: world collision
Left some behind? In chat:
  /kill @e[type=logocraft:simple_ball]
  /kill @e[type=logocraft:frisbee]
  /kill @e[type=logocraft:marble]

In the examples:
  advanced/cannon, demos/golf, demos/angrybirds
SEE: MOBSPAWN
```

See: [MOBSPAWN](#cmd-mobspawn), [world physics](#topic-world-physics), [MOBPROP](#cmd-mobprop), [MOBPOS](#cmd-mobpos), [MOBVELOCITY](#cmd-mobvelocity), [MOBINFO](#cmd-mobinfo), [MOBSETVELOCITY](#cmd-mobsetvelocity), [MOBLIST](#cmd-moblist), [MOBREMOVE](#cmd-mobremove), [world collision](#topic-world-collision)

## Commands

<a id="cmd-abs"></a>

### ABS - Absolute value

```text
USAGE:
ABS :value
:value  Any number

RETURNS:
absolute value (non-negative, magnitude) of a number

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-acos"></a>

### ACOS - Arccosine (inverse cosine)

```text
USAGE:
ACOS :value
:value  Number between -1.0 and 1.0

RETURNS:
Number (degrees, 0 to 180)
  angle whose cosine is the given value

EXAMPLES:
  PRINT ACOS 1          ; 0
  PRINT ACOS 0          ; 90
  PRINT ACOS 0.5        ; 60

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-actionbar"></a>

### ACTIONBAR - Display message on action bar

```text
USAGE:
ACTIONBAR :message
:message  Text to display

ACTION:
Displays temporary message on action bar (above hotbar).
Message disappears after ~3 seconds. Does not appear in
chat history. Useful for status updates and feedback.

SEE: neologo extensions
```

See: [neologo extensions](#topic-neologo-extensions)

<a id="cmd-aim-to"></a>

### AIM\_TO / AIM2 - Face a ref

```text
USAGE:
AIM_TO | AIM2 :to
:to  marker, checkpoint, POS or VEC

ACTION:
Turns the turtle to face it: sets heading and
pitch, and levels the roll. Doesn't move.

EXAMPLES:
  AIM2 "flag1
  AIM2 VEC 0 1 0   ; straight up

SEE: DRAW_TO, world markers
```

See: [DRAW_TO](#cmd-draw-to), [world markers](#topic-world-markers)

<a id="cmd-and"></a>

### AND - Logical AND

```text
USAGE:
AND :a :b
:a  First boolean
:b  Second boolean

RETURNS:
Boolean; returns true only if BOTH inputs are true.

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-ascii"></a>

### ASCII - Character to code point

```text
USAGE:
ASCII :char
:char  One character

RETURNS:
Integer (Unicode code point)
The code for a character, emoji included.
CHARCODE is the same.

EXAMPLES:
  PRINT ASCII "A              ; 65
  PRINT ASCII "a              ; 97
  PRINT ASCII "♥              ; 9829

SEE: CHAR, logo strings
```

See: [CHAR](#cmd-char), [logo strings](#topic-logo-strings)

<a id="cmd-asin"></a>

### ASIN - Arcsine (inverse sine)

```text
USAGE:
ASIN :value
:value  Number between -1 and 1

RETURNS:
angle (degrees, -90 to 90) whose sine is the given value.

EXAMPLES:
  PRINT ASIN 1          ; 90
  PRINT ASIN 0          ; 0
  PRINT ASIN 0.5        ; 30

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-atan"></a>

### ATAN - Arctangent (inverse tangent)

```text
USAGE:
ATAN :value
(ATAN :x :y)
:value  Any number
:x :y   A point; gives its angle from the x axis

RETURNS:
angle in degrees whose tangent is :value, -90 to 90.
With :x :y, -180 to 180, in the right quadrant.

EXAMPLES:
  PRINT ATAN 1          ; 45
  PRINT ATAN 0          ; 0
  PRINT (ATAN -1 1)     ; 135

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-back"></a>

### BACK / BK - Move turtle backward

```text
USAGE:
BACK | BK :distance
:distance  Blocks to move (decimal OK)

ACTION:
Moves opposite to the way the turtle faces,
without turning. Draws like FORWARD.

EXAMPLES:
  BK 3

SEE: FORWARD, turtle movement
```

See: [FORWARD](#cmd-forward), [turtle movement](#topic-turtle-movement)

<a id="cmd-blockat"></a>

### BLOCKAT - Get block name at position

```text
USAGE:
BLOCKAT [ :pos ]
:pos  (Opt) POS; default: the turtle

RETURNS:
The block's full name, e.g. minecraft:stone

EXAMPLES:
  PRINT BLOCKAT
  PRINT BLOCKAT POS 0 60 0

SEE: BLOCKRAY, world collision
```

See: [BLOCKRAY](#cmd-blockray), [world collision](#topic-world-collision)

<a id="cmd-blockbreak"></a>

### BLOCKBREAK - Break block at position

```text
USAGE:
BLOCKBREAK :pos [ :withUndo ]
:pos        POS
:withUndo   (Opt) TRUE (default): UNDO puts it back

ACTION:
Breaks one block, with no drop; the turtle
doesn't move. Air is left alone.
A named digit block can't be undone,
as with REFPLACE.

EXAMPLES:
  BLOCKBREAK POS_AT

SEE: BLOCKPLACE, world placing
```

See: [BLOCKPLACE](#cmd-blockplace), [world placing](#topic-world-placing)

<a id="cmd-blockplace"></a>

### BLOCKPLACE - Place block at position

```text
USAGE:
BLOCKPLACE :blockName :pos [ :withUndo ]
:blockName  Block name, e.g. "stone
:pos        POS
:withUndo   (Opt) TRUE (default): UNDO can remove it

ACTION:
Places one block; the turtle doesn't move.
Handy in a collision handler.

EXAMPLES:
  BLOCKPLACE "glowstone POS_AT

SEE: BLOCKBREAK, world placing
```

See: [BLOCKBREAK](#cmd-blockbreak), [world placing](#topic-world-placing)

<a id="cmd-blockpos"></a>

### BLOCKPOS - Centre of a block

```text
USAGE:
BLOCKPOS :pos
:pos  POS

RETURNS:
The centre of the block :pos is in, as a POS.

EXAMPLES:
  PRINT BLOCKPOS POS 1.2 64.9 -3.7  ; POS[ 1.5 64.5 -3.5 ]

SEE: world collision
```

See: [world collision](#topic-world-collision)

<a id="cmd-blockray"></a>

### BLOCKRAY - Find the first block along a ray

```text
USAGE:
BLOCKRAY
BLOCKRAY :pos :vec
  no inputs: from the Turtle's position, in its forward direction
  :pos  POS to start from
  :vec  VEC direction (its length doesn't matter)
  with calls as inputs, use parentheses:
  (BLOCKRAY POS_AT VEC_FROM_HEADING 1)

RETURNS:
A DICT (empty if no block is within PINGMAX).
  hit        TRUE
  position   POS, the block's centre
  hit_point  POS, where the ray met the block
  face       up down north south east west
  block      block name, e.g. minecraft:stone
  tags       list of MC tags for the block
  distance   from :pos to hit_point

Stops at the first block that isn't air; PINGSTOP doesn't apply.
Collision data already has face and block.

SEE: world raycast
```

See: [world raycast](#topic-world-raycast)

<a id="cmd-butfirst"></a>

### BUTFIRST / BF - All but first element

```text
USAGE:
BUTFIRST | BF :list
or :list.BF  (neologo methods)
:list  List or string

RETURNS:
List/string without first element

EXAMPLES:
  PRINT BF [1 2 3]      ; [2 3]
  PRINT BF "hello"      ; ello

SEE: logo lists
```

See: [neologo methods](#topic-neologo-methods), [logo lists](#topic-logo-lists)

<a id="cmd-butlast"></a>

### BUTLAST / BL - All but last element

```text
USAGE:
BUTLAST | BL :list
or :list.BL  (neologo methods)
:list  List or string

RETURNS:
List/string without last element

EXAMPLES:
  PRINT BL [1 2 3]      ; [1 2]
  PRINT BL "hello"      ; hell

SEE: logo lists
```

See: [neologo methods](#topic-neologo-methods), [logo lists](#topic-logo-lists)

<a id="cmd-char"></a>

### CHAR - Code point to character

```text
USAGE:
CHAR :code
:code  Unicode code point (0-1114111)

RETURNS:
String (single character)
The character for a code, emoji included.

EXAMPLES:
  PRINT CHAR 65               ; A
  PRINT CHAR 97               ; a
  PRINT CHAR 8364             ; Euro sign

SEE: ASCII, logo strings
```

See: [ASCII](#cmd-ascii), [logo strings](#topic-logo-strings)

<a id="cmd-clipcopy"></a>

### CLIPCOPY - Copy the region

```text
USAGE:
CLIPCOPY

ACTION:
Copies the CLIPREGION box to the clipboard,
every block but air, engines, markers and
sensors, with its state and contents (chest
items, sign text).
It clears the region; the clipboard stays until
the next CLIPCOPY, CLIPCUT or CLIPIMPORT.

EXAMPLES:
  CLIPREGION "a "b CLIPCOPY

SEE: turtle clipboard, CLIPPASTE, CLIPCUT
```

See: [turtle clipboard](#topic-turtle-clipboard), [CLIPPASTE](#cmd-clippaste), [CLIPCUT](#cmd-clipcut)

<a id="cmd-clipcut"></a>

### CLIPCUT - Copy the region, then erase it

```text
USAGE:
CLIPCUT

ACTION:
Does CLIPCOPY, then turns the copied blocks
to air. UNDO puts them back.

EXAMPLES:
  CLIPREGION "a "b CLIPCUT

SEE: turtle clipboard, CLIPCOPY, CLIPPASTE
```

See: [turtle clipboard](#topic-turtle-clipboard), [CLIPCOPY](#cmd-clipcopy), [CLIPPASTE](#cmd-clippaste)

<a id="cmd-clipexport"></a>

### CLIPEXPORT - Save the clipboard to a file

```text
USAGE:
CLIPEXPORT :file [ :format ]
:file    name, without .json or .stl
:format  (Opt) "json (default) or "stl

ACTION:
Saves the clipboard in config/logocraft/data.
json keeps every block, for CLIPIMPORT.
stl is a 3D-print mesh of the solid blocks
only: no water, plants, torches or signs.

EXAMPLES:
  CLIPEXPORT "castle
  CLIPEXPORT "castle "stl

SEE: turtle clipboard, CLIPIMPORT
```

See: [turtle clipboard](#topic-turtle-clipboard), [CLIPIMPORT](#cmd-clipimport)

<a id="cmd-clipimport"></a>

### CLIPIMPORT - Load a clipboard file

```text
USAGE:
CLIPIMPORT :file
:file  name, without .json

ACTION:
Loads a CLIPEXPORT json file from
config/logocraft/data (or, if it isn't
there, config/logocraft), ready for CLIPPASTE.

EXAMPLES:
  CLIPIMPORT "castle
  CLIPIMPORT "examples/demos/clipboard/cabin

SEE: turtle clipboard, CLIPEXPORT, CLIPPASTE
```

See: [turtle clipboard](#topic-turtle-clipboard), [CLIPEXPORT](#cmd-clipexport), [CLIPPASTE](#cmd-clippaste)

<a id="cmd-clippaste"></a>

### CLIPPASTE - Paste at the turtle

```text
USAGE:
CLIPPASTE

ACTION:
Pastes the clipboard at the turtle, turned to
its heading, to the nearest 90 degrees. The
copy's bottom north-west corner goes at the
turtle, and from there
  its +Z (south) side goes FORWARD
  its +X (east) side goes LEFT
The whole box is written: spots that were air
in the copy become air, but engines,
markers and sensors in the way are left alone.
UNDO removes it.

EXAMPLES:
  CLIPREGION "a "b CLIPCOPY CLIPPASTE
  CLIPIMPORT "castle SLIDE.UP 1 CLIPPASTE  ; 1 higher

NOTES:
Move or turn the turtle first to place it.
Signs, command blocks, lecterns and spawners
paste blank unless you're an op in Creative,
as in Minecraft: their clicks can run commands.

SEE: turtle clipboard, CLIPSHOW
```

See: [turtle clipboard](#topic-turtle-clipboard), [CLIPSHOW](#cmd-clipshow)

<a id="cmd-clipregion"></a>

### CLIPREGION - Set the region to copy

```text
USAGE:
CLIPREGION :ref1 :ref2 [ :ref3 ]
:ref1  marker or checkpoint: a bottom corner
:ref2  the corner diagonally opposite, at the
       top, so its Y sets the height
:ref3  (Opt) the top: only its Y counts

ACTION:
Sets the box CLIPCOPY and CLIPCUT copy,
always lined up with the world axes.
With :ref3, :ref1 and :ref2 mark the corners
on the ground and :ref3 only sets the height.
A marker's corner is the block above it.
CLIPCOPY takes up to 50 blocks a side.

EXAMPLES:
  CLIPREGION "a "b
  CLIPREGION "a "b "top

SEE: turtle clipboard, CLIPSHOW
```

See: [turtle clipboard](#topic-turtle-clipboard), [CLIPSHOW](#cmd-clipshow)

<a id="cmd-clipshow"></a>

### CLIPSHOW - Show the region with particles

```text
USAGE:
CLIPSHOW

ACTION:
Draws the 12 edges of a box in particles. It
changes nothing.
With a CLIPREGION set, it's that region.
With none, it's where CLIPPASTE would put
the clipboard.

EXAMPLES:
  CLIPREGION "a "b CLIPSHOW

NOTES:
The region and the clipboard are separate.
CLIPCOPY, CLIPCUT and CLIPIMPORT fill the
clipboard and clear the region; the clipboard
stays until the next one.

SEE: turtle clipboard, CLIPREGION, CLIPPASTE
```

See: [turtle clipboard](#topic-turtle-clipboard), [CLIPREGION](#cmd-clipregion), [CLIPPASTE](#cmd-clippaste)

<a id="cmd-cos"></a>

### COS - Cosine function

```text
USAGE:
COS :degrees
:degrees  Angle in degrees

RETURNS:
Number (-1.0 to 1.0) cosine of angle

EXAMPLES:
  PRINT COS 0           ; 1
  PRINT COS 90          ; 0
  PRINT COS 60          ; 0.5

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-count"></a>

### COUNT - Get length

```text
USAGE:
COUNT :value
or :value.COUNT  (neologo methods)
:value  Word, number or LIST

RETURNS:
Integer length of string (characters) or list (elements).

EXAMPLES:
  PRINT COUNT "hello"         ; 5
  PRINT COUNT [1 2 3]         ; 3

SEE: logo strings
```

See: [neologo methods](#topic-neologo-methods), [logo strings](#topic-logo-strings)

<a id="cmd-dict"></a>

### DICT / DICTIONARY - Create a dictionary

```text
USAGE:
DICT [ :key1 :val1 ... ]
:key1  Key (word)
:val1  Value for that key; more pairs may follow
or (DICT :list), a list of key, value pairs

RETURNS:
Dictionary (key-value map) from key-value pairs

EXAMPLES:
  MAKE "d DICT "x" 10 "y" 20
  PRINT GET :d "x"            ; 10
  MAKE :d (DICT PLIST "ball)  ; a property list

SEE: neologo dictionary, neologo methods
```

See: [neologo dictionary](#topic-neologo-dictionary), [neologo methods](#topic-neologo-methods)

<a id="cmd-dictp"></a>

### DICTP / DICT? - Test if dictionary

```text
USAGE:
DICTP | DICT? :value
or :value.DICT?  (neologo methods)
:value  Any value

RETURNS:
Boolean (true if value is DICT type)

EXAMPLES:
  MAKE "d DICT "x" 1
  PRINT DICTP :d            ; true
  PRINT DICT? [1 2 3]       ; false

SEE: logo boolean
```

See: [neologo methods](#topic-neologo-methods), [logo boolean](#topic-logo-boolean)

<a id="cmd-dievalue"></a>

### DIEVALUE - The face on top of a die

```text
USAGE:
DIEVALUE :name
:name  the die's name (a word)

ACTION:
Outputs the face on top of the named die,
1 to 6, without rolling it. An error if no
die has :name.

EXAMPLES:
  PRINT DIEVALUE "myDie

SEE: ROLLDIE, turtle alphablocks
```

See: [ROLLDIE](#cmd-rolldie), [turtle alphablocks](#topic-turtle-alphablocks)

<a id="cmd-distance-to"></a>

### DISTANCE\_TO / DIST2 - Distance to a ref

```text
USAGE:
DISTANCE_TO | DIST2 [ :from ] :to
:from  (Opt) ref, POS or VEC; default: the turtle
:to    ref, POS or VEC (a VEC is from the turtle)

RETURNS:
Distance in blocks, from :from to :to.

EXAMPLES:
  PRINT DIST2 "tee1 "flag1

SEE: world markers
```

See: [world markers](#topic-world-markers)

<a id="cmd-divide"></a>

### DIVIDE - Divide two numbers

```text
USAGE:
DIVIDE :a :b  | :a / :b
:a  Dividend
:b  Divisor (must not be 0)

RETURNS:
Number (:a / :b, decimal result)

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-draw-to"></a>

### DRAW\_TO / DRAW2 - Draw line to reference

```text
USAGE:
DRAW_TO | DRAW2 :to
:to  marker, checkpoint or POS, or a VEC
     from the turtle

ACTION:
Turns to face it, then goes there like FD: a
line with the trail on, else a particle beam.
It stays facing that way.

EXAMPLES:
  DRAW_TO POS 5 64 -5
  DRAW_TO VEC 0 3 0   ; 3 straight up

SEE: MOVE_TO, world markers
```

See: [MOVE_TO](#cmd-move-to), [world markers](#topic-world-markers)

<a id="cmd-drawinfo"></a>

### DRAWINFO - Get drawing state as dictionary

```text
USAGE:
DRAWINFO

RETURNS:
A DICT with these keys
  "trail"      String ("on" or "off")
  "mode"       String (draw mode name)
  "safe"       Boolean (entity protection)
  "lag"        Integer (delay ticks)
  "block"      String (trailblock name)
  "color"      String (trailcolor name)
  "basetype"   String (wool/concrete/etc)
  "alphastyle" String (blocks/terminal)

EXAMPLES:
  /lc @engine PRINT DRAWINFO

SEE: neologo conventions
```

See: [neologo conventions](#topic-neologo-conventions)

<a id="cmd-drawlag"></a>

### DRAWLAG - Slow drawing down

```text
USAGE:
DRAWLAG :ticks
:ticks  Pause after each line (20 ticks = 1 s);
  default 0

ACTION:
Pauses after each FD, BK or DRAW_TO line,
so you can watch it build.

EXAMPLES:
  DRAWLAG 4
  DRAWLAG 0

SEE: turtle drawing
```

See: [turtle drawing](#topic-turtle-drawing)

<a id="cmd-drawmode"></a>

### DRAWMODE / SDM - Set drawing mode

```text
USAGE:
DRAWMODE | SDM :mode
:mode  How trail blocks are placed, one of:
  .default   Normal placement
  .fill      Fill down to the surface (like rain)
  .cut       Cut up to air (carve from below)
  .surface   Place on top of the surface
  .embed     Replace the top surface block
  .break     Break blocks, as a player would
  .place     Place as a player would (torches, rails)

ACTION:
Sets how trail blocks are placed while drawing.

EXAMPLES:
  DRAWMODE .surface
  DRAWMODE .default

SEE: turtle drawing
```

See: [turtle drawing](#topic-turtle-drawing)

<a id="cmd-drawsafe"></a>

### DRAWSAFE - Don't draw on mobs

```text
USAGE:
DRAWSAFE :enabled
:enabled  TRUE (default) or FALSE

ACTION:
With TRUE, drawing skips any block a mob or player
stands in, so it can't trap or suffocate them.
Engines and SurveyMarkers are never overwritten.

EXAMPLES:
  DRAWSAFE FALSE

SEE: turtle drawing
```

See: [turtle drawing](#topic-turtle-drawing)

<a id="cmd-dumpchat"></a>

### DUMPCHAT - Export chat history

```text
USAGE:
DUMPCHAT

ACTION:
Saves the engine's last 400 chat messages to a file
in config/logocraft/data/, tab-separated, for spreadsheets.

NOTES:
Holds what you typed and saw: commands, listings
like /lc list events, and messages that passed
SETCHATLEVEL. Not help text (except help user),
and not event handler calls.

EXAMPLES:
  /lc DUMPCHAT
  /lc @engine DUMPCHAT

SEE: neologo advanced
```

See: [SETCHATLEVEL](#cmd-setchatlevel), [neologo advanced](#topic-neologo-advanced)

<a id="cmd-dumpscope"></a>

### DUMPSCOPE - Show the variables in scope

```text
USAGE:
DUMPSCOPE

ACTION:
Shows each variable you can see from here, with its
value: a procedure's inputs and LOCALs, then globals.

EXAMPLES:
  /lc DUMPSCOPE
  /lc @engine DUMPSCOPE

SEE: neologo advanced
```

See: [neologo advanced](#topic-neologo-advanced)

<a id="cmd-else"></a>

### ELSE - Execute if previous IF was FALSE

```text
USAGE:
ELSE :body
:body  [ list ] of commands to run

ACTION:
Executes body if preceding IF condition was FALSE.
Must follow IF statement in same scope.

EXAMPLES:
  MAKE "x 7
  IF :x > 5 [ PRINT "big" ] ELSE [ PRINT "small" ]

SEE: logo flow
```

See: [logo flow](#topic-logo-flow)

<a id="cmd-emptyp"></a>

### EMPTYP / EMPTY? - Check if empty

```text
USAGE:
EMPTYP | EMPTY? :value
or :value.EMPTY?  (neologo methods)
:value  List, word, or dictionary

RETURNS:
Boolean TRUE if list/word/dict has no elements.

EXAMPLES:
  PRINT EMPTY? []           ; true
  PRINT EMPTYP "hello"      ; false

SEE: logo boolean
```

See: [neologo methods](#topic-neologo-methods), [logo boolean](#topic-logo-boolean)

<a id="cmd-end"></a>

### END - End procedure definition

```text
USAGE:
END

ACTION:
Marks the end of a TO procedure definition.
Every TO must have a matching END.

EXAMPLES:
  TO SQUARE :size
  REPEAT 4 [ FORWARD :size RIGHT 90 ]
  END

SEE: logo variables
```

See: [logo variables](#topic-logo-variables)

<a id="cmd-equalp"></a>

### EQUALP / EQUAL? / = - Test equality

```text
USAGE:
EQUALP :a :b  |  :a = :b
:a  First value
:b  Second value

RETURNS:
Boolean TRUE if two values are equal
  numbers: within 0.0000001, and "5 = 5
  lists: item by item
  words: ignoring case ("ab = "AB)

EXAMPLES:
  PRINT 5 = 5               ; true
  PRINT EQUALP "a" "b"      ; false
  PRINT 0.1 + 0.2 = 0.3     ; true
  PRINT [1 2] = [1 3]       ; false

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-eventlist"></a>

### EVENTLIST - This engine's event handlers

```text
USAGE:
EVENTLIST

RETURNS:
DICT of this engine's handlers: the event name
(lower case) and the procedure that handles it.
Empty if it has none.

NOTES:
In chat, with other engines' handlers too,
/lc list events or /lc list events all

EXAMPLES:
  PRINT EVENTLIST
  PRINT HASKEY? EVENTLIST "GAUSS.DROP

SEE: ONEVENT, world events
```

See: [ONEVENT](#cmd-onevent), [world events](#topic-world-events)

<a id="cmd-eventqueue"></a>

### EVENTQUEUE - Send an event to its handlers

```text
USAGE:
EVENTQUEUE :eventType :data
:eventType  Event name (any case)
:data       Any value for the handlers; usually a DICT

ACTION:
Queues the event; every handler gets it on the next
server tick (1/20 s). It doesn't wait for them.
  A handler on another engine starts then,
  alongside this code.
  A handler on this engine runs after this code ends.

EXAMPLES:
  EVENTQUEUE "SCORE 100
  EVENTQUEUE "GOAL { team "red points 3 }

SEE: ONEVENT, world events
```

See: [ONEVENT](#cmd-onevent), [world events](#topic-world-events)

<a id="cmd-eventremove"></a>

### EVENTREMOVE - Unregister event handler

```text
USAGE:
EVENTREMOVE :eventType
:eventType  Event name string (case-insensitive)

ACTION:
Removes this engine's handler for the specified event type.

EXAMPLES:
  EVENTREMOVE "COLLISION"
  EVENTREMOVE "SCORE"

SEE: world events
```

See: [world events](#topic-world-events)

<a id="cmd-fill2d"></a>

### FILL2D - Flood fill a flat area

```text
USAGE:
FILL2D [ :opts ]
:opts  (Opt) DICT; leave out any key
  plane    .auto (default) .xz .xy .yz
  stop     what stops it (default .solid)
  replace  what it fills (default .air)
  maxdist  reach per axis (default 50)
  mode     .fill (default) .preview .count

ACTION:
Fills with the trail block, out from the turtle.
With plane .auto, FD is the plane's normal.
stop and replace take turtle blocks predicates.

RETURNS:
Only with mode .count: the number of blocks
it would fill. A huge count means a gap.

EXAMPLES:
  PUP 90 FILL2D          ; facing up: a floor (XZ)
  FILL2D { mode .preview }
  PRINT FILL2D { mode .count , maxdist 20 }

SEE: turtle fill2d
```

See: [turtle blocks](#topic-turtle-blocks), [turtle fill2d](#topic-turtle-fill2d)

<a id="cmd-first"></a>

### FIRST - Get first element

```text
USAGE:
FIRST :list
or :list.FIRST  (neologo methods)
:list  List or string

RETURNS:
First element (or first character of string)

EXAMPLES:
  PRINT FIRST [1 2 3]   ; 1
  PRINT FIRST "hello"   ; h

SEE: logo lists
```

See: [neologo methods](#topic-neologo-methods), [logo lists](#topic-logo-lists)

<a id="cmd-for"></a>

### FOR - Loop with counter variable

```text
USAGE:
FOR :var :range :body
FOR :control :body
:var      Loop variable name
:range    [ start end ] or [ start end step ]
:control  [ var start end step ] (UCB style)
:body     [ list ] of commands to run

ACTION:
Iterates variable from start to end by step.

EXAMPLES:
  FOR :i [ 1 10 1 ] [ PRINT :i ]    ; 1 to 10
  FOR :x [ 0 100 10 ] [ FORWARD :x ] ; 0,10,20...100

SEE: logo flow
```

See: [logo flow](#topic-logo-flow)

<a id="cmd-foreach"></a>

### FOREACH - Iterate over list elements

```text
USAGE:
FOREACH :var :list :body
:var   Variable for each item
:list  List to go through: a list, a dict
       (its keys) or a word (its characters)
:body  [ list ] of commands to run

ACTION:
Runs :body once for each item, with :var
set to it.

EXAMPLES:
  FOREACH :x [ 1 2 3 ] [ PRINT :x ]
  MAKE "names [ Ann Bo Cy ]
  FOREACH :name :names [ PRINT :name ]

SEE: neologo dictionary
```

See: [neologo dictionary](#topic-neologo-dictionary)

<a id="cmd-format"></a>

### FORMAT - Format string with values

```text
USAGE:
FORMAT :template :values
:template  Format string with %s, %d, %.2f placeholders
:values    List: one value per placeholder, in order
  %d needs a whole number; %% gives a %

RETURNS:
String with Java-style string formatting.

EXAMPLES:
  PRINT FORMAT "X: %d" [42]       ; X: 42
  PRINT FORMAT "%.2f" [3.14159]   ; 3.14
  PRINT FORMAT "%s at %d" ["pos" 100]

SEE: neologo extensions
```

See: [neologo extensions](#topic-neologo-extensions)

<a id="cmd-formattime"></a>

### FORMATTIME - Format Minecraft time

```text
USAGE:
FORMATTIME :pattern :ticks
:pattern  Text with % codes, e.g. "%H:%M"
  %H  hour 00-23    %I  hour 01-12
  %M  minute 00-59  %p  AM or PM
  %d  day number    %t  ticks into the day
  %%  a percent sign
  other text stays as it is
:ticks    Minecraft time in ticks
  the day starts at 6:00 AM (tick 0)

RETURNS:
The pattern with each code replaced.

EXAMPLES:
  PRINT FORMATTIME "%H:%M" 6000              ; 12:00
  PRINT FORMATTIME "%I:%M %p" 0              ; 06:00 AM
  PRINT FORMATTIME "Day %d at %H:%M" 30000   ; Day 1 at 12:00

SEE: neologo extensions
```

See: [neologo extensions](#topic-neologo-extensions)

<a id="cmd-forward"></a>

### FORWARD / FD - Move turtle forward

```text
USAGE:
FORWARD | FD :distance
:distance  Blocks to move (decimal OK)

ACTION:
Moves the way the turtle faces, up and down too.
  TRAILON: draws every block the path crosses
  TRAILOFF: particles only

EXAMPLES:
  FD 10
  REPEAT 4 [ FD 5 RT 90 ]

SEE: BACK, SLIDE.FD, turtle movement
```

See: [BACK](#cmd-back), [SLIDE.FD](#cmd-slide-forward), [turtle movement](#topic-turtle-movement)

<a id="cmd-fput"></a>

### FPUT - Add to front of list

```text
USAGE:
FPUT :item :list
or :list.FPUT :item  (neologo methods)
:item  Item to add
:list  Existing list

RETURNS:
New list with item at front

EXAMPLES:
  PRINT FPUT 0 [ 1 2 3 ]  ; [ 0 1 2 3 ]
  MAKE :someList [ red blue ]
  PRINT :someList.FPUT "yellow" ; [ "yellow" "red" "blue" ]
  PRINT FPUT "a [ b c ] ; [ a b c ]

SEE: logo lists
```

See: [neologo methods](#topic-neologo-methods), [logo lists](#topic-logo-lists)

<a id="cmd-get"></a>

### GET / GETKEY - Get value from dictionary

```text
USAGE:
GET :dict :key [ :default ]
or :dict.GET :key [ :default ]  (neologo methods)
:dict     Dictionary
:key      Key to look up
:default  Optional default if key missing

RETURNS:
The value for :key, or :default if it's missing.
An error if it's missing and there's no :default.

EXAMPLES:
  MAKE "pet { name "Rex age 3 }
  PRINT GET :pet "name             ; Rex
  PRINT GET :pet "owner "nobody    ; nobody

SEE: neologo dictionary
```

See: [neologo methods](#topic-neologo-methods), [neologo dictionary](#topic-neologo-dictionary)

<a id="cmd-gprop"></a>

### GPROP - Get a property

```text
USAGE:
GPROP :name :prop
or (GPROP :name :prop :default)
:name     The list's name
:prop     The property
:default  Value if it isn't set

RETURNS:
Its value; if it isn't set, :default, or the
empty list [ ] as in UCB.

EXAMPLES:
  PPROP "ball "color "red
  PRINT GPROP "ball "color     ; red
  PRINT EMPTY? GPROP "ball "size  ; true
  PRINT (GPROP "ball "size 1)  ; 1

SEE: logo properties, PPROP
```

See: [logo properties](#topic-logo-properties), [PPROP](#cmd-pprop)

<a id="cmd-greaterequalp"></a>

### GREATEREQUALP / >= - At least

```text
USAGE:
GREATEREQUALP :a :b  |  :a >= :b
:a  First value
:b  Second value

RETURNS:
Boolean (true if a >= b)

EXAMPLES:
  PRINT 5 >= 5              ; true
  PRINT 5 >= 3              ; true
  MAKE "x 7
  IF :x >= 0 [ PRINT "positive ]

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-greaterp"></a>

### GREATERP / GREATER? / > - Greater than

```text
USAGE:
GREATERP :a :b  |  :a > :b
:a  First value
:b  Second value

RETURNS:
Boolean (true if a > b)

EXAMPLES:
  PRINT 5 > 3               ; true
  PRINT GREATERP 2 5        ; false

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-haskeyp"></a>

### HASKEYP / HASKEY? - Check if key exists

```text
USAGE:
HASKEYP :dict :key
or :dict.HASKEY? :key  (neologo methods)
:dict  Dictionary
:key   Key to check

RETURNS:
Boolean true if dictionary contains the specified key

SEE: neologo dictionary
```

See: [neologo methods](#topic-neologo-methods), [neologo dictionary](#topic-neologo-dictionary)

<a id="cmd-heading"></a>

### HEADING - Get turtle's current heading

```text
USAGE:
HEADING

RETURNS:
The compass way the turtle faces, 0 to 360
  0 north (-Z), 90 east (+X),
  180 south (+Z), 270 west (-X)
Correct after any pitch or roll.

EXAMPLES:
  PRINT HEADING

SEE: SETHEADING, PITCH, turtle movement
```

See: [SETHEADING](#cmd-setheading), [PITCH](#cmd-pitch), [turtle movement](#topic-turtle-movement)

<a id="cmd-heading-to"></a>

### HEADING\_TO / HEADING2 - Heading to a ref

```text
USAGE:
HEADING_TO | HEADING2 [ :from ] :to
:from  (Opt) ref, POS or VEC; default: the turtle
:to    ref, POS or VEC (a VEC is from the turtle)

RETURNS:
Heading from :from to :to, 0 up to 360.

EXAMPLES:
  SETHEADING HEADING2 "flag1

SEE: world markers
```

See: [world markers](#topic-world-markers)

<a id="cmd-hideturtle"></a>

### HIDETURTLE / HIDE - Hide the turtle

```text
USAGE:
HIDETURTLE | HIDE

ACTION:
Hides the turtle mob or marker. Hidden is
the default. It still moves and draws.

EXAMPLES:
  HIDE

SEE: SHOWTURTLE, turtle turtle
```

See: [SHOWTURTLE](#cmd-showturtle), [turtle turtle](#topic-turtle-turtle)

<a id="cmd-home"></a>

### HOME - Return turtle to origin

```text
USAGE:
HOME [ :ref ]
:ref  (Opt) marker or checkpoint; default: the engine

ACTION:
Goes there with a particle beam, and faces
north, level. A marker's place is the block above it.

EXAMPLES:
  HOME
  MARKTURTLE "start FD 5 HOME "start

SEE: world markers, turtle movement
```

See: [world markers](#topic-world-markers), [turtle movement](#topic-turtle-movement)

<a id="cmd-if"></a>

### IF - Conditional execution

```text
USAGE:
IF :condition :body
:condition  TRUE or FALSE
:body       [ list ] of commands to run if TRUE

ACTION:
Executes body if condition is TRUE. Sets test state for ELSE.

SEE: logo flow
```

See: [logo flow](#topic-logo-flow)

<a id="cmd-iffalse"></a>

### IFFALSE - Run if TEST was false (old)

```text
USAGE:
IFFALSE :body
:body  [ list ] of commands to run

ACTION:
Executes body if most recent TEST result was FALSE.
Must follow TEST statement in same scope.

EXAMPLES:
  MAKE "x 7
  TEST :x > 5
  IFFALSE [ PRINT "small" ]

NOTES:
Experimental

SEE: neologo conventions
```

See: [neologo conventions](#topic-neologo-conventions)

<a id="cmd-iftrue"></a>

### IFTRUE - Run if TEST was true (old)

```text
USAGE:
IFTRUE :body
:body  [ list ] of commands to run

ACTION:
Executes body if most recent TEST result was TRUE.
Must follow TEST statement in same scope.

EXAMPLES:
  MAKE "x 7
  TEST :x > 5
  IFTRUE [ PRINT "big" ]

NOTES:
Experimental

SEE: neologo conventions
```

See: [neologo conventions](#topic-neologo-conventions)

<a id="cmd-int"></a>

### INT - Integer part (truncate)

```text
USAGE:
INT :value
:value  Any number

RETURNS:
Integer (truncated toward zero)
Positive: floor. Negative: ceiling.

EXAMPLES:
  PRINT INT 3.7         ; 3
  PRINT INT -3.7        ; -3
  PRINT INT 5.999       ; 5

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-iput"></a>

### IPUT - Replace list element at index

```text
USAGE:
IPUT :index :list :value
or :list.IPUT :index :value  (neologo methods)
:index  1-based position to replace
:list   Existing list
:value  New value to store at that position

RETURNS:
New list with element at :index replaced by :value.
  Original list unchanged.

EXAMPLES:
  MAKE :h LISTOF 5 0
  PRINT IPUT 3 :h 99           ; [ 0 0 99 0 0 ]
  PRINT :h.IPUT 1 "start"      ; [ start 0 0 0 0 ]

SEE: logo lists
```

See: [neologo methods](#topic-neologo-methods), [logo lists](#topic-logo-lists)

<a id="cmd-item"></a>

### ITEM - Get element by index

```text
USAGE:
ITEM :index :list
or :list.ITEM :index  (neologo methods)
:index  1-based position
:list   List or word

RETURNS:
Element at index

EXAMPLES:
  PRINT ITEM 2 [ a b c ]  ; b
  PRINT ITEM 3 "hello ; l

SEE: logo lists
```

See: [neologo methods](#topic-neologo-methods), [logo lists](#topic-logo-lists)

<a id="cmd-keys"></a>

### KEYS - Get all keys from dictionary

```text
USAGE:
KEYS :dict
or :dict.KEYS  (neologo methods)
:dict  Dictionary

RETURNS:
A sorted list of the keys

EXAMPLES:
  MAKE :foo DICT "a" 1 "b" 2
  PRINT :foo.KEYS             ; [ a b ]

SEE: VALUES, neologo dictionary
```

See: [neologo methods](#topic-neologo-methods), [VALUES](#cmd-values), [neologo dictionary](#topic-neologo-dictionary)

<a id="cmd-last"></a>

### LAST - Get last element

```text
USAGE:
LAST :list
or :list.LAST  (neologo methods)
:list  List or string

RETURNS:
Last element (or last character of string)

EXAMPLES:
  PRINT LAST [1 2 3]    ; 3
  PRINT LAST "hello"    ; o

SEE: logo lists
```

See: [neologo methods](#topic-neologo-methods), [logo lists](#topic-logo-lists)

<a id="cmd-left"></a>

### LEFT / LT - Turn turtle left

```text
USAGE:
LEFT | LT :degrees
:degrees  Amount to turn

ACTION:
Turns left around the turtle's own up.
Seen from above when level: counterclockwise.
Doesn't move or draw.

EXAMPLES:
  LT 45

SEE: RIGHT, turtle movement
```

See: [RIGHT](#cmd-right), [turtle movement](#topic-turtle-movement)

<a id="cmd-lessequalp"></a>

### LESSEQUALP / <= - At most

```text
USAGE:
LESSEQUALP :a :b  |  :a <= :b
:a  First value
:b  Second value

RETURNS:
Boolean (true if a <= b)

EXAMPLES:
  PRINT 5 <= 5              ; true
  PRINT 3 <= 5              ; true

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-lessp"></a>

### LESSP / LESS? / < - Test less than

```text
USAGE:
LESSP :a :b  |  :a < :b
:a  First value
:b  Second value

RETURNS:
Boolean (true if a < b)

EXAMPLES:
  PRINT 3 < 5               ; true
  PRINT LESSP 5 2           ; false

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-list"></a>

### LIST - Create a list

```text
USAGE:
LIST [ :item1 :item2 ... ]
:item1  Any value; any number of items

RETURNS:
List containing given items

NOTES:
Brackets shorthand must be on one line with whitespace

EXAMPLES:
  MAKE :colors LIST "red" "blue" "green"
  PRINT LIST 1 2 3      ; [ 1 2 3 ]
  MAKE :empty LIST      ; Empty list

SEE: logo lists, neologo methods
```

See: [logo lists](#topic-logo-lists), [neologo methods](#topic-neologo-methods)

<a id="cmd-listof"></a>

### LISTOF - Create a list filled with a value

```text
USAGE:
LISTOF :count :value
:count  Number of elements (non-negative integer)
:value  Value to fill every element with

RETURNS:
New list of :count elements, each equal to :value.

EXAMPLES:
  MAKE :hist LISTOF 18 0           ; [ 0 0 0 ... 0 ]  18 zeros
  PRINT LISTOF 4 "x"               ; [ x x x x ]

SEE: logo lists
```

See: [logo lists](#topic-logo-lists)

<a id="cmd-listp"></a>

### LISTP / LIST? - Check if list

```text
USAGE:
LISTP | LIST? :value
or :value.LIST?  (neologo methods)
:value  Any value

RETURNS:
Boolean (true if list type)

EXAMPLES:
  PRINT LISTP [ 1 2 3 ]       ; true
  PRINT LIST? 3.14          ; false

SEE: logo boolean
```

See: [neologo methods](#topic-neologo-methods), [logo boolean](#topic-logo-boolean)

<a id="cmd-listundo"></a>

### LISTUNDO - Show undo stack info

```text
USAGE:
LISTUNDO

ACTION:
Lists the checkpoints. "Block 2 (Turtle 2.0-2.1)"
is checkpoint 2, with the turtle saves inside it.
The numbers are for POPUNDO :n.

EXAMPLES:
  LISTUNDO

SEE: POPUNDO, turtle undo
```

See: [POPUNDO](#cmd-popundo), [turtle undo](#topic-turtle-undo)

<a id="cmd-load"></a>

### LOAD - Re-read the engine's code

```text
USAGE:
LOAD

ACTION:
Re-reads the .logo files in config/logocraft, the
engine's books, and what they INCLUDE. Nothing runs;
run code with /lc. Closing the engine does the same.

EXAMPLES:
  /lc LOAD
  /lc @engine LOAD

SEE: neologo include
```

See: [neologo include](#topic-neologo-include)

<a id="cmd-loadjson"></a>

### LOADJSON / READJSON - Load a JSON file

```text
USAGE:
LOADJSON :filename
:filename  JSON file path (relative to config/logocraft/data/)

Looks in config/logocraft/data first, then
in config/logocraft, so an example can read
the JSON beside it.

RETURNS:
A JSON object as a DICT, or a JSON list as a LIST
(often a LIST of DICTs), as the file holds it.
An error if the file holds a single value.

EXAMPLES:
  MAKE :config LOADJSON "settings.json"
  MAKE :rows LOADJSON "scores   ; a LIST, if the file has one
  MAKE :e LOADJSON "examples/educational/chemistry/elements

SEE: neologo dictionary
```

See: [neologo dictionary](#topic-neologo-dictionary)

<a id="cmd-local"></a>

### LOCAL - Declare local variable

```text
USAGE:
LOCAL :name ...
:name  Variable name; several may follow

ACTION:
Creates local scope variables. Local variables shadow outer
scope variables of the same name and are discarded when
procedure exits.  Must follow with MAKE

SEE: MAKE, logo variables
```

See: [MAKE](#cmd-make), [logo variables](#topic-logo-variables)

<a id="cmd-lput"></a>

### LPUT - Add to end of list

```text
USAGE:
LPUT :item :list
or :list.LPUT :item  (neologo methods)
:item  Item to add
:list  Existing list

RETURNS:
New list with item appended at end

EXAMPLES:
  PRINT LPUT 4 [1 2 3] ; [1 2 3 4]
  PRINT LPUT "c [a b] ; [a b c]

SEE: logo lists
```

See: [neologo methods](#topic-neologo-methods), [logo lists](#topic-logo-lists)

<a id="cmd-make"></a>

### MAKE - Assign value to variable

```text
USAGE:
MAKE :name :value
:name   Variable name
:value  Value to assign

ACTION:
Creates or updates variable with given value. Variable is
created in current scope if LOCAL was used, otherwise global.

EXAMPLES:
  MAKE :x 10
  MAKE :name "Alice"
  MAKE :pos TURTLEPOS

SEE: logo variables
```

See: [logo variables](#topic-logo-variables)

<a id="cmd-markturtle"></a>

### MARKTURTLE / MARKT - Save a checkpoint

```text
USAGE:
MARKTURTLE | MARKT :name
:name  Checkpoint name

ACTION:
Saves the turtle by name: position, facing,
and pen (trail on/off, trail block and color,
draw mode). Not the mask or alpha style.
SNAPTURTLE goes back, pen included. HOME, MOVE_TO
and the other commands that take a :ref only move.
The same name again replaces it. UNDOALL forgets them.

EXAMPLES:
  MARKT "corner

SEE: SNAPTURTLE, world markers, turtle undo
```

See: [SNAPTURTLE](#cmd-snapturtle), [world markers](#topic-world-markers), [turtle undo](#topic-turtle-undo)

<a id="cmd-maskblock"></a>

### MASKBLOCK - Block for mask modes

```text
USAGE:
MASKBLOCK :block
:block  Block name, or a predicate like .solid
  (all: turtle blocks)

ACTION:
Sets what MASKMODE compares each block with.

EXAMPLES:
  MASKBLOCK "stone
  MASKBLOCK .solid

SEE: MASKMODE, turtle solids
```

See: [turtle blocks](#topic-turtle-blocks), [MASKMODE](#cmd-maskmode), [turtle solids](#topic-turtle-solids)

<a id="cmd-maskinfo"></a>

### MASKINFO - Get mask config as dictionary

```text
USAGE:
MASKINFO

RETURNS:
A DICT of the mask settings
  mode       none intersect or xor
  block      MASKBLOCK's block, or none
  predicate  MASKBLOCK's predicate, or none

EXAMPLES:
  PRINT MASKINFO

SEE: MASKMODE, turtle solids
```

See: [MASKMODE](#cmd-maskmode), [turtle solids](#topic-turtle-solids)

<a id="cmd-maskmode"></a>

### MASKMODE - Set mask operation mode

```text
USAGE:
MASKMODE :mode
:mode  One of:
  .none       Draw as usual (default)
  .intersect  Only where the block matches MASKBLOCK
  .xor        Only where it doesn't

ACTION:
Lets drawing carve into, or skip, what's there.

EXAMPLES:
  MASKBLOCK "stone MASKMODE .intersect
  MASKMODE .none

SEE: MASKBLOCK, turtle solids
```

See: [MASKBLOCK](#cmd-maskblock), [turtle solids](#topic-turtle-solids)

<a id="cmd-memberp"></a>

### MEMBERP / MEMBER? - Check list membership

```text
USAGE:
MEMBERP :item :list
or :list.MEMBER? :item  (neologo methods)
:item  Item to find
:list  List to search

RETURNS:
Boolean true if item exists in list

EXAMPLES:
  PRINT MEMBERP 2 [ 1 2 3 ]    ; true
  PRINT MEMBER? "x [ a b c ]   ; false

SEE: logo lists
```

See: [neologo methods](#topic-neologo-methods), [logo lists](#topic-logo-lists)

<a id="cmd-mobinfo"></a>

### MOBINFO - Get entity settings as dictionary

```text
USAGE:
MOBINFO :name
:name  Entity name

RETURNS:
A DICT. Keys match MOBPROP, so a value
read here can be set back as is.
  "name"         String
  "type"         String (simpleball, cow ...)
  "position"     POS
  "velocity"     VEC
  "gravity"      Boolean
  "noai"         Boolean (mobs only)
  "invulnerable" Boolean
Balls (simpleball, marble, frisbee) also
  have size maxdist restitution friction
  drag mass, and "spin" { axis rate }
Frisbee adds: lift liftscale magnus
  magnusscale spindecay
Simpleball adds: stepup surfaces
Marble adds: jitter
Not found: an empty DICT

EXAMPLES:
  /lc PRINT MOBINFO "f1
  /lc PRINT GET MOBINFO "f1 "friction

SEE: MOBPROP, MOBPOS, MOBVELOCITY, world physics
```

See: [MOBPROP](#cmd-mobprop), [MOBPOS](#cmd-mobpos), [MOBVELOCITY](#cmd-mobvelocity), [world physics](#topic-world-physics)

<a id="cmd-moblist"></a>

### MOBLIST - List all spawned entities

```text
USAGE:
MOBLIST

RETURNS:
LIST of entity names spawned by this engine.

EXAMPLES:
  /lc @engine MOBLIST

SEE: world spawn
```

See: [world spawn](#topic-world-spawn)

<a id="cmd-mobpos"></a>

### MOBPOS - Get entity position

```text
USAGE:
MOBPOS :name
:name  Entity name

RETURNS:
POS of entity current world position
  [ 0,0,0 ] if not found

SEE: MOBINFO, world spawn
```

See: [MOBINFO](#cmd-mobinfo), [world spawn](#topic-world-spawn)

<a id="cmd-mobprop"></a>

### MOBPROP - Change a spawned entity's option

```text
USAGE:
MOBPROP :name :key :value
:name   the entity's name
:key    one of the keys below
:value  its new value

ACTION:
Changes one option after MOBSPAWN.
For any entity
  velocity      VEC
  gravity       TRUE or FALSE
For mobs
  noai          TRUE or FALSE
  invulnerable  TRUE or FALSE
For simpleball, frisbee and marble
  drag          in flight (0-1)
  restitution   speed kept in a bounce (0-1)
  friction      ground slowdown (0-1)
  maxdist       blocks; then OUT_OF_BOUNDS
  size          1 to 4 (a slime: 1, 2 or 4)
  jitter        bounce scatter, 0-0.2 (marble)
  spindecay     spin kept each tick (frisbee, 0.95)
For simpleball
  stepup        tallest lip it climbs (blocks)
  surfaces      DICT per block; { } clears it

EXAMPLES:
  MOBPROP "ball1 "restitution 0.9

SEE: MOBINFO, world physics, world spawn
```

See: [MOBINFO](#cmd-mobinfo), [world physics](#topic-world-physics), [world spawn](#topic-world-spawn)

<a id="cmd-mobremove"></a>

### MOBREMOVE - Remove a spawned entity

```text
USAGE:
MOBREMOVE :name
:name  Entity name from MOBSPAWN

ACTION:
Removes named entity from world.
Warns if not found.

NOTES:
mob cannot be spawned with dup name

EXAMPLES:
  /lc @engine MOBREMOVE "ball1"

SEE: world spawn
```

See: [world spawn](#topic-world-spawn)

<a id="cmd-mobsetvelocity"></a>

### MOBSETVELOCITY - Set entity velocity

```text
USAGE:
MOBSETVELOCITY :name :vec
:name  Entity name
:vec   VEC velocity

ACTION:
Sets entity velocity (for mob already spawned)
If called within collision event handler,
  Clears freeze flag for custom-physics entities.

SEE: world spawn
```

See: [world spawn](#topic-world-spawn)

<a id="cmd-mobspawn"></a>

### MOBSPAWN - Spawn a named entity

```text
USAGE:
MOBSPAWN :type :name [ :pos ] [ :properties ]
MOBSPAWN :type :name :x :y :z [ :properties ]
:type        "simpleball "marble "frisbee, or a
             Minecraft one: world spawn
:name        Unique name for this entity
:pos         (Opt) POS spawn location; default: turtle
:x :y :z     Spawn location as numbers
:properties  (Opt) DICT of entity properties

ACTION:
Spawns entity at position (default to Turtle POS).
Name used as ID for later commands (MOBPOS, MOBREMOVE, etc).
with initial Properties (in DICT)
  size          Integer 1-4 scale multiplier (default 1)
  velocity      VEC initial velocity
  noai          Bool, if true, gravity also off
  gravity       Bool, set mob affected
  invulnerable  Bool, prevent damage
  physics       DICT, in-flight mass and drag
  maxdist       number of blocks before out-of-bounds
  restitution   speed kept in a bounce (0-1, default 0.7)
  friction      ground slowdown per tick (0-1, def 0.05)
  stepup        simpleball: tallest lip it climbs
  surfaces      simpleball: DICT per block
                see world physics

NOTES:
once spawned, Events will be fired for key interactions

SEE: world spawn world physics
```

See: [world spawn](#topic-world-spawn), [world physics](#topic-world-physics)

<a id="cmd-mobvelocity"></a>

### MOBVELOCITY - Get entity velocity

```text
USAGE:
MOBVELOCITY :name
:name  Entity name

RETURNS:
VEC named entity's current velocity vector
  Returns VEC[0,0,0] if not found.

SEE: MOBINFO, world spawn
```

See: [MOBINFO](#cmd-mobinfo), [world spawn](#topic-world-spawn)

<a id="cmd-move-to"></a>

### MOVE\_TO / MOVE2 - Go to a ref, with a beam

```text
USAGE:
MOVE_TO | MOVE2 :to
:to  marker, checkpoint, POS or VEC

ACTION:
Goes there in a straight line, showing a particle
beam. Draws nothing; keeps its facing.

EXAMPLES:
  MOVE_TO POS 0 70 0
  MOVE_TO VEC 0 5 0   ; 5 up

SEE: SLIDE_TO, DRAW_TO, turtle movement
```

See: [SLIDE_TO](#cmd-slide-to), [DRAW_TO](#cmd-draw-to), [turtle movement](#topic-turtle-movement)

<a id="cmd-multiply"></a>

### MULTIPLY - Multiply two numbers

```text
USAGE:
MULTIPLY :a :b
:a  First number
:b  Second number

RETURNS:
Multiplies two numbers (a * b) together.

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-not"></a>

### NOT - Logical NOT

```text
USAGE:
NOT :value
:value  Boolean to negate

RETURNS:
Boolean Logical NOT - returns opposite of input.

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-notequalp"></a>

### NOTEQUALP / NOTEQUAL? / <> - Not equal

```text
USAGE:
NOTEQUALP :a :b  |  :a <> :b
:a  First value
:b  Second value

RETURNS:
Boolean true if two values are not equal

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-numberp"></a>

### NUMBERP / NUMBER? - Check if number

```text
USAGE:
NUMBERP | NUMBER? :value
:value  Any value

RETURNS:
Boolean true if value is a number, or a word that
reads as one ("12 or "-1.5), as in UCB.

EXAMPLES:
  PRINT NUMBERP 42          ; true
  PRINT NUMBER? "12         ; true
  PRINT NUMBER? "hello"     ; false
  PRINT NUMBERP 3.14        ; true

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-onevent"></a>

### ONEVENT - Handle an event

```text
USAGE:
ONEVENT :eventType :procName [ :force ]
:eventType  Event name, e.g. "REDSTONE.btn (any case);
  a * at the end takes a family: "PLAYER.DIGIT.*
:procName   Procedure to run; it takes one input, :data
:force      (Opt) true replaces this engine's handler for
  the event; default false gives an error if there is one

ACTION:
Runs :procName on this engine when :eventType fires,
from any engine. One handler per event per engine.
If two match, only the more specific one runs.
It lasts until EVENTREMOVE or the engine stops.

EXAMPLES:
  TO handleStart :data
    PRINT :data
  END
  ONEVENT "REDSTONE.start "handleStart
  ONEVENT "REDSTONE.start "handleStart true
  ONEVENT "ENTITY.SIMPLEBALL.* "handleBall

NOTES:
Entity events (only from this engine's
entities): world collision
Names before 2026-11 (PLAYER.<name>,
ENTITY.COLLISION.<class>) are an error saying
the new name.
/lc list events shows the handlers.

SEE: EVENTREMOVE, EVENTQUEUE, world events
```

See: [world collision](#topic-world-collision), [EVENTREMOVE](#cmd-eventremove), [EVENTQUEUE](#cmd-eventqueue), [world events](#topic-world-events)

<a id="cmd-or"></a>

### OR - Logical OR

```text
USAGE:
OR :a :b
:a  First boolean
:b  Second boolean

RETURNS:
Boolean Logical OR - true if either input is true.

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-output"></a>

### OUTPUT - Return value from procedure

```text
USAGE:
OUTPUT :value
:value  Value to return

RETURNS:
:value, to the code that called the procedure.
The procedure stops there.

EXAMPLES:
  TO DOUBLE :n
  OUTPUT :n * 2
  END
  PRINT DOUBLE 5             ; Prints 10

SEE: logo variables
```

See: [logo variables](#topic-logo-variables)

<a id="cmd-ping"></a>

### PING - Raycast distance to matching block

```text
USAGE:
PING

RETURNS:
Blocks to the first PINGSTOP block ahead,
the way the turtle faces; -1 if none
within PINGMAX.
It sees through your trail block, unless
PINGSTOP is .trailblock.

EXAMPLES:
  PRINT PING

SEE: PING2D, BLOCKRAY, world raycast
```

See: [PING2D](#cmd-ping2d), [BLOCKRAY](#cmd-blockray), [world raycast](#topic-world-raycast)

<a id="cmd-ping2d"></a>

### PING2D - PING flattened into a plane

```text
USAGE:
PING2D

RETURNS:
Like PING, but along the turtle's FD
flattened into PING2DPLANE (.xz default).
Pitched up 30, it still pings level.
If FD points straight out of the plane,
there's no way to go: it returns 0.

EXAMPLES:
  PRINT PING2D

SEE: PING, world raycast
```

See: [PING](#cmd-ping), [world raycast](#topic-world-raycast)

<a id="cmd-ping2dplane"></a>

### PING2DPLANE - Set the plane PING2D uses

```text
USAGE:
PING2DPLANE :plane
:plane  One of:
  .xz  Flat (Y stays) (default)
  .xy  Upright (Z stays): faces N/S
  .yz  Upright (X stays): faces E/W

ACTION:
Sets the plane PING2D flattens FD into.

EXAMPLES:
  PING2DPLANE .xy
  PING2DPLANE .xz

SEE: PING2D, world raycast
```

See: [PING2D](#cmd-ping2d), [world raycast](#topic-world-raycast)

<a id="cmd-pinginfo"></a>

### PINGINFO - Get raycast config as dictionary

```text
USAGE:
PINGINFO

RETURNS:
A DICT of the PING settings
  maxdist   PINGMAX
  plane2d   PING2DPLANE, e.g. xz
  stopmode  PINGSTOP, e.g. solid

EXAMPLES:
  PRINT PINGINFO

SEE: PING, world raycast
```

See: [PING](#cmd-ping), [world raycast](#topic-world-raycast)

<a id="cmd-pingmax"></a>

### PINGMAX - Set maximum raycast distance

```text
USAGE:
PINGMAX :distance
:distance  Blocks to look (default 50)

ACTION:
Sets how far PING, PING2D and BLOCKRAY look.

EXAMPLES:
  PINGMAX 100

SEE: PING, world raycast
```

See: [PING](#cmd-ping), [world raycast](#topic-world-raycast)

<a id="cmd-pingstop"></a>

### PINGSTOP - Set raycast stop condition

```text
USAGE:
PINGSTOP :condition
:condition  Where PING stops (all: turtle blocks), e.g.
  .any     Any non-air block (default)
  .solid   Solid blocks
  .opaque  Opaque blocks
  .air     The first air block

ACTION:
Sets what stops PING and PING2D.
BLOCKRAY ignores it.

EXAMPLES:
  PINGSTOP .solid

SEE: PING, world raycast
```

See: [turtle blocks](#topic-turtle-blocks), [PING](#cmd-ping), [world raycast](#topic-world-raycast)

<a id="cmd-pitch"></a>

### PITCH - Get turtle's current pitch

```text
USAGE:
PITCH

RETURNS:
Angle of the nose above level, -90 to 90
  0 level, 90 straight up, -90 straight down

EXAMPLES:
  PRINT PITCH

SEE: SETPITCH, HEADING, turtle movement
```

See: [SETPITCH](#cmd-setpitch), [HEADING](#cmd-heading), [turtle movement](#topic-turtle-movement)

<a id="cmd-pitch-down"></a>

### PITCHDOWN / PDN - Pitch turtle nose down

```text
USAGE:
PITCHDOWN | PDN :degrees
:degrees  Amount to tilt (negative = up)

ACTION:
Tilts the nose down, around the turtle's own
side axis. No limit, like PITCHUP.

EXAMPLES:
  PDN 30 FD 5

SEE: PITCHUP, PITCH, turtle movement
```

See: [PITCHUP](#cmd-pitch-up), [PITCH](#cmd-pitch), [turtle movement](#topic-turtle-movement)

<a id="cmd-pitch-to"></a>

### PITCH\_TO / PITCH2 - Pitch to a ref

```text
USAGE:
PITCH_TO | PITCH2 [ :from ] :to
:from  (Opt) ref, POS or VEC; default: the turtle
:to    ref, POS or VEC (a VEC is from the turtle)

RETURNS:
Pitch from :from to :to, -90 to 90 (+ up).

EXAMPLES:
  PRINT PITCH2 "flag1

SEE: world markers
```

See: [world markers](#topic-world-markers)

<a id="cmd-pitch-up"></a>

### PITCHUP / PUP - Pitch turtle nose up

```text
USAGE:
PITCHUP | PUP :degrees
:degrees  Amount to tilt (negative = down)

ACTION:
Tilts the nose up, around the turtle's own
side axis. No limit: PUP 180 flips it over.

EXAMPLES:
  PUP 45 FD 5

SEE: PITCHDOWN, PITCH, turtle movement
```

See: [PITCHDOWN](#cmd-pitch-down), [PITCH](#cmd-pitch), [turtle movement](#topic-turtle-movement)

<a id="cmd-playsound"></a>

### PLAYSOUND - Play sound in world

```text
USAGE:
PLAYSOUND :sound [ :options ]
:sound    Sound name, e.g.
  "minecraft:entity.experience_orb.pickup
  "minecraft:block.note_block.harp
  "minecraft:ui.toast.challenge_complete
:options  (Opt) DICT of:
  pos         POS to play at
  markerName  marker to play at
  volume      0-10 (default 1.0)
  pitch       0.5-2.0 (default 1.0)

ACTION:
Plays specified sound in world
Position priority: pos > markerName > turtle position

EXAMPLES:
  PLAYSOUND "minecraft:block.note_block.pling"
  PLAYSOUND "entity.generic.explode { volume 0.5 }

SEE: world sound
```

See: [world sound](#topic-world-sound)

<a id="cmd-plist"></a>

### PLIST - A whole property list

```text
USAGE:
PLIST :name
:name  The list's name

RETURNS:
A list of property, value, property, value ...
in the order they were set; [ ] if none.

EXAMPLES:
  PPROP "ball "color "red
  PPROP "ball "size 3
  PRINT PLIST "ball            ; color red size 3
  MAKE :d (DICT PLIST "ball)   ; as a DICT

SEE: logo properties, DICT
```

See: [logo properties](#topic-logo-properties), [DICT](#cmd-dict)

<a id="cmd-popturtle"></a>

### POPTURTLE / POPT - Restore the turtle

```text
USAGE:
POPTURTLE | POPT

ACTION:
Puts the turtle back as the last PUSHTURTLE saved
it (position, facing and pen), and drops that save.
Doesn't undo blocks.

EXAMPLES:
  PUSHT FD 5 POPT

SEE: PUSHTURTLE, turtle undo
```

See: [PUSHTURTLE](#cmd-pushturtle), [turtle undo](#topic-turtle-undo)

<a id="cmd-popundo"></a>

### POPUNDO / UNDO - Undo to last checkpoint

```text
USAGE:
POPUNDO | UNDO [ :n ]
:n  (Opt) checkpoint number, from LISTUNDO

ACTION:
Removes the blocks since the last PUSHUNDO, and
puts the turtle back as it was then.
With :n, undoes every checkpoint after n;
n's own blocks stay.

EXAMPLES:
  UNDO
  LISTUNDO

SEE: PUSHUNDO, LISTUNDO, turtle undo
```

See: [PUSHUNDO](#cmd-pushundo), [LISTUNDO](#cmd-listundo), [turtle undo](#topic-turtle-undo)

<a id="cmd-pos"></a>

### POS - Create point from coordinates

```text
USAGE:
POS :x :y :z
:x  X coordinate
:y  Y coordinate
:z  Z coordinate

RETURNS:
Creates a POS point from cartesian coordinates.

SEE: neologo vector, neologo methods
```

See: [neologo vector](#topic-neologo-vector), [neologo methods](#topic-neologo-methods)

<a id="cmd-pos-at"></a>

### POS\_AT - POS of a ref

```text
USAGE:
POS_AT [ :ref ]
:ref  (Opt) marker or checkpoint; default: the turtle

RETURNS:
Its POS. A marker's is the centre of the block
above it.

EXAMPLES:
  MAKE "tee POS_AT "tee1

SEE: world markers, neologo vector
```

See: [world markers](#topic-world-markers), [neologo vector](#topic-neologo-vector)

<a id="cmd-pos-lerp"></a>

### POS\_LERP - Interpolate between points

```text
USAGE:
POS_LERP :pos1 :pos2 :t
or :pos1.LERP :pos2 :t  (neologo methods)
:pos1  Start point
:pos2  End point
:t     Interpolation factor (0-1)

RETURNS:
Linear interpolation between two points.
t=0 returns pos1, t=1 returns pos2, t=0.5 returns midpoint.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-pos-translate"></a>

### POS\_TRANSLATE - Move point by vector

```text
USAGE:
POS_TRANSLATE :pos :vec
or :pos.TRANSLATE :vec  (neologo methods)
:pos  Starting point
:vec  Displacement vector

RETURNS:
The POS :pos + :vec.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-pos-x"></a>

### POS\_X - Get point X coordinate

```text
USAGE:
POS_X :pos
or :pos.X  (neologo methods)
:pos  Point

RETURNS:
Extracts X coordinate from point.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-pos-y"></a>

### POS\_Y - Get point Y coordinate

```text
USAGE:
POS_Y :pos
or :pos.Y  (neologo methods)
:pos  Point

RETURNS:
Extracts Y coordinate from point.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-pos-z"></a>

### POS\_Z - Get point Z coordinate

```text
USAGE:
POS_Z :pos
or :pos.Z  (neologo methods)
:pos  Point

RETURNS:
Extracts Z coordinate from point.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-power"></a>

### POWER - Exponentiation

```text
USAGE:
POWER :base :exponent
:base      Base number
:exponent  Power to raise to

RETURNS:
Raises base to the given exponent.
:base ^ :exponent does the same.

EXAMPLES:
  PRINT POWER 2 3             ; 8
  PRINT 2 ^ 3                 ; 8
  PRINT - 2 ^ 2               ; -4

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-pprop"></a>

### PPROP - Set a property on a property list

```text
USAGE:
PPROP :name :prop :value
:name   The list's name, a word
:prop   The property, a word
:value  Any value

ACTION:
Sets :prop on the list :name, as in UCB Logo.
Every procedure in the engine sees it, and it
lasts until the world closes, even when the
code is loaded again (MAKE's globals aren't).

EXAMPLES:
  PPROP "ball "color "red
  PRINT GPROP "ball "color     ; red

SEE: logo properties, GPROP, PLIST
```

See: [logo properties](#topic-logo-properties), [GPROP](#cmd-gprop), [PLIST](#cmd-plist)

<a id="cmd-print"></a>

### PRINT / PR - Print message to chat

```text
USAGE:
PRINT | PR [ :level ] :message
(PRINT [ :level ] :message1 :message2 ...)
:level    (Opt) shown if SETCHATLEVEL allows; one of:
  .debug  Hidden unless SETCHATLEVEL .debug
  .info   Normal (default)
  .warn   Warning
  .error  Error
:message  Text or value to print

ACTION:
Prints message to player's chat window.

LINKS:
  <h>name</h> shows name; click: its help
  <a>/lc cmd</a> click: paste to prompt
  <a>shootCue 1.7</a> pastes /lc shootCue 1.7
  <c>text</c> click: copy text to clipboard
  as written, quotes too; paste anywhere
  Put tags in a quoted string, with \" for
  a quote inside. They work in a procedure's
  HELP comments too.

EXAMPLES:
  PRINT "hello
  PRINT .warn "careful
  (PRINT .debug "x= 3)
  PRINT "try <h>golfHints</h>"
  PRINT "then <a>/lc swing 3</a>"
  PRINT "marker <c>tee1</c>"

SEE: SETCHATLEVEL, world commands
```

See: [SETCHATLEVEL](#cmd-setchatlevel), [world commands](#topic-world-commands)

<a id="cmd-pushturtle"></a>

### PUSHTURTLE / PUSHT - Save the turtle

```text
USAGE:
PUSHTURTLE | PUSHT

ACTION:
Saves the turtle on a stack: position, facing,
and pen (trail on/off, trail block and color,
draw mode). Not the mask or alpha style.
POPTURTLE goes back. Blocks aren't saved.
The saves belong to the current PUSHUNDO checkpoint.

NOTES:
Useful for allowing tangential drawing at intervals
while navigating turtle along a base path

EXAMPLES:
  PUSHT FD 5 RT 90 FD 2 POPT

SEE: POPTURTLE, MARKTURTLE, turtle undo
```

See: [POPTURTLE](#cmd-popturtle), [MARKTURTLE](#cmd-markturtle), [turtle undo](#topic-turtle-undo)

<a id="cmd-pushundo"></a>

### PUSHUNDO / PUSH - Create undo checkpoint

```text
USAGE:
PUSHUNDO | PUSH

ACTION:
Starts a checkpoint: POPUNDO removes the blocks
placed after it, and puts the turtle back as it was.

EXAMPLES:
  PUSH FD 10
  UNDO

SEE: POPUNDO, turtle undo
```

See: [POPUNDO](#cmd-popundo), [turtle undo](#topic-turtle-undo)

<a id="cmd-put"></a>

### PUT / SETKEY - Set value in dictionary

```text
USAGE:
PUT :dict :key :value
or :dict.PUT :key :value  (neologo methods)
:dict   Dictionary
:key    Key to set
:value  Value to store

RETURNS:
A new DICT with :key set to :value.
The original DICT doesn't change.

SEE: neologo dictionary
```

See: [neologo methods](#topic-neologo-methods), [neologo dictionary](#topic-neologo-dictionary)

<a id="cmd-quotient"></a>

### QUOTIENT - Divide

```text
USAGE:
QUOTIENT :a :b
:a  Dividend
:b  Divisor (must not be 0)

RETURNS:
Same as DIVIDE, as in UCB.
  QUOTIENT 7 2 is 3.5, QUOTIENT 4 2 is 2
For whole-number division use INT: INT QUOTIENT 7 2 is 3.

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-random"></a>

### RANDOM - Generate random integer

```text
USAGE:
RANDOM :max  |  RANDOM :min :max
:min  Lower bound (inclusive, optional)
:max  Upper bound (exclusive with 1 param)

RETURNS:
integer 0 to (:max - 1); or
integer :min to :max ( inclusive ).

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-redstonepulse"></a>

### REDSTONEPULSE - One-tick redstone pulse

```text
USAGE:
REDSTONEPULSE :sensorName :strength
:sensorName  Named redstone sensor
:strength    Signal level 0-15

ACTION:
A one-tick pulse of :strength from a named sensor.
Use REDSTONESET for persistent signals.

NOTES:
Register handler on engine to receive redstone changes
ONEVENT "REDSTONE.<sensorName>" "handleEvent"

SEE: world redstone
```

See: [world redstone](#topic-world-redstone)

<a id="cmd-redstoneset"></a>

### REDSTONESET - Hold a redstone output

```text
USAGE:
REDSTONESET :sensorName :strength
:sensorName  Named redstone sensor
:strength    Signal level 0-15

ACTION:
Sets constant redstone output on a named sensor block.
Use REDSTONEPULSE for single-tick pulses.

NOTES:
Register handler on engine to receive redstone changes
ONEVENT "REDSTONE.<sensorName>" "handleEvent"

SEE: world redstone
```

See: [world redstone](#topic-world-redstone)

<a id="cmd-reflist"></a>

### REFLIST - The names you can refer to

```text
USAGE:
REFLIST [ :type ]
:type  (Opt) .marker, .turtle, .sensor or .digit

RETURNS:
LIST of names, sorted.
.marker  survey markers, near or far
.turtle  this engine's MARKTURTLE checkpoints
.sensor  redstone sensors, near or far
.digit   named digit, LED and die blocks nearby
none     what a :ref takes: markers and checkpoints

NOTES:
MEMBERP ignores case. To use a sensor
only if it is near, see SENSORP.
A checkpoint lasts until the world stops or UNDOALL.

EXAMPLES:
  PRINT REFLIST
  PRINT MEMBERP "gate REFLIST .sensor

SEE: REFPLACE, world markers, world redstone
```

See: [SENSORP](#cmd-sensorp), [REFPLACE](#cmd-refplace), [world markers](#topic-world-markers), [world redstone](#topic-world-redstone)

<a id="cmd-refplace"></a>

### REFPLACE - Place a named block

```text
USAGE:
REFPLACE :type :name [ :pos ] [ :options ]
:type     .marker, .sensor or .digit (as REFLIST)
:name     its name; one per type
:pos      (Opt) where; default: the turtle;
          a call goes in ( ), as in EXAMPLES
:options  (Opt) DICT; a .digit needs its char:
          { char "5 } or a control word:
          play pause stop step record rewind
          rotate arrow die

ACTION:
Places the block and names it. Not undoable.
.marker  a survey marker; its place (POS_AT)
         is the block above, as one by hand.
         A marker already at :pos is renamed.
.sensor  a RedstoneSensor: world redstone
.digit   a glowing digit or control, in the
         trail colour (TC); an arrow points, a
         die turns, the way the turtle faces.
         Clicked: PLAYER.DIGIT.<name>
A name another of its type has, somewhere else,
is an error; the same spot is fine, so setup
code can run again.

EXAMPLES:
  REFPLACE .marker "pin1
  (REFPLACE .sensor "gate POS_AT "tee)
  TC .red REFPLACE .digit "simStop { char .stop }
  ONEVENT "PLAYER.DIGIT.simStop "onStop

SEE: REFLIST, world placing, world interaction
```

See: [world redstone](#topic-world-redstone), [REFLIST](#cmd-reflist), [world placing](#topic-world-placing), [world interaction](#topic-world-interaction)

<a id="cmd-remainder"></a>

### REMAINDER - Modulo operation

```text
USAGE:
REMAINDER :a :b
:a  Dividend
:b  Divisor (must not be 0)

RETURNS:
remainder after dividing a by b.

EXAMPLES:
  PRINT REMAINDER 10 3  ; 1
  PRINT REMAINDER 8 4   ; 0

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-remove"></a>

### REMOVE - Remove an item from a list

```text
USAGE:
REMOVE :thing :list
:thing  Item to remove
:list   List or word

RETURNS:
A new list without any item equal to :thing,
or the word without that character, as in UCB.
The original doesn't change.

EXAMPLES:
  PRINT REMOVE "b [a b c b]    ; a c
  PRINT REMOVE "l "hello       ; heo

NOTES:
To remove a key from a DICT, see REMOVEKEY.

SEE: logo lists
```

See: [REMOVEKEY](#cmd-removekey), [logo lists](#topic-logo-lists)

<a id="cmd-removekey"></a>

### REMOVEKEY - Remove a key

```text
USAGE:
REMOVEKEY :dict :key
or :dict.REMOVE :key  (neologo methods)
:dict  Dictionary
:key   Key to remove

RETURNS:
A new DICT without :key (the same if it isn't there).
The original DICT doesn't change.

SEE: neologo dictionary
```

See: [neologo methods](#topic-neologo-methods), [neologo dictionary](#topic-neologo-dictionary)

<a id="cmd-remprop"></a>

### REMPROP - Remove a property

```text
USAGE:
REMPROP :name :prop
:name  The list's name
:prop  The property

ACTION:
Removes :prop from the list :name. Nothing
happens if it isn't set.

EXAMPLES:
  PPROP "ball "color "red
  REMPROP "ball "color
  PRINT PLIST "ball            ; (empty)

SEE: logo properties, PPROP
```

See: [logo properties](#topic-logo-properties), [PPROP](#cmd-pprop)

<a id="cmd-repcount"></a>

### REPCOUNT - Get current loop iteration

```text
USAGE:
REPCOUNT

RETURNS:
current iteration number (1-based) inside a REPEAT loop.
First iteration = 1. Only valid inside REPEAT blocks.

SEE: logo flow
```

See: [logo flow](#topic-logo-flow)

<a id="cmd-repeat"></a>

### REPEAT - Loop a fixed number of times

```text
USAGE:
REPEAT :count :body
:count  Number of times
:body   [ list ] of commands to run

ACTION:
Runs :body :count times. REPCOUNT is the turn (1, 2, ...).
A count of 0 or less runs it no times.
A fraction is rounded, with a warning.

EXAMPLES:
  REPEAT 4 [ FORWARD 50 RIGHT 90 ]  ; Square
  REPEAT 10 [ PRINT REPCOUNT ]      ; 1 through 10

SEE: logo flow
```

See: [logo flow](#topic-logo-flow)

<a id="cmd-reverse"></a>

### REVERSE - Reverse a list

```text
USAGE:
REVERSE :list
or :list.REVERSE  (neologo methods)
:list  List to reverse

RETURNS:
Creates new list with elements in reverse order.

EXAMPLES:
  PRINT REVERSE [ 1 2 3 ]       ; [ 3 2 1 ]
  PRINT REVERSE [ a b c d ]     ; [ d c b a ]

SEE: logo lists
```

See: [neologo methods](#topic-neologo-methods), [logo lists](#topic-logo-lists)

<a id="cmd-right"></a>

### RIGHT / RT - Turn turtle right

```text
USAGE:
RIGHT | RT :degrees
:degrees  Amount to turn

ACTION:
Turns right around the turtle's own up.
Seen from above when level: clockwise.
Doesn't move or draw.

EXAMPLES:
  RT 90
  REPEAT 6 [ FD 4 RT 60 ]

SEE: LEFT, turtle movement
```

See: [LEFT](#cmd-left), [turtle movement](#topic-turtle-movement)

<a id="cmd-roll-left"></a>

### ROLLLEFT / RLT - Roll turtle left

```text
USAGE:
ROLLLEFT | RLT :degrees
:degrees  Amount to roll (left wing down)

ACTION:
Rolls around the way the turtle faces.
Changes its up: for RT, PUP, SLIDE.UP, VEC_FROM_UP.

EXAMPLES:
  RLT 90 PUP 45 FD 5

SEE: ROLLRIGHT, turtle movement
```

See: [ROLLRIGHT](#cmd-roll-right), [turtle movement](#topic-turtle-movement)

<a id="cmd-roll-right"></a>

### ROLLRIGHT / RRT - Roll turtle right

```text
USAGE:
ROLLRIGHT | RRT :degrees
:degrees  Amount to roll (right wing down)

ACTION:
Rolls around the way the turtle faces.
Changes its up: for RT, PUP, SLIDE.UP, VEC_FROM_UP.

EXAMPLES:
  RRT 30

SEE: ROLLLEFT, turtle movement
```

See: [ROLLLEFT](#cmd-roll-left), [turtle movement](#topic-turtle-movement)

<a id="cmd-rolldie"></a>

### ROLLDIE - Roll a die

```text
USAGE:
ROLLDIE :name
:name  the die's name (a word)

ACTION:
Rolls the named die: a random face lands on
top, turned a random way. Outputs the new top
face, 1 to 6. An error if no die has :name.

Name a die with REFPLACE .digit, char "die,
or the nearest: /lc name digit <name>

EXAMPLES:
  PRINT ROLLDIE "myDie

  ; a die a player punches to roll
  TO onDie :data
  PRINT ROLLDIE GET :data "digit
  END

SEE: DIEVALUE, REFPLACE, turtle alphablocks
```

See: [REFPLACE](#cmd-refplace), [DIEVALUE](#cmd-dievalue), [turtle alphablocks](#topic-turtle-alphablocks)

<a id="cmd-round"></a>

### ROUND - Round to nearest integer

```text
USAGE:
ROUND :value
:value  Any number

RETURNS:
Rounds to nearest integer. Half values round away from zero.

EXAMPLES:
  PRINT ROUND 3.5       ; 4
  PRINT ROUND 3.4       ; 3
  PRINT ROUND -3.5      ; -4

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-savejson"></a>

### SAVEJSON - Save a DICT or LIST as JSON

```text
USAGE:
SAVEJSON :data :filename
:data      A DICT, or a LIST (of DICTs, say)
:filename  JSON file name

ACTION:
Saves :data as JSON in config/logocraft/data/

EXAMPLES:
  MAKE "config { volume 0.5 }
  SAVEJSON :config "settings.json"
  SAVEJSON [ { name "ann } { name "bo } ] "players

SEE: neologo dictionary
```

See: [neologo dictionary](#topic-neologo-dictionary)

<a id="cmd-sensorp"></a>

### SENSORP / SENSOR? - Is the sensor near

```text
USAGE:
SENSORP :name
:name  Sensor name string

RETURNS:
TRUE if a sensor by that name is loaded, so REDSTONESET
and REDSTONEPULSE can use it now. FALSE if there is none,
or it is far away (its chunk isn't loaded).

NOTES:
REFLIST .sensor also gives far sensors.

EXAMPLES:
  IF SENSOR? "gate [REDSTONESET "gate 15]

SEE: REFLIST, world redstone
```

See: [REFLIST](#cmd-reflist), [world redstone](#topic-world-redstone)

<a id="cmd-sentence"></a>

### SENTENCE / SE - Combine into flat list

```text
USAGE:
SENTENCE | SE [ :a :b ... ]
:a  Word or list; lists are flattened one level

RETURNS:
Combines items and lists into single flat list.
Unlike LIST, unpacks nested lists one level.

EXAMPLES:
  PRINT SE [ 1 2 ] [ 3 4 ]      ; [ 1 2 3 4 ]
  PRINT SE "a" [ b c ]          ; [ a b c ]

SEE: logo strings
```

See: [logo strings](#topic-logo-strings)

<a id="cmd-setchatlevel"></a>

### SETCHATLEVEL / SETCHAT - Chat level

```text
USAGE:
SETCHATLEVEL | SETCHAT :level
:level  Minimum level to display
  .DEBUG  Show all messages
  .INFO   Show info, warn, error (default)
  .WARN   Show warn, error only
  .ERROR  Show errors only

ACTION:
Sets active Filter for which PRINT messages appear in chat.

NOTES:
respects PRINT (Opt) level

EXAMPLES:
  /lc SETCHATLEVEL .debug

SEE: world commands
```

See: [world commands](#topic-world-commands)

<a id="cmd-setheading"></a>

### SETHEADING / HEAD - Set turtle heading

```text
USAGE:
SETHEADING | HEAD :degrees
:degrees  Compass heading

ACTION:
Faces the turtle level, toward :degrees.
  0 north (-Z), 90 east (+X),
  180 south (+Z), 270 west (-X)
Also resets pitch and roll to 0.

NOTES:
A crude reset; steer with RT, LT, PUP.

EXAMPLES:
  SETHEADING 90

SEE: HEADING, turtle movement
```

See: [HEADING](#cmd-heading), [turtle movement](#topic-turtle-movement)

<a id="cmd-setorient"></a>

### SETORIENT - Face an axis direction

```text
USAGE:
SETORIENT :direction
:direction  One of:
  .north .south  -Z +Z  (or .zminus .zplus)
  .east .west    +X -X  (or .xplus .xminus)
  .up .down      +Y -Y  (or .yplus .yminus)

ACTION:
Faces the turtle that way. Resets roll to 0.

EXAMPLES:
  SETORIENT .up

SEE: turtle movement
```

See: [turtle movement](#topic-turtle-movement)

<a id="cmd-setpitch"></a>

### SETPITCH - Set turtle pitch

```text
USAGE:
SETPITCH :degrees
:degrees  -90 (down) to 90 (up)

ACTION:
Tilts the nose to :degrees above level,
keeping the heading. Resets roll to 0.

NOTES:
A crude reset; steer with PUP, PDN.

EXAMPLES:
  SETPITCH 30

SEE: PITCH, turtle movement
```

See: [PITCH](#cmd-pitch), [turtle movement](#topic-turtle-movement)

<a id="cmd-showturtle"></a>

### SHOWTURTLE / SHOW - Show the turtle

```text
USAGE:
SHOWTURTLE | SHOW

ACTION:
Shows where the turtle is, by TURTLEMODE
  .mob   a turtle mob that follows it
  .beam  particles: forward white, up red

EXAMPLES:
  TURTLEMODE .mob SHOW

SEE: HIDETURTLE, TURTLEMODE, turtle turtle
```

See: [HIDETURTLE](#cmd-hideturtle), [TURTLEMODE](#cmd-turtlemode), [turtle turtle](#topic-turtle-turtle)

<a id="cmd-sin"></a>

### SIN - Sine function

```text
USAGE:
SIN :degrees
:degrees  Angle in degrees

RETURNS:
sine (-1 to 1) of angle (in degrees)

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-sleep"></a>

### SLEEP - Pause execution

```text
USAGE:
SLEEP :ticks [ :interruptible ]
:ticks         Ticks to pause (20 ticks = 1 second)
:interruptible  (Opt) "true lets one queued command run

ACTION:
Pauses Logo execution for specified ticks.
With "true, one queued command runs first.

NOTES:
Useful for enabling engine to receive key event messages

SEE: neologo advanced
```

See: [neologo advanced](#topic-neologo-advanced)

<a id="cmd-slide-backward"></a>

### SLIDE\_BACKWARD / SLIDE.BK - Back, no trail

```text
USAGE:
SLIDE_BACKWARD | SLIDE.BK :distance
:distance  Blocks to slide (decimal OK)

ACTION:
Moves opposite to the way it faces.
Draws nothing and shows nothing.

EXAMPLES:
  SLIDE.BK 3

SEE: turtle movement
```

See: [turtle movement](#topic-turtle-movement)

<a id="cmd-slide-down"></a>

### SLIDE\_DOWN / SLIDE.DN - Down, no trail

```text
USAGE:
SLIDE_DOWN | SLIDE.DN :distance
:distance  Blocks to slide (decimal OK)

ACTION:
Moves along the turtle's down (roll changes it).
Draws nothing and shows nothing.

EXAMPLES:
  SLIDE.DN 2

SEE: turtle movement
```

See: [turtle movement](#topic-turtle-movement)

<a id="cmd-slide-forward"></a>

### SLIDE\_FORWARD / SLIDE.FD - Ahead, no trail

```text
USAGE:
SLIDE_FORWARD | SLIDE.FD :distance
:distance  Blocks to slide (decimal OK)

ACTION:
Moves the way the turtle faces.
Draws nothing and shows nothing.

EXAMPLES:
  SLIDE.FD 3

SEE: turtle movement
```

See: [turtle movement](#topic-turtle-movement)

<a id="cmd-slide-left"></a>

### SLIDE\_LEFT / SLIDE.L - Left, no trail

```text
USAGE:
SLIDE_LEFT | SLIDE.L :distance
:distance  Blocks to slide (decimal OK)

ACTION:
Moves to the turtle's left, without turning.
Draws nothing and shows nothing.

EXAMPLES:
  SLIDE.L 2

SEE: turtle movement
```

See: [turtle movement](#topic-turtle-movement)

<a id="cmd-slide-right"></a>

### SLIDE\_RIGHT / SLIDE.R - Right, no trail

```text
USAGE:
SLIDE_RIGHT | SLIDE.R :distance
:distance  Blocks to slide (decimal OK)

ACTION:
Moves to the turtle's right, without turning.
Draws nothing and shows nothing.

EXAMPLES:
  SLIDE.R 2

SEE: turtle movement
```

See: [turtle movement](#topic-turtle-movement)

<a id="cmd-slide-to"></a>

### SLIDE\_TO / SLIDE2 - Go to a ref, no beam

```text
USAGE:
SLIDE_TO | SLIDE2 :to
:to  marker, checkpoint, POS or VEC

ACTION:
Like MOVE_TO, with no beam: draws nothing,
shows nothing, keeps its facing.

EXAMPLES:
  SLIDE_TO POS 0 70 0

SEE: MOVE_TO, turtle movement
```

See: [MOVE_TO](#cmd-move-to), [turtle movement](#topic-turtle-movement)

<a id="cmd-slide-up"></a>

### SLIDE\_UP / SLIDE.UP - Up, no trail

```text
USAGE:
SLIDE_UP | SLIDE.UP :distance
:distance  Blocks to slide (decimal OK)

ACTION:
Moves along the turtle's up (roll changes it).
Draws nothing and shows nothing.

EXAMPLES:
  SLIDE.UP 2

SEE: turtle movement
```

See: [turtle movement](#topic-turtle-movement)

<a id="cmd-slidex"></a>

### SLIDEX / SLIDE.X - Slide along world X

```text
USAGE:
SLIDEX | SLIDE.X :distance
:distance  Blocks to slide (+ = east)

ACTION:
Moves along the world X axis, whatever the
turtle faces. Draws nothing; keeps its facing.

EXAMPLES:
  SLIDE.X 5

SEE: turtle movement
```

See: [turtle movement](#topic-turtle-movement)

<a id="cmd-slidey"></a>

### SLIDEY / SLIDE.Y - Slide along world Y

```text
USAGE:
SLIDEY | SLIDE.Y :distance
:distance  Blocks to slide (+ = up)

ACTION:
Moves along the world Y axis, whatever the
turtle faces. Draws nothing; keeps its facing.

EXAMPLES:
  SLIDE.Y 2

SEE: turtle movement
```

See: [turtle movement](#topic-turtle-movement)

<a id="cmd-slidez"></a>

### SLIDEZ / SLIDE.Z - Slide along world Z

```text
USAGE:
SLIDEZ | SLIDE.Z :distance
:distance  Blocks to slide (+ = south)

ACTION:
Moves along the world Z axis, whatever the
turtle faces. Draws nothing; keeps its facing.

EXAMPLES:
  SLIDE.Z -5

SEE: turtle movement
```

See: [turtle movement](#topic-turtle-movement)

<a id="cmd-snapturtle"></a>

### SNAPTURTLE / SNAPT - Go to a checkpoint

```text
USAGE:
SNAPTURTLE | SNAPT :name
:name  Checkpoint name, from MARKTURTLE

ACTION:
Puts the turtle back as :name was saved: position,
facing, and pen (trail on/off, trail block and color,
draw mode). A TRON since then is undone too.
Doesn't undo blocks. Use it any number of times.

EXAMPLES:
  MARKT "corner FD 5 SNAPT "corner

SEE: MARKTURTLE, turtle undo
```

See: [MARKTURTLE](#cmd-markturtle), [turtle undo](#topic-turtle-undo)

<a id="cmd-spawnparticle"></a>

### SPAWNPARTICLE - Spawn particles in world

```text
USAGE:
SPAWNPARTICLE :options
:options  DICT of:
  type      particle name (required), e.g. "end_rod
  pos       POS (default: the turtle)
  count     0-10000 (default 10)
  spread    VEC (default VEC 0.1 0.1 0.1)
  velocity  VEC (default VEC 0 0 0)
  speed     number (default 0.02)

ACTION:
Spawns particles. Experiment!
Some types: end_rod glow flame enchant portal dragon_breath
firework crit smoke cloud heart snowflake
An unknown type is an error.

EXAMPLES:
  SPAWNPARTICLE { type "heart count 20 }
  SPAWNPARTICLE { type "flame count 50 speed 0.05 }

SEE: world particles, world particlenames
```

See: [world particles](#topic-world-particles), [world particlenames](#topic-world-particlenames)

<a id="cmd-sqrt"></a>

### SQRT - Square root

```text
USAGE:
SQRT :value
:value  Non-negative number

RETURNS:
square root of the value.

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-stop"></a>

### STOP - Leave the current procedure

```text
USAGE:
STOP

ACTION:
Leaves the procedure it's in, at once, with no
output. Only inside a procedure.

To halt an engine: /lc stop, or
/lc @engine stop. That stops its running code,
drops what's waiting, and pauses its event handlers
until /lc load or the engine is closed.

EXAMPLES:
  TO countdown :n
    IF :n = 0 [ STOP ]
    PRINT :n
    countdown :n - 1
  END

SEE: OUTPUT, world commands
```

See: [OUTPUT](#cmd-output), [world commands](#topic-world-commands)

<a id="cmd-subtract"></a>

### SUBTRACT - Subtract two numbers

```text
USAGE:
SUBTRACT :a :b
:a  First number
:b  Second number

RETURNS:
Subtracts second number from first.

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-sum"></a>

### SUM - Add two numbers

```text
USAGE:
SUM :a :b
:a  First number
:b  Second number

RETURNS:
Sum of a + b

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-tan"></a>

### TAN - Tangent function

```text
USAGE:
TAN :degrees
:degrees  Angle in degrees

RETURNS:
tangent of angle (in degrees)
  Undefined at 90, 270 degrees (returns very large number).

SEE: logo math
```

See: [logo math](#topic-logo-math)

<a id="cmd-test"></a>

### TEST - Evaluate and store predicate result

```text
USAGE:
TEST :condition
:condition  Boolean expression

ACTION:
Keeps the result for IFTRUE and IFFALSE.
Unlike IF, does not execute a block immediately.

EXAMPLES:
  MAKE "x 7
  TEST :x > 5
  IFTRUE [ PRINT "big" ]
  IFFALSE [ PRINT "small" ]

SEE: neologo conventions
```

See: [neologo conventions](#topic-neologo-conventions)

<a id="cmd-thing"></a>

### THING - The value of a variable, by name

```text
USAGE:
THING :name
:name  A variable's name, as a word

RETURNS:
Its value, as :name gives. Useful when the
name is worked out while the code runs.

EXAMPLES:
  MAKE :x 5
  PRINT THING "x              ; 5

SEE: MAKE, logo variables
```

See: [MAKE](#cmd-make), [logo variables](#topic-logo-variables)

<a id="cmd-to"></a>

### TO - Define a procedure / function

```text
USAGE:
TO name [ :input ... ]
  body
END
:input  An input, e.g. :size. [ :who "friend ] is
  optional: :who is "friend if a call leaves it out

ACTION:
Defines a procedure. Its inputs are variables
inside it. It ends with END.
Optional inputs go last. A call reads one only
when the next thing is a value, as HOME does.
  HELLO, HELLO "Sean, (HELLO "Sean)
They fill in order, so a call can't skip one.
With TO TWO :a [ :b 2 ] [ :c 3 ], TWO 1 20
makes :b 20. To set any of them, pass a DICT.
For no value, give [ ] or " and test EMPTYP.
A default can use the inputs before it.
  TO BOX :size [ :height :size ]

EXAMPLES:
  TO SQUARE :size
  REPEAT 4 [ FORWARD :size RIGHT 90 ]
  END
  TO HELLO [ :who "friend ]
  PRINT WORD "Hello,\  :who
  END

SEE: logo variables
```

See: [logo variables](#topic-logo-variables)

<a id="cmd-trail-block"></a>

### TRAILBLOCK / TB - Set trail block type

```text
USAGE:
TRAILBLOCK | TB :blockName
:blockName  Minecraft block name, e.g. "stone

ACTION:
Sets the block the trail draws.
"minecraft: is optional.
A base on its own takes the TRAILCOLOR: wool, concrete,
concrete_powder, carpet, stained_glass, glazed_terracotta.

EXAMPLES:
  TB "stone
  TB "oak_planks
  TC .red TB "wool      ; red_wool

SEE: TRAILCOLOR, turtle blocks, turtle drawing
```

See: [TRAILCOLOR](#cmd-trail-block-color), [turtle blocks](#topic-turtle-blocks), [turtle drawing](#topic-turtle-drawing)

<a id="cmd-trail-block-color"></a>

### TRAILCOLOR / TC - Set trail block color

```text
USAGE:
TRAILCOLOR | TC :color
:color  One of 16 colors, e.g. .red .light_blue: turtle colors

ACTION:
Colors a colorable trail block (wool, concrete ...).
TRAILBLOCK sets the base; the default is white wool.

EXAMPLES:
  TC .red               ; red wool
  TB "concrete TC .lime ; lime concrete

SEE: TRAILBLOCK, turtle drawing
```

See: [turtle colors](#topic-turtle-colors), [TRAILBLOCK](#cmd-trail-block), [turtle drawing](#topic-turtle-drawing)

<a id="cmd-trailalpha"></a>

### TRAILALPHA / TA - Trail of letter blocks

```text
USAGE:
TRAILALPHA | TA :char
:char  a letter, digit or symbol (the first counts)

ACTION:
Sets the trail block to :char's block in the
TRAILALPHASTYLE, which has
  .blocks    a-z (either case) 0-9 & space
  .terminal  0-9 : . - + ; , space
  .led       0-9 a-f : . - + ; , space
  .dice      1-6 on top, turned to the turtle;
             any other character rolls a face
Any other character gives a blank block (for
.terminal, the "missing" dot; for .led, three
bars).

EXAMPLES:
  TA "Q TRON FD 0.4 TROFF FD 0.6   ; one block

SEE: turtle alphablocks
```

See: [turtle alphablocks](#topic-turtle-alphablocks)

<a id="cmd-trailalphastyle"></a>

### TRAILALPHASTYLE / TAS - Letter block style

```text
USAGE:
TRAILALPHASTYLE | TAS :style
:style  One of:
  .blocks    toy letter blocks (default)
  .terminal  green-screen terminal digits
  .led       7-segment digits, in the trail colour (TC)
  .dice      dice: TA "1 to "6 for the face on
             top, any other character rolls one

ACTION:
Sets the blocks TRAILALPHA uses.

EXAMPLES:
  TAS .terminal
  TAS .led TC .red TA "7 TRON FD 0.4 TROFF
  TAS .dice TA "6 TRON FD 0.4 TROFF
  TAS .blocks

SEE: turtle alphablocks
```

See: [turtle alphablocks](#topic-turtle-alphablocks)

<a id="cmd-trailoff"></a>

### TRAILOFF / TROFF / PU - Trail off

```text
USAGE:
TRAILOFF | TROFF | PENUP | PU

ACTION:
Moves show a particle beam instead of
placing blocks.

EXAMPLES:
  TRAILOFF FD 5

SEE: TRAILON, turtle drawing
```

See: [TRAILON](#cmd-trailon), [turtle drawing](#topic-turtle-drawing)

<a id="cmd-trailon"></a>

### TRAILON / TRON / PD - Trail on

```text
USAGE:
TRAILON | TRON | PENDOWN | PD

ACTION:
Moves draw the TRAILBLOCK (FD, BK, DRAW_TO).
On by default.

EXAMPLES:
  TRAILON FD 5

SEE: TRAILOFF, turtle drawing
```

See: [TRAILOFF](#cmd-trailoff), [turtle drawing](#topic-turtle-drawing)

<a id="cmd-turtlebeam"></a>

### TURTLEBEAM - Set turtle beam particle

```text
USAGE:
TURTLEBEAM :particle
:particle  Minecraft particle name, default "end_rod;
  see world particles

ACTION:
Sets the particle for move beams (TRAILOFF,
MOVE_TO, HOME). An unknown name shows end_rod.

EXAMPLES:
  TURTLEBEAM "flame

SEE: TURTLEINFO, turtle turtle
```

See: [world particles](#topic-world-particles), [TURTLEINFO](#cmd-turtleinfo), [turtle turtle](#topic-turtle-turtle)

<a id="cmd-turtlecolor"></a>

### TURTLECOLOR - Set turtle mob color

```text
USAGE:
TURTLECOLOR :color
:color  One of 16 colors, e.g. .red .light_blue: turtle colors

ACTION:
Colors the turtle mob's name tag and glow.
Chat has fewer colors, so some look alike.

EXAMPLES:
  TURTLECOLOR .lime

SEE: TURTLENAME, turtle turtle
```

See: [turtle colors](#topic-turtle-colors), [TURTLENAME](#cmd-turtlename), [turtle turtle](#topic-turtle-turtle)

<a id="cmd-turtleinfo"></a>

### TURTLEINFO - The turtle's state, a DICT

```text
USAGE:
TURTLEINFO

RETURNS:
info DICT with keys
  "pos"      POS (current position)
  "heading"  Number (0 up to 360)
  "pitch"    Number (-90 to +90)
  "roll"     Number (-180 to +180)
  "mode"     String ("mob", "beam")
  "name"     String (display name)
  "color"    String (name color)
  "particle" String (trail beam particle)

EXAMPLES:
  PRINT TURTLEINFO
  PRINT GET TURTLEINFO "heading

SEE: neologo conventions
```

See: [neologo conventions](#topic-neologo-conventions)

<a id="cmd-turtlemode"></a>

### TURTLEMODE - How SHOWTURTLE shows it

```text
USAGE:
TURTLEMODE :mode
:mode  One of:
  .beam  Particles (default)
  .mob   A turtle mob
  .both  Same as .mob, for now

ACTION:
Sets how SHOWTURTLE shows the turtle.
The mob shows heading and pitch, not roll.
TRAILOFF beams show in every mode.

EXAMPLES:
  TURTLEMODE .mob

SEE: SHOWTURTLE, turtle turtle
```

See: [SHOWTURTLE](#cmd-showturtle), [turtle turtle](#topic-turtle-turtle)

<a id="cmd-turtlename"></a>

### TURTLENAME - Name the turtle mob

```text
USAGE:
TURTLENAME :name
:name  Text shown above the mob

ACTION:
Sets the name tag over the turtle mob.
The default is a Ninja Turtle name.

EXAMPLES:
  TURTLENAME "Shelly

SEE: TURTLECOLOR, turtle turtle
```

See: [TURTLECOLOR](#cmd-turtlecolor), [turtle turtle](#topic-turtle-turtle)

<a id="cmd-turtlepos"></a>

### TURTLEPOS - The turtle's POS (old)

```text
USAGE:
TURTLEPOS

RETURNS:
The turtle's position, as a POS.

NOTES:
Same as POS_AT with no input; prefer that.

EXAMPLES:
  PRINT TURTLEPOS

SEE: POS_AT, turtle movement
```

See: [POS_AT](#cmd-pos-at), [turtle movement](#topic-turtle-movement)

<a id="cmd-undoall"></a>

### UNDOALL - Undo all blocks

```text
USAGE:
UNDOALL

ACTION:
Removes every block this engine placed, sends
the turtle home, and starts a new undo stack.
Also forgets all MARKTURTLE names.

SEE: POPUNDO, turtle undo
```

See: [POPUNDO](#cmd-popundo), [turtle undo](#topic-turtle-undo)

<a id="cmd-until"></a>

### UNTIL - Loop until condition becomes TRUE

```text
USAGE:
UNTIL :condition :body
:condition  TRUE or FALSE, checked before each run
:body       [ list ] of commands to run

ACTION:
Repeats body until condition becomes TRUE (while FALSE).

SEE: logo flow
```

See: [logo flow](#topic-logo-flow)

<a id="cmd-values"></a>

### VALUES - Get all values from dictionary

```text
USAGE:
VALUES :dict
or :dict.VALUES  (neologo methods)
:dict  Dictionary

RETURNS:
A list of the values, in key order.

EXAMPLES:
  MAKE :d DICT "a" 1 "b" 2
  PRINT VALUES :d             ; [ 1 2 ]

SEE: KEYS, neologo dictionary
```

See: [neologo methods](#topic-neologo-methods), [KEYS](#cmd-keys), [neologo dictionary](#topic-neologo-dictionary)

<a id="cmd-vec"></a>

### VEC - Create vector from components

```text
USAGE:
VEC :dx :dy :dz
:dx  DX component
:dy  DY component
:dz  DZ component

RETURNS:
vector from cartesian components (deltas).

SEE: neologo vector, neologo methods
```

See: [neologo vector](#topic-neologo-vector), [neologo methods](#topic-neologo-methods)

<a id="cmd-vec-add"></a>

### VEC\_ADD - Add two vectors

```text
USAGE:
VEC_ADD :vec1 :vec2
or :vec1.ADD :vec2  (neologo methods)
:vec1  First vector (VEC type)
:vec2  Second vector (VEC type)

RETURNS:
VEC (component-wise sum of two vectors)
  result = VEC (dx1+dx2) (dy1+dy2) (dz1+dz2)

EXAMPLES:
  MAKE :v1 VEC 1 2 3
  MAKE :v2 VEC 4 5 6
  MAKE :sum VEC_ADD :v1 :v2     ; VEC [ 5, 7, 9 ]
  MAKE :sum :v1.ADD :v2          ; Same result

SEE: VEC_SUBTRACT, VEC_SCALE, neologo vectorops
```

See: [neologo methods](#topic-neologo-methods), [VEC_SUBTRACT](#cmd-vec-subtract), [VEC_SCALE](#cmd-vec-scale), [neologo vectorops](#topic-neologo-vectorops)

<a id="cmd-vec-angle-between"></a>

### VEC\_ANGLE\_BETWEEN - Angle between VECs

```text
USAGE:
VEC_ANGLE_BETWEEN :vec1 :vec2
or :vec1.ANGLE_BETWEEN :vec2  (neologo methods)
:vec1  First vector
:vec2  Second vector

RETURNS:
Number (angle in degrees, 0-180) between two vectors

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-cross"></a>

### VEC\_CROSS - Cross product

```text
USAGE:
VEC_CROSS :vec1 :vec2
or :vec1.CROSS :vec2  (neologo methods)
:vec1  First vector
:vec2  Second vector

RETURNS:
VEC Computes cross product - perpendicular to both inputs.
Useful for normals and rotation axes.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-dominant-axis"></a>

### VEC\_DOMINANT\_AXIS - Biggest axis

```text
USAGE:
VEC_DOMINANT_AXIS :vec
or :vec.DOMINANT_AXIS  (neologo methods)
:vec  Vector

RETURNS:
The biggest part, as a word: xplus, xminus, yplus,
yminus, zplus or zminus. For snapping to a grid direction.

EXAMPLES:
  PRINT VEC_DOMINANT_AXIS VEC 5 2 1   ; xplus

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-dot"></a>

### VEC\_DOT - Dot product

```text
USAGE:
VEC_DOT :vec1 :vec2
or :vec1.DOT :vec2  (neologo methods)
:vec1  First vector
:vec2  Second vector

RETURNS:
Number (dot product)
Useful for projections and angle calculations.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-dx"></a>

### VEC\_DX - Get vector DX component

```text
USAGE:
VEC_DX :vec
or :vec.DX  (neologo methods)
:vec  Vector

RETURNS:
Extracts DX component from vector.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-dy"></a>

### VEC\_DY - Get vector DY component

```text
USAGE:
VEC_DY :vec
or :vec.DY  (neologo methods)
:vec  Vector

RETURNS:
Extracts DY component from vector.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-dz"></a>

### VEC\_DZ - Get vector DZ component

```text
USAGE:
VEC_DZ :vec
or :vec.DZ  (neologo methods)
:vec  Vector

RETURNS:
Extracts DZ component from vector.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-from-angles"></a>

### VEC\_FROM\_ANGLES - VEC from angles

```text
USAGE:
VEC_FROM_ANGLES :heading :pitch :magnitude
:heading    Degrees: 0 north (-Z), 90 east (+X)
:pitch      Pitch in degrees (-90 to +90)
:magnitude  Vector length

RETURNS:
A VEC from a heading, pitch and length.

SEE: neologo vector
```

See: [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-from-heading"></a>

### VEC\_FROM\_HEADING - VEC along the facing

```text
USAGE:
VEC_FROM_HEADING :magnitude
:magnitude  Vector length

RETURNS:
Creates vector in turtle's current forward direction.
Uses turtle's heading and pitch.

SEE: neologo vector
```

See: [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-from-up"></a>

### VEC\_FROM\_UP - VEC along the turtle's up

```text
USAGE:
VEC_FROM_UP :magnitude
:magnitude  Vector length

RETURNS:
Creates vector in turtle's current up direction.
Affected by roll. Useful for a Frisbee's spin axis.

SEE: neologo vector
```

See: [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-heading"></a>

### VEC\_HEADING - Extract heading from vector

```text
USAGE:
VEC_HEADING :vec
or :vec.HEADING  (neologo methods)
:vec  Vector

RETURNS:
Its compass heading, 0-360, ignoring Y.
  0=North (-Z), 90=East (+X), 180=South (+Z), 270=West (-X).

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-length"></a>

### VEC\_LENGTH - Get vector magnitude

```text
USAGE:
VEC_LENGTH :vec
or :vec.LENGTH, :vec.MAG  (neologo methods)
:vec  Vector

RETURNS:
Length (magnitude) of the vector.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-lerp"></a>

### VEC\_LERP - Interpolate between vectors

```text
USAGE:
VEC_LERP :vec1 :vec2 :t
or :vec1.LERP :vec2 :t  (neologo methods)
:vec1  Start vector
:vec2  End vector
:t     Interpolation factor (0-1)

RETURNS:
VEC Linear interpolation between two vectors.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-multiply"></a>

### VEC\_MULTIPLY / VEC\_MUL - Part by part

```text
USAGE:
VEC_MULTIPLY :vec1 :vec2
or :vec1.MULTIPLY :vec2  (neologo methods)
:vec1  First vector
:vec2  Second vector

RETURNS:
VEC component-wise product.

EXAMPLES:
  MAKE :v VEC_MUL VEC 1 2 3 VEC 4 5 6  ; [ 4 10 18 ]

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-negate"></a>

### VEC\_NEGATE - Reverse vector direction

```text
USAGE:
VEC_NEGATE :vec
or :vec.NEGATE  (neologo methods)
:vec  Vector

RETURNS:
vector in reverse direction (multiplies by -1).

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-normalize"></a>

### VEC\_NORMALIZE - Get unit vector

```text
USAGE:
VEC_NORMALIZE :vec
or :vec.NORMALIZE  (neologo methods)
:vec  Vector

RETURNS:
Unit vector in same direction (length = 1).

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-pitch"></a>

### VEC\_PITCH - Extract pitch from vector

```text
USAGE:
VEC_PITCH :vec
or :vec.PITCH  (neologo methods)
:vec  Vector

RETURNS:
pitch angle (degrees, -90 to +90) of the vector.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-scale"></a>

### VEC\_SCALE - Scale vector by scalar

```text
USAGE:
VEC_SCALE :vec :scalar
or :vec.SCALE :scalar  (neologo methods)
:vec     Vector
:scalar  Scale factor

RETURNS:
VEC with all components multiplied by scalar.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-subtract"></a>

### VEC\_SUBTRACT - Subtract vectors

```text
USAGE:
VEC_SUBTRACT :vec1 :vec2
or :vec1.SUBTRACT :vec2  (neologo methods)
:vec1  First vector
:vec2  Second vector

RETURNS:
Subtracts vec2 from vec1 component-wise.

SEE: neologo vector
```

See: [neologo methods](#topic-neologo-methods), [neologo vector](#topic-neologo-vector)

<a id="cmd-vec-to"></a>

### VEC\_TO / VEC2 - VEC between two POS

```text
USAGE:
VEC_TO [ :pos1 ] :pos2
or :pos1.VEC_TO :pos2  (neologo methods)
:pos1  (Opt) start; default: the turtle
:pos2  end

RETURNS:
The VEC from :pos1 to :pos2.

EXAMPLES:
  MAKE "p POS 0 64 0
  PRINT :p.VEC_TO POS 3 64 4   ; VEC[ 3 0 4 ]

SEE: VECTOR_TO, neologo vector
```

See: [neologo methods](#topic-neologo-methods), [VECTOR_TO](#cmd-vector-to), [neologo vector](#topic-neologo-vector)

<a id="cmd-vector-to"></a>

### VECTOR\_TO / VECT2 - VEC to a ref

```text
USAGE:
VECTOR_TO | VECT2 [ :from ] :to
:from  (Opt) ref, POS or VEC; default: the turtle
:to    ref, POS or VEC (a VEC is from the turtle)

RETURNS:
VEC from :from to :to.

EXAMPLES:
  PRINT VECT2 "tee1

SEE: world markers
```

See: [world markers](#topic-world-markers)

<a id="cmd-while"></a>

### WHILE - Loop while condition is TRUE

```text
USAGE:
WHILE :condition :body
:condition  TRUE or FALSE, checked before each run
:body       [ list ] of commands to run

ACTION:
Repeats body while condition remains TRUE.

SEE: logo flow
```

See: [logo flow](#topic-logo-flow)

<a id="cmd-word"></a>

### WORD - Concatenate two strings

```text
USAGE:
WORD :a :b
:a  First string/value
:b  Second string/value

RETURNS:
String (concatenated) of two values
  All base Logo types have implicit string representation

EXAMPLES:
  PRINT WORD "hello" "world"  ; helloworld
  PRINT WORD "x=" 42          ; x=42

SEE: logo strings
```

See: [logo strings](#topic-logo-strings)

<a id="cmd-wordp"></a>

### WORDP / WORD? - Check if word

```text
USAGE:
WORDP | WORD? :value
:value  Any value

RETURNS:
TRUE for a word. Numbers and true/false are words;
lists, dictionaries, VEC and POS are not.

EXAMPLES:
  PRINT WORDP "hello"       ; true
  PRINT WORDP 42            ; true
  PRINT WORD? [ 1 2 3 ]     ; false

SEE: logo boolean
```

See: [logo boolean](#topic-logo-boolean)

<a id="cmd-worldtime"></a>

### WORLDTIME - Get Minecraft world time

```text
USAGE:
WORLDTIME

RETURNS:
The world's time in ticks. It keeps counting, 24000
a day. For the time of day, use FORMATTIME or
REMAINDER :t 24000.
  0 = 6:00 AM, 6000 = noon, 12000 = 6:00 PM, 18000 = midnight.

SEE: FORMATTIME, neologo extensions
```

See: [FORMATTIME](#cmd-formattime), [neologo extensions](#topic-neologo-extensions)

