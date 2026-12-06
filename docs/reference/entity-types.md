# Entity Types

What MOBSPAWN can spawn: LogoCraft's three physics entities, and some of Minecraft's own.

In game: `/lc help world spawn`, `/lc help MOBSPAWN`, `/lc help world physics`,
`/lc help world collision`.

**In the examples** (`config/logocraft/examples`): `lab/physics/mobTests.logo` spawns
and throws any type you name (`/lc mbHints`). `advanced/cannon`, `demos/golf`, `demos/billiards`, `demos/frisbee`
and `educational/gauss` use them in games.

## LogoCraft's entities

For anything that flies, bounces or rolls, use one of these. LogoCraft moves them, so they
follow the options you give them, fire events you can handle, and bounce the way your handler
says.

| Type | Aliases | What it is | Made for |
|---|---|---|---|
| `simpleball` | `simple_ball`, `ball` | a ball, 1 to 4 blocks across | throws, bounces, golf, billiards |
| `marble` | | a small ball that bounces off pins | pin boards, like the Galton board |
| `frisbee` | `disc` | a spinning disc with lift | throws that glide and curve |

```logo
PUP 30
MOBSPAWN "ball "b1 { velocity VEC_FROM_HEADING 1.0 }
```

Each one has its own page, with its options and what to expect, measured in game:

- [SimpleBall physics](simpleball-physics.md)
- [Marble physics](marble-physics.md)
- [Frisbee physics](frisbee-physics.md)

Events: `ENTITY.COLLISION`, `ENTITY.AT_REST` and `ENTITY.OUT_OF_BOUNDS`, with `.SIMPLEBALL`,
`.MARBLE` or `.FRISBEE` on the end.

## Minecraft's entities

| Kind | Types |
|---|---|
| Animals and mobs | `slime`, `pig`, `chicken`, `cow`, `sheep`, `zombie`, `skeleton` |
| Thrown things | `arrow`, `snowball`, `egg`, `enderpearl` (`ender_pearl`), `potion` (`throwable_potion`), `xp_bottle` (`experience_bottle`), `trident` |
| Others | `falling_block`, `tnt`, `boat`, `item` |

Minecraft moves these, with its own gravity and air drag for each kind, so they don't follow
LogoCraft's physics options. They're for fun more than for measuring.

- **Options**: `velocity`, `gravity`, `noai` and `invulnerable` (see `/lc help world spawn`).
  `size` works on a slime. The physics options (`restitution`, `friction`, `physics` and so
  on) do nothing here.
- **Animals and mobs** spawn invulnerable, with their AI on, and don't despawn. With AI on
  they walk about after they land. `{ noai TRUE }` turns off their AI, and their gravity
  and velocity with it: a slime thrown with `noai TRUE` stayed in the air where it spawned,
  and fired no events.
- **Events**: only `ENTITY.MOB.COLLISION`, when one lands, hits a wall or hits the ceiling.
  Minecraft doesn't say which face it hit, so LogoCraft looks with a short ray. If that finds
  nothing, `block` is `minecraft:air`. There's no bounce to set: Minecraft decides how it
  moves on.
  - A slime with its AI on hops about after it lands, and every hop's landing fires an event:
    a thrown slime fired 10 in 12 seconds.
  - A `falling_block` fires none: it turns into a block as it lands.
- **A falling block that has landed stays in MOBLIST**, though it's now a block. MOBPOS gives
  where it landed, and its name stays taken until MOBREMOVE (Gogs #18).

```logo
ONEVENT "ENTITY.MOB.COLLISION "landed

TO landed :data
  PRINT FORMAT "%s landed on %s" LIST GET :data "entity GET :data "block
END
```

```logo
PUP 45
MOBSPAWN "pig "p1 { velocity VEC_FROM_HEADING 1.2 }
```

## Ideas

- **Flying animals**: throw a pig, a cow or a sheep with a velocity.
- **Slimes** in different sizes: `{ size 4 }`.
- **A race**: spawn a SimpleBall, a Frisbee and a snowball side by side at the same speed and
  see which goes furthest.
- **Fireworks**: a COLLISION handler can spawn particles or play a sound where a mob lands
  (`/lc help world particles`, `/lc help world sound`).
- **TNT** blows up after a few seconds and breaks blocks. Try it in a test world.
- **Dice**: a `falling_block` flies, lands and turns into a sand block where it lands. It's
  always sand for now, and nothing tells your code it has landed. Rolling dice is on the
  roadmap.

## See also

- [Commands](COMMANDS.md): MOBSPAWN, MOBPROP, MOBINFO, MOBLIST, MOBREMOVE, and the
  `world spawn`, `world collision` and `world hitdata` topics
