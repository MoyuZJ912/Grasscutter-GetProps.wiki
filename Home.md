# GetProps 使用手册

> 插件版本：v1.0
> 适用服务端：LunaGC（Grasscutter 系列，plugin API 2）
> 更新时间：2026-08-15

---

## 1. 插件简介

GetProps 是一个**只读**调试辅助插件。通过 `/getprop` 命令查看玩家账户、角色、背包、任务、场景实体等服务器实时数据，方便排查协议、任务、场景、每日委托等问题。

**特性：**

- 三级权限控制，防止普通玩家窥探他人数据
- `@UID` 选择器查询任意在线/离线玩家
- 格式化 / 原始输出两种模式（raw 模式适合脚本抓取）
- 中文/英文输出，按玩家客户端语言自动切换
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

> 源码与构建说明见同目录 `README.md` 和 `PLAN.md`。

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
/getprop entity 50 @10001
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
getprop entity 50 @10001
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

---

## 5. 命令详解

### 5.1 格式化开关

```
/getprop formatted on
/getprop formatted off
```

| 模式 | 说明 |
|---|---|
| `on`（默认） | 人性化输出，带中/英文标签与排版 |
| `off` | raw 原始输出：`section.field=value`，适合脚本抓取 |

示例（formatted on）：

```
== 玩家 ==
  UID: 10001
  昵称: Traveler
  等级: 60
  世界等级: 9
```

示例（formatted off）：

```
player.uid=10001
player.nickname=Traveler
player.level=60
player.world_level=9
```

- 设置按用户保存（游戏内按 UID，控制台单独一份），重启不丢失。
- 多语言根据**玩家客户端语言**自动切换（v1 支持 zh-CN / en-US，其他语言回退英文）。
- 有 `getprops.bypass.format` 权限者可临时强制本次输出格式：
  ```
  /getprop player --raw @10001       ← --raw 必须在 @UID 前
  /getprop player --pretty @10001
  ```

---

### 5.2 玩家状态 `player`

```
/getprop player [@UID]
/getprop player abyss [@UID]
/getprop player stamina [@UID]
/getprop player pos [@UID]
/getprop player perm [@UID]
```

| 命令 | 输出内容 |
|---|---|
| `player` | 玩家基础汇总：UID、昵称、账号、语言、等级、世界等级、经验、原石、摩拉、创世结晶、洞天宝钱、无敌/无限体力、多人模式、月卡天数、场景、坐标、区域、天气 |
| `player abyss` | 深境螺旋：当前层/关卡、当前层星数、总星数、已通层数、各层记录 |
| `player stamina` | 体力上限 / 当前体力 / 临时体力 |
| `player pos` | 当前场景 ID、坐标 (X,Y,Z)、朝向 |
| `player perm` | 是否 OP、权限节点列表 |

示例：

```
/getprop player
/getprop player abyss @122322
/getprop player perm @10001
```

---

### 5.3 场景与实体 `scene` / `entity`

```
/getprop scene [@UID]
/getprop entity [半径] [@UID]
/getprop entity <实体ID> [@UID]
```

| 命令 | 说明 |
|---|---|
| `scene` | 当前场景：场景 ID、类型、加载状态、实体数、区块/场景组数、天气、气候、场景标签 |
| `entity`（无参数） | 扫描附近 **30 米**内的实体（最多 50 条，按距离排序） |
| `entity <实体ID>` | 查询指定实体详情（纯数字或 `entity.xxx` 均视为实体 ID；不存在则提示 not found） |
| `entity <数字>m` | 按指定半径（米）扫描，如 `10m`、`50米` |

实体详情包含：ID、**本地化名称**、类型、configId/groupId/blockId、坐标、朝向、存活状态、HP、能力数、阵营。

实体列表会尽量输出本地化译名（按玩家客户端语言）：
- 怪物 / 元素方碑等 Gadget / NPC / 角色 / 掉落物 均会显示名称
- 示例：
  ```
  Gadget name=元素方碑 config=xxx group=xxx dist=1.2m hp=.../...
  Monster name=丘丘人 config=xxx group=xxx dist=5.0m hp=...
  ```

示例：

```
/getprop entity                ← 默认 30 米
/getprop entity 10m            ← 10 米扫描（半径必须带 m 后缀）
/getprop entity 403302001      ← 查询该实体 ID 详情（纯数字=实体 ID）
/getprop entity entity.2067155 ← 查询该实体 ID 详情（带前缀也=实体 ID）
```

> 提示：`entity` 需要目标玩家**在线**（离线玩家无场景实例，结果为 0 条）。

---

### 5.4 角色 `char`

```
/getprop char [@UID]
/getprop char <角色ID> [@UID]
```

| 命令 | 输出 |
|---|---|
| `char` | 所有已拥有角色：名称、ID、等级、命座、guid |
| `char <角色ID>` | 角色详细面板：名称、等级/突破/经验/好感、命座、元素、HP/攻击/防御/精通/暴击/爆伤/充能、天赋等级、武器、圣遗物 |

示例：

```
/getprop char
/getprop char 10000005 @10001
```

> 角色数据需要玩家**在线或已加载**；离线未加载时列表为 0。

---

### 5.5 武器装备 `weapon`

```
/getprop weapon [@UID]
/getprop weapon <武器ID> [@UID]
```

| 命令 | 输出 |
|---|---|
| `weapon` | 已装配在角色身上的武器列表：名称、ID、精炼、等级、装备角色 |
| `weapon <武器ID>` | 武器详情：等级/突破/精炼/guid/装备者、基础属性与副属性 |

示例：

```
/getprop weapon
/getprop weapon 11101 @10001
```

> 仅查询**已装备**武器；未装备武器请用 `inventory` 查询。

---

### 5.6 任务 `quest`

```
/getprop quest [@UID]
/getprop quest <任务ID> [@UID]
```

| 命令 | 输出 |
|---|---|
| `quest` | 所有进行中的任务：名称、ID、主线 ID、状态、游戏日 |
| `quest <任务ID>` | 任务详情：完成/失败进度数组、触发器、接取时间、开始游戏日 |

示例：

```
/getprop quest
/getprop quest 10202 @10001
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

| 命令 | 输出 |
|---|---|
| `inventory` | 各分类占用：Material / Weapon / Reliquary / Furniture 的 `已用/上限`，物品总数 |
| `inventory <分类>` | 该分类物品列表（最多 200 条）：名称、ID、数量、等级 |
| `inventory <分类> <物品ID>` | 单个物品：持有总数、名称、各实例 guid/数量/等级/锁定/收藏/装备者 |

分类支持数字或名称（大小写不敏感）：

```
MATERIAL    → ITEM_MATERIAL
WEAPON      → ITEM_WEAPON
RELIQUARY   → ITEM_RELIQUARY
FURNITURE   → ITEM_FURNITURE
```

示例：

```
/getprop inventory
/getprop inventory MATERIAL
/getprop inventory MATERIAL 101
/getprop inventory 2 101        ← 2 = ITEM_MATERIAL 的数字值
```

---

### 5.8 账号管理 `account`（需 `getprops.admin`）

```
/getprop account
/getprop account <UID>
```

| 命令 | 输出 |
|---|---|
| `account` | 所有在线账号：UID、用户名、昵称、在线状态 |
| `account <UID>` | 账号详情：UID、昵称、在线状态、冒险等级、世界等级、用户名、邮箱、语言、封禁状态/原因/起止时间、是否 OP、权限节点 |

示例（控制台）：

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
/getprop entity 50 @10001
```

### 服务器控制台（必须带 @UID，account/formatted 除外）

```
getprop player @10001
getprop entity 50 @10001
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

## 8. 常见问题（FAQ）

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
