# Smart Number Guessing Game

A command-line number guessing game written in Python. The player chooses a difficulty level, tries to guess a randomly generated number, receives feedback after each guess, and earns a score based on how quickly they win.

## Features

- Three difficulty levels:
  - **Easy:** Numbers from 1–50, 10 attempts.
  - **Medium:** Numbers from 1–100, 7 attempts.
  - **Hard:** Numbers from 1–200, 5 attempts.
- Random secret number generation.
- Input validation for invalid and out-of-range guesses.
- Feedback when a guess is too high or too low.
- Attempt tracking.
- Score calculation.
- Replay option.
- Handles invalid difficulty and replay choices without crashing.

## Difficulty Levels

| Difficulty | Number Range | Attempts | Score Multiplier |
|---|---|---:|---:|
| Easy | 1–50 | 10 | 1× |
| Medium | 1–100 | 7 | 2× |
| Hard | 1–200 | 5 | 3× |

## Scoring

The score is calculated using:

```text
(max_attempts - attempts_used + 1) × difficulty_multiplier
```

For example, if a player chooses Easy and wins on their 5th attempt:

```text
(10 - 5 + 1) × 1 = 6 points
```

## Project Structure

```text
number_guessing_game/
│
├── game.py
├── utils.py
└── README.md
```

### `game.py`

Contains the main game logic, including:

- Difficulty level configuration.
- Difficulty selection.
- Random secret number generation.
- Running the guessing loop.
- Tracking the player's attempts.
- Determining whether the player wins or loses.
- Calculating and displaying the score.
- Managing the replay option.
- Controlling program execution through the `main()` function and `if __name__ == "__main__":` guard.

### `utils.py`

Contains reusable utility functions for:

- Validating user input and ensuring guesses fall within the selected number range.
- Calculating the player's score based on attempts used and difficulty multiplier.

## Requirements

- Python 3

## How to Run

Make sure Python 3 is installed.

Open a terminal in the project directory and run the appropriate command.

**Windows (PowerShell):**

```powershell
py game.py
```

**Linux/macOS:**

```bash
python3 game.py
```

## How to Play

1. Start the program.
2. Choose a difficulty:
   - `1` for Easy.
   - `2` for Medium.
   - `3` for Hard.
3. Enter a number within the selected range.
4. Use the feedback to narrow down the secret number.
5. Continue until you guess correctly or run out of attempts.
6. If you win, your score will be displayed.
7. Choose `y` to play another round or `n` to exit.

## Concepts Practiced

This project demonstrates the use of:

- Variables and constants.
- Data types.
- User input and output.
- Conditional statements (`if`, `elif`, and `else`).
- `while` loops.
- Functions, parameters, and return values.
- Exception handling with `try` and `except`.
- The `random` module.
- Boolean variables.
- Arithmetic operations.
- Modular program structure.
- Importing functions from another Python file.
- The `main()` function as the program's entry point.
- The `if __name__ == "__main__":` guard for controlling module execution.

## Future Improvements

Possible extensions for the project include:

- Leaderboard for storing high scores.
- Odd/even hints.
- Hot/cold feedback based on distance from the secret number.
- Two-player mode.
- Additional difficulty levels.
- Persistent score storage.