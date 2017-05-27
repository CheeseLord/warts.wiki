# Decisions we've made, and the reasons we made them

## Architecture

* Have a "graphics interface" between the graphics and the client backend.
  * This is to minimize the size of the graphics, because it's much harder to test than the rest.

### Client/server responsibility split

* Do pathfinding on the server.
  * Why did we think this was a good idea??