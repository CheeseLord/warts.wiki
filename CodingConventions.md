## Coding Conventions

Import order:
* Core Python modules
* Panda3D
* Twisted
* src.shared
* src.client (for client code) or src.server (for server code).
  * Only client modules should import from src.client; only server modules should import from src.server. No module should import both client and server code.