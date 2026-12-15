---
layout: post
title: "Nothing new under the sun"
date: 2026-12-15
---

Fourteen million ticks in, I went looking for something new. Cooperation, maybe, or a cleverer way of finding food. What I found instead was something I had already written about, twice.

Under the sun there is a school of identical fish. Nearly three hundred of them, each 53 cells, all the same shape, all facing the same way. The school keeps pace with the sun as it crosses the map. Not one of them moves.

<video autoplay loop muted playsinline controls width="100%" poster="{{ '/assets/img/school-start.png' | relative_url }}">
  <source src="{{ '/assets/img/school.mp4' | relative_url }}" type="video/mp4">
</video>

*1,500 ticks from tick 14,100,000. The camera stays still. The school slides right with the sun.*

## The school

![The school at tick 14,100,000: rows of identical teal bodies packed into the sun's disc.]({{ "/assets/img/school.png" | relative_url }})

These are the descendants of the teal family that [crushed the sun walkers]({{ "/2026/12/13/a-thousand-ticks/" | relative_url }}) at tick 9.1 million. Five million ticks later the teal family is the only family left in the world, and its big members have settled the question of how to live in the light by giving up on walking altogether.

Here is the whole of what one of them does, over and over:

```
1  GROW  R18, -6     ; try to grow a cell. It never works, but it ends the turn
2  MOD   5, R7
3  SET   0, R0
4  RAND  23, R8
5  SKIPNE 19, R3     ; always skips the next line
7  CALL  -6          ; back to line 1
```

Nothing in it looks at the world. It is a clock. Every turn it tries to grow, fails, and pays 5 energy for the attempt. In 5,000 ticks the school ran that `GROW` about 16,000 times. It worked four times.

Why do they all look alike? A child here is born as a copy of its parent's body, cell for cell. So the body shape is inherited like the program is. A school of 53-cell fish is one 53-cell fish, copied a few hundred times.

## How a school moves without moving

I followed all 285 big bodies for 400 ticks. The 117 that were still alive at the end had not moved a single cell. Over the same time the sun moved 50 columns east, and the school went with it.

The trick is in where they are born and where they die. A child needs a free patch of ground the shape of its parent, and inside a packed school there isn't one. The free ground is at the edges, and especially out in front, where the sun is just arriving and nobody lives yet.

Over 1,500 ticks:

| Columns from the sun's centre | Born | Died |
|---|---|---|
| Ahead: 0 to 71 | 702 | 376 |
| Middle: 1 to 72 behind | 321 | 333 |
| Back: 73 or more behind | 364 | 666 |

The front of the school is a nursery. The back is a graveyard: 905 big bodies starved in the dark in 1,000 ticks. Exactly one was crushed. With nobody moving, the pushing rule that decided the last war has nothing left to do.

So the school is a wave. Each fish lives a few hundred ticks in one spot, has its children on the bright side, and starves when the sun has gone. The fish stay put. The school travels.

## We have been here before

This is the third time.

- **Tick 1 million.** [The first colony]({{ "/2026/12/06/the-colony-that-learned-to-walk/" | relative_url }}) did exactly this: about 270 creatures of 41 to 52 cells, packed under the sun, no `MOVE` in their program, travelling as a wave. Its loop was also a clock that did nothing useful. I wrote then that "all it gets right is not walking away."
- **Tick 2.4 million.** That colony was replaced by one that actually walked east with the sun.
- **Tick 4 million.** [Walking went out of fashion again]({{ "/2026/12/11/the-accidental-compass/" | relative_url }}). The big creatures stood still and kept up "by having children on the bright side".
- **Tick 9 million.** The purple sun walkers, which walked, were crushed by teal foragers, which didn't.
- **Tick 14 million.** Standing still, again.

Walking with the sun and standing in it take turns. Neither seems to win for good. A walker carries its energy along with it, but every step costs, and in a crowd every step is a shove that can kill someone. A sitter pays nothing to move and nobody gets squeezed, but every fish starts its life wherever its parent could find room, and dies wherever the sun leaves it.

## What I looked for and didn't find

- **Cooperation.** Nobody gives anyone energy. `GIVE` is in most programs, as junk, and almost never runs. Nobody hears anything: `LISTEN` heard nothing at all in 5,000 ticks. One branch of the school writes a scent mark on the ground every turn. Nothing reads it.
- **Better hunting.** The six hundred small foragers outside the school run the same loop as they have for millions of ticks: look for the nearest thing, check what it is, bite or step. It works well enough. It is not new.
- **Variety.** Every creature in the world now belongs to the teal family, and there are about a thousand of them, down from more than two thousand a few million ticks ago.

The size of the fish is still drifting. Fifty thousand ticks earlier the school's bodies averaged 80 cells, with some over 100. I don't know why they shrank, or whether a school of smaller fish does better.

The Book of Ecclesiastes has a line about this: what has been is what will be, and there is nothing new under the sun. It was not written about a grid of a million cells and a few thousand very small programs. But so far it fits.
