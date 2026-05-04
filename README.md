# rpze-ize-testing skill

一个 [Kiro](https://kiro.dev) skill, 教会 LLM 使用 [rpze](https://github.com/ObeliskGate/rpze) 包编写 PvZ I, Zombie Endless (IZE) 自动化测试脚本.

## 什么是 rpze

rpze 是一个 Python 框架, 通过 DLL 注入控制 PvZ 进程, 提供帧级精度的 IZE 自动化测试. 使用 async/await 风格编写非定态测试脚本.

## 使用方式

### 作为 Kiro skill

将本目录放入项目的 `.kiro/skills/rpze-ize-testing/` 或全局 `~/.kiro/skills/rpze-ize-testing/`, 然后在 agent 配置中引用:

```json
{
  "resources": ["skill://.kiro/skills/rpze-ize-testing/SKILL.md"]
}
```

### 文件结构

| 文件 | 说明 |
|------|------|
| `SKILL.md` | 核心指令入口, LLM 首先加载此文件 |
| `references/glossary.md` | IZE 术语、缩写表、数值速查 |
| `references/structs.md` | Plant/Zombie/GameBoard 数据结构参考 |
| `references/api.md` | IzTest、FlowFactory、条件/操作函数 API |
| `references/dancing.md` | 舞王测试与女仆秘籍 |
| `references/advanced.md` | 自定义判定、栈位、调试、多进程等高级技巧 |

## 许可证

GPL-3.0, 与 rpze 保持一致.
