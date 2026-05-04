---
name: rpze-glossary
description: "IZE 术语、僵尸/植物缩写、坐标系统、数值速查。当需要理解 IZE 领域术语、查找缩写含义、或查询植物/僵尸数值时使用。"
---

# IZE 术语 + 缩写表 + 数值速查

## 核心术语

| 术语 | 含义 |
|------|------|
| IZE | I, Zombie Endless. PvZ "我是僵尸无尽版", 玩家操控僵尸吃植物和脑子 |
| 阵形 | 一局 5×5 植物布局. A类阵(综合/控制/即死), B类阵(输出/爆炸/倾斜/穿刺/回复) |
| 单破 | 用僵尸组合击破单独一行 |
| 花费 | 破一行的总阳光. ≤125 低花费, 175+ 高花费 |
| 模型 | 一行中的植物组合模式, 如"坚果后双DPS" |
| 过率 | 解法成功概率 |
| 相位 | 植物攻击周期位置. generate_cd 从 max_boot_delay 附近倒数到 0 |
| 卡相位 | 在植物停火间隙放僵尸, 利用攻击空窗期 |
| 栈位 | DataArray 中对象 slot index, 影响判定顺序 |
| 定态 | 固定操作, 不根据游戏状态做决策 |
| 非定态 | 根据游戏状态动态决策 (rpze 核心能力) |
| 补刀 | 追加放置僵尸 |
| 漏花 | 向日葵被吃前产出的阳光 |
| 精确矿 | 矿工必须在特定位置出土, 用 `until_precise_digger()` |
| 准确矿 | 矿工需大致正确位置出土, 容错稍高 |
| 一般矿 | 容错极高的矿工法, 凭感觉即可 |
| 女仆秘籍 | 程序控制舞王(MJ)行为, 用 `get_dancing_manipulator()` |

## 僵尸缩写

| 缩写 | 僵尸 | ZombieType | 花费 |
|------|------|------------|------|
| xg | 小鬼 | imp | 50 |
| lz | 路障 | conehead | 75 |
| cg | 撑杆 | pole_vaulting | 75 |
| tt | 铁桶 | buckethead | 125 |
| xt, bj | 蹦极/小偷 | bungee | 125 |
| kg | 矿工 | digger | 125 |
| tz, ft | 梯子 | ladder | 150 |
| gl | 橄榄球 | football | 175 |
| ww, mj | 舞王 | dancing | 350 |

## 植物缩写

| 缩写 | 植物 | PlantType |
|------|------|-----------|
| . | 空 | None |
| 1 | 豌豆 | pea_shooter |
| h | 向日葵 | sunflower |
| o | 坚果 | wallnut |
| t | 土豆 | potato_mine |
| b | 冰豆 | snow_pea |
| z | 大嘴 | chomper |
| 2 | 双发 | repeater |
| p | 小喷 | puffshroom |
| d | 大喷 | fumeshroom |
| x | 胆小 | scaredyshroom |
| w | 窝瓜 | squash |
| 3 | 三线 | threepeater |
| _ | 地刺 | spikeweed |
| j | 火树 | torchwood |
| l | 裂荚 | split_pea |
| 5 | 杨桃 | starfruit |
| c | 磁铁 | magnetshroom |
| y | 玉米 | kernelpult |
| s | 伞叶 | umbrella_leaf |

## 坐标系统

- **GridStr**: `"R-C"` 从 1 开始. `"3-1"` = 第3行第1列. `"5-0"` = 第5行脑子
- **内部 API**: row/col 从 0 开始. GridStr `"3-1"` 对应 row=2, col=0
- **x 坐标**: 第1列中心 x=40, 每列 +80. 即 col 列中心 x = 40 + col * 80

## launch_cd 初始值

generate_cd 倒数到 0 时, 若有僵尸在攻击范围内, launch_cd 被赋值并开始倒计时. launch_cd == 1 时出子弹.

| 植物 | launch_cd | 攻击耗时(cs) |
|------|-----------|-------------|
| 豌豆/冰豆/裂荚右 | 35 | 34 |
| 双发/裂荚左 | 26 | 25 |
| 小喷 | 29 | 28 |
| 大喷 | 50 | 49 |
| 杨桃 | 40 | 39 |
| 玉米 | 30 | 29 |
| 胆小 | 25 | 24 |

双发特殊: generate_cd == 25 时第一发, == 0 时第二发.

## max_boot_delay

| 植物类别 | max_boot_delay |
|----------|---------------|
| 大部分植物 | 150 |
| 投手类(玉米等) | 300 |
| 忧郁菇 | 200 |

## generate_cd 分布

初值范围: `max_boot_delay - 14` ~ `max_boot_delay`. 即大部分植物 136~150.
`randomize_generate_cd()` 模拟稳态梯形分布.

## 常用 PlantStatus

| 状态 | 值 | 说明 |
|------|----|------|
| idle | 0 | 空闲 |
| wait | 1 | 等待 |
| work | 2 | 工作 |
| squash_look | 3 | 窝瓜锁定 |
| squash_jump_up | 4 | 窝瓜起跳 |
| squash_stop_in_the_air | 5 | 窝瓜滞空 |
| squash_jump_down | 6 | 窝瓜下落 |
| squash_crushed | 7 | 窝瓜落地 |
| chomper_bite_begin | 10 | 大嘴开咬 |
| chomper_bite_success | 11 | 大嘴咬中 |
| chomper_chew | 14 | 大嘴咀嚼 |
| potato_sprout_out | 15 | 土豆出土 |
| potato_armed | 16 | 土豆就绪 |
| spike_attack | 18 | 地刺攻击 |
| magnetshroom_working | 26 | 磁铁吸附中 |
| magnetshroom_inactive_idle | 27 | 磁铁冷却 |
| kernelpult_launch_butter | 39 | 玉米投黄油 |

## 常用 ZombieStatus

| 状态 | 值 | 说明 |
|------|----|------|
| walking | 0 | 行走 |
| dying | 1 | 濒死 |
| dying_from_instant_kill | 2 | 秒杀死亡 |
| pole_vaulting_running | 11 | 撑杆助跑 |
| pole_vaulting_jumping | 12 | 撑杆跳跃 |
| pole_vaulting_walking | 13 | 撑杆弃杆行走 |
| digger_dig | 32 | 矿工挖掘 |
| digger_drill | 34 | 矿工钻地 |
| digger_lost_dig | 35 | 矿工丢铲 |
| digger_landing | 36 | 矿工出土 |
| digger_walk_right | 37 | 矿工右行(地下) |
| digger_walk_left | 38 | 矿工左行(出土后) |
| dancing_moonwalk | 40 | 舞王后退 |
| dancing_summoning | 43 | 舞王召唤 |
| dancing_walking | 44 | 舞王行走 |
| backup_spawning | 50 | 伴舞出土 |
| ladder_walking | 76 | 梯子行走 |
| ladder_placing | 77 | 梯子搭梯 |
