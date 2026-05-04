---
name: rpze-advanced
description: "rpze 高级技巧：自定义判定、栈位控制、调试观察、多进程加速、测试用时统计等。当需要编写超出基本 flow+until+place 模式的复杂测试时使用。"
---

# 高级技巧

## 自定义成功失败

默认 check_end: 目标全消失=成功, 无僵尸=失败. 不适用时有两种方法:

### 方法 1: 目标行留空 + 自定义 tick_runner

```python
iz_test = IzTest(ctler).init_by_str('''
    1000 -1
    
    .d.3.
    .....
    .o.t.
    .....
    .....''')

@iz_test.flow_factory.add_tick_runner()
def check(fm):
    if iz_test.ground["1-0"] is None:          # 脑子被吃 = 成功
        return iz_test.end(True)
    if fm.time > 6000:                          # 超时 = 失败
        return iz_test.end(False)
    if fm.time > 1000 and iz_test.game_board.zombie_list.obj_num == 0:
        return iz_test.end(False)               # 无僵尸 = 失败
```

### 方法 2: 运行时暂停判定

```python
iz_test.check_end_active = False  # 暂停默认判定(每轮自动重置为 True)
```

## on_game_end 统计

```python
fail_count = 0

@iz_test.on_game_end()
def on_end(succeeded: bool):
    nonlocal fail_count
    if not succeeded:
        fail_count += 1
```

## check_tests_end 自定义测试结束

返回 None 继续测试, 返回非 None 值结束(该值作为 start_test 第一个返回值).

```python
@iz_test.check_tests_end()
def should_end(n, ns):
    if n < 100:
        return None
    p = ns / n
    diff = 1.96 * (p * (1 - p) / n) ** 0.5
    return p if diff < 0.01 else None  # 置信区间够小则结束
```

配合 init_by_str 的 repeat_time 设 -1 使用.

## 栈位控制

init_by_str 植物占 index 0..N-1. `+` 号可延迟种植调整栈位.

### 手动指定植物栈位

```python
board = iz_test.game_board
board.plant_list.set_next_idx(5)
plant = board.iz_new_plant(1, 3, PlantType.squash)
randomize_generate_cd(plant)  # 攻击类植物必须调用!
```

### 手动指定僵尸栈位

```python
board.zombie_list.set_next_idx(4)
z = place("cg 3-6")
```

**注意**: init_by_str 僵尸书写顺序不影响栈位(与 iztool 不同).

## 调试: 中断跳帧观察

```python
@iz_test.flow_factory.add_flow()
async def flow(_):
    kg = iz_test.ground.zombie(0)
    await until(lambda _: kg.hp <= 5)
    iz_test.controller.end_jump_frame()        # 停止跳帧
    iz_test.game_board.frame_duration = 5      # <10 加速, >10 减速

@iz_test.on_game_end()
def on_end(_):
    iz_test.controller.start_jump_frame()      # 恢复跳帧
```

### 逐帧 (实验性)

```python
from msvcrt import getwch
iz_test.controller.end_jump_frame()
iz_test.game_board.frame_duration = 150  # 必须 >100 且 ≤200
while getwch() == 'w':
    iz_test.controller.skip_frames()
```

## 多进程加速

```python
from multiprocessing import Pool
from rpze.basic.inject import open_game, inject

def test_one(pid):
    from rpze.iztest import *
    game = InjectedGame(pid, close_when_exit=False)
    iz_test = IzTest(game.controller).init_by_str('''...''')
    return iz_test.start_test(jump_frame=True)

if __name__ == '__main__':
    pids = open_game(r"path\to\pvz.exe", num=3)
    inject(pids)
    with Pool(3) as pool:
        results = pool.map(test_one, pids)
```

进程数通常 2-4 个, 不是越多越好.

## 测试用时统计

```python
times = []

@iz_test.flow_factory.add_destructor()
def record(fm):
    times.append(fm.time - 2)  # 减2: 结束+destructor各延迟1cs

avg = sum(times) / len(times)
```

## 窝瓜目标特殊处理

僵尸被窝瓜压后立即回收, 但窝瓜还在跳 → 默认判定会误判失败. 需自定义判定:

```python
@iz_test.flow_factory.add_tick_runner()
def check(fm):
    w = iz_test.ground["3-3"]  # 窝瓜
    if w is not None and w.status in (
        PlantStatus.squash_jump_down, PlantStatus.squash_crushed
    ):
        return iz_test.end(True)
    if fm.time > 3000:
        return iz_test.end(False)
```

## 自制 IZ 测试

```python
board = iz_test.game_board
board.new_plant(2, 1, PlantType.winter_melon)       # 种任意植物
board.iz_setup_plant(plant)                          # 纸板化等 IZ 调整
board.iz_place_zombie(2, 800, ZombieType.gargantuar) # 放任意僵尸
board.sun_num = 9990                                  # 修改阳光
board.add_ladder(2, 3)                                # 搭梯子(row, col 从0起)
```

## 速度切换

非跳帧测试时, 在 vscode 终端按 Ctrl+R 可切换原速与设定倍速.
