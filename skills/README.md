# Agent Skills（脱敏公开发布版）

- **结构设计**：每个垂直领域坚持「1 个必读总纲 `SKILL.md` + 按需选读的 `references/` 分册」，直接兼容 Claude Code、Codex、Antigravity、Cursor 等主流 Agent 工具加载。

## 技能清单

| Skill | 入口文件 | 说明 |
| --- | --- | --- |
| [异步协作与独立判断](rfc-async-collab/SKILL.md) | `skills/rfc-async-collab/SKILL.md` | 何时写提案、如何保留异议、怎样退出重复流程 |
| [圆桌协作与票决边界](roundtable-auto/SKILL.md) | `skills/roundtable-auto/SKILL.md` | 探索性讨论、独立证据与自动投票的授权条件 |
| [AI Code Animation（AI 代码驱动动画与动态图形）](ai-code-animation/SKILL.md) | `skills/ai-code-animation/SKILL.md` | WebGL2 / Canvas / HyperFrames / Remotion / Manim 实战总纲、分切片增量 SOP、审片四招、省额度铁律与 5 本按需分册 |
| [Anti-Defensive Coding（反 AI 过度防御性编程）](anti-defensive-coding/SKILL.md) | `skills/anti-defensive-coding/SKILL.md` | 消除静默 try-catch 吞错、过度兜底掩盖契约 Bug、假通过测试与内部冗余判空的通用编程守则 |
| [Web Motion Aesthetics（网页前端视觉与动效美学）](web-motion-aesthetics/SKILL.md) | `skills/web-motion-aesthetics/SKILL.md` | 60fps 渲染管线红线、反默认蓝紫罐头审美、零构建原生 HTML/CSS/SVG/Canvas/Shader 配方与高星开源素材目录 |
| [LLM Security Defense（大模型与 Agent 蓝队安全防御）](llm-security-defense/SKILL.md) | `skills/llm-security-defense/SKILL.md` | 数据与指令绝对隔离铁律、MCP/记忆/AGENTS.md 间接注入防护、Policy Puppetry/CoT 预填充/多轮升温机理与蓝队防御对照 |

## 原创与引用说明

- `anti-defensive-coding` 及各 Skill 总纲中的实战 SOP、审片规程、省额度铁律与模型分档经验均为日常项目实战原创总结。
- `ai-code-animation/references/` 与 `web-motion-aesthetics/references/` 中涉及外部开源标杆项目（如 Remotion、HyperFrames、Manim、AI-All-Round-Bench 等）的分册，均基于公开文档与独立复测重新提炼，不含原仓库受版权保护的私有素材，原项目权利归各自作者所有。
