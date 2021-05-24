## About the Fake Server

The fake server is a test server that exists to mimic the SnakeAI server, and provide the Game Viewer with realistic fake gamestates when the actual server is not running.

At the moment we are simply hosting JSON files on our github, and requesting those files and parsing the JSON on the client side. This allows for easier communication, especially for statistics testing but is difficult to set up to handle variable gamestates. This approach was chosen when we were notified that the server was now able to provide much of our statistics focused requests, and so there is little need for a database.


# Deprecated:

The previous server used [Socket.io](https://socket.io/) as our means of communication between the client and the server, and [Express (v4)](https://expressjs.com/) for hosting our route HTML.


***

## Setup

As a pre-requisite you'll have to install [Node.js](https://nodejs.dev/), as well as ensure you have the following libraries through npm:

[Socket.io](https://socket.io/)

[Express (version 4)](https://expressjs.com/)

[HTTP](https://nodejs.org/api/http.html)

To run the viewer simply navigate to the `fakeserver` directory and run `node app.js`

***
### app.js
The main logic for the server is found in app.js. 

Here we set up a webserver running on port 3001, display our index.html page, and setup the Socket.io connection.
***


### index.js
The index.js exists to allow for easy monitoring if the server is up and running.

First we import express:

`const express = require("express");`

`const router = express.Router();`

The we set the page to display some information:

`
router.get("/", (req, res) => {
  res.send({ response: "I am alive" }).status(200);
});`

`module.exports = router;`