# Marble Physics

How a Marble flies, bounces off blocks and pins, and comes to rest, and the options that
change it. A Marble is one of LogoCraft's three physics entities, with SimpleBall and Frisbee.
It's made for pin boards like the Galton board in `educational/gauss`.

In game: `/lc help world physics` (the options), `/lc help world collision` (its events),
`/lc help MOBSPAWN`, `/lc help MOBPROP`, `/lc help MOBINFO`.

**In the examples** (`config/logocraft/examples`): `educational/gauss` drops marbles
through a Galton board, and `lab/physics` has throwing tests for all three entities.

## Dropping one

```logo
MOBSPAWN "marble "m1 { size 2  jitter 0.1 }
```

With no `velocity` it drops from the turtle. To throw one, give it a velocity, as for a
SimpleBall:

```logo
PUP 30
MOBSPAWN "marble "m1 { velocity VEC_FROM_HEADING 1.0 }
```

## Options

Given to MOBSPAWN in its options DICT. Each key has one place: `drag` at the top level, or
`friction` inside `physics`, is an error.

| Key | Where | Default | What it does |
|---|---|---|---|
| `velocity` | top | none: it drops | a VEC, in blocks per tick |
| `gravity` | top | TRUE | FALSE: it floats, in a straight line |
| `size` | top | 1 | 1 to 4: the marble is a quarter block across, times size |
| `jitter` | top | 0 | 0 to 0.2: a random nudge when it bounces off a pin |
| `maxdist` | top | 300 | blocks from the spawn point before OUT_OF_BOUNDS; 0 never |
| `restitution` | top | 0.7 | share of speed kept in a bounce (0 to 1) |
| `friction` | top | 0.05 | share of speed lost each tick on the ground (0 to 1) |
| `spin` | top | no spin | `{ axis VEC  rate n }`; kept and reported, but doesn't change how it moves |
| `physics` | top | | a DICT of the flight keys below |
| `drag` | physics | 0 | share of speed lost each tick in the air: 0.02 loses 2% |
| `mass` | physics | 0.005 | kept and shown by MOBINFO; nothing uses it |

## Each tick

1. **Gravity** pulls it down 0.05 blocks a tick more (unless `gravity FALSE`), except while it
   rolls.
2. **Drag** (if set) slows it in the air.
3. **Friction** slows it on the ground, and it stops dead below 0.01 blocks a tick.

A bounce too low to leave the ground (under 0.1 blocks a tick, upward) becomes a roll. A
marble that rolls off an edge falls. The marble turns to face where it's going.

## Pins

An end rod, a lightning rod or a chain is a **pin**: the marble bounces off it as off a round
bar, not a flat block. A hit on the side of a pin sends it off at an angle; a hit on top
sends it back up.

- **Jitter** gives each pin bounce a small random nudge, across the pin, never along it. It's
  strongest on the very top of a pin, where a real marble can't balance. With `jitter 0`, a
  marble dropped onto the top of a level pin bounces straight up and down until it stops
  there.
- Jitter changes pin bounces only. Off flat blocks a marble bounces the same way every time.
- A pin lies the way it was placed: a chain along its axis, a rod along the way it faces.

## Hitting things

- **Hitting a block or a pin** fires `ENTITY.MARBLE.COLLISION`, with `type` `pin` for a pin.
  The marble waits there while your handler runs. A rolling marble fires one when it lands,
  not for each block it rolls over.
- **With no handler** it bounces at once: a mirror bounce, keeping `restitution` of its speed,
  off the face it hit, or off the pin's curved surface.
- **With a handler**, the handler can set a new velocity with MOBSETVELOCITY, or scale the
  `bounce` it's given. If it sets none, the marble takes the default bounce when the handler
  ends, or after 5 seconds.
- **Mobs and players** stop it too: it bounces off them. It passes through other marbles,
  SimpleBalls and Frisbees.
- **Five hits in a row on the same pin** stop it: it fires AT_REST there. That's how a marble
  trapped on top of a pin stops.
- **At rest** (still, on the ground, on a pin or in the air) fires `ENTITY.MARBLE.AT_REST`,
  once each time it stops. MOBSETVELOCITY starts it again, so it fires again at the next stop.
- **Too far** (more than `maxdist` from the spawn point) fires `ENTITY.MARBLE.OUT_OF_BOUNDS`,
  once. The marble then stops going sideways and drops where it is.

The data each event carries: `/lc help world collision` and `/lc help world hitdata`. A pin
hit's `normal` is the pin's curved surface, and its `jitter` is the marble's setting.

```logo
ONEVENT "ENTITY.MARBLE.COLLISION "marbleHit

TO marbleHit :data
  IF (GET :data "type) = "pin [ PRINT FORMAT "%s hit a pin" LIST GET :data "entity ]
END
```

## Setting up

MOBPROP sets `velocity`, `gravity`, `drag`, `restitution`, `friction`, `maxdist`, `size` and
`jitter`. `mass` and `spin` are set only by MOBSPAWN. MOBINFO shows them all.

```logo
MOBSPAWN "marble "m1 { size 2 }
MOBPROP "m1 "jitter 0.15
```

A collision handler can use MOBPROP too, for example to lower `restitution` once a marble
reaches the bottom of a board.

## What to expect

Measured in game, on flat ground and on one end rod.

**Throws**, from 2 blocks up. Distances are in blocks. "Lands" is where it first touches the
ground; "bounces" counts its collision events; "stops" is where it comes to rest.

| Throw | Lands | Bounces | Stops |
|---|---|---|---|
| speed 0.5, 30° up | 7 | 5 | 16 |
| speed 1.0, 30° up | 20 | 5 | 42 |
| speed 1.5, 30° up | 42 | 6 | 84 |
| speed 1.0, 30°, `restitution 0.5` | 20 | 3 | 29 |
| speed 1.0, 30°, `restitution 0.9` | 20 | 14 | 103 |
| speed 1.0, 30°, `friction 0.01` | 20 | 5 | 53 |
| speed 1.0, 30°, `friction 0.2` | 20 | 5 | 40 |

**Drops** onto a level end rod from 3 blocks above, size 2, 10 drops each:

| Jitter | Fell ahead | Fell behind | Stayed on the pin | Landed, from the pin |
|---|---|---|---|---|
| 0 | 0 | 0 | 10 | |
| 0.1 | 6 | 4 | 0 | 0.3 to 4.9 blocks |
| 0.2 | 4 | 6 | 0 | 0.7 to 4.9 blocks |

What the tests show:

- **Most of the distance is bouncing.** `restitution` matters most: 29 blocks at 0.5, 103 at
  0.9. Friction slows only the roll after the last bounce: 53 blocks at 0.01, 42 at 0.05,
  40 at 0.2.
- **A thrown marble lands like a SimpleBall** (20 blocks for speed 1.0 at 30°).
- **With no jitter, a marble stays on top of a level pin.** Any jitter knocks it off, about
  as often each way.
- **0.1 scatters about as much as 0.2** here, because on top of a pin the nudge is made up to
  10 times stronger.
- **Marbles go a long way off a pin.** Dropped 3 blocks onto a pin 2 blocks up, they landed up
  to 5 blocks away and rolled about as far again. Leave room around a board.

To run these yourself, or measure your own settings: `lab/physics/marbleTests.logo` in
the examples (`/lc mtHints`).

## Known limits

- **Mass and spin** don't change how a marble moves.
- **Marbles pass through each other.**
- **velocity** must be a VEC; a list is ignored.

## See also

- [SimpleBall physics](simpleball-physics.md)
- [Frisbee physics](frisbee-physics.md)
- [Entity types](entity-types.md)
- [Commands](COMMANDS.md): MOBSPAWN, MOBPROP, MOBINFO, MOBSETVELOCITY, and the
  `world physics`, `world collision` and `world hitdata` topics
