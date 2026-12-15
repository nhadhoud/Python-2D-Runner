# Python 2D Runner

A Pygame runner with procedurally generated levels and a MySQL leaderboard.

## Setup

1. Install Python 3 and start a local MySQL server. MariaDB 11.8 also works.
2. From the repository directory, install the Python dependencies:

   ```sh
   python -m pip install pygame mysql-connector-python
   ```

3. In MySQL, create a database and an account for the game. Run this once as a database administrator, replacing the example password:

   ```sql
   CREATE DATABASE runner_scores;
   CREATE USER 'runner'@'127.0.0.1' IDENTIFIED BY 'replace-this-password';
   GRANT CREATE, SELECT, INSERT, UPDATE ON runner_scores.* TO 'runner'@'127.0.0.1';
   ```

   Use `127.0.0.1` in both the account and the config so the TCP connection matches the grant. The game creates the `players` table in the configured database. It does not need permission to create other databases.
4. Edit `config.ini` locally. Keep your password out of Git.

   ```ini
   [database]
   host = 127.0.0.1
   user = runner
   password = replace-this-password
   database = runner_scores
   ```

5. From the repository directory, run `python main.py`.

## Controls

- Click **Play**, type a player name and click the confirmation button.
- Press **Space** to reverse direction and avoid obstacles. Press **Esc** to pause.
- Open **Leaderboard** from the main menu to see high scores.

## Troubleshooting

- **Could not initialise database**: Check that MySQL is running, the database in `config.ini` already exists and the game's account has the grants above.
- **No module named pygame or mysql**: Install the dependencies with the same Python interpreter used to launch the game.
- **Missing config or images**: Run from the repository directory so the game can find `config.ini` and `assets/`.
