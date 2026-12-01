# AVL Rotations, Step by Step

An interactive page for learning why and how AVL trees rebalance themselves. One
self-contained `index.html` — no build step, no dependencies, no framework.

## What it does

- **A guided intro** on first visit: five cards covering heights and balance
  factors, the ±2 alarm, naming A/B/C, the four shapes, and how insertion
  differs from deletion.
- **Six lessons** — a full insert, the four rotation cases (LL, RR, LR, RL),
  and a deletion — where *every pointer reassignment is its own click*, with
  the matching line of pseudocode highlighted next to the tree.
- **A wrong rotation, shown failing.** Before each double rotation, the page
  tries the single rotation instead and lets you watch the tree stay
  unbalanced.
- **An order puzzle.** You assemble the rotation function from its lines. Any
  correct ordering is accepted; each wrong line explains what it would break.
- **Case-naming practice** on randomly generated trees, with a hard mode that
  hides the balance factors once you are on a streak.
- **A live in-order check.** The strip under the tree walks the real child
  pointers on every step and verifies the keys still come out ascending —
  which is the reason a rotation is allowed at all.

## Conventions used throughout

- A leaf has height 0; an empty subtree has height −1.
- BF = height(right) − height(left).
- **A** is the lowest node with |BF| = 2, **B** is its taller child, **C** is
  B's child on that side. Subtrees are T1–T4.
- BF(A) = −2 → L…, BF(A) = +2 → R…. If B leans the same way (or is level) it is
  LL/RR and takes one rotation; if B leans the other way it is LR/RL and takes
  two.

## Running it

Open `index.html` in a browser. That is all — there is nothing to install.

## Browser support

Tested in Chromium at widths from 375px to 1920px. Uses plain ES2020, SVG and
CSS grid.
