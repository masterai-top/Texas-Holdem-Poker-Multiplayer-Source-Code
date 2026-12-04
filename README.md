# 多人实时德州扑克联盟平台源码 | 俱乐部、私人桌、AOF、SNG 与 MTT

[简体中文](README.md) | [繁體中文](README.zh-TW.md) | [English](README.en.md) | [图文项目网站](https://masterai-top.github.io/Texas-Holdem-Poker-Multiplayer-Source-Code/zh-cn/)

![多人德州扑克房间列表](docs/assets/images/room-list.png)

这是一个面向 **多人实时德州扑克联盟与俱乐部** 的源码项目，包含房间大厅、俱乐部/联盟、私人桌、多人牌桌、快速游戏、SNG、MTT，以及 AOF、短牌、奥马哈等玩法相关模块。仓库还包含 C++ 游戏逻辑、Tars 接口、Protocol Buffers 协议、Unity/XLua 相关文件和玩法时序图，适合做技术评估与二次开发研究。

> 本仓库的独立定位是“联盟与多玩法实时平台”。它不是单纯的牌型计算示例，也不与账号下的完整解决方案、赛事平台或积分大厅仓库使用完全相同的关键词。可运行范围、依赖和交付内容应以当前代码与书面清单为准。

## 产品功能

| 模块 | 公开资料可观察到的能力 |
|---|---|
| 大厅与房间 | 房间列表、玩家入桌、座位、筹码及牌局状态 |
| 俱乐部与联盟 | 俱乐部/联盟组织、私人桌、好友局和成员相关流程 |
| 多人实时牌桌 | 2 人、6 人、9 人桌，行动顺序、下注、结算与记录 |
| 快速游戏 | 快速匹配、入桌、开始、行动、结束和返回大厅流程 |
| 赛事系统 | SNG 与 MTT 协议、报名、牌桌及比赛状态相关资料 |
| 多种玩法 | 标准德州、AOF、短牌、奥马哈及保险等扩展方向 |
| 管理与数据 | GM 服务、配置、数据库操作、订单和战绩协议资料 |

## 玩法流程

私人局由创建/加入房间开始，玩家完成入座与准备后进入牌局。服务端负责发牌、合法动作、下注轮、终局结算和记录；快速游戏增加匹配与自动分桌；SNG/MTT 还包含报名、开赛条件、桌间状态和排名流程。

```text
登录/大厅 -> 俱乐部或联盟 -> 创建/加入私人桌
          -> 入座与准备 -> 发牌 -> Fold/Call/Raise
          -> 结算与战绩 -> 下一局或返回大厅
```

### 真实产品界面

| 多人牌桌 | 九人牌桌 |
|---|---|
| ![多人实时德州牌桌](docs/assets/images/table-game.png) | ![九人德州扑克牌桌](docs/assets/images/table-nine.png) |

## 技术结构

- **服务端逻辑**：C++ 牌局状态、开始/结束、计分、座位和玩家信息
- **服务接口**：Tars 服务与 GM 接口文件
- **协议层**：登录、大厅、订单、战绩、MTT 和通用结构的 Protocol Buffers 资料
- **客户端资料**：Unity Packages、XLua 工具与 Lua 规范文档
- **数据与配置**：数据库操作、应用配置、游戏参数和基础服务配置
- **玩法文档**：Private、快速游戏、SNG 时序图及玩法说明文档

### 可验证的流程图

| 私人局流程 | 快速游戏流程 | SNG 流程 |
|---|---|---|
| ![德州扑克私人局时序图](docs/assets/images/private-game-flow.png) | ![德州扑克快速游戏时序图](docs/assets/images/quick-game-flow.png) | ![德州扑克 SNG 时序图](docs/assets/images/sng-flow.png) |

## 联系：

Telegram `@xuzongbin001` 

Email `masterai918@gmail.com` 

## 评估建议

1. 按仓库中的工程依赖、配置和协议文件确认可构建范围。
2. 独立验证并发、延迟、断线恢复、资金/积分一致性与安全边界。
3. 核对 `LICENSE`、第三方库、素材、支付和地区法规。
4. 不把 README 中的营销表述当作性能、运营或完整交付保证。

## 图文文档

- [简体中文](https://masterai-top.github.io/Texas-Holdem-Poker-Multiplayer-Source-Code/zh-cn/)
- [繁體中文](https://masterai-top.github.io/Texas-Holdem-Poker-Multiplayer-Source-Code/zh-tw/)
- [English](https://masterai-top.github.io/Texas-Holdem-Poker-Multiplayer-Source-Code/en/)

