# Welcome to the Runtime-Terror _Snake Game Viewer_  wiki!

## About
The Snake Game Viewer is a web based interface for viewing the games of snakes competing in the the [Wits SnakeAI challenge](https://snake.wits.ai/).
It will allow users to watch any running games in real-time, as well as allow for rewinding and viewing past games.
***

## What makes up the game viewer
The Snake Game viewer is comprised of 3 main components: the viewer, the data-cache, and the socket client.

* The socket client reads gamestates from the SnakeAI server, and passes them along to the data-cache. 
* The data-cache stores information from the client, and organizes it in a structure that is easily readable by the viewer and the rest of the UI components.
* The viewer reads information from the data-cache, and displays whatever the current gamestate is.

***

## Setup

As a pre-requisite you'll have to install [Node.js](https://nodejs.dev/), as well as ensure you have the following libraries through npm:

[Socket.io](https://socket.io/)

[Express (version 4)](https://expressjs.com/)

[HTTP](https://nodejs.org/api/http.html)

[Axois](https://www.npmjs.com/package/axios)

To run the viewer simply navigate to the main directory and run `npm start`

***

## Design
The snake game viewer client is designed to connect via the Socket.io interface to the server providing the gamestate updates. On connection the server will save the client's socket ID and will send through an initial JSON describing the current divisions, as well as the players in each division and the current game "tick" of each game. The client will then select a division to view, and this will trigger a request to be sent through to the server, containing an ID token corresponding to the requested game. On reception of this token, the server then assigns the referenced game ID to the clients socket ID, and begins to provide an updated JSON on each new gamestate. This gamestate JSON will describe the position of the objects, snakes and apple, as well as the current decay of the apple, current points for each user, and the current game "tick". These values will then be parsed by the client, and used to fill in the viewer and leaderboard. At the end of each game, an end state is sent through, and the viewer will display the leader board and scores for the last viewed game. After a few seconds the first game state of the next queued game will be sent through, and the viewer will again display the game progress in the current division.

On the server side, we maintain a list of currently running games, as well as a reference of currently connected sockets to the game division they are currently viewing. On each game tick, an updated gamestate is sent through to every connected socket that has a linked game. At the end of each game, each user's score and position is saved to a database, for record keeping and analysis purposes.

***

## UI
The user interface was designed in 3 sections: the division selection, the game viewer and the leaderboard.

In the division selection the user is able to select which game (by division) they want to watch. This information feeds to the viewer in the centre, which displays the current gamestate of the game taking place in the selected division. The user is also able to interact with the viewer and can pause the game, rewind, fast-forward or skip to any past gamestate by using the buttons displayed beneath the viewer or by clicking on the interactive progress bar. Finally the leaderboard area on the left displays the rankings of all players in all divisions, and can be sorted by name, division or score. There is also a statistics page that the user can select in order to view their progress along the divisions as well as other data such as number of kills of a user and their longest length they have achieved. 
***

## Known issues


***