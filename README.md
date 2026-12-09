# API and Socket Code Sample (Unity)

Reusable sample code for talking to a backend from Unity: a Socket.IO client with automatic reconnection, plus a singleton web-request manager with success and failure callbacks.

## What is included

- **`SocketManagerVC`**: connects on start, registers and removes listeners for server events (`mask_event`, `ball_frame`), and exposes connect and disconnect `UnityEvent`s.
- **`Game.cs` (`Lobby`)**: Socket.IO connection setup with reconnection enabled (up to 100 attempts, 1 s delay, 10 s timeout) and handlers for the connect, reconnect and disconnect events.
- **`WebRequestManager`**: singleton that wraps GET requests and reports back through success and failure callbacks.
- **`ClassStrutures.cs` and `Constants.cs`**: payload classes and server URL constants.

## Requirements

- Unity
- The BestHTTP package (provides the Socket.IO client and `HTTPManager`)
- A `ServerCommunication` helper in your project for the web requests

## Usage

Copy `Script/SocketSpecial/` into a Unity project, set the server base URL in `Constants.cs`, and add `SocketManagerVC` to a scene object. The sample scene is in `Scene/`.
