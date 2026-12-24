# Python 2D Runner

A Pygame runner with procedurally generated levels and a MySQL leaderboard.

## Quick start (no leaderboard)

From the repository directory, install Python 3 and run:

```sh
python -m pip install pygame mysql-connector-python
python main.py
```

You can play without a database. Scores are not saved while the leaderboard is unavailable.

## Optional leaderboard setup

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
4. Copy `config.example.ini` to `config.ini` and edit the local copy with your account details. Git ignores `config.ini`. If updating an existing checkout, back up your local configuration outside the repository before pulling, then restore it as the ignored `config.ini`. Keep the same database to retain existing scores.

   ```ini
   [database]
   host = 127.0.0.1
   user = runner
   password = replace-this-password
   database = runner_scores
   ```

5. From the repository directory, run `python main.py`.

## Controls

- Click **Play**, type a player name (up to 15 characters), then press **Enter** or click the confirmation button. Blank names are rejected. If the leaderboard is enabled, choose a name that is not already taken.
- Press **Space** to reverse direction and avoid obstacles. Press **Esc** to pause.
- Open **Leaderboard** from the main menu to see high scores.

## Troubleshooting

- **Could not initialise database**: Check that MySQL is running, the database in `config.ini` already exists and the game's account has the grants above.
- **No module named pygame or mysql**: Install the dependencies with the same Python interpreter used to launch the game.
- **Leaderboard unavailable**: Check that `config.ini` exists beside `main.py` and that the server is running. Restart the game after restoring the connection.
- **Missing images**: Run from the repository directory so the game can find `assets/`.
