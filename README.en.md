# Real-Time Multiplayer Texas Holdem League Source Code

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | [English](README.en.md) | [Visual documentation](https://masterai-top.github.io/Texas-Holdem-Poker-Multiplayer-Source-Code/en/)

![Multiplayer poker room list](docs/assets/images/room-list.png)

This repository documents a **real-time multiplayer Texas Holdem league and club platform** with room lobbies, private friend tables, 2/6/9-player games, quick play, SNG, MTT, and extension paths for AOF, Short Deck, Omaha, and insurance. It includes C++ game logic, Tars interfaces, Protocol Buffers, Unity/XLua materials, and gameplay sequence diagrams.

## Product features

| Area | Documented scope |
|---|---|
| Lobby and rooms | Room discovery, joining, seating, stacks, and game state |
| Clubs and leagues | Organisations, members, private tables, and friend-game flows |
| Real-time tables | Player actions, betting rounds, settlement, and records |
| Quick play | Matchmaking, automatic seating, game lifecycle, and lobby return |
| Tournaments | SNG/MTT protocols, registration, tables, and tournament state |
| Game variants | Texas Holdem, AOF, Short Deck, Omaha, and insurance directions |

| Multiplayer table | Nine-player table |
|---|---|
| ![Real-time multiplayer poker table](docs/assets/images/table-game.png) | ![Nine-player Texas Holdem table](docs/assets/images/table-nine.png) |

## Technical structure

- C++ game state, seating, actions, scoring, and player information
- Tars services, GM interfaces, configuration, and database operations
- Protocol Buffers for login, lobby, orders, game records, and MTT
- Unity package metadata, XLua tools, and Lua conventions
- Private-game, quick-play, and SNG sequence diagrams

## Verification

Independently verify build dependencies, concurrency, latency, reconnect behaviour, data consistency, licensing, third-party assets, and regional requirements. README descriptions are not performance or delivery guarantees.

## Contact：

Telegram `@xuzongbin001` 

Email `masterai918@gmail.com` 
