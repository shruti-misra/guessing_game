# Rust Guessing Game

A command-line guessing game built in Rust. The program generates a random number between 1 and 100, prompts the player for a guess, and gives feedback ("Too small!", "Too big!", "Very Close" or "You win!") until the correct number is found.

## Features
* **Random Generation:** Generates a unique number each game using the `rand` crate.
* **Input Validation:** Error handling protects against crashes if a player types non-numeric text.
* **Interactive Loop:** Continues playing until you guess the correct answer.

## Credits & Documentation
This project was built while following the official Rust documentation. For the full tutorial and code breakdown, see [The Rust Programming Language Book - Guessing Game](https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html).

## How to Run
1. Make sure you have [Rust installed](https://rust-lang.org).
2. Clone this repository and navigate into the folder.
3. Run the game using Cargo:
   ```bash
   cargo run
   ```
