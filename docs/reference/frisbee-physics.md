# Frisbee Physics

How a Frisbee flies, bounces and comes to rest, and the options that change it. A Frisbee
is one of LogoCraft's three physics entities, with SimpleBall and Marble.

In game: `/lc help world physics` (the options), `/lc help world collision` (its events),
`/lc help MOBSPAWN`, `/lc help MOBPROP`, `/lc help MOBINFO`.

**In the examples** (`config/logocraft/examples`): `demos/frisbee` sets one up and
flings it, and `lab/physics` has throwing tests for all three entities.

## Throwing one

```logo
PUP 20
ROLLRIGHT 30
MOBSPAWN "frisbee "disc1 {
  velocity VEC_FROM_HEADING 1.2
  spin { axis VEC_FROM_UP 1  rate 0.6 }
  features { lift TRUE  magnus TRUE  precession TRUE }
}
```

It starts at the turtle and flies along the turtle's heading and pitch. Its spin axis is the
turtle's up direction, so rolling the turtle tilts the disc.

## Options

Given to MOBSPAWN in its options DICT. Each key has one place: a flight key at the top level,
or `friction` inside `physics`, is an error.

| Key | Where | Default | What it does |
|---|---|---|---|
| `velocity` | top | none: it drops | a VEC, in blocks per tick |
| `gravity` | top | TRUE | FALSE: no gravity |
| `size` | top | 1 | 1 to 4: the disc is 0.5 blocks across and 0.125 thick, times size |
| `maxdist` | top | 300 | blocks from the spawn point before OUT_OF_BOUNDS; 0 never |
| `restitution` | top | 0.7 | share of speed kept in a bounce (0 to 1) |
| `friction` | top | 0.05 | share of sideways speed lost each tick on the ground (0 to 1) |
| `spin` | top | no spin | `{ axis VEC  rate n }`, both needed; rate in radians per tick |
| `physics` | top | | a DICT of the flight keys below |
| `features` | top | all FALSE | `{ lift  magnus  precession }`, each TRUE or FALSE |
| `drag` | physics | 0.08 | slowdown in flight |
| `lift` | physics | 0.15 | lift strength (with `features lift`) |
| `liftscale` | physics | 0.01 | a second multiplier on lift |
| `magnus` | physics | 0.10 | Magnus strength (with `features magnus`) |
| `magnusscale` | physics | 0.005 | a second multiplier on Magnus |
| `mass` | physics | 0.175 | kept and shown by MOBINFO; flight doesn't use it |

A negative spin rate spins the other way: the axis is flipped and the rate made positive.

## Each tick in flight

1. **Gravity** pulls it down (unless `gravity FALSE`).
2. **Drag** slows it a little. At the default 0.08 it loses under 2% of its speed a second.
3. **Lift** (if on, and spinning) pushes it at right angles to the way it's going and to its
   spin axis. Faster flight and faster spin push harder.
4. **Magnus** (if on, and spinning) pushes it the other way from lift: the curve.
5. **Precession** (if on, and spinning) tips the spin axis a little each tick. A fast spin
   tips less.
6. **Spin** slows: each tick it keeps `spindecay` of its rate (default 0.95). At 0.95 the
   spin is a third of its start after 1 second, and gone after about 4.

The disc turns to face where it's going.

## Hitting things

- **Hitting a block or an entity** fires `ENTITY.FRISBEE.COLLISION`. The disc waits there
  while your handler runs.
- **With no handler** it bounces at once: a mirror bounce off the face it hit, keeping
  `restitution` of its speed.
- **With a handler**, the handler can set a new velocity with MOBSETVELOCITY, or scale the
  `bounce` it's given. If it sets none, the disc takes the default bounce when the handler
  ends, or after 5 seconds.
- **On the ground** it slides: `friction` slows it each tick, and it stops dead below 0.01
  blocks a tick. Drag is for flight only; lift and Magnus keep pushing while it still spins.
- **At rest** (on the ground, slower than 0.001 a tick) fires `ENTITY.FRISBEE.AT_REST`, once
  each time it stops. MOBSETVELOCITY starts it again, so it fires again at the next stop.
- **Too far** (more than `maxdist` from the spawn point) fires
  `ENTITY.FRISBEE.OUT_OF_BOUNDS`, once. The disc keeps flying.

The data each event carries: `/lc help world collision` and `/lc help world hitdata`.

```logo
ONEVENT "ENTITY.FRISBEE.OUT_OF_BOUNDS "frisbeeGone

TO frisbeeGone :data
  PRINT FORMAT "%s went out of bounds, %.0f blocks out" LIST GET :data "entity GET :data "distance
END
```

## Setting up a throw

A disc spawned with no `velocity` drops to the ground and waits. Set it up with MOBPROP, then
throw it with MOBSETVELOCITY:

```logo
MOBSPAWN "frisbee "disc1 { spin { axis VEC_FROM_UP 1  rate 0.6 } }
MOBPROP "disc1 "spindecay 0.99     ; keep 99% of the spin each tick
MOBPROP "disc1 "friction 0.3       ; rough ground
MOBSETVELOCITY "disc1 VEC_FROM_HEADING 1.2
```

MOBPROP sets `velocity`, `gravity`, `drag`, `restitution`, `friction`, `maxdist`, `size` and
`spindecay`. Lift, Magnus, their scales, the features and the spin are set only by MOBSPAWN.
MOBINFO shows them all.

A collision handler can use MOBPROP too, to change the disc when it lands, for example
`friction` for the ground it hit.

## What to expect

At the defaults, lift and Magnus are weak: a disc flies much like a plain throw with light
drag, and barely curves. A stronger set makes the curve easy to see:

```logo
MAKE :phys { mass 0.175  drag 0.08  lift 0.25  liftscale 0.2  magnus 0.20  magnusscale 0.4 }
MAKE :feat { lift TRUE  magnus TRUE  precession TRUE }
MAKE :spin { axis VEC_FROM_UP 1  rate 0.5 }
MAKE :v VEC_FROM_HEADING 1.2
MOBSPAWN "frisbee "disc1 { velocity :v  spin :spin  physics :phys  features :feat }
```

Measured in game: throws on flat ground, from 2 blocks up, 15° up, with a flat disc. Each
cell is the distance in blocks, then how far it drifted sideways. "Lands" is where it first
touches the ground; "stops" is where it comes to rest after sliding.

| Speed | Spin | Default: lands | Default: stops | Stronger: lands | Stronger: stops |
|---|---|---|---|---|---|
| 0.7 | 0.5 | 9, 0 | 20, 0.1 right | 9, 1.2 left | 19, 5.1 left |
| 1.2 | 0.5 | 20, 0.1 right | 40, 0.3 right | 20, 1.5 left | 40, 5.8 left |
| 2.0 | 0.5 | 44, 0.5 right | 87, 1.3 right | 44, 3.5 right | 88, 8.0 right |
| 1.2 | 0.3 | 20, 0.1 right | 40, 0.2 right | 20, 0.9 left | 40, 3.5 left |
| 1.2 | 0.9 | 20, 0.2 right | 40, 0.5 right | 20, 2.6 left | 40, 10.2 left |
| 1.2 | -0.5 | 20, 0.1 left | 40, 0.3 left | 20, 1.5 right | 40, 5.8 right |

What the throws show:

- **The stronger set curves; it doesn't fly farther.** Distances are the same in both sets.
- **Most of the curve shows in the slide.** At speed 1.2 the stronger set lands 1.5 blocks
  left and stops almost 6 blocks left: lift and Magnus keep pushing while it slides and spins.
- **More spin, more curve.** At speed 1.2, spin 0.9 curves about three times as much as 0.3.
- **A negative spin curves the other way**, by the same amount.
- **A fast throw curves the other way.** Lift and Magnus push opposite ways, and lift grows
  faster with speed. With the stronger set Magnus wins below about speed 1.6 (it curves left),
  and lift wins above it (right). At the defaults lift always wins, so it drifts right.
- **A disc slides about as far again as it flew** on the default `friction` 0.05.

To run these throws yourself, or measure your own settings:
`lab/physics/frisbeeTests.logo` in the examples (`/lc ftHints`).

## Known limits

- **Lift pushes sideways for a flat disc.** Lift is at right angles to the spin axis, so with
  the axis straight up (a flat disc) it pushes left or right, not up. It pushes up only when
  the axis lies sideways (a disc on its edge). Magnus, for a flat disc, pushes the other way
  from lift, so with both on they partly cancel.
- **Mass** isn't used in flight.
- **velocity** must be a VEC; a list is ignored.
- **spin** needs both `axis` and `rate`; with only one, the disc doesn't spin.

## See also

- [SimpleBall physics](simpleball-physics.md)
- [Marble physics](marble-physics.md)
- [Entity types](entity-types.md)
- [Commands](COMMANDS.md): MOBSPAWN, MOBPROP, MOBINFO, MOBSETVELOCITY, VEC_FROM_UP, and the
  `world physics`, `world collision` and `world hitdata` topics
