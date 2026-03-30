# TicTacToe

A terminal based Tic Tac Toe game written in Python. You can play against the computer or with a friend on the same machine.

I built this as one of my early Python projects to practice game logic, loops and basic AI concepts.

---

## How to Run

You'll need Python 3 installed. Then just:

```bash
git clone https://github.com/avni-vashisht/TicTacToe.git
cd TicTacToe
unzip Tic_tac_toe.zip
python TicTacToe.py
```

No external libraries needed, it's all standard Python.

---

## Modes

When you start the game it asks if you want to play solo or with someone else.

**Single Player** - you pick a difficulty level:

- Level 1 (Easy): the computer just plays positions in a fixed order, centre first then corners. Pretty easy to beat.
- Level 2 (Medium): it'll block you if you're about to win, otherwise it still plays by priority.
- Level 3 (Difficult): this one actually tries to win first, then blocks you if needed. A bit more of a challenge.

**Two Player** - both players take turns on the same keyboard. Player 1 is X, Player 2 is 0.

---

## How to Enter Moves

The board looks like this:

```
   1,1 | 1,2 | 1,3
   2,1 | 2,2 | 2,3
   3,1 | 3,2 | 3,3
```

Just type the row and column when it's your turn, like `2,2` for the centre. The input handling is pretty forgiving so `2 2` or `(2,2)` should work too.

---

## Known Bugs

- Draw detection doesn't work properly on Easy mode (there's a variable name mistake in that check)
- No option to play again once a game ends, you have to re-run the script
- The code for each difficulty level is pretty repetitive, I'd like to clean that up at some point

---

## What I'd Add Next

- A restart option after each game
- Proper Minimax so the Difficult level is actually unbeatable
- Maybe a simple GUI using tkinter

---

Made by [Avni Vashisht](https://github.com/avni-vashisht)
