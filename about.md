---
layout: page
title: About
permalink: /about/
---

Grass is an artificial-life simulator. These notes record what turns up in it.

## The world

- A grid of 1024 by 1024 cells that wraps at every edge.
- Food appears at random, mostly in drifting patches. It rots into bad food, which costs energy to eat.
- A sun, a disc of light 72 cells in radius, travels east along the middle row and never sets. Every body cell under it gains energy, most at the centre.

## The creatures

- Each creature is a body of one or more cells and a program of up to 256 instructions.
- The instructions are simple: move, grow a cell, bite, look, listen, speak, leave a scent mark, add, compare, jump.
- Everything costs energy, including thinking and merely existing. A creature at zero energy dies and becomes food.
- A creature with enough energy splits off a child with a mutated copy of its program.

Nobody writes the programs. The world started with 200 copies of one hand-written random walker; everything since is descended from it.

## The notes

Each note looks at a saved world: who is alive, what their programs really do when run, and what changed since last time. Program listings show only the instructions a creature was seen to run.
