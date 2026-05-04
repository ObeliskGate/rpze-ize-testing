# rpze-ize-testing skill

一个 LLM skill, 教会 LLM 使用 [rpze](https://github.com/ObeliskGate/rpze) 包编写 PvZ I, Zombie Endless (IZE) 自动化测试脚本.

## 什么是 rpze

rpze 是一个 Python 框架, 通过 DLL 注入控制 PvZ 进程, 提供帧级精度的 IZE 自动化测试. 使用 async/await 风格编写非定态测试脚本.

## 使用方式

将本目录放入你使用的 AI 编程工具的 skill/规则 目录中. 例如:

- **Kiro**: `.kiro/skills/rpze-ize-testing/`
- **Cursor**: `.cursor/rules/rpze-ize-testing/`
- **Claude Code**: 在 `CLAUDE.md` 中引用 `SKILL.md`
- 或任何支持自定义指令/规则的 LLM 工具

核心入口是 `SKILL.md`, LLM 首先加载此文件, 然后按需查阅 `references/` 下的详细文档.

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
