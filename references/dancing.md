---
name: rpze-dancing
description: "舞王(MJ)测试和女仆秘籍的完整参考。当需要编写涉及舞王、伴舞、mj_clock、partner() 或 get_dancing_manipulator 的测试时使用。"
---

# 舞王(MJ)测试 + 女仆秘籍

## mj_clock

```python
iz_test.game_board.mj_clock = randint(456, 466)  # 设置相位
phase = iz_test.game_board.mj_clock % 460         # 读取实际相位(0-459)
```

init_by_str 第1行第2个数字设置 mj 初始相位, -1 = 随机. 也可在 add_flow 中直接修改 mj_clock.

## partner() — 获取伴舞

```python
from rpze.iztest.dancing import partner

wb = partner(mj, "a")             # 前伴舞 (w=上, s=下, a=前, d=后)
front, back = partner(mj, "ad")   # 多个方向 → tuple
```

不存在或已死亡 → None.

## 关键 ZombieStatus

| 状态 | 说明 |
|------|------|
| dancing_summoning | 舞王召唤伴舞中 |
| backup_spawning | 伴舞正在出土 |
| dancing_walking | 舞王行走 |
| dancing_moonwalk | 舞王后退 |

## 常用模式: 等待伴舞

```python
# 等待召唤 → 获取伴舞 → 等出土 → 检查
mj = place("mj 2-8")
iz_test.game_board.mj_clock = randint(456, 466)

await until(lambda _: mj.status is ZombieStatus.dancing_summoning)
wb = partner(mj, "a")
if wb is not None:
    await until(lambda _: wb.status is not ZombieStatus.backup_spawning)
    await delay(4)  # 出土后第2cs才啃食, 取4(啃食每4cs判定)
    if wb.x < 86 and not wb.is_eating:
        place("xt 2-2")
```

## 循环等多个伴舞

```python
wb_num = 0
while wb_num < 3:
    await until(lambda _: mj.status is ZombieStatus.dancing_summoning)
    wb = partner(mj, "a")
    if wb is not None:
        wb_num += 1
        if wb_num < 3:
            await until(lambda _: wb.is_dead)

# 第3个伴舞出土后检查
await until(lambda _: wb.status is not ZombieStatus.backup_spawning).after(4)
if wb.x < 86 and not wb.is_eating:
    place("xt 2-2")
```

## 女仆秘籍 (get_dancing_manipulator)

```python
from rpze.iztest.dancing import get_dancing_manipulator

dm = get_dancing_manipulator(iz_test)  # 在 add_flow 外初始化!

@iz_test.flow_factory.add_flow()
async def flow(_):
    mj = place("mj 4-8")
    dm.start("move")                                         # 初始: 移动
    await dm.until_next_phase("summon", lambda _: mj.x < 76) # 到位→召唤
    await delay(192)                                          # 召唤 192cs
    dm.next_phase("move")                                     # 切回移动
```

### API

| 方法 | 说明 |
|------|------|
| `dm.start(state)` | 开始控制, 设初始状态 |
| `dm.next_phase(state)` | 立即切换状态 |
| `await dm.until_next_phase(state, cond)` | 等条件满足后切换 |
| `dm.stop()` | 停止控制 |

三种状态: `"move"`(行走), `"summon"`(召唤), `"dance"`(跳舞).

不调 `stop()` 则最后状态维持到测试结束.

## 完整示例

```python
from rpze.iztest import *
from rpze.iztest.dancing import get_dancing_manipulator
from random import randint

def fun(ctler):
    iz_test = IzTest(ctler).init_by_str('''
        1000 -1
        4-0 3-0 5-0
        .s...
        .....
        bzp3w
        d__ts
        ppppz
        lz
        0
        4-6''')

    dm = get_dancing_manipulator(iz_test)

    @iz_test.flow_factory.add_flow()
    async def flow(_):
        pl = iz_test.ground["4-5"]
        await until(lambda _: pl.hp <= 140)
        mj = place("mj 4-8")
        dm.start("move")
        await dm.until_next_phase("summon", lambda _: mj.x < 76)
        await delay(192)
        dm.next_phase("move")

    iz_test.start_test(jump_frame=False, speed_rate=2)

with InjectedGame() as game:
    fun(game.controller)
```
