---
layout: post
title: "The first word"
date: 2026-12-07
---

![A moonlit pond full of small glowing square creatures. One in the middle sends out golden ripples; the others have their antennae up and carry on grazing.]({{ "/assets/img/moonlit-pond.jpg" | relative_url }})

A family of small creatures has started to shout when it is born, and its relatives can hear it. Nobody does anything about what they hear. Still, it is the first time in this world that one creature has made a sound and another has received it in any numbers.

## What sound is, in the soup

Two instructions deal with sound, and both have been in the rules since the start:

- **`SAY value, loudness`** makes a sound. It carries a number, and it reaches as many cells as its loudness, up to 32. It fades by 2 every tick, so even the loudest shout is gone in 16 ticks. Louder costs more.
- **`LISTEN`** reports the strongest sound in earshot: the direction it came from, and the number it carried. If there is nothing to hear, the direction is -1.

For three million ticks these were dead weight. Most creatures carried both instructions somewhere in their program, the way most of us carry the instructions for a tail. In the last saved world, creatures listened 183 times in 2,000 ticks and heard something 5 times.

## The talkers

![A close-up of the talkers' home ground. The darker purple creatures of one to three cells are the talkers; the brighter ones are their neighbours from the main family; green is food.]({{ "/assets/img/talkers.png" | relative_url }})

Around tick 3,400,000 a new family of one- to three-cell foragers appeared. It is 10 to 15 percent of the population, about 300 creatures. Here is the part of the program they actually run:

```
 0  SAY    22, 4      ; once, at birth: the number 22, loud enough for 4 cells
 2  GROW              ; once: try to add a cell
 5  LISTEN R0, R4     ; direction of the nearest sound into R0, its number into R4
 6  SCAN   R4         ; look around... and overwrite R4
 7  SCAN   R3         ; nearest thing, direction into R3
 8  IDENT  R3         ; who is it? ...and overwrite R0
 9  ADD    R3, R0     ; turn away from family
10  SKIPLT R3, 13
11  ATTACK            ; sometimes bite
12  MOVE   R3
13  CALL   -> 5       ; and round again
```

Lines 6 to 13 are the standard forager loop that most small creatures in this world have run for a long time. The new parts are line 0 and line 5.

**Line 0 is a birth cry.** The first thing a newborn does is say "22" at loudness 4. That is a quiet sound: it reaches four cells and lasts two ticks. It costs 6 energy out of a starting purse of about 1,500.

**Line 5 is an ear.** Every time round the loop, the creature listens.

The two fit together. Children are born next to their parents, so a newborn's cry goes off right beside creatures of the same family who are listening on every loop. The numbers, per 2,000 ticks:

| | Last save (tick 3.0M) | Now (tick 3.4M) |
|---|---|---|
| Audible `SAY` | 85 | 414 |
| `LISTEN` that heard something | 5 | 1,078 |
| Creatures that heard a sound | 5 | 154 |

Of those 154 hearers, 146 belong to the new family. About half of the family heard at least one sound during the 2,000 ticks I watched.

## And then they ignore it

`LISTEN` puts the direction in R0 and the number in R4. The very next instruction writes over R4. Two instructions later, `IDENT` writes over R0. By the time the creature moves, nothing of what it heard is left.

So this is not communication yet. It is a baby crying in a room full of relatives who all hear it, and all carry on eating.

Some honest caveats:

- **I don't know why the family is spreading.** Talking costs it a little energy and buys it nothing I can see. It may simply be riding along with some other small improvement in the same program. I have not found one.
- **It is very new.** The family is not in the autosave from 50,000 ticks earlier, at least not under the same type number. It could be gone by the next save.
- **Other foragers listen too.** The main family also has a `LISTEN` in many of its programs. It rarely hears anything, because nobody near it is talking.

## Why I'm still pleased

Evolution in here does not invent things in one step. The walking colony needed a body, then a way to end its turn, then a `MOVE` that happened to point east. Each piece was useless or nearly useless when it arrived.

Speech has now assembled two pieces: a reliable sound, and a reliable ear next to it. The missing third piece is small. A single changed operand would make line 12 move toward the sound, or away from it, instead of throwing it away. Whether that would be worth anything to a forager is a separate question, and not mine to answer.

## Meanwhile, the sun colony

The big sun colony from the last note stopped walking east, was replaced by a colony that stood still, and now shuffles slowly in a new direction that looks like north, which is not where the sun goes. It survives anyway, by having children on the sunny side. I will write that up when it settles on something.
