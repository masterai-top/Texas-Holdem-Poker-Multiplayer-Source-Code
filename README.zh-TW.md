# 多人即時德州撲克聯盟平台原始碼 | 俱樂部、私人桌、AOF、SNG 與 MTT

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | [English](README.en.md) | [圖文專案網站](https://masterai-top.github.io/Texas-Holdem-Poker-Multiplayer-Source-Code/zh-tw/)

![多人德州撲克房間列表](docs/assets/images/room-list.png)

本專案聚焦 **多人即時德州撲克聯盟與俱樂部平台**，涵蓋房間大廳、聯盟、私人桌、好友局、快速遊戲、SNG、MTT，以及 AOF、短牌、奧馬哈等玩法相關模組。倉庫包含 C++ 遊戲邏輯、Tars 介面、Protocol Buffers、Unity/XLua 資料和玩法時序圖。

## 產品與玩法功能

| 模組 | 說明 |
|---|---|
| 大廳與房間 | 房間列表、入桌、座位、籌碼及牌局狀態 |
| 俱樂部與聯盟 | 組織、成員、私人桌與好友局流程 |
| 多人牌桌 | 2/6/9 人桌、行動、下注、結算和戰績 |
| 快速遊戲 | 配對、自動分桌、開局與返回大廳 |
| 賽事 | SNG/MTT 報名、牌桌和比賽狀態資料 |
| 擴充玩法 | 標準德州、AOF、短牌、奧馬哈和保險方向 |

| 牌桌畫面 | 九人桌畫面 |
|---|---|
| ![多人即時牌桌](docs/assets/images/table-game.png) | ![九人德州撲克牌桌](docs/assets/images/table-nine.png) |

## 联系：

Telegram `@xuzongbin001` 

Email `masterai918@gmail.com` 

## 技術架構

- C++ 牌局狀態、座位、行動、計分與玩家資訊
- Tars 服務、GM 介面及應用設定
- 登入、大廳、訂單、戰績和 MTT 的 Protocol Buffers 資料
- Unity Packages、XLua 工具與 Lua 規範
- MySQL/Redis 相關配置與資料操作需按目前程式碼驗證

## 流程圖

| 私人局 | 快速遊戲 | SNG |
|---|---|---|
| ![私人局流程](docs/assets/images/private-game-flow.png) | ![快速遊戲流程](docs/assets/images/quick-game-flow.png) | ![SNG 流程](docs/assets/images/sng-flow.png) |

部署前請驗證依賴、效能、斷線恢復、資料一致性、授權和所在地規範。公開 README 不構成效能或完整交付保證。

