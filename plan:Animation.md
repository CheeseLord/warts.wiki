## How do I shot time ticks?

Basic ideas:

* Server is in charge.
* Clients will get ticks from the server from time to time.
* Client should know the target tickrate, so it can speculatively animate things.
* Means it'll need to sync up when it gets a message from the server and it's inevitably off by a bit (or a lot).

Possible difficulties:

* If an enemy unit changes direction but we don't find out until after animating it in its old direction, it'll need to "teleport" a bit.
* Probably nothing to be done about that.
* Need to send some information about where the enemy units are going.
* But don't send information about future moves, because that gives unfair animation. Just the current destination.
  * Well, maybe when we're like 2 ticks away from current destination, if there's a move queued, then send it.

Plan for how to proceed:

* First, add very long ticks to the server. Like 1s or 2s. Have the obelisks teleport on the next tick, rather than immediately.
* Next, have the obelisks "move" by a series of small teleports, one on each tick. Still a server-only change.
* Then have the _client_ interpolate between those teleports, so that the obelisks look like they're moving smoothly (or at least, as smoothly as possible given the client's framerate).
  * I'm not sure how much work we want to put in at this stage to have the obelisks not all be 1/10 second behind the server.
* Once the client is interpolating, then I think we're ready to start animating them. Probably using the panda, because none of us know how to create our own animations yet.
* ???
* Profit