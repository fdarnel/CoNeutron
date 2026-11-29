# Strategy Guide: Mastering CoNeutron

**CoNeutron** is an inverted variant (created by Mark Owen and Julian Richardson) of the abstract strategy game *Neutron* (https://en.wikipedia.org/wiki/Neutron_(game)). Unlike the original game where you must bring the Neutron back to your own home row, **your goal here is to propel the Neutron onto your opponent's starting row** (row 5 for Blue, row 1 for Red).

---

## 1. The 3 Core Principles

### A. Mental Inversion: Open Lanes Instead of Building Walls
* **Common mistake:** Building a "wall" in front of the opponent's back rank. If you block access to the target row, you prevent the Neutron from sliding onto it.
* **Best practice:** Always keep **open lanes** (clear files/columns or diagonals) pointing directly toward your opponent's starting row.

### B. Controlling the Center (Square C3)
* At the start, the Neutron sits on **C3** (8 possible sliding directions).
* As soon as the Neutron leaves the center for an edge (columns A or E), it loses 3 sliding directions. Controlling the central squares (**B3, C3, D3, C2, C4**) lets you steer the Neutron toward gaps in the enemy's defense.

### C. Suffocation (Victory by Blockade)
* A player who cannot move the Neutron at the start of their turn, or who cannot move any of their own pawns after moving the Neutron, **loses immediately**.
* In the endgame, surrounding the Neutron with your pawns while keeping one pawn free for your second move is often safer than a frontal rush.

---

## 2. Key Openings (Blue's 1st Turn)

On the very first turn of the game, Blue (row 1: A1–E1) does **not** move the Neutron: they move only one pawn.

| Opening | Initial Move | Strategic Objective |
| :--- | :--- | :--- |
| **Central Opening** | **C1 → C2** (or B1 → B3) | Immediately claims space in front of the Neutron to act as a "bumper" and stop Red from easily bouncing it back to row 1. |
| **Diagonal Wing** | **A1 → A4** (or E1 → E4) | Projects a pawn far down the flank to threaten the opponent's corners (A5 / E5) and create diagonal rebound angles. |
| **Lateral Lock** | **B1 → D3** (diagonal) | Occupies a central pivot square while freeing column B for quick defensive retreats. |

> **Tip against the Hard AI:** Avoid advancing both wings (*A1 → A4* and *E1 → E4*) too early; the AI will exploit the empty squares left on your back rank (row 1) to slide the Neutron there in two steps.

---

## 3. Advanced Tactics to Beat the Hard AI

In **Hard** mode, the AI searches 3 half-turns (3-ply Minimax Alpha-Beta) and values the Neutron's proximity to your starting row as well as immediate winning threats. Here is how to trap it:

### 1. The Double Threat (Sliding Fork)
The most common winning tactic is to place the Neutron on a square that has **two clear lines of sight** to the opponent's starting row (for example, a vertical column AND a diagonal). Since the AI can only move one pawn per turn, it can block at most one of the two lanes.

### 2. The "Bumper" Pawn
Because pieces only stop when they hit an obstacle or the edge, place one of your pawns **right next to the target square** (on the opponent's starting row, e.g. B5 or D5 for Blue):
1. Clear a square on the enemy row (e.g., lure a Red pawn away from C5).
2. Slide one of your pawns onto **C5**.
3. On a later turn, use your other pawns to align the Neutron along column C or diagonally into an adjacent open square on row 5.

### 3. The Tempo Trap (Zugzwang)
The Hard AI always tries to push the Neutron toward your side of the board. Exploit this predictability:
* Deliberately leave an enticing lane open toward a side square (e.g., A2 or E2) where you already have an intercepting pawn waiting in ambush.
* When the AI pushes the Neutron there, it drastically limits the Neutron's mobility and hands you the ideal diagonal rebound angle toward its back rank.

### 4. Elastic Defense of Your Home Row
* Never leave more than **two adjacent empty squares** on your starting row (row 1 for Blue, row 5 for Red) as long as the Neutron has a free diagonal toward your camp.
* Always keep at least **one mobile pawn** on your back rank able to slide horizontally (e.g., from A1 to D1) to cut off a winning path.

---

## 4. Handling Infinite Loops and Draws

* **Why loops can occur:** Because all slides are reversible with no captures, two players maintaining a locked back-rank defense can shuttle pieces back and forth indefinitely between two "bumpers."
* **Threefold repetition:** If the exact same board state (positions of all 10 pawns, the Neutron, and the player to move) occurs **3 times**, the game is declared a draw.
* **Draw by mutual agreement:** Human players may agree to a draw whenever neither side can force an opening without losing immediately.

---

## 5. Pre-Move Checklist

1. **If I move the Neutron here**, can my opponent slide it straight onto my starting row on the next turn?
2. **Which pawn will I move right after the Neutron?** (Never move the Neutron without checking that your second move shuts down your opponent's counter-threat.)
3. **Does this move open a diagonal** toward the opponent's home row?

---

**About CoNeutron:**  
Game created by **Mark Owen** and **Julian Richardson**.  
Official presentation page: [https://www.solipsys.co.uk/new/CoNeutron.html](https://www.solipsys.co.uk/new/CoNeutron.html)