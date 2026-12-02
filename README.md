# Unity Multiplayer Game

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logoColor=white)
![Unity](https://img.shields.io/badge/Unity_6-000000?style=flat-square&logo=unity&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

Online multiplayer shooter with dedicated server, built with Unity Netcode.

> [!NOTE]
> Proof of concept from 2026. Playable, but not a finished game. It stays as it is.

---

## About

This project started from my interest in multiplayer architecture. I wanted to understand networking, real time synchronization and server authority by building a small shooter from scratch. The idea was to host the game myself on my own self-built home server, as a proof of concept and learning project rather than a full game. The server runs headless on Linux in Docker, and players connect with a Windows client.

---

## Features

- Online matches on a dedicated server (Unity Netcode for GameObjects)
- Server authoritative shooting with hit effects and tracers
- First and third person camera
- Modular weapon system based on ScriptableObjects (damage, magazine size, fire rate, reload, range)
- Health, damage zones and respawn points
- Reload and ammo UI, player names, pause menu
- Basic shop

---

## Tech

C# · Unity 6 (6000.0.25f1) · Netcode for GameObjects · Unity Transport · URP · Docker

---

## Getting Started

### Play (Windows)

1. Download the latest version from the [Releases](../../releases) page
2. Extract the ZIP and open the `Windows` folder
3. Run `Unity-Multiplayer-Game.exe`
4. Enter the server IP and join

### Host a Server (Linux, Docker)

1. Copy the contents of the `LINUX` folder from the release to your server
2. Make sure the server binaries, `dockerfile` and `docker-compose.yml` are in the same folder
3. Start it

   ```bash
   docker compose up -d --build
   ```

→ The server listens on port `7777/udp`

### Open in Unity

1. Open the project in Unity Hub with Unity 6000.0.25f1
2. ParrelSync is included, so you can test with several editor instances at once

---

## Project Structure

```
Assets/Scripts/Player/            movement, shooting, health, pause
Assets/Scripts/ServerLogic/       spawning, network transform
Assets/Scripts/ScriptableObjects/ weapon data and catalog
Assets/Scripts/UI/                menus, shop, bars, name display
dockerfile, docker-compose.yml    dedicated server container
```

---

## Status

| Area | State | Note |
|---|---|---|
| Networking and dedicated server | ✓ Done | Docker on Linux |
| Shooting and weapon system | ✓ Done | Modular, data driven |
| Shop | ✓ Done | Basic version |
| Main menu and pause screen redesign | ✗ Not finished | Branch `T-0001` |
| Player controller refactoring | ✗ Not finished | Branch `T-0011` |
| Development | ✗ Stopped | Proof of concept, kept as it is |

---

## Screenshots

<p align="center">
  <img src="docs/duel.gif" alt="Two clients on the dedicated server, side by side" width="100%">
  <br>
  <em>Two Windows clients connected to the Docker server, side by side</em>
</p>

<p align="center">
  <img src="docs/walls.gif" alt="Building walls in third person" width="60%">
</p>

| Main menu | First person | Third person |
|---|---|---|
| ![Main menu](docs/menu.png) | ![First person](docs/firstperson.png) | ![Third person](docs/thirdperson.png) |

> Recorded with the `Pre-Alpha` release, which is older than the weapon system, ammo UI and shop.

---

## Credits

Uses [ParrelSync](https://github.com/VeriorPies/ParrelSync) (MIT) for multi instance testing.

---

## License

[MIT](LICENSE) © 2026 MrXMrQ
