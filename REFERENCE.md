# Villagers & Thief 1.0.2 详细机制参考

三个模组合并后的**单个 Fabric 模组**，面向 Minecraft Java Edition **26.3**。最终只需要安装一个 jar：

- 成品：[`build/libs/villagers-and-thief-1.0.2.jar`](build/libs/villagers-and-thief-1.0.2.jar)
- 源码包：[`build/libs/villagers-and-thief-1.0.2-sources.jar`](build/libs/villagers-and-thief-1.0.2-sources.jar)
- 合并来源：Durability20x 1.1.0（MIT）、LockedChest 1.5.0（CC0-1.0）、GuardVillagers 2.2.1-26.3（MIT，原项目 MrSterner）

## 合并说明

这不是把三个 jar 简单打进一个 jar-in-jar，而是把三个项目的 Java 源码、Mixins 和资源合并到同一个 `guardvillagers` 模组中：

- 模组 ID 沿用 `guardvillagers` 以兼容旧存档和配置，版本为 `1.0.2`，显示名“Villagers & Thief”。

## 1.0.2 崩溃修复

修复崩溃报告中的 `IllegalArgumentException: Invalid weapon firing an arrow`：守卫弓手的 AI 会先调用 `stopUsingItem()`，随后才调用 `GuardEntity.performRangedAttack`。旧代码把此时已经为空的 `getUseItem()` 当作 `firedFromWeapon` 传给 `ProjectileUtil.getMobArrow`；26.3 的 `AbstractArrow` 会拒绝空发射武器并抛出异常，导致服务端 tick 崩溃。现在改为从实际持弓的手读取 `bowStack`，用弓作为发射武器，同时从弓读取力量/火焰附魔，并正确扣除弓的耐久。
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

## 守卫掉落物

守卫死亡时除原有内部物品栏装备/食物掉落外，额外按等级掉落：

| 守卫等级 | 保底绿宝石 | 稀有额外掉落 |
| --- | --- | --- |
| 一级 | 2–3 颗 | 无 |
| 二级 | 3–4 颗 | **1/20（5%）** 概率额外掉 **1 个**随机东西：随机机构颜色的未开启新锁箱 或 未使用的单次钥匙卡 |
| 三级 | 5–6 颗 | **1/10（10%）** 概率额外掉 **1 个**随机东西：随机机构颜色的未开启新锁箱 或 未使用的单次钥匙卡 |

稀有掉落每次死亡最多 1 个；箱子和钥匙卡二选一各 50%，箱子为新锁上的未开启状态，钥匙卡为剩余 1 次的新卡。额外绿宝石和稀有掉落不经过 `chanceToDropEquipment` 判定，是独立于装备掉落的固定掉落。

实现：[`GuardTierLoot.java`](src/main/java/dev/sterner/guardvillagers/common/wanted/GuardTierLoot.java)，在 `GuardEntity.dropCustomDeathLoot` 中调用。

## 其他合并保留内容

- **5 倍耐久与磨损外观**：所有普通物品耐久消耗 ×5；盔甲/武器/工具 5 个磨损阶段贴图（物品栏、手持、掉落物、穿在守卫/玩家/盔甲架身上的对应层）；盗贼/守卫相关物品只要属于原版可损坏物品也遵循该耐久逻辑。特殊渲染器例外仍与 1.1.0 版 README 一致（盾牌、三叉戟特殊 3D 状态、自定义披风鞘翅覆盖层）。
- **LockedChest**：16 种机构颜色 3×3 保险柜、16 种匹配钥匙卡、黑色衣服小偷（15 分钟期望生成一次、无羊驼）、9 格主题奖励池、开关箱动画/音效、隐藏内容提示等全部保留；新价格 40–64 / 10–20 绿宝石（原价）。
- **GuardVillagers**：三级守卫、食物/饥饿、治疗、AI、声望、巡逻/跟随、界面等全部保留。2.2.1 的客户端装备镜像同步修复也包含在合并版中。

## 验证

服务端 GameTest（[`WantedMechanicsGameTests`](src/gametest/java/dev/sterner/guardvillagers/test/WantedMechanicsGameTests.java) 和原有 [`GuardVillagersGameTests`](src/gametest/java/dev/sterner/guardvillagers/test/GuardVillagersGameTests.java)）全部通过（日志显示 11 个测试，含框架测试，全部 required tests passed）：

1. **通缉等级扫描**：空背包 0；已打开箱子/已用卡 1；未用卡 2；未开启箱子 3；混合携带取最高；覆盖主背包、快捷栏、副手槽、无关物品为 0。
2. **守卫分等级掉落**：4,000 次随机滚动验证一级 2–3 绿宝石无稀有；二级 3–4 绿宝石 + 约 1/20 稀有；三级 5–6 绿宝石 + 约 1/10 稀有；稀有物必为未开启锁箱或 1 次新卡；另实际杀死一/二/三级守卫并用延迟回调检查真实 `ItemEntity` 掉落。
3. **巡逻队**：验证每级人数 4–5 / 5–6 / 6–7、同队共享 team id、成员守卫等级/巡逻等级/持久化/装备/食物；验证每级每分钟 1/20 频率；用真实巡逻守卫验证 3 个巡逻等级 × 4 个通缉等级的猎杀矩阵。
4. **五波通缉事件**：验证 1/10 触发概率函数；真实启动事件后逐波检查 5–6 名三级守卫、强制追踪玩家；杀死全部 5 波后获得永久 Attachment + 无限时长小偷英雄效果，且移除效果后能从 Attachment 恢复；验证玩家死亡会结束事件并移除剩余守卫。
5. **小偷价格与折扣**：反复随机验证 5 个不重复单次报价、锁箱 40–64、钥匙卡 10–20、新物品状态正确；验证无英雄原价、英雄 25% 折扣（向上取整）、取消英雄恢复原价。
6. **5 倍耐久**：验证钻石剑每点损耗变为 5、钻石护腿两点损耗变为 10、打火石 64 耐久在第 13 次原版损耗时损坏，以及守卫护甲同样按 5 倍扣除耐久。
7. **真实开锁入口**：用 `FakePlayer` 对真实放置的锁箱使用匹配钥匙卡，确认真实 `LockedChestBlock.useItemOn` 入口能解锁并消耗一次钥匙卡；再次打开已解锁箱子不会扣新卡。若随机触发通缉事件，测试会清理产生的事件守卫。
8. **守卫弓手崩溃回归**：直接调用 `GuardEntity.performRangedAttack`（此时 `useItem` 为空，复现 `RangedBowAttackPassiveGoal` 的实际调用时机），确认不再抛出 `Invalid weapon firing an arrow`，能生成箭实体并把弓损坏 5 点（5 倍耐久）。

真实 Minecraft 26.3 客户端测试（[`GuardVillagersClientGameTest`](src/gametest/java/dev/sterner/guardvillagers/test/GuardVillagersClientGameTest.java)）在合并后的单模组上启动通过，客户端加载 `guardvillagers 1.0.2`（显示名 Villagers & Thief），覆盖三级守卫与界面、五波通缉事件及 Boss 条、通关后的永久小偷英雄效果、自然巡逻队生成、以及带英雄折扣的小偷交易界面，检查日志无资源/Mixin 运行异常。此前对三个独立 jar 的三模组联测验证了“玩家铁剑攻击守卫 → 护甲按倍率磨损 → 死亡掉落保留耐久”的完整渲染链路，合并保留了该修复和全部相关代码；当前耐久倍率为 **5 倍**。

未做的验证：没有真实等待 20 分钟去统计自然巡逻队刷新次数（用固定随机分布的频率/数量测试代替）；没有在真实客户端手动点击保险柜去等待 10% 通缉触发（测试直接验证概率函数、事件流程和解锁代码调用点）；没有逐一验证每种机构颜色锁箱/钥匙卡掉落的视觉贴图；也没有做服务器重启中途保存五波事件的持久化（事件设计为重启取消）。

## 运行测试 / 构建

```powershell
..\.tools\gradle-9.9.4\bin\gradle.bat --no-daemon --console=plain --init-script ..\.tools\init-mirror.gradle runGameTest
..\.tools\gradle-9.9.4\bin\gradle.bat --no-daemon --console=plain --init-script ..\.tools\init-mirror.gradle runClientGameTest
..\.tools\gradle-9.9.4\bin\gradle.bat --no-daemon --console=plain --init-script ..\.tools\init-mirror.gradle build
```

需要 JDK 25、Gradle 9.9.4、Fabric API 0.170.0+26.3。最终交付只安装一个 `villagers-and-thief-1.0.2.jar`。
