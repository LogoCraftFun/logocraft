# SimpleBall Physics

How a SimpleBall flies, bounces, rolls and comes to rest, and the options that change it. A
SimpleBall is one of LogoCraft's three physics entities, with Frisbee and Marble.

In game: `/lc help world physics` (the options), `/lc help world collision` (its events),
`/lc help MOBSPAWN`, `/lc help MOBPROP`, `/lc help MOBINFO`.

**In the examples** (`config/logocraft/examples`): `advanced/cannon` fires them, and
`demos/golf` and `demos/billiards` hit them; `lab/physics` has throwing tests for all three entities.

## Throwing one

```logo
PUP 30
MOBSPAWN "simpleball "ball1 { velocity VEC_FROM_HEADING 1.0 }
```

It starts at the turtle and flies along the turtle's heading and pitch. The turtle's spot is
the bottom of the ball. `ball` and `simple_ball` work as names too.

## Options

Given to MOBSPAWN in its options DICT. Each key has one place: `drag` at the top level, or
`friction` inside `physics`, is an error.

| Key | Where | Default | What it does |
|---|---|---|---|
| `velocity` | top | none: it drops | a VEC, in blocks per tick |
| `gravity` | top | TRUE | FALSE: it floats, in a straight line |
| `size` | top | 1 | 1 to 4: the ball is 1 block across, times size |
| `maxdist` | top | 300 | blocks from the spawn point before OUT_OF_BOUNDS; 0 never |
| `restitution` | top | 0.7 | share of speed kept in a bounce (0 to 1) |
| `friction` | top | 0.05 | share of speed lost each tick while rolling (0 to 1) |
| `spin` | top | no spin | `{ axis VEC  rate n }`; kept and reported, but doesn't change how it moves |
| `showname` | top | FALSE | TRUE: show its name tag |
| `stepup` | top | 0 | the tallest lip (in blocks) it climbs instead of bouncing back |
| `surfaces` | top | none | a DICT of friction and bounce for each block: [Surfaces](#surfaces) |
| `physics` | top | | a DICT of the flight keys below |
| `drag` | physics | 0 | share of speed lost each tick in the air: 0.02 loses 2% |
| `mass` | physics | 0.046 | used when two SimpleBalls hit each other |

Frisbee's `lift`, `magnus`, their scales and `features` are ignored on a SimpleBall.

## Each tick

In the air:

1. **Gravity** pulls it down 0.05 blocks a tick more (unless `gravity FALSE`).
2. **Drag** (if set) slows it. With no drag it flies a clean arc.

On the ground, it rolls:

1. **No gravity** while it rolls on the floor.
2. **Friction** slows it each tick, and it stops dead below 0.01 blocks a tick.
3. **Off an edge**, it falls again.

The ball turns to face where it's going.

## Hitting things

- **Hitting a block** fires `ENTITY.SIMPLEBALL.COLLISION`. The ball waits there while your
  handler runs.
- **With no handler** it bounces at once: a mirror bounce off the face it hit, keeping
  `restitution` of its speed. That's all of its speed, so each bounce also slows it along the
  ground. When a bounce off the floor would go up less than 0.1 blocks a tick, it rolls
  instead.
- **With a handler**, the handler can set a new velocity with MOBSETVELOCITY, or scale the
  `bounce` it's given. If it sets none, the ball takes the default bounce when the handler
  ends, or after 5 seconds.
- **Rolling along the floor** fires no events. Landing does, and so do walls it rolls into.
- **Another SimpleBall**: the two bounce off each other at once, by their masses, keeping the
  lower of their two `restitution`s. Each gets `ENTITY.SIMPLEBALL.COLLISION` with `type`
  `entity` and its `new_velocity`; a handler can change it with MOBSETVELOCITY.
- **Mobs, players, Frisbees and Marbles**: a SimpleBall passes through them.
- **At rest** (on the ground and still) fires `ENTITY.SIMPLEBALL.AT_REST`. It fires again each
  time the ball stops after a new velocity.
- **With gravity off** it stops once it's slower than 0.01 blocks a tick, and fires AT_REST
  there, in the air. A ball spawned still doesn't fire it until it has moved.
- **Too far** (more than `maxdist` from the spawn point) fires
  `ENTITY.SIMPLEBALL.OUT_OF_BOUNDS`, once. The ball then stops going sideways and drops where
  it is.

- **A lip no taller than `stepup`**: a ball moving into its side goes up onto it and keeps
  going, if it's fast enough to climb that high. It loses the speed the climb takes and fires no
  event. Stairs take it up a whole block. A slower ball bounces back as usual.
- **A lip lower than the ball's middle** (a slab edge, or a block whose top is level with the
  ball's middle) counts as a wall: the ball bounces back with a `wall` COLLISION, or steps up
  under the `stepup` rule. Lips under 0.15 blocks (carpet, one snow layer) are rolled over.

The data each event carries: `/lc help world collision` and `/lc help world hitdata`.

```logo
ONEVENT "ENTITY.SIMPLEBALL.AT_REST "ballStopped

TO ballStopped :data
  PRINT FORMAT "%s stopped at %s" LIST GET :data "entity GET :data "position
END
```

## Surfaces

`surfaces` gives each kind of block its own `friction` and `bounce`. A key is a block name, a
block tag with `#`, or `default`:

```logo
MAKE :surfaces {
  "minecraft:moss_block" { friction 0.08 , bounce VEC 1 0.7 1 } ,
  "#minecraft:wool" { friction 0.15 , bounce VEC 0.8 0.5 0.8 } ,
  "minecraft:sand" { friction 0.6 , bounce VEC 0.3 0.3 0.3 } ,
  "default" { bounce VEC 0.4 0.3 0.4 }
}
MOBSPAWN "simpleball "golfball { restitution 0.8 , stepup 1 , surfaces :surfaces }
```

- **friction** is used while the ball rolls on that block, in place of its own `friction`.
- **bounce** scales the default bounce: (along, into, along) the face it hit. The middle
  number scales the speed coming off the face, the outer two the speed along it. On a floor
  that's y up; on a wall it's the speed back off the wall. Give the outer two the same value.
- **Which entry**: the block's name, then the first of its tags in the table, then `default`.
  With none, the ball's own `restitution` and `friction` stand.
- **A handler** gets the scaled bounce as `bounce`. If it sets no velocity, the ball takes it,
  so the handler can just play sounds or show particles.
- **MOBPROP "golfball "surfaces :table** swaps it; `{ }` clears it. MOBINFO shows it.

## Setting up a throw

A ball spawned with no `velocity` drops to the ground and waits. Set it up with MOBPROP, then
throw it with MOBSETVELOCITY:

```logo
MOBSPAWN "simpleball "ball1 { restitution 0.9 }
MOBPROP "ball1 "friction 0.2       ; rough ground
MOBSETVELOCITY "ball1 VEC_FROM_HEADING 1.0
```

MOBPROP sets `velocity`, `gravity`, `drag`, `restitution`, `friction`, `maxdist` and `size`.
`mass` and `spin` are set only by MOBSPAWN. MOBINFO shows them all.

A collision handler can use MOBPROP too, to change the ball when it lands, for example
`friction` for the ground it hit.

## What to expect

Measured in game: throws on flat ground, from 2 blocks up. Distances are in blocks. "Lands" is
where it first touches the ground; "bounces" counts the landings before it rolls; "stops" is
where it comes to rest.

| Throw | Lands | Bounces | Stops |
|---|---|---|---|
| speed 0.5, 30° up | 7 | 6 | 17 |
| speed 1.0, 30° up | 21 | 8 | 45 |
| speed 1.5, 30° up | 42 | 8 | 87 |
| speed 1.0, 60° up | 18 | 7 | 36 |
| speed 1.0, 30°, `restitution 0.5` | 21 | 4 | 29 |
| speed 1.0, 30°, `restitution 0.9` | 21 | 28 | 124 |
| speed 1.0, 30°, `friction 0.01` | 21 | 8 | 48 |
| speed 1.0, 30°, `friction 0.2` | 21 | 8 | 44 |
| speed 1.0, 30°, `drag 0.02` | 16 | 5 | 24 |
| speed 1.0, 30°, `drag 0.05` | 11 | 4 | 14 |

What the throws show:

- **Most of the speed goes in the bounces.** Each bounce keeps `restitution` of all its speed,
  so by the time it rolls the ball is slow. That's why `friction` barely changes where it stops
  (45 blocks at 0.05, 48 at 0.01, 44 at 0.2), and `restitution` changes it a lot (29 blocks
  at 0.5, 124 at 0.9).
- **Bounces and the roll carry it about as far again as it flew**, at the default restitution.
- **Drag shortens the flight and the bounces both.** At 0.05 it stops only 2 blocks past where
  it first lands.
- **30° goes farther than 60°** at the same speed.
- **Throws are repeatable.** The same launch always lands at the same spot (21 blocks for speed
  1.0 at 30°).

To run these throws yourself, or measure your own settings:
`lab/physics/ballTests.logo` in the examples (`/lc btHints`).

## Known limits

- **Spin** doesn't change how a SimpleBall moves; it's only kept and reported in events.
- **Mobs and players** don't stop it: a SimpleBall only hits blocks and other SimpleBalls.
- **velocity** must be a VEC; a list is ignored.
- **spin** needs both `axis` and `rate`; with only one, the ball doesn't spin.

## See also

- [Frisbee physics](frisbee-physics.md)
- [Marble physics](marble-physics.md)
- [Entity types](entity-types.md)
- [Commands](COMMANDS.md): MOBSPAWN, MOBPROP, MOBINFO, MOBSETVELOCITY, and the
  `world physics`, `world collision` and `world hitdata` topics
