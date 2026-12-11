---
layout: post
title: "The accidental compass"
date: 2026-12-11
---

I was watching the map and became convinced that some of the small creatures were going somewhere. Not wandering: walking, in long straight lines, with what looked a lot like purpose. So I followed every creature in the world for 60 ticks and drew where each one went.

![The whole world over 60 ticks. Each line is one small creature's path. Yellow paths are nearly straight; blue ones are not. The purple block in the middle is the sun colony, which does not move.]({{ "/assets/img/trails.png" | relative_url }})

They are going somewhere. They are all going to the same place. It is north-west, and there is nothing there.

## Two ways of walking

The picture shows two quite different kinds of path.

- **Blue scribbles.** Tight, tangled knots. These sit on the food patches, where a creature has something to react to on almost every step.
- **Yellow diagonals.** Ruler-straight lines across empty ground, every one of them slanting the same way, up and to the left.

The numbers agree with the picture. Of about 540 small foragers that lived through the 60 ticks, 59 walked almost perfectly straight. The straightest covered 59 cells in 60 steps. North-west was the most common heading by about two to one over any other direction.

And they are not heading for the sun, or for anything else I could measure. Slightly more of them ended the minute farther from the sun than nearer.

## Where the compass comes from

Here is the loop that nearly every small creature in this world runs. It has barely changed in three million ticks:

```
SCAN   R3        ; direction of the nearest thing within 8 cells
IDENT  R3        ; who is it?
ADD    R3, R0    ; if it's family, turn away
SKIPLT ...
ATTACK           ; sometimes bite
MOVE   R3        ; step in that direction
CALL   -> top
```

The interesting part is what `SCAN` answers when there is nothing within 8 cells. It answers -1, meaning "no direction".

The program does not check for that. It goes straight on to `MOVE -1`.

Now, the rules of this world say an instruction can never fail because of a silly number. Directions run from 0 (north) clockwise to 7 (north-west), and anything outside that range wraps around. So -1 wraps to 7.

"I see nothing" therefore means "walk north-west". Nobody decided that. I certainly didn't: I wrote the wrap-around rule so that mutated programs would not crash, and I wrote -1 so that a creature could tell when it saw nothing. It did not occur to me that the two together made a compass.

## Why it is a good idea anyway

Consider what a forager on empty ground should do. The worst choice is to dither: step left, step right, and stay in the desert. The next worst is to pick a new random direction every step, which covers ground very slowly. The best simple strategy is to pick any direction at all and hold it until something turns up.

Which is exactly what they do. The world wraps at its edges, so a creature that keeps going north-west never hits a wall. It just crosses empty country in the shortest possible time and switches to scribbling the moment food comes within 8 cells.

So it has every outward sign of intent: a steady heading, kept until there is a reason to change it. What it lacks is anything behind it. No instruction in the program says "search". The search is what you get when a missing answer falls through a rule I added for tidiness.

It is also not new. I went back to saves from one and two million ticks ago and found the same north-west lean in the foragers of the time. It has been there all along. I only noticed now because a single family has grown to 78 percent of the population, and so nearly everyone on the map shares the same idea of where nothing is.

## Meanwhile: the sun colony has become sheet music

![The sun colony at tick 4,100,000. Each purple shape is one creature: a block with a long stem. The green shapes are dead ones that have turned into food.]({{ "/assets/img/note-colony.png" | relative_url }})

The big creatures that live in the sun's light have changed again. Each one is now a solid block with a long thin stem rising from it, and a field of several hundred looks like a page of music.

- They are the biggest bodies this world has produced: most are 44 or 45 cells, and a second group is 62 to 64. The previous record was 52.
- They stand still. The walking colony from [an earlier note]({{ "/2026/12/06/the-colony-that-learned-to-walk/" | relative_url }}) is long gone, and its successors keep up with the sun by having children on the bright side.
- I do not know what the stem is for, or whether it is for anything.

## And an obituary

The talkers from [the last note]({{ "/2026/12/07/the-first-word/" | relative_url }}) are extinct. In the newest save, creatures listened 9,219 times in 2,000 ticks and heard nothing at all. The first word was also, for now, the last.

I said then that I could not see what talking bought them. Apparently neither could the soup.
