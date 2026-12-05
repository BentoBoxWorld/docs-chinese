# 玩家指南 { #player-guide }

第一次进 BentoBox 服务器？这页带你快速上手：领岛、拉朋友、守住自己的地盘、到处跑图，一次讲清楚。

!!! info "不同服务器，命令不一样"
    这页用的是 SkyBlock（BSkyBlock）的命令 `/island`。其他游戏模式有自己的命令，比如 OneBlock 是 `/ob`，AcidIsland 是 `/ai`，CaveBlock 是 `/cave`。看到 `/island` 换成你玩的模式就行。有些服务器还会关掉部分功能或改默认设置，以服务器为准。

## 开始使用 { #get-started }

输入 **`/island`**，就这么简单。

- 还没有岛？先选一个岛的类型（如果有得选），然后直接传送过去。
- 已经有岛了？`/island` 随时带你回家。

搞定，剩下的都看你心情。

## 四处移动 { #getting-around }

| 命令 | 作用 |
|---|---|
| `/island` 或 `/island go` | 传送回自己的岛 |
| `/island sethome` | 把脚下的位置设为家 |
| `/island sethome <name>` | 再设一个带名字的家（服务器允许多个家时） |
| `/island go <name>` | 传送到指定名字的家 |
| `/island homes` | 查看所有的家 |
| `/island spawn` | 传送到游戏模式的出生点 |
| `/island info` | 查看脚下这座岛的信息 |
| `/island near` | 查看附近都有哪些岛 |

## 与朋友一起玩 { #playing-with-friends }

想让朋友来帮忙？有两种玩法。

**直接组队。** 队友和你永久共享一座岛。

1. 发邀请：`/island team invite <name>`。对方必须在线。
2. 对方输入 `/island team accept` 接受（弹出窗口的话，点**接受**就行）。

反悔了？`/island team uninvite <name>` 撤回邀请。没人理的邀请会自动过期，大多数服务器是一天。

!!! warning "加入别人的岛之前想清楚"
    接受组队邀请，通常意味着**你自己的岛就没了**。系统会先让你确认。有些服务器还会清空你的背包。

**不组队，只来帮忙。** 对方保留自己的岛。

- `/island team trust <name>`：一直能帮忙，直到你用 `/island team untrust <name>` 把人移出。
- `/island team coop <name>`：能帮忙到你们队所有人都下线为止。

输入 **`/island team`** 打开菜单，查看队伍、邀请玩家、管理等级都在这里。

| 命令 | 作用 |
|---|---|
| `/island team leave` | 退出队伍。岛主得先把岛转给别人才能退 |
| `/island team kick <name>` | 踢出成员 |
| `/island team promote <name>` | 提升成员权限 |
| `/island team demote <name>` | 降低成员权限 |
| `/island team setowner <name>` | 把岛转给队里的另一个成员 |

## 保护你的岛屿 { #keeping-your-island-safe }

岛默认就是受保护的。访客可以随便逛，但没有你的允许，挖不了方块、开不了箱子、也动不了你的动物。

打开 **`/island settings`**，决定访客、合作玩家、信任玩家和队友各能干什么。点一下设置，就会轮流切换允许的等级。

| 命令 | 作用 |
|---|---|
| `/island settings` | 设置每个等级能做什么 |
| `/island lock` | 锁岛，访客进不来（再输一次解锁） |
| `/island expel <name>` | 把访客请出你的岛 |
| `/island ban <name>` | 禁止某个玩家上你的岛 |
| `/island unban <name>` | 解除禁止 |
| `/island banlist` | 查看被禁止的玩家 |

有什么操作被拦了又不知道为啥？提示消息一般会写清楚。问问岛主，或者看看 `/island settings`。

## 你的岛屿 { #your-island }

| 命令 | 作用 |
|---|---|
| `/island setname <name>` | 给岛起名 |
| `/island resetname` | 删除岛名 |
| `/island language` | 切换 BentoBox 消息的语言 |
| `/island reset` | 换一座新岛从头再来。**旧岛会被删掉！** 有些服务器会限制重置次数 |

## 你的服务器可能有的额外功能 { #extras-your-server-may-have }

服务器可以装附属来加功能。常见的有这些：

| 命令 | 附属 | 作用 |
|---|---|---|
| `/island level` | [Level](../addons/Level/index.md) | 计算岛屿等级 |
| `/island top` | [Level](../addons/Level/index.md) | 查看岛屿排行榜 |
| `/island challenges` | [Challenges](../addons/Challenges/index.md) | 打开挑战菜单 |
| `/island warps` | [Warps](../addons/Warps/index.md) | 查看玩家传送点。在告示牌第一行写 `[Welcome]` 就能加上你自己的 |
| `/island bank` | [Bank](../addons/Bank/index.md) | 全岛共用的银行 |
| `/island fly` | [IslandFly](../addons/IslandFly/index.md) | 在自己岛上飞 |

想看所有能用的命令？输入 `/island help`。

## 直播与视频 { #streaming }

!!! tip "主播们，欢迎来玩！"
    用 BentoBox 的游戏模式开直播、做视频，尽管来！把直播间或视频链接发到 [BentoBox 的 Discord](https://discord.bentobox.world)，BentoBox 团队会帮你推荐。

**直播与视频规范**

- 个人、公司、签约主播都可以，放心播
- 可以开收益、留录播、做切片
- 简介里放个 [docs.bentobox.world](https://docs.bentobox.world) 的链接，我们会很开心

Minecraft 本身的直播规则请遵守 [Mojang 的使用准则](https://www.minecraft.net/usage-guidelines)。在服务器里玩的时候，也记得看看那个服务器的规矩。
