---
name: rpze-ize-testing
description: "rpze IZE 自动化测试框架完整指南。rpze 通过 DLL 注入控制 PvZ 进程，提供帧级精度的 I, Zombie Endless (IZE) 测试。覆盖 InjectedGame、IzTest、init_by_str、async flow 控制（until/delay/AwaitableCondFunc）、条件函数（until_plant_last_shoot/until_n_butter/until_precise_digger）、操作函数（place/repeat）、Plant/Zombie/GameBoard 数据结构、舞王控制、IZE 领域术语。当用户编写、阅读、调试 rpze 测试脚本，或询问 IZE 测试相关问题时使用此 skill。即使用户没有明确提到 rpze，只要涉及 PvZ 僵尸测试、IZE、ize、非定态测试、植物僵尸自动化等话题也应使用。"
---

# rpze — IZE 自动化测试框架

rpze 通过 DLL 注入控制 PvZ 进程, 提供帧级精度的 I, Zombie Endless (IZE) 自动化测试. 使用 Python async/await 风格编写非定态测试脚本. 核心导入: `from rpze.iztest import *`.

## 安装与环境

```bash
pip install rpze
```

要求: CPython ≥ 3.11, Windows 10+, [lcx 版](https://pvz.tools/download/) PvZ 1.0.0.1051. 游戏路径通过 `RP_GAME_PATH` 环境变量或构造函数传入.

## 最小完整示例 (定态测试)

```python
from rpze.iztest import *

def fun(ctler):
    iz_test = IzTest(ctler).init_by_str('''
        1000 -1
        3-0 4-0 5-0 3-3
        .....
        .....
        bs3_c
        b2ljh
        blyl_
        cg   cg   xg   ww
        0    1    300  700
        4-6  4-6  4-6  4-6''')
    print(iz_test.start_test(jump_frame=True))

with InjectedGame() as game:
    fun(game.controller)
```

## init_by_str 格式

10 行 (行 8-10 可省略变 7 行):

| 行 | 内容 | 示例 |
|----|------|------|
| 1 | 测试次数 mj相位(-1=随机) | `1000 -1` |
| 2 | 目标(R-0=脑子, R-C=植物, **空=不启用默认判定**) | `3-0 4-0 5-0 3-3` |
| 3-7 | 5×5 植物网格(缩写, 查 [glossary.md](references/glossary.md)) | `bs3_c` |
| 8 | 僵尸类型(缩写, 空格分隔) | `cg cg xg ww` |
| 9 | 放置时间(cs) | `0 1 300 700` |
| 10 | 放置位置(GridStr) | `4-6 4-6 4-6 4-6` |

## start_test

```python
result, elapsed = iz_test.start_test(
    jump_frame=True,    # True=跳帧(最快), False=倍速
    speed_rate=5.0,     # 仅 jump_frame=False 时生效
    print_interval=10,  # 每 N 次打印进度, 0=不打印
)  # → (概率, 用时秒)
```

## ground 对象

```python
iz_test.ground["3-1"]       # 植物(死亡→None)
iz_test.ground["5-0"]       # 脑子(被吃→None)
iz_test.ground["1-1 2-2"]   # 多个→list
iz_test.ground.zombie(0)    # init_by_str 第 0 个僵尸
```

## 非定态测试核心模式

```python
from rpze.iztest import *
from random import randint

def fun(ctler):
    iz_test = IzTest(ctler).init_by_str('''
        1000 -1
        3-0 4-0 5-0 3-3
        .....
        .....
        bs3_c
        b2ljh
        blyl_
        cg   cg   xg   ww
        0    1    300  700
        4-6  4-6  4-6  4-6''')

    @iz_test.flow_factory.add_flow()
    async def flow(_):
        b = iz_test.ground["3-1"]                          # 获取冰豆
        await until(lambda _: b.hp <= 220).after(randint(0, 10))  # 等血量+模拟误差
        place("cg 3-6")                                     # 放撑杆

    print(iz_test.start_test(jump_frame=True))

with InjectedGame() as game:
    fun(game.controller)
```

关键要素:
- `@iz_test.flow_factory.add_flow()` 定义异步流, 每帧推进
- `await until(lambda _: 条件)` 等待条件满足
- `.after(n)` 条件满足后再等 n cs (允许 0)
- `place("缩写 R-C")` 放置僵尸或植物
- `await delay(n)` 延迟 n cs (必须 > 0)

## 常用代码模式

### 多条件判断

```python
# 任一条件满足即继续 (用 | 不能用 or!)
await (until(lambda _: kg.hp <= 50) | until(lambda _: b.hp <= 100))
place("lz 3-6")

# 简洁写法 (不需要 .after() 时)
await until(lambda _: kg.hp <= 50 or b.hp <= 100)
```

### 模拟操作误差

```python
await until(lambda _: b.hp <= 220).after(randint(0, 10))
```

### 连续放置 (repeat)

```python
cg1, cg2 = await repeat("cg 1-6", time=2, interval=20)
```

### 卡相位

```python
t = await until_plant_last_shoot(iz_test.ground["3-2"])  # 等停火
place("tz 3-6")  # 停火瞬间放梯子
```

### 精确矿 + 多 flow 同步

```python
@iz_test.flow_factory.add_flow()
async def digger_flow(_):
    magnet = iz_test.ground["3-5"]
    await until_precise_digger(magnet)
    place("kg 1-9")

@iz_test.flow_factory.add_flow()
async def main_flow(_):
    await until(lambda _: iz_test.ground["4-3"].hp <= 100)
    place("cg 4-6")
```

### 自定义判定 + 统计

```python
iz_test = IzTest(ctler).init_by_str('''
    1000 -1
    
    .....
    .d.3.
    .o.t.
    .....
    .....''')  # 目标行留空 → 不启用默认判定

@iz_test.flow_factory.add_tick_runner()
def check(fm):
    if iz_test.ground["1-0"] is None:
        return iz_test.end(True)
    if fm.time > 6000:
        return iz_test.end(False)
    if fm.time > 1000 and iz_test.game_board.zombie_list.obj_num == 0:
        return iz_test.end(False)

three_fail = 0

@iz_test.on_game_end()
def on_end(succeeded):
    nonlocal three_fail
    if not succeeded and iz_test.ground["3-0"] is not None:
        three_fail += 1
```

## ⚠️ 关键注意事项

1. **不能用 `or`/`and`/`not` 连接 `until`**, 必须用 `|` `&` `~`. 但在单个 `until(lambda)` 内部可以用 `or`/`and`.
2. **`delay(n)` 参数必须 > 0**, `.after(n)` 允许 0.
3. **init_by_str 僵尸书写顺序不影响栈位** (与 iztool 不同). 需要指定栈位用 `set_next_idx()`.
4. **手动种攻击植物后必须调用 `randomize_generate_cd(plant)`**.
5. **窝瓜目标需自定义判定**: 僵尸被压后立即回收, 但窝瓜还在跳, 默认判定会误判失败.
6. **`ground["R-C"]` 植物死亡返回 None**, 使用前需判空.
7. **`grid_to_pixel_x(col, row)` 参数 col 在前**, 与其他方法不同.
8. **`enter_level` 的 `look_for_saved_game` 默认 False 会毁坏存档**.

## 参考文档

需要更详细的信息时, 查阅以下文件:

| 主题 | 文件 | 何时查阅 |
|------|------|----------|
| IZE 术语 / 缩写 / 数值 | [references/glossary.md](references/glossary.md) | 需要理解 IZE 术语、查缩写含义、查数值 |
| Plant / Zombie / GameBoard | [references/structs.md](references/structs.md) | 需要查属性名、类型、含义 |
| 完整 API 参考 | [references/api.md](references/api.md) | 需要查函数签名、参数、用法 |
| 舞王 / 女仆秘籍 | [references/dancing.md](references/dancing.md) | 涉及 MJ、伴舞、女仆控制 |
| 高级技巧 | [references/advanced.md](references/advanced.md) | 自定义判定、栈位、调试、多进程 |

## 查阅 rpze 源码

本 skill 的文档只记录核心模式、惯用法和陷阱。当需要查具体的函数签名、参数列表、属性名、返回类型时, **直接读 rpze 源码** — 这样能确保与当前安装版本一致。

关键源码路径:

| 需要查什么 | 去读哪里 |
|------------|----------|
| Plant/Zombie 属性和方法 | `rpze/structs/plant.py`, `rpze/structs/zombie.py` |
| GameBoard 方法 | `rpze/structs/game_board.py` |
| ObjList 基类操作 | `rpze/structs/obj_base.py` |
| IzTest 类 (init_by_str/init_by_kwargs/start_test) | `rpze/iztest/iztest.py` |
| 条件函数 (until_plant_last_shoot 等) | `rpze/iztest/cond_funcs.py` |
| 操作函数 (place/repeat 等) | `rpze/iztest/operations.py` |
| until/delay/AwaitableCondFunc | `rpze/flow/utils.py` |
| FlowFactory | `rpze/flow/flow.py` |
| 舞王/女仆秘籍 | `rpze/iztest/dancing.py` |
| InjectedGame/Controller | `rpze/basic/inject.py` |

这些路径相对于 rpze 包安装目录 (`rpze/` 即 `site-packages/rpze/`).

## 完整示例: 多条件 + 补刀循环

```python
from rpze.iztest import *
from random import randint

def fun(ctler):
    iz_test = IzTest(ctler).init_by_str('''
        1000 -1
        3-0 4-0 5-0 3-3
        .....
        .....
        bs3_c
        b2ljh
        blyl_
        kg
        0
        3-9''')

    @iz_test.flow_factory.add_flow()
    async def flow(_):
        b = iz_test.ground["3-1"]       # 冰豆
        kg = iz_test.ground.zombie(0)    # 矿工
        # 矿工血量低 或 冰豆血量低 → 放路障
        await (until(lambda _: kg.hp <= 50) | until(lambda _: b.hp <= 100))
        place("lz 3-6")
        await delay(randint(1, 10))

    print(iz_test.start_test(jump_frame=True))

with InjectedGame() as game:
    fun(game.controller)
```

## 完整示例: 卡大喷相位 + 精确矿

```python
from rpze.iztest import *

def fun(ctler):
    iz_test = IzTest(ctler).init_by_str('''
        1000 -1
        1-0 2-0 3-0 4-0 5-0
        _c.d.
        .l.3.
        .b.y.
        .2.l.
        _c.d.''')

    @iz_test.flow_factory.add_flow()
    async def digger_flow(_):
        magnet = iz_test.ground["3-5"]
        await until_precise_digger(magnet)
        place("kg 3-9")

    @iz_test.flow_factory.add_flow()
    async def main_flow(_):
        plant = iz_test.ground["2-3"]  # 大喷
        await until_plant_n_shoot(plant, n=2)
        place("tz 2-6")

    print(iz_test.start_test(jump_frame=True))

with InjectedGame() as game:
    fun(game.controller)
```
