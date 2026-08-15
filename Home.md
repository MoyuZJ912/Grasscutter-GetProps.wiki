# GetProps 使用手册

> 插件版本：v1.0
> 适用服务端：LunaGC / Grasscutter 系列（plugin API 2）
> 更新时间：2026-08-15

---

## 目录

1. [插件简介](#1-插件简介)
2. [安装](#2-安装)
3. [权限体系](#3-权限体系)
4. [命令通用规则](#4-命令通用规则)
5. [命令功能板块](#5-命令功能板块)
   - [5.1 格式化设置](#51-格式化设置-formatted)
   - [5.2 玩家状态](#52-玩家状态-player)
   - [5.3 场景与实体](#53-场景与实体-scene--entity)
   - [5.4 角色](#54-角色-char)
   - [5.5 武器装备](#55-武器装备-weapon)
   - [5.6 任务](#56-任务-quest)
   - [5.7 背包](#57-背包-inventory)
   - [5.8 账号管理](#58-账号管理-account)
6. [完整示例](#6-完整示例)
7. [输出与本地化](#7-输出与本地化)
8. [常见问题 FAQ](#8-常见问题-faq)
9. [权限授予速查](#9-权限授予速查)

---

## 1. 插件简介

GetProps 是一个**只读**调试辅助插件。通过 `/getprop` 命令查看玩家账户、角色、背包、任务、场景实体等服务器实时数据，方便排查协议、任务、场景、每日委托等问题。

**特性：**

- 三级权限控制，防止普通玩家窥探他人数据
- `@UID` 选择器查询任意在线/离线玩家
- 格式化 / 原始输出两种模式（raw 模式适合脚本抓取）
- 中文/英文输出，按玩家客户端语言自动切换
- 实体本地化名称：怪物、元素方碑等 Gadget、NPC、角色、掉落物都会显示名称
- 查询过程只读，不修改任何玩家、场景、账号数据

---

## 2. 安装

1. 将 `GetProps.jar` 放入服务器插件目录：

   ```
   Server\LunaGC\plugins\GetProps.jar
   ```

2. 重启服务器。看到以下日志即加载成功：

   ```
   GetProps enabled — use /getprop to inspect server state.
   ```

3. 插件运行时会在 `Server\LunaGC\plugins\GetProps\` 生成 `settings.json`，用于保存格式化偏好。

> 源码与构建说明见仓库 `README.md`。

---

## 3. 权限体系

| 权限节点 | 说明 | 默认拥有者 |
|---|---|---|
| `getprops.use` | 使用 `/getprop` 的基础权限 | OP 及控制台 |
| `getprops.uid.selector` | 允许在命令中使用 `@UID` 查询**其他玩家** | OP 及控制台 |
| `getprops.admin` | 允许使用 `/getprop account` 账号管理命令 | OP 及控制台 |
| `getprops.bypass.format` | 允许使用 `--raw` / `--pretty` 强制输出格式 | OP 及控制台 |

**OP 判定**：账号拥有 `*` 权限节点即为 OP。

**给普通玩家授权**（服务端控制台执行，`@UID` 为目标玩家）：

```
permission add @122322 getprops.use
```

撤销权限：

```
permission remove @122322 getprops.use
```

---

## 4. 命令通用规则

### 4.1 语法

```
/getprop <子命令> [参数...] [@UID]
```

主命令：`/getprop`
别名：`/getprops`、`/gp`、`/gprops`

### 4.2 `@UID` 规则（重要）

- `@UID` **必须放在命令最末尾**，否则命令拒绝执行。
- 游戏内 OP/管理员：不带 `@UID` 查询自己；带 `@UID` 查询指定玩家。
- 普通玩家：**只能查自己**，使用 `@UID` 会直接拒绝。
- `@UID` 可以是 UID 数字，也可以是在线账号用户名（由服务器命令系统解析）。

正确：

```
/getprop player @10001
/getprop entity 10m @10001
```

错误：

```
/getprop player @10001 50        ← @UID 不在末尾，拒绝
```

### 4.3 控制台规则

- 服务器控制台拥有最高权限，但**查询玩家数据必须末尾带 `@UID`**。
- 例外（无需 `@UID`）：
  - `/getprop formatted on|off` —— 设置控制台自身格式
  - `/getprop account [UID]` —— 账号命令直接使用数字 UID
  - `/getprop help`、`/getprop` —— 查看帮助

正确（控制台）：

```
getprop player @10001
getprop entity 10m @10001
getprop account 10001
```

错误（控制台）：

```
getprop player                   ← 缺少 @UID，拒绝
```

### 4.4 ID 参数兼容 raw 输出前缀

角色/武器/任务/物品/实体/账号的 ID 参数支持直接粘贴 raw 输出里的完整键名，插件会自动提取其中的数字：

```
/getprop char char.10000005          ← 等价于 /getprop char 10000005
/getprop weapon weapon.11101
/getprop quest quest.10202
/getprop inventory MATERIAL item.101
/getprop account account.10001
/getprop entity entity.403302001
```

如果输入中完全不含数字，才会提示“无效数字”。

### 4.5 半径与实体 ID 的区分（entity）

- **纯数字** 或 **带前缀** `entity.xxx`：一律视为实体 ID。
- 只有带 `m` / `米` 后缀的数字才是扫描半径。

```
/getprop entity 403302001      ← 实体 ID 查询
/getprop entity entity.2067155 ← 实体 ID 查询
/getprop entity 10m            ← 10 米扫描
/getprop entity 50米            ← 50 米扫描
```

---

## 5. 命令功能板块

### 5.1 格式化设置 `formatted`

```
/getprop formatted on
/getprop formatted off
```

| 参数 | 说明 |
|---|---|
| `on`（默认） | 人性化输出，带中/英文标签与排版 |
| `off` | raw 原始输出：`section.field=value`，适合脚本抓取 |

**适用环境**：全部（控制台、游戏内）
**权限**：`getprops.use`
**是否需要 `@UID`**：否（控制台也无需 `@UID`，作用于自身）

#### 输出示例

formatted on：

```
== 玩家 ==
  UID: 10001
  昵称: Traveler
  等级: 60
  世界等级: 9
```

formatted off：

```
player.uid=10001
player.nickname=Traveler
player.level=60
player.world_level=9
```

#### 临时强制格式（需 `getprops.bypass.format`）

```
/getprop player --raw @10001       ← --raw 必须在 @UID 前
/getprop player --pretty @10001
```

#### 注意事项

- 设置按用户保存（游戏内按 UID，控制台单独一份），重启不丢失。
- 多语言根据**玩家客户端语言**自动切换（v1 支持 zh-CN / en-US，其他语言回退英文）。

---

### 5.2 玩家状态 `player`

```
/getprop player [@UID]
/getprop player abyss [@UID]
/getprop player stamina [@UID]
/getprop player pos [@UID]
/getprop player perm [@UID]
```

| 子命令 | 说明 | 权限 | 适用环境 |
|---|---|---|---|
| `player` | 玩家基础汇总 | `getprops.use` | 全部 |
| `player abyss` | 深境螺旋进度与星数 | `getprops.use` | 全部 |
| `player stamina` | 当前体力值 | `getprops.use` | 全部 |
| `player pos` | 当前坐标与朝向 | `getprops.use` | 全部 |
| `player perm` | GM 权限等级与权限节点 | `getprops.use` | 全部 |

#### `player` 输出字段

| 字段 | 含义 |
|---|---|
| `uid` | 玩家 UID |
| `nickname` | 昵称 |
| `online` | 是否在线 |
| `account` | 账号用户名 |
| `locale` | 账号语言 |
| `level` | 冒险等级 |
| `world_level` | 世界等级 |
| `exp` | 冒险经验 |
| `primogems` | 原石 |
| `mora` | 摩拉 |
| `crystals` | 创世结晶 |
| `home_coin` | 洞天宝钱 |
| `god_mode` | 是否无敌模式 |
| `unlimited_stamina` | 是否无限体力 |
| `multiplayer` | 是否多人世界 |
| `moon_card_days` | 月卡剩余天数 |
| `scene_id` | 当前场景 ID |
| `scene_load_state` | 场景加载状态 |
| `world_host_uid` | 世界主机 UID |
| `world_players` | 世界玩家数 |
| `world_time` | 世界时间 |
| `time_locked` | 时间是否锁定 |
| `pos` | 坐标 (X,Y,Z) |
| `rot` | 朝向 |
| `area` | 区域 ID / 类型 |
| `weather` | 天气 ID |
| `climate` | 气候 |

#### `player abyss` 输出字段

| 字段 | 含义 |
|---|---|
| `in_progress` | 是否挑战中 |
| `current_floor` | 当前层 |
| `current_level` | 当前关卡 |
| `current_stars` | 当前层星数 |
| `total_stars` | 总星数 |
| `floor_count` | 已通层数 |
| `floor.<id>` | 各层星数与通过关卡 |

#### `player stamina` 输出字段

| 字段 | 含义 |
|---|---|
| `max_stamina` | 体力上限 |
| `cur_stamina` | 当前体力 |
| `temp_stamina` | 临时体力 |

#### `player pos` 输出字段

| 字段 | 含义 |
|---|---|
| `scene_id` | 场景 ID |
| `pos` | 坐标 |
| `rot` | 朝向 |

#### `player perm` 输出字段

| 字段 | 含义 |
|---|---|
| `uid` | UID |
| `is_op` | 是否 OP |
| `permissions` | 权限节点列表 |

#### 示例

```
/getprop player
/getprop player abyss @122322
/getprop player stamina @10001
/getprop player pos @10001
/getprop player perm @10001
```

---

### 5.3 场景与实体 `scene` / `entity`

```
/getprop scene [@UID]
/getprop entity [@UID]
/getprop entity <实体ID> [@UID]
/getprop entity <数字>m [@UID]
```

| 命令 | 说明 | 权限 | 适用环境 |
|---|---|---|---|
| `scene` | 当前场景信息 | `getprops.use` | 全部 |
| `entity`（无参数） | 默认 30 米扫描附近实体（最多 50 条，按距离排序） | `getprops.use` | 全部 |
| `entity <实体ID>` | 查询指定实体详情 | `getprops.use` | 全部 |
| `entity <数字>m` | 指定半径扫描（如 `10m`、`50米`） | `getprops.use` | 全部 |

#### `scene` 输出字段

| 字段 | 含义 |
|---|---|
| `scene_id` | 场景 ID |
| `scene_type` | 场景类型 |
| `loaded` | 是否加载完成 |
| `paused` | 是否暂停 |
| `player_count` | 场景玩家数 |
| `scene_time` | 场景时间 |
| `entity_count` | 实体数 |
| `weapon_entity_count` | 武器实体数 |
| `loaded_blocks` | 已加载区块数 |
| `loaded_groups` | 已加载场景组数 |
| `killed_monster_count` | 击杀怪物数 |
| `weather` | 天气 |
| `climate` | 气候 |
| `scene_tags` | 场景标签列表 |

#### `entity` 扫描输出

| 字段 | 含义 |
|---|---|
| `scan_radius` | 扫描半径 |
| `count` | 找到的实体数 |
| `entity.<id>` | 实体摘要：类型、名称、config、group、距离、HP |

扫描示例（formatted）：

```
== 附近实体 ==
  扫描半径: 30.0m
  数量: 5
  entity.4194325: Monster name=丘丘人 config=356 group=133004129 dist=3.2m hp=100.0/100.0
  entity.8389992: Gadget name=元素方碑 config=285001 group=133004285 dist=5.1m hp=.../...
```

#### `entity` 详情输出字段

| 字段 | 含义 |
|---|---|
| `id` | 实体 ID |
| `type` | 实体类型 |
| `name` | 本地化名称（怪物/Gadget/NPC/角色/掉落物） |
| `config` | configId |
| `group` | 场景组 ID |
| `block` | 区块 ID |
| `pos` | 坐标 |
| `rot` | 朝向 |
| `alive` | 是否存活 |
| `life_state` | 生命状态 |
| `motion_state` | 运动状态 |
| `hp` | 当前 HP |
| `max_hp` | 最大 HP |
| `ability_count` | 能力数 |
| `camp` | 阵营 |

#### 示例

```
/getprop entity                ← 默认 30 米
/getprop entity 10m            ← 10 米扫描
/getprop entity 403302001      ← 实体 ID 详情
/getprop entity entity.2067155 ← 实体 ID 详情（不存在则 not found）
```

> 提示：`entity` 需要目标玩家**在线**（离线玩家无场景实例，结果为 0 条或 no scene）。

---

### 5.4 角色 `char`

```
/getprop char [@UID]
/getprop char <角色ID> [@UID]
```

| 命令 | 说明 | 权限 | 适用环境 |
|---|---|---|---|
| `char` | 所有已拥有角色列表 | `getprops.use` | 全部 |
| `char <角色ID>` | 角色详细面板 | `getprops.use` | 全部 |

#### `char` 列表输出字段

| 字段 | 含义 |
|---|---|
| `count` | 角色数量 |
| `char.<id>` | 角色摘要：名称、等级、命座、guid |

#### `char <角色ID>` 详情输出字段

| 字段 | 含义 |
|---|---|
| `id` | 角色 ID |
| `name` | 角色名 |
| `guid` | 角色唯一 GUID |
| `level` | 等级 |
| `promote` | 突破等级 |
| `exp` | 经验 |
| `fetter` | 好感等级 |
| `constellation` | 命座数 |
| `element` | 元素 |
| `hp` / `max_hp` | 生命值 |
| `atk` | 攻击力 |
| `def` | 防御力 |
| `em` | 元素精通 |
| `crit_rate` | 暴击率 |
| `crit_dmg` | 暴击伤害 |
| `energy_recharge` | 元素充能 |
| `talents` | 天赋等级 |
| `weapon` | 当前武器摘要 |
| `equips` | 圣遗物/装备摘要 |

#### 示例

```
/getprop char
/getprop char 10000005 @10001
/getprop char char.10000005 @10001
```

> 角色数据需要玩家**在线或已加载**；离线未加载时列表为 0。

---

### 5.5 武器装备 `weapon`

```
/getprop weapon [@UID]
/getprop weapon <武器ID> [@UID]
```

| 命令 | 说明 | 权限 | 适用环境 |
|---|---|---|---|
| `weapon` | 已装配武器列表 | `getprops.use` | 全部 |
| `weapon <武器ID>` | 武器详情 | `getprops.use` | 全部 |

#### `weapon` 列表输出字段

| 字段 | 含义 |
|---|---|
| `count` | 已装配武器数量 |
| `weapon.<id>` | 武器摘要：名称、精炼、等级、装备角色 |

#### `weapon <武器ID>` 详情输出字段

| 字段 | 含义 |
|---|---|
| `id` | 武器 ID |
| `name` | 武器名 |
| `guid` | 武器 GUID |
| `level` | 强化等级 |
| `promote` | 突破等级 |
| `refinement` | 精炼等级 |
| `owner_avatar` | 装备角色 |
| `prop.<type>` | 基础属性/副属性 |

#### 示例

```
/getprop weapon
/getprop weapon 11101 @10001
/getprop weapon weapon.11101 @10001
```

> 仅查询**已装备**武器；未装备武器请用 `inventory` 查询。

---

### 5.6 任务 `quest`

```
/getprop quest [@UID]
/getprop quest <任务ID> [@UID]
```

| 命令 | 说明 | 权限 | 适用环境 |
|---|---|---|---|
| `quest` | 所有进行中的任务列表 | `getprops.use` | 全部 |
| `quest <任务ID>` | 任务详情 | `getprops.use` | 全部 |

#### `quest` 列表输出字段

| 字段 | 含义 |
|---|---|
| `count` | 进行中任务数 |
| `quest.<id>` | 任务摘要：名称、主线 ID、状态、游戏日 |

#### `quest <任务ID>` 详情输出字段

| 字段 | 含义 |
|---|---|
| `id` | 任务 ID |
| `name` | 任务名 |
| `main_id` | 主线 ID |
| `state` | 任务状态 |
| `accept_time` | 接取时间 |
| `start_game_day` | 开始游戏日 |
| `finish_progress` | 完成进度数组 |
| `fail_progress` | 失败进度数组 |
| `triggers` | 触发器状态 |

#### 示例

```
/getprop quest
/getprop quest 10202 @10001
/getprop quest quest.10202 @10001
```

> 任务系统未启用或玩家离线未加载任务时，列表为空。

---

### 5.7 背包 `inventory`

三级查询：总量 → 分类 → 物品详情。

```
/getprop inventory [@UID]
/getprop inventory <分类> [@UID]
/getprop inventory <分类> <物品ID> [@UID]
```

| 命令 | 说明 | 权限 | 适用环境 |
|---|---|---|---|
| `inventory` | 各分类占用情况 | `getprops.use` | 全部 |
| `inventory <分类>` | 分类下物品列表 | `getprops.use` | 全部 |
| `inventory <分类> <物品ID>` | 单个物品详情 | `getprops.use` | 全部 |

#### 分类对照

| 输入名称 | 内部类型 | 数字值 |
|---|---|---|
| `MATERIAL` | `ITEM_MATERIAL` | 2 |
| `WEAPON` | `ITEM_WEAPON` | 4 |
| `RELIQUARY` | `ITEM_RELIQUARY` | 3 |
| `FURNITURE` | `ITEM_FURNITURE` | 6 |

#### `inventory` 汇总输出字段

| 字段 | 含义 |
|---|---|
| `tab.ITEM_MATERIAL` | 材料占用/上限 |
| `tab.ITEM_RELIQUARY` | 圣遗物占用/上限 |
| `tab.ITEM_WEAPON` | 武器占用/上限 |
| `tab.ITEM_FURNITURE` | 家具占用/上限 |
| `total_items` | 物品总数 |

#### `inventory <分类>` 列表输出字段

| 字段 | 含义 |
|---|---|
| `type` | 分类 |
| `capacity` | 占用/上限 |
| `count` | 物品种类数 |
| `items.<id>` | 物品摘要：名称、数量、等级 |
| `truncated` | 是否截断（最多 200 条） |

#### `inventory <分类> <物品ID>` 详情输出字段

| 字段 | 含义 |
|---|---|
| `id` | 物品 ID |
| `total_count` | 持有总数 |
| `name` | 物品名 |
| `instance.<guid>` | 每个实例：数量、等级、锁定、收藏、装备者 |

#### 示例

```
/getprop inventory
/getprop inventory MATERIAL
/getprop inventory MATERIAL 101
/getprop inventory MATERIAL item.101
/getprop inventory 2 101          ← 2 = ITEM_MATERIAL 的数字值
```

---

### 5.8 账号管理 `account`

```
/getprop account
/getprop account <UID>
```

| 命令 | 说明 | 权限 | 适用环境 |
|---|---|---|---|
| `account` | 所有在线账号 | `getprops.admin` | 控制台 & OP |
| `account <UID>` | 账号详情 | `getprops.admin` | 控制台 & OP |

#### `account` 列表输出字段

| 字段 | 含义 |
|---|---|
| `count` | 在线账号数 |
| `account.<uid>` | UID、用户名、昵称、在线状态 |

#### `account <UID>` 详情输出字段

| 字段 | 含义 |
|---|---|
| `uid` | UID |
| `nickname` | 昵称 |
| `online` | 是否在线 |
| `player_level` | 冒险等级 |
| `world_level` | 世界等级 |
| `scene_id` | 当前场景（在线时） |
| `username` | 账号用户名 |
| `email` | 邮箱 |
| `locale` | 语言 |
| `is_banned` | 是否封禁 |
| `ban_reason` | 封禁原因 |
| `ban_start` | 封禁开始时间 |
| `ban_end` | 封禁结束时间 |
| `is_op` | 是否 OP |
| `permissions` | 权限节点 |

#### 示例

控制台：

```
getprop account
getprop account 10001
```

游戏内（OP）：

```
/getprop account
/getprop account 10001
```

> 按需求确认：**不输出注册时间**字段（LunaGC 数据模型无此字段）。

---

## 6. 完整示例

### 普通玩家（查自己）

```
/getprop formatted on
/getprop player
/getprop entity
/getprop inventory MATERIAL 101
```

### OP / 管理员（查他人）

```
/getprop player @10001
/getprop char 10000005 @10001
/getprop inventory @10001
/getprop entity 10m @10001
```

### 服务器控制台（必须带 @UID，account/formatted 除外）

```
getprop player @10001
getprop entity 10m @10001
getprop account 10001
getprop formatted off
```

---

## 7. 输出与本地化

- **formatted 模式**：按玩家客户端语言输出中文或英文标签。
- **raw 模式**：输出内部键名，格式为：

  ```
  <section>.<field>=<value>
  ```

  例如：

  ```
  player.uid=10001
  player.level=60
  ```

- 超长输出自动按 **1800 字符**分段，避免聊天消息过长。
- 控制台输出同样写入 `server-run.log`。

---

## 8. 常见问题 FAQ

**Q1：普通玩家输入 `/getprop` 提示没有权限？**
需要服主授权：`permission add @122322 getprops.use`（122322 换成实际 UID）。

**Q2：普通玩家带 `@UID` 会被拒绝吗？**
会。查询其他玩家需要 `getprops.uid.selector` 权限（默认仅 OP/控制台）。

**Q3：`@UID` 位置有什么要求？**
必须放在命令**最末尾**。`/getprop player @10001 50` 会被拒绝。

**Q4：控制台查询玩家为什么不带 @UID 会失败？**
控制台没有"自己"这个对象，必须明确查询对象：`getprop player @10001`。

**Q5：查询某玩家角色/任务/背包为空？**
离线玩家部分运行期数据（场景、已加载的角色/任务/背包）不可用，属正常现象。请让玩家登录后再查。

**Q6：`entity <数字>` 怎么区分半径和实体 ID？**
不需要区分：**纯数字或带前缀 `entity.xxx` 一律视为实体 ID**；只有带 `m`/`米` 后缀才是半径，如 `10m`。不存在该实体 ID 会提示 not found，不会再被当成半径扫描。

**Q7：raw 输出怎么恢复？**
`/getprop formatted on`。

**Q8：设置保存在哪里？**
`Server\LunaGC\plugins\GetProps\settings.json`。

**Q9：支持哪些语言？**
v1 支持中文（zh-CN）和英文（en-US）；其他客户端语言回退英文。

**Q10：为什么有些字段没有输出？**
离线玩家部分运行期字段（世界、场景、已加载角色/背包等）不可用；账号详情按需求不包含注册时间。

---

## 9. 权限授予速查

```text
# 给玩家基础使用权限（122322 换成实际 UID）
permission add @122322 getprops.use

# 允许玩家查其他人（谨慎）
permission add @122322 getprops.uid.selector

# 允许账号管理命令（谨慎）
permission add @122322 getprops.admin

# 允许强制输出格式（可选）
permission add @122322 getprops.bypass.format
```

---

*文档版本：v1.0*
*最后更新：2026-08-15*
