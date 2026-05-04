---
name: rpze-structs
description: "Plant/Zombie/GameBoard/Projectile 数据结构的属性和方法参考。当需要查询植物、僵尸、游戏面板的具体属性名、类型、含义时使用。"
---

# Plant / Zombie / GameBoard 数据结构

## Plant 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| hp / max_hp | int | 血量 |
| type_ | PlantType | 类型 |
| status | PlantStatus | 状态 |
| row / col | int | 行列(0起) |
| x / y | int | 坐标 |
| generate_cd | int | 子弹生成倒计时 |
| max_boot_delay | int | generate_cd 最大值 |
| launch_cd | int | 发射倒计时. ==1 时出子弹, 平时 0 |
| status_cd | int | 属性倒计时(磁铁cd/地刺攻击cd) |
| can_attack | bool | 是否为发射类植物 |
| is_dead | bool | 是否死亡 |
| target_zombie_id | ObjId | 窝瓜/水草目标 |

方法: `die()` — 立即杀死植物.

### launch_cd 详解

各植物 generate_cd == 0 时赋值:

| 植物 | launch_cd |
|------|-----------|
| 豌豆/冰豆/裂荚右 | 35 |
| 双发/裂荚左 | 26 |
| 小喷 | 29 |
| 大喷 | 50 |
| 杨桃 | 40 |
| 玉米 | 30 |
| 胆小 | 25 |

双发: generate_cd == 25 时第一发, == 0 时第二发.

胆小菇: launch_cd == 0 时检测周围僵尸决定缩头; 攻击前兆期不检测; 非正常站立时每帧 generate_cd = 150.

## Zombie 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| hp / max_hp | int | 本体血量 |
| type_ | ZombieType | 类型 |
| status | ZombieStatus | 状态 |
| x / y | float | 浮点坐标 |
| int_x / int_y | int | 整数坐标 |
| dx | float | x 速度 |
| row | int | 行 |
| is_dead | bool | 彻底死亡(濒死时仍 False) |
| is_not_dying | bool | 有头 = 不在濒死 |
| is_eating | bool | 啃食中 |
| accessories_type_1 / hp_1 | | 一类防具(路障/铁桶) |
| accessories_type_2 / hp_2 | | 二类防具(门板/报纸) |
| slow_cd / butter_cd / freeze_cd | int | 减速/黄油/冻结倒计时 |
| flash_cd | int | 发亮倒计时 |
| time_since_spawn | int | 出生时间 |
| action | ZombieAction | 行为(入水/爬梯等) |
| master_id | ObjId | 舞王 id(伴舞用) |
| partner_ids | tuple[ObjId*4] | 伴舞(上下前后) |

方法: `die_no_loot()` — 立即杀死僵尸且不掉落.

### is_dead vs is_not_dying

- `is_dead == True`: 彻底死亡, 即将回收
- `is_not_dying == False`: 濒死(无头), 但 is_dead 可能仍为 False
- 秒杀型植物(窝瓜/土豆): 直接 is_dead = True, is_not_dying 可能仍 True
- 判断"正在死亡": `not z.is_not_dying or z.is_dead`

## GameBoard

获取: `get_board(controller)` 或 `iz_test.game_board`.

### 属性

| 属性 | 说明 |
|------|------|
| zombie_list / plant_list / projectile_list / griditem_list | 对象列表 |
| sun_num | 阳光(可读写) |
| game_time | 游戏时间 |
| mj_clock | mj 时钟(可读写), 实际相位 = % 460 |
| frame_duration | 帧时长 ms(可读写). 10=原速, <10 加速, >10 减速 |

### 方法

| 方法 | 说明 |
|------|------|
| `iz_place_zombie(row, col, type_)` → Zombie | IZ 放僵尸 |
| `iz_new_plant(row, col, type_)` → Plant\|None | IZ 种植物(含纸板化) |
| `new_plant(row, col, type_)` → Plant | 直接种(无IZ调整) |
| `iz_setup_plant(plant)` | 对植物做 IZ 调整(纸板化等) |
| `get_plants_on_lawn(row, col)` → (底座,南瓜,飞行,常规) | 获取格子植物 |
| `pixel_to_grid(x, y)` → (row, col) | 坐标→行列 |
| `grid_to_pixel(row, col)` → (x, y) | 行列→坐标 |
| `grid_to_pixel_x(col, row=0)` → int | **注意: col 在前!** |
| `new_iz_brain(row)` → Griditem | 创建脑子 |
| `add_ladder(row, col)` → Griditem | 添加梯子 |

## ObjList 通用操作

```python
for z in ~board.zombie_list: ...     # 迭代存活对象
board.zombie_list.obj_num            # 对象数量
board.plant_list.find(index, count)  # 按 id 查找 → obj|None
board.zombie_list.at(index)          # 按 index 取
board.plant_list.set_next_idx(5)     # 设置下一个分配 index
board.plant_list.free_all()          # 释放所有
board.plant_list.reset_stack()       # 重置分配栈
```

PlantList 特有: `get_by_grid(row, col)` → Plant|None.
