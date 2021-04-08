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

To run the viewer simply navigate to the main directory and run `npm start`

***

## Known issues

At the moment you will have to use a [CORS manipulating extension](https://chrome.google.com/webstore/detail/moesif-origin-cors-change/digfbfaphojjndkpccljibejjbppifbc) in order for the page to communicate with the server. It is an issue with the header and will be fixed soon.

***