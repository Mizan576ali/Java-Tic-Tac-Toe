# Java Tic-Tac-Toe

A console-based Tic-Tac-Toe game developed using Java that supports a dynamically sized board and two-player gameplay.

## Features

- **Dynamic Board Size:** Allows players to choose the board dimensions.
- **Two-Player Gameplay:** Supports two players with custom names.
- **Move Validation:** Prevents players from selecting invalid or already occupied cells.
- **Retry Mechanism:** Gives players another chance when an invalid move is entered.
- **Win Detection:** Checks rows, columns, and both diagonals to determine the winner.
- **Draw Detection:** Declares a draw when the board is filled without a winner.
- **Enum-Based Game Outcomes:** Uses an enum to represent move results.

## Technologies Used

- Java
- Arrays (`char[][]`, `boolean[][]`)
- Methods
- BufferedReader
- Enums
- Conditional statements and loops

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/Mizan576ali/Java-Tic-Tac-Toe.git
   ```

2. Navigate to the project directory.



3. Run the program:

   ```bash
   java TicTacToe
   ```

## Gameplay

- Enter the board size.
- Enter the names of both players.
- Players take turns selecting row and column positions.
- Invalid moves are rejected, with a limited number of retry attempts.
- The game announces the winner or a draw.



## Author

Mizan Ali
