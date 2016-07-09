## Things to figure out how to do before we dive into coding

### Network communications

* How can one of us create a server and another of us connect to it?
  * Need a public IP, do something with the firewall
  * Joel says this should be possible
* How do I shot UDP?
* (theoretically done) How to avoid EADDRINUSE when shutting down
  * In Spiffy, we decided that the answer was to shut down the clients before the server (see http://hea-www.harvard.edu/%7Efine/Tech/addrinuse.html), which means having a structured shutdown procedure where the server probably tells all the clients to disconnect, gives them some time to disconnect, and then shuts down itself.

### Panda3D

* Text, menus, GUIs
* (done) Import models
* Move and turn models (smoothly)
* Use model animations
* Make a model follow the ups and downs of the ground on which it walks
* Play sound
* (done) Detect keyboard and mouse input
* (mostly done) Convert mouse click location to world coordinates

### Modeling

* How to texture a model (and have the texture visible in Panda3D)
* How to add animations to a model
* More?? I'm not sure we know all of the problems here.



## Architectural questions to solve before we get too far in the coding

* What library/framework to use for networking? Bare sockets are kind of a pain...
  * Let's try Twisted. [Panda3D's website](https://www.panda3d.org/manual/index.php/Main_Loop) says that Panda3D doesn't need to own the event loop, and in fact specifically names Twisted as an example of where you wouldn't want it to.
* How to keep client and server in sync?