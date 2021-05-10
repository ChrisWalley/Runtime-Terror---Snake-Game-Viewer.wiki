The purpose of the database is to store the information from all past games, to enable to creation of statistics to show on the analysis page of the website.

Each time a new player is detected, their details will be added as an entry into the PLAYERS table. Every time a game ends, its details will be added into the GAMES table, and the scores of all the players who competed in that game will be added to the SCORES table, with foreign keys linking each unique score entry to a player and game. This linking is important, as multiple players compete in a single game, and multiple games take place at once, and so unique identification of a score for a specific player in a specific game cannot be done by just the username, or timestamp.

![ERD](https://i.imgur.com/d8s4AYq.png)