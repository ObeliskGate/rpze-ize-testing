---
name: rpze-structs
description: "Plant/Zombie/GameBoard/Projectile 数据结构的语义说明和关键陷阱。当需要理解属性含义、判定逻辑、或遇到反直觉行为时使用。具体属性名和类型请直接读源码。"
---

# Plant / Zombie / GameBoard 数据结构

> 具体属性名、类型、方法签名请直接读源码。本文件只记录源码中不明显的语义、陷阱和领域知识。

## 源码位置

| 类 | 源码文件 |
|----|----------|
| Plant | `rpze/structs/plant.py` |
| Zombie | `rpze/structs/zombie.py` |
| GameBoard | `rpze/structs/game_board.py` |
| Projectile | `rpze/structs/projectile.py` |
| Griditem | `rpze/structs/griditem.py` |
| ObjList / ObjNode 基类 | `rpze/structs/obj_base.py` |

## Plant 关键语义

### launch_cd 机制

`generate_cd` 从 `max_boot_delay` 附近倒数到 0。到 0 时若有僵尸在攻击范围内，`launch_cd` 被赋值并开始倒计时。**`launch_cd == 1` 时出子弹**（不是 0）。

双发特殊：`generate_cd == 25` 时第一发，`== 0` 时第二发。

胆小菇：`launch_cd == 0` 时检测周围僵尸决定缩头；攻击前兆期不检测；非正常站立时每帧 `generate_cd = 150`。

### generate_cd 分布

初值范围：`max_boot_delay - 14` ~ `max_boot_delay`。`randomize_generate_cd()` 模拟稳态梯形分布。

### 常用属性提示

- `is_dead`：死亡标记。`ground["R-C"]` 植物死亡返回 None。
- `can_attack`：是否为发射类植物。
- `status_cd`：多用途倒计时（磁铁吸附 cd、地刺攻击 cd 等）。
- `target_zombie_id`：窝瓜/水草的锁定目标。

## Zombie 关键语义

### is_dead vs is_not_dying

这是最常见的混淆点：

- `is_dead == True`：彻底死亡，即将回收
- `is_not_dying == False`：濒死（无头），但 `is_dead` 可能仍为 False
- 秒杀型植物（窝瓜/土豆）：直接 `is_dead = True`，`is_not_dying` 可能仍 True
- 判断"正在死亡"的正确写法：`not z.is_not_dying or z.is_dead`

### 常用属性提示

- `x` / `y` 是 float，`int_x` / `int_y` 是 int。
- `accessories_type_1` / `hp_1`：一类防具（路障/铁桶）。`accessories_type_2` / `hp_2`：二类防具（门板/报纸）。
- `master_id`：伴舞的舞王 id。`partner_ids`：舞王的 4 个伴舞（上下前后）。

## GameBoard 关键陷阱

### ⚠️ grid_to_pixel_x(col, row) — 参数 col 在前！

与其他方法（`row, col` 顺序）不同。这是一个已知的 API 不一致。

### ObjList 迭代

```python
for z in ~board.zombie_list: ...     # ~ 迭代存活对象
board.zombie_list.obj_num            # 对象数量
board.plant_list.find(index, count)  # 按 id 查找 → obj|None
board.plant_list.set_next_idx(5)     # 设置下一个分配 index（栈位控制）
```

PlantList 特有：`get_by_grid(row, col)` → Plant|None。

### 常用方法提示

- `iz_place_zombie(row, col, type_)`：IZ 放僵尸
- `iz_new_plant(row, col, type_)`：IZ 种植物（含纸板化）
- `new_plant(row, col, type_)`：直接种（无 IZ 调整）
- `get_plants_on_lawn(row, col)` → (底座, 南瓜, 飞行, 常规)
