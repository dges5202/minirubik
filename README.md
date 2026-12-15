# minirubik on RV32I: an optimal 2×2×2 solver in hand-written assembly

Coursework for Computer Architecture (Fall 2026, National Cheng Kung University,
instructor Jim Huang), Assignment 1. Forked from the upstream C99 solver at
commit `231796c`; everything listed under [My work](#my-work) is mine.

**The task:** run an optimal 2×2×2 Rubik's Cube solver on the
[Ripes](https://github.com/mortbopet/Ripes) RV32I simulator under hard limits:
128 KiB of static data, no heap, and at most 5 × 10⁷ retired instructions.
The upstream solver builds a breadth-first table of all 3,674,160 states; that
needs about 18 MB and about 10⁹ instructions, so it is 140 times over the memory
budget and 20 times over the instruction budget.

### 中文摘要

國立成功大學 2026 秋季「計算機結構」作業一。把一個 2×2×2 魔術方塊最佳解求解器移植到
Ripes 模擬的 RV32I 處理器上，限制是 128 KiB 靜態資料、不能用 heap、最多 5,000 萬條指令。
我把原本的全狀態 BFS 換成 IDA* 搭配三個 pattern database，並以手寫 RV32I 組語實作，
依 5 級管線排程消除 load-use stall。2,644 個最難狀態全部求得最佳解，最壞情況只用了
19.7% 的指令預算；與 `gcc -O2` 編譯同一演算法相比，指令數少 43.6%、cycle 數少 46.5%。

## Results

| | Value |
| :--- | ---: |
| Worst case over all 2,644 distance-11 states | **9,869,511 instructions** (19.7% of budget) |
| Static data | 104,908 bytes (80.0% of 128 KiB) |
| Speed-up over my first working assembly version | 4.96× fewer instructions, 5.54× fewer cycles |
| Against `gcc -O2` on the same C algorithm | **−43.6% instructions, −46.5% cycles** |
| Solutions | optimal for every distance-11 state, checked against BFS on the host |

<p>
  <img src="docs/led-solved.png" alt="Solved cube on the Ripes LED matrix" width="45%">
  <img src="docs/led-one-r.png" alt="Cube after one R turn on the Ripes LED matrix" width="45%">
</p>

*The cube's face net drawn by `rubik.S` on Ripes' LED matrix: solved, and after one `R` turn.*

## My work

- **Algorithm.** Replaced the full BFS with IDA*, a depth-first search that keeps
  only the current path, pruned by three pattern databases (corner positions,
  corner twists, and positions plus twists of three corners). Each lower bound is
  checked against the exact BFS distance for all 3,674,160 states.
- **Hand-written RV32I assembly** (`rubik.S`, about 1,000 lines): recursion
  without calls, power-of-two padded tables so every lookup is one shift,
  and instruction scheduling for the 5-stage pipeline to remove load-use stalls
  and taken-branch flushes.
- **Measurement-driven optimization.** Twenty commits, each measured on
  retired instructions, cycles, code and data size; the table is in
  [`notes.md`](notes.md#stage-5-iterative-refinement).
- **Verification on two levels.** On the host, exhaustive checks over every
  state. On the target, gate T5 replays each answer on an independent
  seven-corner model before it is accepted.
- **Pipeline analysis.** Traced instructions through Ripes' 5-stage pipeline:
  control signals, forwarding, load-use stalls and branch flushes.
- **LED matrix renderer** that draws the cube's net from the solver's state.

The full write-up, with every measurement and design decision, is
[`notes.md`](notes.md), also published on
[HackMD](https://hackmd.io/@dges5202/arch2026-homework1).

### Files I added

| File | Purpose |
| :--- | :--- |
| `rubik.S` | the RV32I solver and LED renderer |
| `ida.c` | IDA* reference in C, the model for the assembly |
| `gen_tables.c` | builds the move tables and pattern databases as `tables.h` and `tables.s` |
| `scan.c` | host gates: checks the heuristic and the search on every state |
| `bench/` | Ripes measurement scripts, `gcc -O2` comparison build, per-state results |
| `tests/d11_states.txt` | all 2,644 states at distance 11 |
| `led_practice.s` | first LED matrix exercise: draws a solved net |
| `notes.md` | assignment write-up |

### Build and run

```sh
make ida && ./ida 54721631111111   # host reference
make iret STATE=54721631111111     # retired instructions on Ripes
make test-ripes                    # test states on RV32_ISS and RV32_5S
make scan-ripes                    # all 2,644 distance-11 states
make gcc-ref                       # gcc -O2 build of the same algorithm
```

The Ripes targets need `riscv64-unknown-elf-gcc` and the `RIPES` variable set
to the path of the Ripes binary, for example `make iret RIPES=~/Ripes.AppImage`.

---

# Original project: minirubik

An optimal C99 solver for the 2×2×2 Rubik’s Cube. It builds a breadth-first
table for all 3,674,160 states and solves every valid position in at most 11
half-turn-metric moves.

## Why a cube is a graph

Ernő Rubik created the original cube in 1974 to demonstrate how parts can move
independently without breaking the whole. A 3×3 cube has 20 moving pieces and
about 4.3 × 10¹⁹ reachable arrangements. The smaller 2×2 cube keeps the eight
corners and removes the edges and fixed centers. [Philo Li’s formula-free
introduction](https://philoli.com/zh/blog/solve-rubiks-cube-without-formulas/)
offers the key intuition: every turn is reversible, turns can be composed, and
their order matters—`R U` is generally not `U R`.

Human solvers use those facts to move a few pieces while restoring the rest;
the commutator `A B A⁻¹ B⁻¹` is the standard example. This program uses the
same group structure differently: it treats every valid arrangement as a node,
every face turn as an edge, and searches the entire graph once. It does not use
the article’s 3×3 Roux stages or a library of memorized algorithms.

The solver gives the eight corner positions the numbers `0–7`. The 2.5D
walkthrough below shows where those numbers are on the physical cube.

## How it works

1. Fix one corner to remove whole-cube rotations.
2. Rank the remaining corner permutation and six independent orientations into
   a dense integer.
3. Breadth-first search outward from solved using `R`, `B`, and `D`, including
   inverse and half turns.
4. Store one move toward solved for every state; following those moves gives an
   optimal solution of at most 11 moves.

## Build and run

```sh
make
make check
make prove   # optional: Frama-C WP proof, needs frama-c and alt-ergo
./solver 21345671111111
```

`make` builds two binaries. `solver` is the documented one, with contracts, a
`--self-test` mode, and diagnostics on stderr. `mini` is a golfed variant that
solves the same input and prints the same line, kept as a readability contrast;
it has no `--self-test` and prints nothing on failure, and it trades roughly
eight times the runtime and three times the memory for its brevity.

The 14-digit argument describes the scramble and the printed line is the
solution. Both formats are explained below.

### Reading the 14-digit input

The program receives one 14-digit code with no spaces. For explanation, split
it into two groups:

```diagram
2134567 1111111
└── P ─┘ └── O ─┘
  cubies   twists
```

Imagine seven numbered seats and seven students. A position is a seat fixed in
space; a cubie is the physical corner that can move to another seat. In the
solved cube, cubie 1 sits in position 1, cubie 2 in position 2, and so on.
The real cube has no printed numbers; `0–7` are labels used only by this solver.

#### Step 1: Hold the cube in one direction

Keep `FRONT` facing you and `UP` pointing upward. Position `0` is the corner
nearest the upper-left of the front face. It is an anchor for describing the
other corners; the physical cubie is not glued in place.

```diagram
                              BACK
                    ·───────────────·
                   ╱               ╱│
                  ╱        UP     ╱ │
                 ╱               ╱  │
              [0]───────────────·   │
               │                │   │
               │     FRONT      │ R │
               │                │   ·
               │                │  ╱
               │                │ ╱
               │                │╱
               ·────────────────·
```

`R` marks the narrow `RIGHT` face.

#### Step 2: Separate the front and back layers

A 2×2×2 cube has only corner cubies. Looking from the fixed direction, four
corner positions touch the front face and four touch the back face. Each
bracketed number below names one whole corner, not one colored sticker:

```diagram
 FRONT LAYER                          BACK LAYER

 upper-left   upper-right             upper-left   upper-right
     [0]────────[1]                       [7]────────[4]
      │          │                         │          │
      │          │       front ↔ back      │          │
     [3]────────[2]                       [6]────────[5]
 down-left    down-right               down-left    down-right
```

The front layer runs clockwise from its upper-left corner as `0, 1, 2, 3`.
The back layer is drawn as if seen through the cube from the front: `7` is
upper-left, followed clockwise by `4, 5, 6`.

#### Step 3: Join the two layers into positions 0–7

Slide the back square up and to the right, the same direction the cube recedes
in Step 1, to get the complete 2.5D position map. The back edges are drawn
through the front face rather than hidden behind it:

```diagram
                           BACK
                      [7]────────[4]
                     ╱ │        ╱ │
                  [0]──│─────[1]  │
                   │   │      │   │
                   │  [6]─────│──[5]
                   │ ╱        │ ╱
                  [3]────────[2]
                      FRONT
```

The seven characters of `P` describe positions `1, 2, 3, 4, 5, 6, 7` in that
order; the anchor at position `0` is left out.

#### Step 4: Put the cubies into those positions

Compare the position map on the left with the filled cube on the right. Read
`P = 2134567` from left to right to fill the positions. The arrows below the
figure identify the two positions that change.

```diagram
 POSITION MAP                             AFTER P = 2134567
 (fixed seats)                            (cubies now in seats)

     [7]────────[4]                           [7]────────[4]
    ╱ │        ╱ │                           ╱ │        ╱ │
 [0]──│─────[1]  │                        [0]──│─────[2]  │
  │   │      │   │                         │   │      │   │
  │  [6]─────│──[5]                        │  [6]─────│──[5]
  │ ╱        │ ╱                           │ ╱        │ ╱
 [3]────────[2]                           [3]────────[1]
     FRONT                                    FRONT

 position:     1 2 3 4 5 6 7
 P says:       2 1 3 4 5 6 7
               │ │ └───────── cubies 3–7 stay in their matching seats
               │ └─────────── put cubie 1 in position 2: [2] becomes [1]
               └───────────── put cubie 2 in position 1: [1] becomes [2]
```

So the first two digits, `21`, exchange the two corners on the front-right
edge. The remaining digits, `34567`, leave the other five movable corners
where they were. `P` must contain every digit from `1` through `7` exactly
once; otherwise a cubie would be missing or duplicated.

The seven seats named by `P` are:

| Position | Corner of the cube |
| :---: | :--- |
| 1 | front, upper, right |
| 2 | front, down, right |
| 3 | front, down, left |
| 4 | back, upper, right |
| 5 | back, down, right |
| 6 | back, down, left |
| 7 | back, upper, left |

The second group, `O = 1111111`, describes the twist of the cubie in each of
those same seven positions:

| Digit | Meaning |
| :---: | :--- |
| 1 | not twisted |
| 2 | twisted by +120° |
| 3 | twisted by −120° |

Here every orientation digit is `1`, so the two corners change places without
being twisted. For a valid cube, convert orientation digits to `0`, `1`, and
`2`; their sum must be divisible by three. The solved code is
`12345671111111`. `make check` uses the exchanged-corner example above.

## Reading the solution

```sh
$ ./solver 21345671111111
B' R' D2 R' B R B' R D2 B R'
```

Each token is one face turn. Apply them left to right; after the last one the
cube is solved.

| Token | Meaning |
| :---: | :--- |
| `R` | turn the `RIGHT` face 90° clockwise |
| `B` | turn the `BACK` face 90° clockwise |
| `D` | turn the `DOWN` face 90° clockwise |

Clockwise means clockwise as seen by someone looking directly at that face from
outside the cube, so you have to walk around to the back to read `B` and look up
from underneath to read `D`. Two suffixes modify a turn:

| Suffix | Meaning |
| :---: | :--- |
| none | 90° clockwise |
| `'` | 90° counterclockwise, the inverse |
| `2` | 180°, direction does not matter |

`R`, `B`, and `D` are the only faces that appear, because turning `UP`, `FRONT`,
or `LEFT` would move the anchor at position `0`. A turn counts as one move
whichever suffix it carries, which is the half-turn metric; under that metric no
position needs more than 11 moves. Solving an already-solved cube prints an
empty line.

See [`report.md`](report.md) for the model, algorithm, diagrams, and Frama-C
validation notes.
