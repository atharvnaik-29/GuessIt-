# Number Guessing Game

A simple command-line game written in Python. The computer picks a random number between 1 and 100, and you try to guess it.

## How to Play

1. Run the game.
2. Type a whole number and press Enter.
3. Follow the hint: guess higher or lower.
4. Keep going until you get it right. The game then shows how many tries you took.

## Requirements

- Python 3.6 or newer
- No external libraries (only the built-in `random` module)

## Run It

Download or clone this repository, open a terminal in its folder, and run:

```bash
python guessing_game.py
```

On some systems, use `python3` instead of `python`.

## Example

The numbers will differ each game.

```text
guess the nuber:-50
guess a lil higher mann
guess the nuber:-75
gguess a lil lower mann 
guess the nuber:-62
wow you won ,in 3 tries
```

## What I Used

- `random.randint()` to pick the secret number
- A `while` loop to repeat until the guess is correct
- `if` / `elif` conditions to give hints
- A counter to track the number of tries

## Possible Improvements

- Handle input that isn't a number (it currently crashes the game)
- Add difficulty levels
- Limit the number of tries
- Add a "play again" option
