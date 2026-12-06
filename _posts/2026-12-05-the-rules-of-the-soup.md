---
layout: post
title: "The rules of the soup"
date: 2026-12-05
---

Before the field notes make sense, here is what the world is made of. The short version: a square of cells, some food, a fire, a sun, and a few thousand small programs trying not to starve.

## The world

![The whole map. The yellow patch is a colony of large creatures sitting in the sun; the specks are food and small creatures.]({{ "/assets/img/rules-world.png" | relative_url }})

The map is 1024 by 1024 cells and wraps at every edge, so walking off the right side brings you in on the left. A cell holds one thing: nothing, a piece of food, a piece of fire, or one cell of a creature's body.

Time moves in ticks. Everything is counted in whole units of energy, and the books always balance. Energy comes in as food and sunlight, and leaves as the cost of living.

## A creature

![A close view, one square per cell. Blue: small creatures of one to three cells. Green: good food. Purple: bad food.]({{ "/assets/img/rules-small.png" | relative_url }})

A creature is two things: a body and a program.

- **The body** is one or more cells that touch along their edges. A newborn usually has the same body as its parent.
- **The program** is a list of up to 256 instructions.
- **It also has** eight small number registers, R0 to R7, and a store of energy.

Living costs energy every tick: 1 per body cell, plus a little for every instruction in the program, used or not. Carrying a long program is not free. A creature that reaches zero dies, and its body turns into food for whoever finds it.

## The assembler

![A 45-cell creature, outlined in white, with its energy, registers and the start of its program. The arrow marks the instruction it will run next.]({{ "/assets/img/rules-inspector.png" | relative_url }})

Programs are written in a tiny assembler language. Every instruction is a name and up to two operands, each either a plain number or a register.

The world began with 200 copies of this, the only program I wrote:

```
RAND R3, 8      ; R3 = a random direction, 0 to 7
MOVE R3         ; take one step that way
JMP  -2         ; go back and do it again
```

Directions are numbered clockwise from north: 0 is north, 2 is east, 4 is south, 6 is west, and the odd numbers are the diagonals.

There are 24 instructions:

| Kind | Instructions | What they do |
|---|---|---|
| Acting | `MOVE` `GROW` `ATTACK` `SHED` `WAIT` | Step, add a body cell, bite a neighbour, drop a cell, sit still |
| Looking | `SENSE` `SCAN` `IDENT` `SELF` | Look along a line, find the nearest thing, read a neighbour's family tag, read something about yourself |
| Signalling | `SAY` `LISTEN` `MARK` `SMELL` | Make a sound, hear one, leave a scent mark on the ground, sniff for one |
| Arithmetic | `SET` `ADD` `SUB` `MOD` `RAND` | The usual |
| Control | `JMP` `SKIPEQ` `SKIPNE` `SKIPLT` `CALL` `RET` | Jump, skip the next instruction on a test, call and return |

Some things about the language matter more than the rest.

- **Nothing ever crashes.** Every operand is bent into range. Register 11 means register 3, direction 10 means direction 2, a jump past the end wraps round to the start. A mutation can make a program useless, but never illegal.
- **Junk exists.** An instruction's code is a number from 0 to 31 and only 24 of them mean something. The rest show up in listings as `?24` to `?31`. They are skipped, for a small fee.
- **Thinking is fast, acting is slow.** On its turn a creature runs instructions until one of them is an action, and that ends the turn. Looking and arithmetic cost energy but no time.
- **Everything has a price.** Arithmetic costs 1. Looking costs about 3, more for a wide `SCAN`. A step costs 10 plus extra for every cell of body, and more again if the body is moving broadside. A bite costs 20 whether it lands or not. A new body cell costs 500.

## Being big

![Large creatures packed side by side. Each body is about 45 cells; the shades mark different branches of the family, and the dark gaps are empty ground.]({{ "/assets/img/rules-big.png" | relative_url }})

Size is a trade.

- **A bigger body is slower.** A one-cell creature takes a turn every tick. A 45-cell creature takes one every 6 ticks.
- **A bigger body can use more of its program.** One cell can reach only the first 32 instructions. Each added cell unlocks more, up to all 256.
- **A bigger body wins fights.** A bite succeeds with odds of the biter's size against the victim's. A hit takes one cell and its share of the victim's energy.
- **A bigger body can shove.** A creature walking into a smaller one pushes it along. A creature pushed against something bigger than itself is crushed.

## Birth, mutation, death

A creature with 3,000 energy to spare, or more if its body is large, splits. The child appears beside it with half the energy and a copy of the program.

The copy is imperfect. Now and then an instruction changes, or one is inserted, deleted or duplicated. That is the only source of anything new.

Each creature also carries two family tags, a type and a subtype, which are passed on and occasionally mutate. They set its colour on the map. `IDENT` lets a creature read the tags of a neighbour, so in principle it can tell kin from strangers.

## Food, good and bad

![A food patch. Green is good food, purple is bad, and the blue lines are creatures working through it.]({{ "/assets/img/rules-food.png" | relative_url }})

Food appears out of nothing, a little every tick.

- **Where.** Most of it falls in about 40 patches that drift around the map. It is thinner toward the top and bottom edges.
- **Worth.** A piece of good food is 1,000 energy. A creature eats it by stepping or growing onto it.
- **Bad food.** One piece in ten is bad from the start, and good food left lying rots into bad food. Eating a bad piece costs 1,000 energy.
- **Remains.** A dead creature's cells become food, and that rots too.
- **Telling them apart.** `SENSE` can tell good food from bad. `SCAN`, which is cheaper to use well, points at the nearest thing without saying what it is.

Bad food vanishes on its own in the end, but it lingers longer than good food stays good. An old, uneaten patch is mostly poison.

## Fire

![A fire that has grown to 72 cells.]({{ "/assets/img/fire.png" | relative_url }})

There is always a fire somewhere. When the last one goes out, a new one starts in a random empty cell.

- **It burns what touches it.** Good food feeds it. Bad food burns away. A creature's cell is consumed, along with that cell's share of the creature's energy.
- **It starves.** A fire loses a little energy every tick and goes out at zero.
- **It spreads.** A well-fed fire splits into a neighbouring cell.
- **It can't be crossed.** A creature cannot step into fire. It can see fire with `SENSE`, if it looks.

A fire in empty space dies quickly. A fire that wanders into a crowd is the picture above.

## The sun

![The sun's disc, drawn as a faint glow on the ground, with a colony of large creatures living in it.]({{ "/assets/img/rules-sun.png" | relative_url }})

The sun is a disc of light 72 cells in radius. It travels east along the middle row of the map, one cell every 8 ticks, and never sets. It leaves by the east edge and comes in from the west, and a full lap takes 8,192 ticks.

Every body cell under the disc gains energy each tick, most at the centre and fading to nothing at the rim. Food and fire get nothing from it. The sun rewards size: a creature with 45 cells in the light earns 45 times what a single cell does.

A creature can ask how bright it is where it stands, and which way the sun lies, using `SELF`. So far almost nobody asks.

## What I didn't put in

There is no goal, no score and no fitness test. Nothing is rewarded except indirectly: a program that gathers more energy than it spends gets copied, and one that doesn't is lunch.

Every behaviour in the notes that follow, including the bad ideas, is something the creatures arrived at on their own.
