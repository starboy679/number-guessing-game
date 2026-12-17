# Number Guessing Game

A command-line number guessing game built with Bash and PostgreSQL. The application generates a random number, guides players through their guesses, and stores player statistics and game results in a relational database.

## Project Overview

Players attempt to guess a randomly generated secret number between 1 and 1000.

The application identifies whether a player is new or returning:

- **New players:** Their usernames are registered in the database.
- **Returning players:** Their previous game count and best game are displayed.

After successfully guessing the number, the application saves the result and the number of attempts to PostgreSQL.

## Technologies

- Bash
- PostgreSQL
- SQL
- psql CLI

## Project Files

| File | Description |
|---|---|
| `number_guess.sh` | Interactive game logic and database operations. |
| `number_guess.sql` | Database schema, constraints, and sample records. |

## Database Structure

The project uses two relational tables:

- **users:** Stores unique user IDs and usernames.
- **games:** Stores game IDs, player IDs, and the number of guesses.

A foreign key connects each game to its corresponding player.

## Key Features

- Generates random numbers between 1 and 1000.
- Accepts interactive player input.
- Provides higher-or-lower hints.
- Validates integer input.
- Registers new players automatically.
- Recognizes returning players.
- Tracks total games played.
- Calculates each player's best game using the minimum number of guesses.
- Saves completed games in PostgreSQL.

## How to Play

Clone the repository:

```bash
git clone https://github.com/starboy679/number-guessing-game.git
cd number-guessing-game
```

Restore the database:

```bash
psql -U postgres -f number_guess.sql
```

Make the script executable:

```bash
chmod +x number_guess.sh
```

Start the game:

```bash
./number_guess.sh
```

Follow the terminal instructions and try to guess the secret number!

## Skills Demonstrated

- Bash scripting
- Variables, loops, and conditional statements
- Random number generation
- Input validation and regular expressions
- SQL INSERT and SELECT statements
- Aggregate functions such as COUNT and MIN
- Database relationships and constraints
- Connecting shell scripts to PostgreSQL

## Author

**Abdalbagi Mokhtar**

GitHub: [@starboy679](https://github.com/starboy679)

Part of the [freeCodeCamp Relational Database Certification](https://www.freecodecamp.org/learn/relational-database/).
