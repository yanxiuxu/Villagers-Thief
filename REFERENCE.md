# Villagers & Thief 1.4.0 详细机制参考

三个模组合并后的**单个 Fabric 模组**，面向 Minecraft Java Edition **26.3**。最终只需要安装一个 jar：

- 成品：[`build/libs/villagers-and-thief-1.4.0.jar`](build/libs/villagers-and-thief-1.4.0.jar)
- 源码包：[`build/libs/villagers-and-thief-1.4.0-sources.jar`](build/libs/villagers-and-thief-1.4.0-sources.jar)
- 合并来源：Durability20x 1.1.0（MIT）、LockedChest 1.5.0（CC0-1.0）、GuardVillagers 2.2.1-26.3（MIT，原项目 MrSterner）

## 合并说明

这不是把三个 jar 简单打进一个 jar-in-jar，而是把三个项目的 Java 源码、Mixins 和资源合并到同一个 `guardvillagers` 模组中：

- 模组 ID 沿用 `guardvillagers` 以兼容旧存档和配置，版本为 `1.4.0`，显示名“Villagers & Thief”。

## 1.4.0 五色保险柜、重做战利品表与免费铁砧

- **只保留五种机构**：`LockedChestMod.ACTIVE_COLORS = [WHITE, LIGHT_GRAY, GREEN, PURPLE, PINK]`。`ModBlocks`、`ModItems`、`ThiefTrades`、`GuardTierLoot`、创意标签页和 `SafeLoot` 都只遍历这个列表，因此只注册以下五种保险柜方块、五种箱子和五种对应钥匙卡；旧版其余 11 色的方块/物品、模型、贴图、语言键及 `mineable/axe` 标签引用已移除。
  - 白色 = 射击训练中心
  - 浅灰色 = 治安部
  - 绿色 = 爆破工程队
  - 紫色 = 附魔研究院
  - 粉色 = 医疗救援队
- **五张新战利品表**（仍固定填满 9 格，并追加原有 1 格通用补给装备池）：
  - **射击训练中心（WHITE）**：签名单品池 1 次，必然是高级附魔弓（力量 V、冲击 II、火矢 I、耐久 III）或高级附魔弩（快速装填 III、多重射击 I、耐久 III、经验修补 I）；主池 4–5 次，包含普通箭 12–16（权重 10）、伤害药水箭 8–12（权重 6）、强效伤害药水箭 8–12（权重 6）；填充物为 8–16 普通箭、6–12 伤害/强效伤害药水箭。
  - **治安部（LIGHT_GRAY）**：签名单品池 1 次，为高级附魔的钻石/下界合金剑或斧；主池 3–4 次，为高级附魔的钻石/下界合金盔甲（权重较高）以及剑/斧；填充物也全是高级附魔的钻石/下界合金盔甲。高级附魔由固定词条提供：剑为锋利 V、火焰附加 II、抢夺 III、耐久 III、经验修补 I；斧为锋利 V、效率 V、时运 III、耐久 III；四件盔甲统一保护 IV、耐久 III、经验修补 I，并按部位追加水下呼吸 III/水下速掘、荆棘 III、迅捷潜行 III、摔落缓冲 IV/深海探索者 III；下界合金版本保持同样词条。**独有 0.1%** 概率把最后一格替换为 **耐久 X + 经验修补 X** 宝藏附魔书（`TREASURE_BOOK_CHANCE = 0.001F`）。
  - **爆破工程队（GREEN）**：保底 5–8 个 TNT、1 把打火石；主池 2–3 次为高级附魔的钻石/下界合金镐/锹/锄/斧（效率 V、时运 III、耐久 III；斧为锋利 V、效率 V、时运 III、耐久 III）；填充物为 2–5 个 TNT、1 把打火石、2–6 个火药。
  - **附魔研究院（PURPLE）**：保底 8–12 颗末影珍珠；主池 3–4 次为附魔之瓶 8–16 或末影珍珠 4–8；填充物为附魔之瓶 6–12 或末影珍珠 2–4，所以每箱至少有大量附魔之瓶（测试要求 ≥24 瓶）和末影珍珠（测试要求 ≥8 颗）。**10%** 概率（`MENDING_UNBREAKING_BOOK_CHANCE = 0.10F`）把最后一格替换为 **经验修补 I + 耐久 III** 附魔书；该判定仅紫色箱子执行。
  - **医疗救援队（PINK）**：药水池 1–2 次，为强效（II 级）力量、再生、瞬间治疗的普通/喷溅药水；保底金色食物池 1 次：金苹果 1–2（权重 3）或金胡萝卜 3–6（权重 4）；主池 2–3 次继续给二级药水或金苹果/金胡萝卜；填充物为金胡萝卜、金苹果、强效治疗/再生喷溅药水。**5%** 概率（`MEDICAL_RARE_CHANCE = 0.05F`）把最后一格替换为不死图腾或附魔金苹果（各 50%）。
- **免费铁砧**：新增 [`AnvilMenuMixin`](src/main/java/dev/sterner/guardvillagers/mixin/AnvilMenuMixin.java) 并加入 `guardvillagers.mixins.json`：
  - `onTake` 中对 `Player.giveExperienceLevels(I)V` 的调用被重定向为空操作，拿取结果不再扣等级；
  - `mayPickup` 只要求存在可拿结果（内部 `cost > 0`），不再要求玩家等级足够；
  - `getCost()` 返回 0，界面不显示经验花费；
  - `createResult` 中第二处 `Player.hasInfiniteMaterials()`（专门用于“花费 ≥ 40 级就清空结果”的判定）被重定向为 true，移除等级上限；第一处判断保持不变，不改变创造模式判断和物品/等级消耗规则。
  - 铁砧仍会正常消耗修理材料、合并物品，铁砧自身损坏概率不变。

## 1.3.2 守卫举盾修复

- **盾牌不扣耐久**：26.3 的 `BlocksAttacks.hurtBlockingItem` 只在格挡者是 `Player` 时调用 `item.hurtAndBreak`；守卫是普通 `Mob`，所以原版格挡路径不会磨损守卫的盾牌。`GuardEntity.applyItemBlocking` 现在在成功格挡后，读取盾牌 `BLOCKS_ATTACKS` 的 `ItemDamageFunction`（盾牌阈值 3，伤害低于 3 不磨损；达到阈值按 `floor(1 + 格挡伤害)` 计算），再对实际正在使用的盾牌调用 `hurtAndBreak(..., 副手槽位)`；共享的 5 倍耐久 Mixin 会在后面把损耗乘 5。该路径覆盖近战和弹射物格挡。
- **盔甲被误扣**：`GuardEntity.hurtArmor` 原条件为 `damage >= 0.0F`，并把小于 1 的伤害夹到 1，因此被完全格挡后传入的 0 伤害仍会让四件盔甲各扣耐久。现改为 `damage > 0.0F`，完整格挡时盔甲不再受损；未被完全挡住的剩余伤害仍按原规则磨损盔甲。
- **回归验证**：真实 `GuardEntity` 持盾并开启格挡，挡下 6 点近战伤害后生命不变、盾牌恰好扣 35 点耐久（7 × 5）、四件铁甲耐久均为 0。

## 1.3.1 结构展示架与奖励箱修复

- **展示架掉落**：物品展示框的 `Facing` 使用 `Direction.LEGACY_ID_CODEC`（3D 方向序号，南 = 3），旧模板误写为 0（DOWN），展示框实际朝下、并未挂在墙上。`ItemFrame` 每 100 tick 执行一次 `survives()` 支撑检查，发现背后的方块不是实体墙后就把展示框掉落；20 tick 的旧测试正好看不到这一步。现在模板生成器写入 `Facing=3`（SOUTH），结构旋转仍由 `HangingEntity.rotate` 正确旋转方向；所有守卫基地密室的钥匙卡展示框都能稳定留在北墙上，钥匙卡仍可正常取下。
- **结构锁箱为空**：`LockedChestBlockEntity.pendingStructureLoot` 原来只存在于内存中：结构生成后若区块在首个服务端 tick 前保存/卸载，`StructureLoot` 标记就丢失，重新加载后的箱子永久为空。现在 `saveAdditional` 在待生成期间把 `StructureLoot=true` 持久化；`ensureStructureLoot(ServerLevel)` 由 tick 和玩家交互两条路径调用，生成成功后清除标记并保存内容。没有该标记、但处于上锁且为空的旧版结构奖励箱，在 `loadAdditional` 中也会被识别为待补发一次战利品，因此旧存档里已生成但为空的奖励箱重新加载后能自动补上；已经解锁的箱子不会被误补发或重置。

## 1.3.0 新手礼包

- **发放时机**：`StarterKit.init()` 订阅 Fabric `ServerPlayConnectionEvents.JOIN`（玩法就绪事件，此时玩家物品栏已加载）。玩家首次进入某个存档时，若 Attachment `guardvillagers:starter_kit_received` 不为 true，就发放一份礼包并把它设为 true，同时发送 `starter.guardvillagers.received` 提示。
- **礼包内容**：铁剑 1、弓 1、箭 16、盾牌 1、皮革帽子/胸甲/护腿/靴子各 1、面包 8、熟牛肉 4、火把 16。物品栏空位不足时，放不下的部分会掉落在玩家脚边。
- **只发一次**：Attachment 使用 `persistent(Codec.BOOL).copyOnDeath()`，重进存档、死亡重生都不会再次发放；同一个玩家重复调用 `StarterKit.giveIfEligible` 会返回 false 且不产生重复物品。已有存档更新到这个版本后，玩家第一次进入时会补领一次。
- **不含通缉违禁品**：礼包不包含未开启的锁箱（3 级通缉）或未使用的钥匙卡（2 级通缉），避免新玩家开局即被巡逻队盯上。

## 1.0.2 崩溃修复

修复崩溃报告中的 `IllegalArgumentException: Invalid weapon firing an arrow`：守卫弓手的 AI 会先调用 `stopUsingItem()`，随后才调用 `GuardEntity.performRangedAttack`。旧代码把此时已经为空的 `getUseItem()` 当作 `firedFromWeapon` 传给 `ProjectileUtil.getMobArrow`；26.3 的 `AbstractArrow` 会拒绝空发射武器并抛出异常，导致服务端 tick 崩溃。现在改为从实际持弓的手读取 `bowStack`，用弓作为发射武器，同时从弓读取力量/火焰附魔，并正确扣除弓的耐久。

## 1.0.3 弓手 AI 修复

- 近战目标 `GuardEntityMeleeGoal` 原来只排除弩，不排除弓；近战优先级是 2，弓箭目标优先级是 3，所以持弓守卫总是被近战目标抢走。现在近战目标的 `canUse` 和 `canContinueToUse` 同时排除 `BowItem` 和 `CrossbowItem`，持弓守卫会正常交给弓箭目标处理。
- 弓手目标原本有一个匿名覆写：当 `guard.isPatrolling()` 为 true 时，每 tick 调用 `navigation.stop()` 并把横移速度清 0。巡逻队成员恰好全都处于 `isPatrolling()` 状态，所以巡逻弓手被钉在巡逻点，目标跑远后不追、也不会进入射击流程。现已删除这个覆写，让基础弓箭目标按距离自行接近、停下和射击；脱战以后 `WalkBackToCheckPointGoal` 仍会把巡逻队带回巡逻点。
- 三个初始化入口都在同一个 jar 中执行：`GuardVillagers`、`LockedChestMod`、`Durability20xMod`；客户端入口为 `GuardVillagersClient` 和 `LockedChestClient`。
- Mixin 配置同时包含 `guardvillagers.mixins.json` 和 `durability20x.mixins.json`。
- 锁箱、钥匙卡、小偷、新效果的注册 ID 仍使用原来的命名空间（例如 `lockedchest:*`、`guardvillagers:thief_hero`），以保持旧存档方块/物品引用兼容；Durability20x 的物品模型覆盖和贴图资源路径保持不变。
- **安装这个合并版时，请先删除旧的 `durability20x`、`lockedchest` 和旧版 `guardvillagers` jar**，只保留这个 jar 和 Fabric API。GuardVillagers 仍内嵌 MidnightLib 1.10.1，不需要额外安装。

## 通缉等级

通缉等级由玩家当前随身物品实时决定，扫描玩家物品栏全部槽位（快捷栏、主背包、装备槽、副手），多种物品同时存在时取最高等级：

| 通缉等级 | 触发条件 |
| --- | --- |
| 0 | 没有携带保险柜类物品或钥匙卡 |
| 1 | 背包里有已打开的箱子（`CHEST_DATA.unlocked=true` 的锁箱物品），或已经用完的钥匙卡（剩余次数 0） |
| 2 | 背包里有未使用的钥匙卡（剩余次数 > 0） |
| 3 | 背包里有未开启过的箱子（`CHEST_DATA.unlocked=false` 的锁箱物品） |

表现：

- 干净的箱子物品（新箱子、小偷卖出的箱子、守卫掉落的新箱子）是未开启状态，携带它即等级 3。
- 被打开并解锁后的箱子，用镐/爆炸等方式收回成物品时保留 `unlocked=true` 状态，携带它至少等级 1；若它的 9 格内容里还有解锁过的箱子或钥匙卡，不会嵌套扫描（锁箱物品禁止放入容器物品，本身也不能嵌套在锁箱中）。
- 已使用的钥匙卡仍然留在物品栏里（数量不变、剩余次数 0），携带它即等级 1；新卡或未消耗次数的卡为等级 2。
- 通缉状态不会缓存，放下/移走物品后等级即时变化。目标和巡逻守卫每 tick 重新检查，不再符合等级的玩家会失去目标资格。
- 普通村民守卫不会自动追杀通缉玩家；只有巡逻队和通缉事件守卫有这套目标逻辑。

实现：[`WantedLevel.java`](src/main/java/dev/sterner/guardvillagers/common/wanted/WantedLevel.java)。

## 世界自然刷新的三级巡逻队

世界上自然刷新三种独立巡逻队：

| 巡逻队等级 | 成员 | 人数 | 会主动攻击的通缉等级 |
| --- | --- | --- | --- |
| 一级巡逻队 | 一级守卫 | 4–5 名 | 1、2、3 |
| 二级巡逻队 | 二级守卫 | 5–6 名 | 2、3 |
| 三级巡逻队 | 三级守卫 | 6–7 名 | 3 |

刷新规则：

- 每个等级独立计时与判定：每 1200 tick（现实 1 分钟）检查一次，每个等级各自有 1/20 概率尝试生成一支巡逻队。因此每个等级的刷新间隔服从期望为 20 分钟的几何分布；一级、二级、三级互不抑制，可以同一分钟都刷新。
- 一次生成优先在随机玩家附近寻找村庄会议点（48 格内），找不到就在玩家附近；整支队伍在中心周围 6–12 格寻找可站立地面。一个成员的放置失败不会留下残缺队伍，无法凑齐完整人数时整队取消。
- 同队所有守卫具有相同 `PatrolTier`（1–3）、相同的队伍 UUID 和对应的守卫等级；会设置持久化和巡逻状态，以出生区域为巡逻检查点，空闲时回到巡逻点。
- 每个成员按自己的守卫等级生成装备、附魔和食物（一级/二级/三级守卫规则见下）。
- 目标选择仅对有足够通缉等级的玩家生效；潜行/创造/旁观玩家不会被普通巡逻目标选中。测试用真实巡逻守卫验证了 3 个巡逻等级 × 4 个通缉等级的猎杀矩阵。
- 巡逻队本身持久存在（不设置定时消失）；这是按“本来就会刷新一些巡逻队”的实现。若需要限制数量/消失时间，可在此基础上另加。

实现：[`PatrolSpawner.java`](src/main/java/dev/sterner/guardvillagers/common/wanted/PatrolSpawner.java)，守卫目标和持久化字段在 [`GuardEntity.java`](src/main/java/dev/sterner/guardvillagers/common/entity/GuardEntity.java)。

## 五波“通缉”事件

### 触发

- 只有玩家**成功用匹配的未使用钥匙卡把上锁箱子解锁**时才会触发判定：即 `LockedChestBlockEntity.isLocked()` 为 true、颜色匹配、钥匙卡有可用次数，并且 `chest.unlock()` 成功并消耗一次钥匙卡。
- 打开一个已经解锁的箱子、颜色不匹配、钥匙卡已用完、空手打开、箱子未解锁失败等都不会触发判定。
- 每次成功解锁有 **1/10（10%）** 概率开启事件；若该玩家已经有一个进行中的通缉事件，则不会叠加第二个，本次判定直接跳过。
- 触发入口在 [`LockedChestBlock.java`](src/main/java/com/lockedchest/block/LockedChestBlock.java) 的 `if (chest.unlock())` 分支内。

### 波次与追杀逻辑

- 共 **5 波**，每波生成 **5–6 名三级守卫**（随机取 5 或 6）。
- 模仿袭击：有红色 Boss 条“通缉：第 x/5 波”、波次系统消息、袭击号角音效；清完当前波所有守卫后等待 60 tick（3 秒）进入下一波。
- 每波守卫都是三级守卫（三级装备/附魔/金苹果），持久化，并记录触发事件的玩家 UUID。
- 这些守卫不会切换其他目标：只要目标玩家在线且存活，它们持续将玩家作为目标（即使玩家拥有“村庄英雄”或曾被设为 owner 也会继续追杀）。守卫不会自然消失。
- 如果目标玩家死亡、断开连接或切换维度，事件判定失败，清除 Boss 条、结束事件并移除还活着的波次守卫。
- 玩家存活并击杀全部 5 波守卫后，事件胜利：获得永久的 **小偷英雄** 效果。
- 通缉事件不写入世界存档：服务器重启会取消未完成事件，残留的带“通缉事件守卫”标记的守卫在加载后的第一个 tick 自动清除标记并被移除，不会变成永久追杀的孤儿。

### 小偷英雄奖励

- 新增效果 `guardvillagers:thief_hero`（中文“小偷英雄”），生物效果类型为 BUFF、无期限（`infinite duration`）。
- 同时写入玩家持久 Attachment（`copyOnDeath`）；每次服务端 tick 和玩家重生后，只要玩家已获得过奖励但效果丢失，就自动重新施加无限时长的小偷英雄效果。所以效果不会被死亡/重生清除。
- 带有小偷英雄效果（或已获得永久标记）的玩家与小偷交易时享受 **25% 折扣**（原价 × 75%，向上取整到整数绿宝石，最低 1 颗）。
  - 锁箱原价 **40–64 颗绿宝石**，折扣后 **30–48 颗**。
  - 钥匙卡原价 **10–20 颗绿宝石**，折扣后 **8–15 颗**。
- 折扣在服务端打开交易界面前按当前玩家计算（`Thief.mobInteract` 调用 `ThiefTrades.applyHeroDiscount`），非英雄玩家每次都会重置回原价；小偷每次仍卖 5 个互不相同的单次交易商品（随机机构颜色和箱子/卡类型）。

说明：需求只说“可以有折扣”，没有指定折扣比例；本实现选择 25%，并在测试中固定验证该比例。

实现：[`WantedEventManager.java`](src/main/java/dev/sterner/guardvillagers/common/wanted/WantedEventManager.java)、[`WantedHero.java`](src/main/java/dev/sterner/guardvillagers/common/wanted/WantedHero.java)、[`ThiefTrades.java`](src/main/java/com/lockedchest/entity/ThiefTrades.java)。

## 守卫等级装备与进食（合并保留）

守卫等级、装备概率、附魔和玩家式进食沿用上一版并全部保留：

| 等级 | 主手武器 | 武器附魔 | 盔甲 | 食物（3–5 个） |
| --- | --- | --- | --- | --- |
| 一级 | 50% 铁剑 / 50% 弓 | 20% 锋利 I / 力量 I | 全套铁甲，25% 概率 1–2 件换钻甲；每件 20% 概率保护 I–II | 面包 |
| 二级 | 50% 钻石剑 / 50% 弓 | 75% 概率锋利/力量 I–III | 全套钻石甲，25% 概率 1–2 件换下界合金；每件 75% 概率保护 I–III | 金胡萝卜 |
| 三级 | 各 25%：下界合金剑、钻石剑、弓、盾牌 | 剑/弓 85% 概率锋利/力量 IV–V；盾牌不附魔 | 全套钻石甲，75% 概率 1–4 件换下界合金；每件 85% 概率保护 III–IV | 金苹果 |

三级盾牌放在副手，主手为空。自然生成权重默认 60/30/10，可在配置 `tier1SpawnWeight`/`tier2SpawnWeight`/`tier3SpawnWeight` 调整。

守卫仍拥有玩家式饱食度/饱和度、低于 70% 生命值时进食、进食不直接回血、依靠饱食度自然回血并应用食物效果；具体规则与上一版相同。原有牧师治疗、铁匠/盔甲匠修理、盾牌/远程/近战、跟随、巡逻界面和村民转化等机制均保留。

## 1.1.0 战利品调整

- **保险柜偏食物、武器、盔甲**：`SafeLoot` 在原有每个机构主题池之外，给每个保险柜追加一个 1–1 次掷骰的通用池 `SafeLoot.provisionsAndEquipmentPool()`。该池条目只含食物、武器、盔甲，权重约为食物 59%、武器 19%、盔甲 22%。原主题池、签名单品和填充池不变，保险柜仍固定输出 9 格。1.4.0 起只保留五种机构，内部测试确认这五张表都包含通用池。
- **治安部宝藏附魔书**：治安部对应 `DyeColor.LIGHT_GRAY`。每次生成治安部保险柜并在原有内容填满后，额外独立判定 `TREASURE_BOOK_CHANCE = 0.001F`（0.1%，约千分之一）；命中时把最后一格填充替换为附魔书，附魔为 **耐久 X（10 级）+ 经验修补 X（10 级）**，两个等级都写入 `DataComponents.STORED_ENCHANTMENTS`。1.4.0 起其他四种颜色不执行该判定，普通附魔书也不会同时带这两个 10 级附魔。
- **守卫武器额外掉落**：`GuardTierLoot.rollWeaponDrops` 读取守卫主手：主手为弓或弩 → 掉落 5–20 根箭；其余近战形态（剑、斧、只拿盾牌或空手）→ 掉落 5–10 个圆石。每名守卫必掉其中一叠，独立于原有按等级的绿宝石/稀有物掉落。

## 1.2.0 世界结构

- **自然生成**：四个结构共用 `guard_settlements` 结构集（`data/guardvillagers/worldgen/structure_set/guard_settlements.json`），`random_spread` 参数 `spacing=28`、`separation=10`、`salt=271828182`，权重为一级营地 4、二级基地 3、三级要塞 2、小偷之家 3。适合群系由 `#guardvillagers:has_structure/guard_settlements` 指定：平原、向日葵平原、草甸、雪原、樱花林，以及 `#minecraft:is_forest`、`#minecraft:is_taiga`、`#minecraft:is_savanna`、`#minecraft:is_jungle`。
- **四种模板**：
  - `tier1_guard_camp`（17×6×19）：木栅栏营地、两顶布棚、篝火、干草/木桶/工作台；**3 名一级守卫**。北侧石砖奖励密室由普通橡木门封闭，内有 **1 只白色（射击训练中心）锁箱 + 2 张白色钥匙卡**（物品展示框挂在北墙）。
  - `tier2_guard_base`（25×8×25）：石砖外墙、垛口、四座角部瞭望塔、圆石与深板岩主楼；**4 名二级守卫**。主楼内以深色橡木门隔出奖励密室，内有 **2 只绿色（爆破工程队）锁箱 + 2 张绿色钥匙卡**；前厅另有工作台、酿造台和普通补给箱。
  - `tier3_guard_fortress`（35×12×35）：深板岩/磨制黑石外墙、垛口、四座角塔、中央主楼；**5 名三级守卫**。主楼北侧的铁门密室门旁有石质按钮，按下按钮开启铁门；室内 **3 只浅灰色（治安部）锁箱 + 3 张浅灰色钥匙卡**，锁箱走正常 `SafeLoot` 规则，因此治安部箱子有 0.1% 概率出现耐久 X + 经验修补 X 宝藏书。
  - `thief_house`（17×8×15）：深色橡木/云杉木小屋，深板岩瓦屋顶，内有黑羊毛、地毯、木桶、酿造台、讲台和普通木箱；**6 名小偷**（`lockedchest:thief`，`NoAI=1`、`PersistenceRequired=1`，不会乱跑或自然消失，但仍可交易）。
- **奖励箱生成机制**：结构模板里的锁箱方块携带 `StructureLoot: 1` 的方块实体 NBT；`LockedChestBlockEntity.loadAdditional` 读取该标记，首个服务端 tick 在 `generateSafeLootIfEligible` 中调用正常 `SafeLoot.generate`，生成完整的 9 格按颜色主题战利品（含 0.1% 治安部宝藏书判定），之后标记清空，不会重复刷新。玩家正常放置的锁箱不带该标记，仍只在放置时生成一次。奖励箱保持上锁状态。
- **模板与资源**：4 个 NBT 模板在 `data/guardvillagers/structure/`；4 个 `legacy_single_pool_element` 模板池在 `data/guardvillagers/worldgen/template_pool/`；4 个 `minecraft:jigsaw` 结构定义在 `data/guardvillagers/worldgen/structure/`；语言文件包含四个 `structure.guardvillagers.*` 名称键。结构模板可由 [`tools/generate_structures.py`](tools/generate_structures.py) 重新生成。

## 守卫掉落物

守卫死亡时除原有内部物品栏装备/食物掉落外，额外按等级掉落：

| 守卫等级 | 保底绿宝石 | 稀有额外掉落 |
| --- | --- | --- |
| 一级 | 2–3 颗 | 无 |
| 二级 | 3–4 颗 | **1/20（5%）** 概率额外掉 **1 个**随机东西：随机机构颜色的未开启新锁箱 或 未使用的单次钥匙卡 |
| 三级 | 5–6 颗 | **1/10（10%）** 概率额外掉 **1 个**随机东西：随机机构颜色的未开启新锁箱 或 未使用的单次钥匙卡 |

稀有掉落每次死亡最多 1 个；箱子和钥匙卡二选一各 50%，箱子为新锁上的未开启状态，钥匙卡为剩余 1 次的新卡。额外绿宝石和稀有掉落不经过 `chanceToDropEquipment` 判定，是独立于装备掉落的固定掉落。

所有守卫还会按武器类型额外掉落一叠：主手为 `BowItem` 或 `CrossbowItem` 时掉 **5–20 根箭**；主手是剑、斧、空手（包括三级只拿副手盾牌）时掉 **5–10 个圆石**。这部分同样独立于装备掉落，不会替代绿宝石或稀有物。

实现：[`GuardTierLoot.java`](src/main/java/dev/sterner/guardvillagers/common/wanted/GuardTierLoot.java)，在 `GuardEntity.dropCustomDeathLoot` 中调用。

## 其他合并保留内容

- **5 倍耐久与磨损外观**：所有普通物品耐久消耗 ×5；盔甲/武器/工具 5 个磨损阶段贴图（物品栏、手持、掉落物、穿在守卫/玩家/盔甲架身上的对应层）；盗贼/守卫相关物品只要属于原版可损坏物品也遵循该耐久逻辑。特殊渲染器例外仍与 1.1.0 版 README 一致（盾牌、三叉戟特殊 3D 状态、自定义披风鞘翅覆盖层）。
- **LockedChest**：五种机构颜色 3×3 保险柜、五种匹配钥匙卡、黑色衣服小偷（15 分钟期望生成一次、无羊驼）、9 格主题奖励池 + 通用补给武器装备池、开关箱动画/音效、隐藏内容提示等保留；新价格 40–64 / 10–20 绿宝石（原价）。1.4.0 起不再注册其余 11 色，旧存档中对应的移除物品会变空。
- **GuardVillagers**：三级守卫、食物/饥饿、治疗、AI、声望、巡逻/跟随、界面等全部保留。2.2.1 的客户端装备镜像同步修复也包含在合并版中。

## 验证

服务端 GameTest（[`WantedMechanicsGameTests`](src/gametest/java/dev/sterner/guardvillagers/test/WantedMechanicsGameTests.java) 和原有 [`GuardVillagersGameTests`](src/gametest/java/dev/sterner/guardvillagers/test/GuardVillagersGameTests.java)）全部通过（日志显示 19 个测试，含框架测试，全部 required tests passed）：

1. **通缉等级扫描**：空背包 0；已打开箱子/已用卡 1；未用卡 2；未开启箱子 3；混合携带取最高；覆盖主背包、快捷栏、副手槽、无关物品为 0。
2. **守卫分等级掉落**：4,000 次随机滚动验证一级 2–3 绿宝石无稀有；二级 3–4 绿宝石 + 约 1/20 稀有；三级 5–6 绿宝石 + 约 1/10 稀有；稀有物必为未开启锁箱或 1 次新卡；另创建一/二/三级真实 `GuardEntity` 并调用其 `dropCustomDeathLoot` 使用的 `rollWantedDropStacks`，检查三级守卫各自的合并掉落结果。
3. **巡逻队**：验证每级人数 4–5 / 5–6 / 6–7、同队共享 team id、成员守卫等级/巡逻等级/持久化/装备/食物；验证每级每分钟 1/20 频率；用真实巡逻守卫验证 3 个巡逻等级 × 4 个通缉等级的猎杀矩阵。
4. **五波通缉事件**：验证 1/10 触发概率函数；真实启动事件后逐波检查 5–6 名三级守卫、强制追踪玩家；杀死全部 5 波后获得永久 Attachment + 无限时长小偷英雄效果，且移除效果后能从 Attachment 恢复；验证玩家死亡会结束事件并移除剩余守卫。
5. **小偷价格与折扣**：反复随机验证 5 个不重复单次报价、锁箱 40–64、钥匙卡 10–20、新物品状态正确；验证无英雄原价、英雄 25% 折扣（向上取整）、取消英雄恢复原价。
6. **5 倍耐久**：验证钻石剑每点损耗变为 5、钻石护腿两点损耗变为 10、打火石 64 耐久在第 13 次原版损耗时损坏，以及守卫护甲同样按 5 倍扣除耐久。
7. **真实开锁入口**：用 `FakePlayer` 对真实放置的锁箱使用匹配钥匙卡，确认真实 `LockedChestBlock.useItemOn` 入口能解锁并消耗一次钥匙卡；再次打开已解锁箱子不会扣新卡。若随机触发通缉事件，测试会清理产生的事件守卫。
8. **守卫弓手崩溃回归**：直接调用 `GuardEntity.performRangedAttack`（此时 `useItem` 为空，复现 `RangedBowAttackPassiveGoal` 的实际调用时机），确认不再抛出 `Invalid weapon firing an arrow`，能生成箭实体并把弓损坏 5 点（5 倍耐久）。
9. **弓手目标选择回归**：持弓守卫面对近处僵尸时 `GuardEntityMeleeGoal.canUse()` 必须为 false；持剑守卫在同样场景下必须仍能选择近战目标。该断言不依赖远处 GameTest 区块的实体 tick。
10. **保险柜战利品偏向与宝藏书**：验证通用池只产出食物/武器/盔甲，且食物权重最高、武器与盔甲权重都大于 0；五张保险柜表都包含通用池并仍生成 9 格；12,000 枚治安部保险柜样本中出现耐 10 + 经验修补 10 的附魔书，其他颜色样本均未出现，且其他颜色即使有附魔书也不满足双 10 附魔。
11. **守卫武器掉落**：200 次随机滚动验证弓/弩掉 5–20 根箭、剑/空手掉 5–10 个圆石；并为持弓、持弩、持剑和空手的真实 `GuardEntity` 调用 `rollWantedDropStacks`，检查合并掉落中的箭或圆石数量，且远程与近战两类不会串掉。
12. **新手礼包一次性发放**：对新的测试玩家验证首次调用 `StarterKit.giveIfEligible` 会写入 `guardvillagers:starter_kit_received`，铁剑/弓/箭/盾牌/四件皮革护甲/面包/熟牛肉/火把数量全部准确；第二次调用返回 false 且不复制任何物品。
13. **结构锁箱持久化与旧箱恢复**：把带 `StructureLoot` 标记的锁箱序列化验证标记会保留；调用 `ensureStructureLoot` 后生成非空战利品、标记清除、再次调用不重掷。另用空 NBT 载入一个旧版空锁箱，验证其被识别为待补发并恢复一份战利品。
14. **守卫举盾耐久**：真实 `GuardEntity` 副手持盾、开启格挡并等待 0.25 秒格挡延迟后，承受 6 点近战攻击，验证生命不变、盾牌扣 35 点耐久（5 倍于原版 7 点）、头/胸/腿/脚四件铁甲耐久均不变。
15. **五色保险柜与主题战利品**：验证 `ACTIVE_COLORS`、方块、箱子物品、钥匙卡物品和战利品表都只剩白/浅灰/绿/紫/粉五色；80 箱射击训练中心样本均含高级附魔弓/弩和 ≥30 根箭或药水箭；80 箱治安部样本均含高级附魔下界/钻石武器和盔甲；80 箱爆破工程队样本均含 TNT、打火石和高级附魔下界/钻石工具；4000 箱附魔研究院样本都含 ≥24 瓶附魔之瓶和 ≥8 颗末影珍珠，其中约 10% 出现经验修补 I + 耐久 III 书；4000 箱医疗救援队样本都含二级力量/再生/瞬间治疗药水和金苹果或金胡萝卜，其中约 5% 出现不死图腾或附魔金苹果。
16. **免费铁砧**：构造一把受损钻石剑加一颗钻石的修理配方，玩家经验等级为 0，确认能生成修理结果、界面花费为 0、结果可被拿取，拿取后经验等级仍为 0。高花费组合的 40 级上限由 `AnvilMenuMixin.createResult` 的 `hasInfiniteMaterials` 重定向解除。

真实 Minecraft 26.3 客户端测试（[`GuardVillagersClientGameTest`](src/gametest/java/dev/sterner/guardvillagers/test/GuardVillagersClientGameTest.java)）在合并后的单模组上启动通过，客户端加载 `guardvillagers 1.4.0`（显示名 Villagers & Thief），覆盖首次进存档的初始物资与重复发放检查、三级守卫与界面、五波通缉事件及 Boss 条、通关后的永久小偷英雄效果、自然巡逻队生成、带英雄折扣的小偷交易界面，以及四个结构（白色营地、绿色基地、浅灰色要塞奖励箱）的模板放置与真实 `jigsaw` 生成测试。结构模板测试在放置后等待 130 tick、真实结构生成测试等待 120 tick（超过物品展示框每 100 tick 的支撑检查），再确认展示框没有掉落、钥匙卡匹配；同时确认三座守卫基地的锁箱颜色正确、仍上锁且已生成非空战利品、四个结构对应等级守卫/小偷数量正确（小偷之家为 6 名 `NoAI` 小偷）。对应截图保存在 `docs/structure-tier1-camp.png`、`docs/structure-tier2-base.png`、`docs/structure-tier3-fortress.png`、`docs/structure-thief-house.png`。此前对三个独立 jar 的三模组联测验证了“玩家铁剑攻击守卫 → 护甲按倍率磨损 → 死亡掉落保留耐久”的完整渲染链路，合并保留了该修复和全部相关代码；当前耐久倍率为 **5 倍**。

未做的验证：没有真实等待 20 分钟去统计自然巡逻队刷新次数（用固定随机分布的频率/数量测试代替）；没有在真实客户端手动点击保险柜去等待 10% 通缉触发（测试直接验证概率函数、事件流程和解锁代码调用点）；没有逐一验证每种机构颜色锁箱/钥匙卡掉落的视觉贴图；也没有做服务器重启中途保存五波事件的持久化（事件设计为重启取消）。

## 运行测试 / 构建

```powershell
..\.tools\gradle-9.9.4\bin\gradle.bat --no-daemon --console=plain --init-script ..\.tools\init-mirror.gradle runGameTest
..\.tools\gradle-9.9.4\bin\gradle.bat --no-daemon --console=plain --init-script ..\.tools\init-mirror.gradle runClientGameTest
..\.tools\gradle-9.9.4\bin\gradle.bat --no-daemon --console=plain --init-script ..\.tools\init-mirror.gradle build
```

需要 JDK 25、Gradle 9.9.4、Fabric API 0.170.0+26.3。最终交付只安装一个 `villagers-and-thief-1.4.0.jar`。
