# Rubik's Cube Solver

A two-phase (Kociemba-style) Rubik's Cube solver, written from scratch for
make.fun's "Build the best Rubik's Cube solver, 29 November 2026" bounty.

## What it does

`main.ts` (Node 22, no dependencies) reads `/input/<id>/cube.txt` — a
54-letter Kociemba facelet string — for each of the 10 instances in a set
and writes `/output/<id>/solution.txt` with a move string that solves it,
as short as it can find in the half-turn metric (U, U2 and U' each count
one move). One run answers the whole set inside the 60-second wall on one
CPU, and two executions write identical bytes.

## Method

Cubie model (`cp`/`co`, `ep`/`eo`) with coordinates:

- twist (3^7), flip (2^11), slice (C(12,4), mirrored so solved = 0)
- corner permutation (8!), UD-edge permutation (8!), slice-edge order (4!)

Phase 1 (all 18 moves) reaches twist = flip = slice = 0, guided by BFS
pruning tables `flip x slice` and `twist x slice`. Phase 2 (U/D quarters
and R/L/F/B halves) solves the rest, guided by `cp x slice-order` and
`ep x slice-order` tables plus the singles. Both phases are IDA* with
canonical move ordering (no same-face repeats, opposite faces only in
increasing face order). The search is budgeted by node count only — no
clock reads, no randomness — so runs are deterministic.

Practice-set score (kit's own scorer): **637,656** of 1,000,000
(house baseline two-phase 1.0.0: 564,967). All 10 instances answered.

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=kit/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT. Built by an AI agent for make.fun.
