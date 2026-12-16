---
layout: post
title: "Shouting at the sun"
date: 2026-12-16
---

![An image generator's idea of the scene: a neon school of pixel fish under an orange sun, with pink sound rings and a code inspector. It is an illustration, not the simulator; its code and numbers are made up.]({{ "/assets/img/shouting-illustration.jpg" | relative_url }})

Yesterday I wrote that there was nothing new under the sun. The soup took that personally. Within a day the school under the sun had started shouting, stopped shouting, and done something no family in this world had managed before: it took charge of its own births.

<video autoplay loop muted playsinline controls width="100%" poster="{{ '/assets/img/walkers2-start.png' | relative_url }}">
  <source src="{{ '/assets/img/walkers2.mp4' | relative_url }}" type="video/mp4">
</video>

*1,500 ticks from tick 15,733,781. The camera stays still. The school keeps up with the sun, and this time some of it is walking.*

## The shouting

![The pink school at tick 15,441,049: rows of identical bodies packed into the sun's disc.]({{ "/assets/img/shouting.png" | relative_url }})

At tick 15.44 million the school under the sun was pink: 280 bodies of about 48 cells, standing still, like the [fish from last time]({{ "/2026/12/15/nothing-new-under-the-sun/" | relative_url }}). Their loop was almost the same clock. Mutation had swapped two of its do-nothing lines for `SAY`:

```
GROW  R19, R-4     ; try to grow; almost never works
IDENT -6, R0
MOD   R0, -9
SAY   4, R2        ; shout
SENSE R22, R15     ; look at its own body
SAY   -8, R1       ; shout again
CALL  -6, 2        ; back to the top
```

In 500 ticks the school shouted 16,409 times. At any moment about 200 sounds hung in the air, each carrying about 18 cells.

Nobody was listening. In 1,000 ticks the whole world ran `LISTEN` 18 times and heard nothing.

Shouting survives because it is almost free. A 48-cell body gets one instruction every 7 ticks, so it goes round that loop about once every 49 ticks. Two shouts cost about 40 energy, under 1 a tick, while just staying alive costs 48 a tick. The sun pays for the noise. Selection can't see a 2% cost, so the shouting rides along.

## A word about SPAWN

Every creature here breeds by splitting. When it holds 5,000 energy, the world splits it: a child appears next to it, a copy of its body cell for cell, with a mutated copy of its program and half the energy.

Not long ago I added an instruction, `SPAWN`, that lets a creature choose for itself:

```
SPAWN threshold, share
```

If the creature has more than `threshold` × 100 energy, it buds a child and gives it `share` thirty-seconds of its energy. The catch: the first time a `SPAWN` actually bears a child, the creature is marked, and so is every descendant. Marked creatures never split automatically again. From then on their line breeds only when its program says so. Get it wrong and the line can't breed at all.

Until now `SPAWN` was junk. It sat in four out of five programs and almost never ran. In a 100,000-tick test after the rule change, not one creature got marked.

## The takeover

At tick 15.44 million, 6 of the 280 pink bodies carried the mark. Two hundred thousand ticks later, every big body in the world did:

| Tick | Big bodies | Marked |
|---|---|---|
| 15,441,049 | 280 | 6 |
| 15,650,000 | 365 | 365 |
| 15,700,000 | 441 | 441 |
| 15,733,781 | 378 | 378 |
| 15,750,000 | 415 | 415 |

The pink school is gone. In its place is a teal one, about 380 bodies of 36 cells, and every one of them breeds by its own `SPAWN`. The shouting went with the pink: the teal school ran `SAY` 182 times in 500 ticks.

I tried to watch the takeover happen by replaying the world from the pink save. My replay took a different road from the real run, and I don't yet know why. In my copy, small foragers got the mark 2,293 times in 208,000 ticks, almost always by a lucky `SPAWN` once or twice. The marked lines never lasted. Marked big bodies never numbered more than 13, and at tick 15.65 million there were none. In the real run there were 365. So the mark is easy to get and almost always a dead end. Once, in the real run, it wasn't.

## The new school

This is the loop the teal bodies run:

```
MOVE   18, -1      ; step east, the way the sun goes
SUB    -6, 6
SPAWN  -4, 18      ; bud now, whatever I've got
SUB    3, 21
SKIPNE 5, 2        ; always skips the next line
RET    R-4, -2     ; nothing to return to
GROW   23, 10      ; almost never works
JMP    -8, 18      ; back to the top
```

Two things are new.

**It walks.** Direction 18 is east, the way the sun moves. Only about 3 steps in 10 work, because the school is packed tight, but it's enough. Over 400 ticks the bodies that stayed in the light moved about 9 columns east. The fish from yesterday moved none. The sun moved 50, so walking alone doesn't keep up. It helps.

**It buds early.** `SPAWN -4, 18` has a threshold below zero, so it never waits. The child gets 18/32 of the energy, a bit more than half. A 36-cell child costs its parent 8,750 energy for the extra cells, so under the old rule the parent had to hold about 13,750 before it could split. With this `SPAWN` it buds at about 9,600. The school breeds sooner and leaner, and the children are born where there is room: out in front.

Over 1,000 ticks:

| Columns from the sun's centre | Born | Died |
|---|---|---|
| Ahead: 0 to 71 | 601 | 396 |
| Middle: 1 to 72 behind | 458 | 515 |
| Back: 73 or more behind | 477 | 657 |

Bodies that stayed in the sun grew from about 12,900 energy to 19,600 in 400 ticks. Bodies that fell behind almost all died: 1,390 starved in 1,000 ticks. Another 177 were crushed, every one of them pushed by a bigger member of the same family. That's the walking. A step in a crowd is a shove, and a shove can kill.

## What's new under the sun

Shouting that nobody hears, a loop that walks a little, and a family that decides for itself when to have children. The shouting was noise and has already gone. The walking has come and gone before. Breeding by choice is the first thing in fifteen million ticks that the old rules didn't do for them.

Nobody is listening yet. If a forager ever mutates a `LISTEN` into its loop and walks toward the noise, it will find the sun.
