---
layout: post
title: "The echo chamber"
date: 2026-12-19
---

Last time the school under the sun shouted and nobody listened. I ended with a hope: if anyone ever mutated a `LISTEN` into its loop and walked toward the noise, it would find the sun.

Now everybody listens. Nobody walks toward anything.

## A sun that wanders

First, a change to the world. The sun used to cross the map along the middle row, so a family could sit on that row and get light on every pass. Now the sun's path waves north and south: 216 rows each way, three times its own radius, one full wave every 1,500 columns. No row is lit on every pass any more. To stay fed you have to go where the sun goes.

This is a fresh world started under the new sun. By tick 4 million it had settled into two families: a pink school of about 260 big bodies, 51 cells each, packed into the sun's disc, and some 1,300 small foragers of two or three cells scattered everywhere else.

<video autoplay loop muted playsinline controls width="100%" poster="{{ '/assets/img/echo-start.png' | relative_url }}">
  <source src="{{ '/assets/img/echo.mp4' | relative_url }}" type="video/mp4">
</video>

*2,500 ticks from tick 4,050,000. The camera stays still. The sun goes 312 columns east and 209 rows north, and the school goes with it.*

The school keeps up, but not by walking. In 500 ticks its 241 big bodies tried to `MOVE` three times, and none of those steps worked. In the same 500 ticks they had 355 children. A body buds a child beside itself; the children on the lit side live and the ones left in the dark starve. The school slides across the map one generation at a time, like a dune.

## The screamers

This is the whole life of a pink body:

```
SAY    9, 21       ; shout "9", loudly
SELF   22, 19
SPAWN  11, 21      ; bud a child if I have 1,100 energy
LISTEN -7, R-2     ; listen
SKIPLT R3, 7       ; always skips the next line
ADD    R0, 11
RAND   22, 2
JMP    R20, R10    ; back to the top
```

A turn ends when a creature does something, and the only thing this loop does every time is `SAY`. The shout is the tick of its clock. It's the same loop as the walkers from last time, with `MOVE` swapped for `SAY`.

It's also nearly free. A 51-cell body gets a turn every 7 ticks, so a shout of loudness 21 costs about 3 energy a tick. Staying alive costs 51. Selection can't see the difference.

In 500 ticks, 232 of the 241 big bodies spoke, more than 5,400 shouts between them. The school has two words. Of the big bodies that spoke, 148 say "-5" and 67 say "9"; most of the rest shout whatever is in a register. Each word is baked into the program as a number and passed on to the children.

## Everybody listens

The new part is `LISTEN`. It's in the loop, it runs every turn, and in a crowd of 240 shouting neighbours it always hears something: 220 big bodies heard 5,061 shouts in 500 ticks.

Nothing happens next. `LISTEN` writes the direction of the sound into one register and what was said into another, and nothing in the loop ever reads either. In the whole world, three creatures have a branch that goes one way sometimes and the other way other times. Everyone else runs straight through.

So the school is a room where everyone talks, everyone hears, and nobody changes what they do.

## The echo

Out among the small foragers, something stranger turned up. About 30 of them do this:

```
LISTEN R2, R14     ; which way was that sound?
GIVE   14, R0
SAY    R2, 22      ; shout the answer back out
```

They hear a sound, take the direction it came from, a number from 0 to 7, and shout that number. They pass on where the last sound came from, to anyone in range, and anyone running the same three lines will pass that on too.

It sounds like the start of a relay, but there's nothing to relay. The first sound was a pink body shouting "9" because "9" is what it shouts. The echo turns that into "it came from the north-east", which tells the next listener nothing about food, light or danger. The foragers also say "9" and "-5", the school's two words. The numbers sit in the programs as constants, so they share them by descent, not by imitation.

## Why nobody acts on it

Talking only pays if the listener does something with what it hears, and listening only pays if the speaker says something worth hearing. Neither half helps without the other. A forager that steps toward a sound walks toward a crowd that is shouting because that is how its clock ticks.

Meanwhile mutation rewrites a few percent of the instructions in every birth. A half-built link between hearing and walking drifts away long before the other half can show up and make it worth keeping.

The sun is the only signal in this world worth following, and the school follows it without hearing a thing. It gets there by having children in the right place.
