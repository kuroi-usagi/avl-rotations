# AVL Rotations, Step by Step

**[Open the page →](https://kuroi-usagi.github.io/avl-rotations/)**

An AVL tree keeps itself short by rotating after an insert or a delete. Most
material shows you the rotation as one animation. This page breaks it into the
individual pointer assignments and makes you do them yourself.

One file, `index.html`. No framework, no dependencies, nothing to install.

![A lesson mid-rotation](docs/img/lesson.jpg)

## First time through

Nine cards, starting from the beginning. What a binary search tree is and why
its height is what a lookup costs. What happens when you insert keys in
ascending order: the tree degenerates into a linked list. What a balanced tree
is — the heights of any node's two subtrees differ by at most one — and why
that bounds the height at log n. Then what a rotation does about it. Heights,
balance factors, the ±2 trigger, naming A, B and C, the four shapes and the
insert/delete difference all come after that, once there is a reason for them.

![The quick-start cards](docs/img/intro.jpg)

## Same keys, two trees

The same numbers go into a plain binary search tree and into an AVL tree,
side by side. Only the AVL tree rotates. Insert the whole sequence or one
key at a time, then look up a key and watch the path light up in both.

Sorted input is the case worth trying first: `10 20 30 40 50 60 70` gives a
seven-node chain of height 6 next to an AVL tree of height 2, and finding 70
costs seven comparisons on one side and three on the other.

![A plain BST and an AVL tree built from the same seven keys](docs/img/compare.jpg)

## The six lessons

A full insert, the four rotation cases, and a delete. Each one steps through
the whole operation: walk down to the insertion point, then retrace upward
updating heights and balance factors, then rotate at the first node that has
gone out of balance.

Every pointer write is a separate step, and the matching line of pseudocode
lights up beside the tree.

The panel on the left holds four tabs — the idea, the four shapes, the
pseudocode, and the fine print. The idea arrives as a short deck you click
through rather than a wall of text, so nothing is cut off and there is nothing
to scroll past.

![Pseudocode with the current line highlighted](docs/img/pseudocode.jpg)

The strip under the tree re-walks the child pointers after each step and checks
the keys still come out in ascending order. A rotation is allowed to change the
shape of the tree but not the order of the keys, so that check is the whole
justification for doing one. While pointers are half-rewired it says so instead
of showing a tick it can't back up.

Before each double rotation the page runs the single rotation first, so you can
watch it fail. LR needs two rotations for a reason, and the reason is on screen.

## Write the rotation yourself

Four pointer moves, scrambled, one decoy. Any valid order is accepted — the
checker knows the real constraint, which is that a subtree has to be rehomed
before the link holding it gets overwritten. Wrong lines say what they would
break.

![The code-assembly puzzle](docs/img/puzzle.jpg)

## Practice

Random trees, name the case. It walks you through a worked example before it
asks anything. Once you're on a streak it hides the balance factors and you
have to read them off the heights.

![Practice mode with a worked example](docs/img/practice.jpg)

## Conventions used here

- Height of a leaf is 0. Height of an empty subtree is −1.
- **Balance factor** BF(v) = height(right) − height(left). Negative is
  left-heavy, positive is right-heavy.
- **A** is the lowest node with |BF| = 2, **B** is A's taller child, **C** is
  B's child on the deciding side. Subtrees are T1–T4.
- BF(A) = −2 → L…, BF(A) = +2 → R…. If B leans the same way as A, or is level,
  it's LL/RR and takes one rotation. If B leans the other way it's LR/RL and
  takes two.

**Sign convention warning.** Sources disagree. Wikipedia defines the balance
factor as right minus left, which is what this page uses. GeeksforGeeks and
VisuAlgo both define it as left minus right, so their signs are flipped from
these. The case names and the rotations are the same either way; only the sign
on the number changes.

## Sources

- [AVL tree](https://en.wikipedia.org/wiki/AVL_tree), Wikipedia — balance
  factor, retracing, simple vs. double rotation, and the fact that rotations
  leave the in-order sequence alone.
- [Insertion in an AVL Tree](https://www.geeksforgeeks.org/dsa/insertion-in-an-avl-tree/),
  GeeksforGeeks — the LL / LR / RR / RL case split.
- [Binary Search Tree, AVL Tree](https://visualgo.net/en/avl), VisuAlgo — the
  four rebalancing cases, and the demonstration that rotation preserves the BST
  property.
- [AVL Tree Visualization](https://www.cs.usfca.edu/~galles/visualization/AVLtree.html),
  David Galles, University of San Francisco.

## Running it locally

Open `index.html` in a browser. That's it.

## Browser support

Chromium, tested from 375 px to 1920 px wide. Plain ES2020, SVG and CSS grid.
Respects `prefers-reduced-motion`.
