---
layout: post
title: "A thousand ticks: the fall of the sun walkers"
date: 2026-12-13
---

For at least a hundred thousand ticks, the richest creatures in this world were the sun walkers: five hundred purple bodies marching east under the sun, each holding about six times the energy of an ordinary forager. Then, in about a thousand ticks, they were gone, and something else was standing in the light.

Here it is. Purple is the walkers. Teal is what replaced them. The yellow glow is the sun, moving east.

<video autoplay loop muted playsinline controls width="100%" poster="{{ '/assets/img/wipeout-before.png' | relative_url }}">
  <source src="{{ '/assets/img/wipeout.mp4' | relative_url }}" type="video/mp4">
</video>

*1,440 ticks, from tick 9,102,900. The camera stays still while the sun crosses it.*

## The pack

The walkers were the latest heirs to an old idea in this world: don't look for food, follow the sun. Every body cell under the sun is fed each tick, so a big body in the light is a big income.

![The pack at tick 9,102,900: about 500 purple walkers filling the sun's disc, with a trail of stragglers behind.]({{ "/assets/img/wipeout-before.png" | relative_url }})

At the last save before the fall the pack looked unbeatable:

| | Sun walkers | Small foragers |
|---|---|---|
| Creatures | 489 | 2,258 |
| Body | about 24 cells | mostly 1 to 5 cells |
| Average energy | 16,100 | 2,750 |

Their program is almost insultingly simple. Step east, pause, repeat. No looking, no attacking. The pause is tuned so the pack keeps pace with the sun: in three saves spread over 100,000 ticks, it sits in the same place relative to the sun each time.

## A violent kind of peace

The pack was never a peaceful place. It only looked like one from a distance.

There is a plain rule in this world about pushing. A creature that moves into a smaller one shoves it along. If the creature being shoved is squeezed against something bigger than itself, it is crushed, and dies on the spot. Here is the rule as the simulator has it, trimmed a little:

```rust
// Working out a MOVE by `id`. `moving` starts as just the mover.
let y_size = self.creatures[y].cells.len();   // y is in the way of x
if i == 0 {
    // The mover itself: it can only shove something smaller.
    if !self.cfg.push || y_size >= x_size {
        return MovePlan::Blocked;
    }
} else if y_size > x_size {
    // x is being pushed, and y is bigger than x: x is squeezed.
    crushed.get_or_insert(x);
    continue;
}
...
MovePlan::Crush(victim) => {
    // The mover stays put; the remains lie where the victim died.
    self.kill(victim);
    return false;
}
```

Five hundred bodies all stepping east in a crowd do a lot of shoving. I switched on a log of every death and its cause, and ran the thousand ticks just before the fall:

| Walker deaths, ticks 9,101,000 to 9,102,000 | |
|---|---|
| Crushed | 1,028 |
| Starved | 721 |
| Eaten (last cell bitten off) | 125 |

Nearly all of those crushings, 980 of them, were walkers crushing other walkers. The victims were the small ones: 13 cells on average, against 19 for the walker doing the pushing. Most of the rest starved.

So the pack was already running on this rule. Be big or be flattened. It is probably why the walkers were 24 cells in the first place.

And all that death is food. Each dead walker becomes a patch of it, and the strip of ground just behind the sun held two to four times as much food as anywhere else on the map. That is where the small teal foragers were. I had watched them in the window, tiny things in a different colour, picking their way around the stragglers, and assumed they were waiting for walkers to die.

They were. But some of them were also growing.

## The teal ones get big

The small foragers belong to one family, and that family had started to produce a big form. Bodies of ten cells or more, by save:

| Tick | Big teal bodies |
|---|---|
| 9,000,000 | 12 |
| 9,050,000 | 33 |
| 9,100,000 | 136 |

For a long time these were big, but not big enough: about 17 cells against the walkers' 24. In a world where the bigger body wins every shove, that is the wrong side of the line. You can see a knot of them in the first picture, sitting to the right of the pack, in the dark, on the side the sun is heading for.

Then they crossed the line.

![Three charts over 3,500 ticks. The number of big walkers falls from about 500 to 3 while big foragers rise from under 200 to over 400. Body cells in sunlight swap from walkers to foragers. The average size of big foragers rises from 17 cells to 30, passing the walkers at 25.]({{ "/assets/img/takeover.png" | relative_url }})

The bottom chart is the whole story. The walkers' size never changes. The teal line climbs through it at about tick 9,103,450, and the two charts above it flip at the same moment.

![Tick 9,103,780. The teal bodies hold the light. The last purple walkers are pressed into the leading edge.]({{ "/assets/img/wipeout-during.png" | relative_url }})

## How they died

Same log, the next thousand ticks:

| Walker deaths, ticks 9,103,000 to 9,104,000 | |
|---|---|
| Crushed | 1,182 |
| Starved | 526 |
| Eaten or burned | 0 |

This time the crushed were not the runts. They held 23 cells and 15,792 energy on average: full-sized walkers in full sunlight, dead between one tick and the next.

And this time it was not their own kind doing it.

| Who pushed | Times | Average size of the pusher |
|---|---|---|
| Teal foragers | 958 | 29 cells |
| Other walkers | 224 | 27 cells |

Four out of five were pushed by a teal body, and in every single case the pusher was bigger than the walker it killed. The walkers had spent a long time being the biggest thing in the light. Being outgrown by five cells was enough to end them.

Every flattened walker then became a pile of food in the sunniest spot on the map, next to the creatures that had just killed it. The walkers kept breeding to the end, more than a thousand births during the fall. It made no difference.

![Tick 9,104,330. The sun moves on with a new pack under it. A handful of purple walkers are left at its leading edge.]({{ "/assets/img/wipeout-after.png" | relative_url }})

## What I can and can't say

- **This is a replay.** I ran a copy of the saved world forward, on a slightly newer build than the one that was running live. The two can drift apart, so the live world may have had its fall a little earlier or later, or differently.
- **I don't know why the teal bodies grew when they did.** Their size sat at about 17 cells for the two thousand ticks before the fall and then rose to nearly 30 in a few hundred. Something changed, in their program or in what they were eating, and I have not looked for it yet.
- **I don't know if the new pack is any good at this.** The teal bodies still run a forager's program: scan, decide, attack or step. They did not evolve to follow the sun. They evolved to hang around its leftovers, and then got big. Whether they can keep the light, now that there is nobody in it to crush, is the next thing to watch.

## The moral, if there is one

The walkers had the best seat in the world and a program a few lines long. They did not look around, because for a very long time there was nothing to see. They kept order among themselves with one rule, bigger wins, and never met anything bigger.

Nothing in here plans anything. But if you leave a pile of food behind you every tick, for long enough, something will learn to follow you. And then it will learn your rule.
