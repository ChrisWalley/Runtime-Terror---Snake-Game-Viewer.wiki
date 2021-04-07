Welcome to the Runtime-Terror---Snake-Game-Viewer wiki!

The Snake Game viewer is comprised of 3 main components: the viewer, the data-cache, and the client.

The client reads gamestates from the SnakeAI server, and passes them along to the data-cache. 
The data-cache stores information from the client, and organizes it in a structure that is easily readable by the viewer and the rest of the UI components.
The viewer reads information from the data-cache, and displays whatever the current gamestate is.

