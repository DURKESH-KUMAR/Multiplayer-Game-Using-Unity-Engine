# Multiplayer Shooter (Unity + Photon)

> An online third-person team shooter built with Unity and Photon PUN 2.

Players connect to Photon, create or join a room, and fight in two teams until the match timer ends.

## Features

- Online rooms with a room browser, player list and usernames
- Two teams with separate spawn areas and a scoreboard
- Shooting with ammo, reloading and synchronised damage
- Third-person movement with sprinting, jumping and a collision-aware camera
- Player name tags and match timer

## Controls

| Action | Input |
| --- | --- |
| Move | WASD |
| Look | Mouse |
| Sprint | Shift |
| Jump | Space |
| Fire | Left mouse button |
| Scope | Right mouse button |
| Reload | R |

## Files

- `Assets/Game/Scripts/Multiplayer/` - connection, rooms, teams and spawning
- `Assets/Game/Scripts/PlayerControls/` - input handling
- `Assets/Game/Scripts/PlayerMovement/` - movement, camera, animation and health
- `Assets/Game/Scripts/ShootingController/` - weapon firing and reloading
- `Assets/Game/Scripts/UIScripts/` - scoreboard, timer and name tags
- `Assets/Scenes/` - MainMenu, Game and End

## Getting started

```bash
git clone --depth 1 https://github.com/DURKESH-KUMAR/Multiplayer-Game-Using-Unity-Engine.git
cd Multiplayer-Game-Using-Unity-Engine
```

The repository is large (about 0.9 GB), so `--depth 1` skips the older history.

1. Install Unity **6000.3.1f1** through Unity Hub.
2. In Unity Hub choose **Add project from disk** and select the project folder.
3. Open `Assets/Scenes/MainMenu.unity` and press **Play**.
4. Create a Photon PUN app at [photonengine.com](https://www.photonengine.com/) and enter its App ID in **PhotonServerSettings**.
5. To test alone, make a build and run it next to the editor.

## Related projects

- [Multiplayer-Shooter-Game](https://github.com/DURKESH-KUMAR/Multiplayer-Shooter-Game) contains the same project files.
- [Multiplayer Transformer Game](https://github.com/DURKESH-KUMAR/Multiplayer-Transformer-Game-Unity-Photon) and [AZI Protocol](https://github.com/DURKESH-KUMAR/AZI-PROTOCOL-WINDOWS) share many of its scripts and assets.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
