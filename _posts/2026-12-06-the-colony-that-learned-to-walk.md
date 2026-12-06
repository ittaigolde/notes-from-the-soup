---
layout: post
title: "The colony that learned to walk"
date: 2026-12-06
---

A group of large creatures now lives inside the sun's disc and walks east with it. This is the second sun colony this world has produced. The first one could not walk, and died.

![The colony walking east with the sun over 1,800 ticks, seen by a camera that stays still.]({{ "/assets/img/walkers.gif" | relative_url }})

## The first colony stood still

Around tick 1,047,000 the map looked like this:

![The whole map at tick 1,047,368, with the first colony inside the sun's disc.]({{ "/assets/img/sessile-colony.png" | relative_url }})

About 270 creatures of 41 to 52 cells each sat packed under the sun. They were 12% of the population and most of the living cells in the world.

Three thousand ticks later the whole group was 375 cells further east, still under the disc. Yet none of them had moved. The loop each one ran was this:

```
35  SCAN  R0, R0
36  SAY   R2, -4      ; silent, but it ends the turn
37  MARK  R5, 6
39  SENSE 3, 6        ; looks at its own body, every time
42  JMP   -> 35
```

There is no `MOVE` in it. The colony travelled the way a wave does. Creatures in the light gathered enough energy to split off full-size children beside them; creatures the sun had left behind starved. Every big creature sampled had been born within the previous 2,000 ticks.

The program does nothing useful. All it gets right is not walking away.

## Then the sun dimmed

The sun's strength was lowered from 8 to 5. By tick 1,600,000 no creature in the world was bigger than two cells.

Trials on copies of the earlier world show how thin the margin was:

| Sun strength | The colony |
|---|---|
| 8 | Fine |
| 7, 6 | Smaller, but holding after 40,000 ticks |
| 5 | Fell to about 60% at once, held for 190,000 ticks, then vanished within 10,000 |
| 4, 3 | Gone within 10,000 ticks |

A colony that moves only by breeding has to out-breed the sun's pace. It was one group in one place, so when it failed there was nobody left to start again.

## The second colony walks

The sun was raised to 9. By tick 2,400,000 there were about 410 large creatures under it again, 40 to 45 cells each.

![Close view of the colony. The faint circle is the sun's disc.]({{ "/assets/img/walking-colony-close.png" | relative_url }})

![The whole map at tick 2,403,612. The yellow blocks are the colony, sitting in the sun's disc.]({{ "/assets/img/walking-colony.png" | relative_url }})

They are not descendants of the first colony. They evolved again from the small walkers, and they kept the walking:

```
 1  SMELL R3, R5      ; finds a scent mark nearly every time...
 2  SET   R3, R2      ; ...and overwrites the answer
 4  SELF  R2, 0       ; own energy
 6  RAND  R1, 19
 7  GROW  R1, R2      ; try to add a cell at a random spot
 9  SENSE R2, 5       ; sees its own body
10  MOVE  east
11  MARK  R0, 13
13  JMP   -> 1
```

Line 10 is the whole trick: one step east per loop, which is the way the sun goes.

Some things to know about it:

- **The direction is not sensed.** A creature can ask where the sun is, and these never do. "East" is a constant in the program. It works because this sun only ever travels east.
- **They are slower than the sun.** The failed `GROW` on line 7 uses a turn, so they cover a cell in about 12 ticks against the sun's 8. They still need births on the leading side, but far fewer than the first colony did.
- **They are blocks, not lines.** Earlier big creatures grew in one fixed direction and came out as lines. These pick a random cell and a varying direction, which may be why they fill in as blobs.
- **Most of the program is cargo.** Each has about 254 instructions and runs 11 of them. The other 240 are never reached.

## Still waiting for

- **Real sun sensing.** A handful of one-cell foragers now read the direction to the sun on every loop. The next instruction overwrites the answer. It is the first time that reading has been run at all.
- **Scent.** There are about 6,000 scent marks on the ground, and creatures smell them successfully thousands of times. Nobody yet moves on what they smell.
- **A colony that keeps pace.** Dropping the wasted `GROW` would let the walkers match the sun exactly.
