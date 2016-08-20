## Coding Conventions

Import order:
* Core Python modules
* Panda3D
* Twisted
* src.shared
* src.client (for client code) or src.server (for server code).
  * No module should be importing both client and server code.