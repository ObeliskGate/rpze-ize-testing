---
name: rpze-api
description: "IzTest、InjectedGame、FlowFactory、条件函数、操作函数的完整 API 参考。当需要查询 rpze 测试框架的函数签名、参数、用法时使用。"
---

# IzTest / FlowFactory / 条件函数 / 操作函数 API

## InjectedGame

```python
from rpze.iztest import InjectedGame

with InjectedGame() as game:                    # 从 RP_GAME_PATH 环境变量
with InjectedGame(r"path\to\pvz.exe") as game:  # 传路径
with InjectedGame(pid) as game:                  # 传进程 id
with InjectedGame(controller) as game:           # 传 Controller
```

参数: `close_when_exit=True`, `check_hash=True`. 属性: `game.controller`.

## IzTest

### 构造与初始化

```python
iz_test = IzTest(game.controller)
iz_test.init_by_str(iztools_str, wait_squashes=True, reset_generate_cd=True)  # → Self
iz_test.init_by_kwargs(**kwargs)  # → Self
```

### init_by_str 格式 (10行, 行8-10可省略变7行)

| 行 | 内容 | 示例 |
|----|------|------|
| 1 | 测试次数 mj相位(-1=随机) | `1000 -1` |
| 2 | 目标(R-0=脑子, R-C=植物, 空=不启用默认判定) | `3-0 4-0 5-0 3-3` |
| 3-7 | 5×5 植物网格(缩写, 见 glossary.md) | `bs3_c` |
| 8 | 僵尸类型(缩写, 空格分隔) | `cg cg xg ww` |
| 9 | 放置时间(cs) | `0 1 300 700` |
| 10 | 放置位置(GridStr) | `4-6 4-6 4-6 4-6` |

### init_by_kwargs 参数

| 参数 | 类型 | 默认 | 说明 |
|------|------|------|------|
| repeat_time | int | 1000 | 测试次数, -1 配合 check_tests_end 使用 |
| mj_init_phase | int\|None | None | None=随机, 0-459 |
| plant_type_lists | str\|tuple | "" | 5行植物字符串 |
| target_pos | str\|list | "" | 目标位置 |
| place_zombie_list | str\|list | "" | 僵尸放置 |
| enable_default_check_end | bool | True | 启用默认判定 |
| start_check_end_time | int | 0 | 开始判定时刻(cs) |
| wait_squashes | bool | True | 等窝瓜消失再判定 |
| reset_generate_cd | bool | True | 攻击间隔处理 |
| check_tests_end_callback | Callable\|None | None | 自定义测试结束 |
| end_callback | Callable\|None | None | 单轮结束回调 |

### 属性

| 属性 | 说明 |
|------|------|
| controller | Controller |
| flow_factory | FlowFactory |
| game_board | GameBoard (property, 仅测试中可用) |
| ground | 获取原始植物/脑子/僵尸(仅测试中) |
| check_end_active | 运行时判定开关, 每轮重置为 True |

### 方法

| 方法 | 说明 |
|------|------|
| `start_test(jump_frame, speed_rate, print_interval)` → (float, float) | 开始测试, 返回 (概率, 用时秒) |
| `end(succeeded)` → TickRunnerResult | 手动结束本次测试 |
| `check_end()` → TickRunnerResult\|None | 默认判定: 目标全消失=成功, 无僵尸=失败 |
| `@on_game_end()` | 装饰器, 每次结束回调 `def f(succeeded: bool)` |
| `@check_tests_end()` | 装饰器, `def f(n, ns) → float\|None` |

### ground 对象

```python
iz_test.ground["3-1"]       # 植物(死亡→None)
iz_test.ground["5-0"]       # 脑子
iz_test.ground["1-1 2-2"]   # 多个→list
iz_test.ground.zombie(0)    # init_by_str 第 0 个僵尸
```

## FlowFactory

通过 `iz_test.flow_factory` 访问:

```python
@iz_test.flow_factory.add_flow()
async def flow(_): ...                    # 异步流, 每帧推进

@iz_test.flow_factory.add_tick_runner(priority=0)
def tr(fm): ...                           # 每帧执行

@iz_test.flow_factory.connect(until(0), only_once=True, priority=10)
def init(_): ...                          # 条件触发

@iz_test.flow_factory.add_destructor()
def cleanup(fm): ...                      # 测试结束时执行
```

优先级: 越大越先执行. DEFAULT_PRIORITY=0. IzTest 内部: 放僵尸=10, check_end=-10.

## until / delay / AwaitableCondFunc

```python
await until(100)                              # fm.time >= 100
await until(lambda _: plant.hp <= 220)        # 条件满足
await delay(50)                               # 延迟 50cs (必须 > 0)

# AwaitableCondFunc 运算 (不能用 or/and/not!)
await (until(cond_a) | until(cond_b))         # 或
await (until(cond_a) & until(cond_b))         # 与
await ~until(cond_a)                          # 非
await until(cond).after(10)                   # 条件满足后再等 10cs
await until(cond).after(randint(0, 10))       # 模拟操作误差
```

## VariablePool

条件函数中维护跨帧状态:

```python
def my_cond(fm, v=VariablePool(count=0)):
    v.count += 1
    return v.count >= 10
```

## TickRunnerResult

- `DONE`: 不再执行
- `BREAK_DONE`: 打断 + 不再执行 (用于 `iz_test.end()`)
- `BREAK_ONCE`: 打断但继续

## FlowManager

`fm.time`: 帧计数, 从 0 开始, 每帧 +1.

---

## 条件函数

### until_plant_die(plant) → AwaitableCondFunc[None]

等待 `plant.is_dead`.

### until_zombie_dying(zombie) → AwaitableCondFunc[None]

等待 `not zombie.is_not_dying or zombie.is_dead`.

### until_precise_digger(magnet, interval=912) → AwaitableCondFunc[None]

等待精确矿时机: `magnet.status_cd <= 1502 - interval`. 默认 interval=912 对应 6 列释放矿工到 1 列精确矿.

```python
await until_precise_digger(iz_test.ground["3-5"])
place("kg 1-9")
```

### until_plant_last_shoot(plant, wait_until_mbd=False) → AwaitableCondFunc[int]

等待植物"本段最后一次攻击结束"(停火瞬间). 返回攻击间隔时长. 双发/裂荚/香蒲以第一发为判定点.

`wait_until_mbd=True`: 停火后继续等 max_boot_delay 时间(模拟人类观察).

```python
t = await until_plant_last_shoot(iz_test.ground["3-2"])
place("xg 3-6")  # 卡相位
```

### until_plant_n_shoot(plant, n=1, non_stop=True) → AwaitableCondFunc[None]

等待 n 次攻击. `non_stop=True`: 连续(中断清零). `non_stop=False`: 累计.

### until_n_butter(plant, n=1, mode=1) → AwaitableCondFunc[int]

等待玉米 n 发黄油. 返回总攻击次数. 通过 `PlantStatus.kernelpult_launch_butter` 检测.

mode: 0/"total"(累计), 1/"nonstop"(不间断), 2/"continuous"(不间断且连续黄油).

---

## 操作函数

### place(place_str, board=None) → Zombie | Plant | None

```python
place("cg 1-6")   # 撑杆到1行6列
place("1 1-2")    # 豌豆到1行2列
```

### await repeat(place_str, time=2, interval=20) → list

async 函数. 连续放置:

```python
cg1, cg2 = await repeat("cg 1-6", time=2)
```

### randomize_generate_cd(plant, *args)

攻击间隔处理. 仅 can_attack=True 且非地刺. **手动种植攻击植物后必须调用**.

### set_puff_x_offset(puff, offset)

小喷偏移. offset: int(-5~4) 或 Iterable[int](随机选取). 不偏 x=40(1列).

### get_sunflower_remaining_sun(sf) → int

向日葵剩余阳光. None/死亡→0.

### get_all_remaining_suns(board=None) → dict[GridStr, int]

全场向日葵剩余阳光.

### enter_ize(ctler) → GameBoard

进入 IZE 关卡. 通常由 IzTest 自动调用.

---

## Controller

| 方法 | 说明 |
|------|------|
| `start()` / `end()` | 连接/断开主循环 hook |
| `skip_frames(num=1)` | 跳过帧 |
| `start_jump_frame()` / `end_jump_frame()` | 跳帧开关 |
| `is_jumping_frame()` | 是否跳帧中 |
| `read_*(offset_chain...)` | 内存读取(bool/i8~u64/f32/f64/bytes) |
| `write_*(value, offset_chain...)` | 内存写入 |
| `global_connected()` | 游戏进程是否存活 |

## ConnectedContext

```python
with ConnectedContext(controller, ensure_jump_frame=False) as ctler:
    ctler.skip_frames()  # 退出时恢复原状态
```

## enter_level

```python
enter_level(controller, game_mode=70, look_for_saved_game=False)
# game_mode=70 为 IZE. look_for_saved_game 默认 False 会毁坏存档!
```

## HookPosition

`MAIN_LOOP`, `CHALLENGE_I_ZOMBIE_SCORE_BRAIN`(禁用脑子计分), `CHALLENGE_I_ZOMBIE_PLACE_PLANTS`(禁用自动种植).
