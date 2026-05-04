---
name: rpze-api
description: "IzTest、FlowFactory、条件函数、操作函数的核心模式和陷阱。当需要理解 API 的使用模式、注意事项、或遇到反直觉行为时使用。具体函数签名请直接读源码。"
---

# IzTest / FlowFactory / 条件函数 / 操作函数

> 具体函数签名、参数列表、返回类型请直接读源码。本文件只记录核心使用模式、惯用法和陷阱。

## 源码位置

| 模块 | 源码文件 | 内容 |
|------|----------|------|
| IzTest | `rpze/iztest/iztest.py` | 测试框架主类、init_by_str/init_by_kwargs、ground、start_test |
| FlowFactory | `rpze/flow/flow.py` | add_flow、add_tick_runner、connect、add_destructor |
| until / delay | `rpze/flow/utils.py` | AwaitableCondFunc、VariablePool、TickRunnerResult |
| 条件函数 | `rpze/iztest/cond_funcs.py` | until_plant_last_shoot、until_precise_digger 等 |
| 操作函数 | `rpze/iztest/operations.py` | place、repeat、randomize_generate_cd |
| InjectedGame | `rpze/basic/inject.py` | 游戏注入、Controller |
| 舞王控制 | `rpze/iztest/dancing.py` | partner、get_dancing_manipulator |
| 阳光工具 | `rpze/iztest/sun_num_utils.py` | get_sunflower_remaining_sun 等 |
| 示例 | `rpze/examples/` | 完整可运行示例 |

## FlowFactory 装饰器模式

```python
@iz_test.flow_factory.add_flow()
async def flow(_): ...                    # 异步流, 每帧推进

@iz_test.flow_factory.add_tick_runner(priority=0)
def tr(fm): ...                           # 每帧执行, 返回 TickRunnerResult 或 None

@iz_test.flow_factory.connect(until(0), only_once=True, priority=10)
def init(_): ...                          # 条件触发

@iz_test.flow_factory.add_destructor()
def cleanup(fm): ...                      # 测试结束时执行
```

优先级：越大越先执行。DEFAULT_PRIORITY=0。IzTest 内部：放僵尸=10，check_end=-10。

## until / delay 核心规则

```python
await until(100)                              # fm.time >= 100
await until(lambda _: plant.hp <= 220)        # 条件满足
await delay(50)                               # 延迟 50cs
```

### ⚠️ 关键陷阱

1. **`delay(n)` 参数必须 > 0**，`.after(n)` 允许 0。
2. **不能用 `or`/`and`/`not` 连接 `until`**，必须用 `|` `&` `~`。但在单个 `until(lambda)` 内部可以用 `or`/`and`。

```python
# ✅ 正确
await (until(cond_a) | until(cond_b))
await until(lambda _: a.hp <= 50 or b.hp <= 100)

# ❌ 错误
await until(cond_a) or until(cond_b)
```

### .after() 模拟操作误差

```python
await until(lambda _: b.hp <= 220).after(randint(0, 10))
```

## VariablePool

条件函数中维护跨帧状态：

```python
def my_cond(fm, v=VariablePool(count=0)):
    v.count += 1
    return v.count >= 10
```

## place / repeat

```python
place("cg 1-6")                                    # 放僵尸
place("1 1-2")                                      # 种植物（用缩写）
cg1, cg2 = await repeat("cg 1-6", time=2, interval=20)  # 连续放置
```

### ⚠️ randomize_generate_cd

**手动种攻击植物后必须调用 `randomize_generate_cd(plant)`**，否则攻击间隔不正确。

## 条件函数使用模式

条件函数的具体签名和参数请读 `rpze/iztest/cond_funcs.py`。以下是典型用法：

### 卡相位

```python
t = await until_plant_last_shoot(iz_test.ground["3-2"])
place("xg 3-6")  # 停火瞬间放僵尸
```

`until_plant_last_shoot` 等待植物"本段最后一次攻击结束"（停火瞬间）。双发/裂荚/香蒲以第一发为判定点。

### 精确矿

```python
await until_precise_digger(iz_test.ground["3-5"])
place("kg 1-9")
```

### 等 n 发黄油

```python
n_attacks = await until_n_butter(corn, n=1)
```

通过 `PlantStatus.kernelpult_launch_butter` 检测。有 total/nonstop/continuous 三种 mode。

## IzTest 关键行为

### init_by_str 僵尸栈位

**init_by_str 僵尸书写顺序不影响栈位**（与 iztool 不同）。需要指定栈位用 `set_next_idx()`。

### ground 对象

```python
iz_test.ground["3-1"]       # 植物(死亡→None)
iz_test.ground["5-0"]       # 脑子(被吃→None)
iz_test.ground["1-1 2-2"]   # 多个→list
iz_test.ground.zombie(0)    # init_by_str 第 0 个僵尸
```

### end() 手动结束

```python
return iz_test.end(True)   # 在 tick_runner 中手动判定成功
return iz_test.end(False)  # 手动判定失败
```

返回 `TickRunnerResult.BREAK_DONE`。

## InjectedGame / enter_level

### ⚠️ enter_level 的 look_for_saved_game 默认 False 会毁坏存档

```python
enter_level(controller, game_mode=70, look_for_saved_game=False)
```
