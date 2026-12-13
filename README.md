# Note & Skill

个人日常学习笔记、概念整理、经典长文收录，以及实战沉淀的脱敏版 Agent Skills（学习笔记、文章收录与 Agent Skills 均于每周日定期经本地白名单脚本脱敏同步）。

欢迎路过观看、批评指正与理性交流——如果你在某条笔记、文章解析或 Skill 里发现事实错误、逻辑漏洞或更好的参考资料，非常欢迎直接提 Issue 留言讨论。

## 记录偏好与同步说明

- **记录偏好**：更偏向把平时遇到的陌生概念、底层原理、易混辨析和真实思考脉络按问题记下来（追求讲透直觉、留出处与辨析边界），不做大而全的教材搬运或词条堆砌；值得长期精读的经典长文、原文翻译与逐段解析独立收录在 `articles/` 目录。
- **同步机制**：
  - **更新频率**：定期经本地白名单脚本同步（有实质更新才提交推送，不产生空提交）。
  - **学习笔记与文章**：**仅读取显式白名单内的公开文件并做单向脱敏导出**（非白名单文件、个人记录型条目与个人时间戳均在导出时剔除）；每次同步前均先在内存中完成全量脱敏与隐私门禁校验，任一规则命中或配置缺失即中止本次写入与推送。
  - **Agent Skills**：同步更新脱敏公开发布版，已剥离本地私有路径与内部协作信息。

## 笔记目录（`notes/`）

| 主题 | 文件 | 条目数 |
| --- | --- | --- |
| [00 · 知识树总索引（MOC）](notes/00-Index.md) | `notes/00-Index.md` | 6 条 |
| [01 · 数学、统计与形式逻辑](notes/01-Math-Logic.md) | `notes/01-Math-Logic.md` | 15 条 |
| [02 · 物理、天文与自然科学](notes/02-Natural-Science.md) | `notes/02-Natural-Science.md` | 4 条 |
| [03 · 计算机科学、系统底层与软件工程](notes/03-CS-Engineering.md) | `notes/03-CS-Engineering.md` | 46 条 |
| [04 · 网络安全、AI 安全与数字法务](notes/04-CyberSecurity.md) | `notes/04-CyberSecurity.md` | 15 条 |
| [05 · 人工智能原理、深度学习与强化学习](notes/05-AI-Foundations.md) | `notes/05-AI-Foundations.md` | 28 条 |
| [06 · AI Agent 工程与多智能体协作](notes/06-AI-Agent-Systems.md) | `notes/06-AI-Agent-Systems.md` | 20 条 |
| [07 · 经济学、博弈论与金融商业](notes/07-Econ-Finance-Game.md) | `notes/07-Econ-Finance-Game.md` | 37 条 |
| [08 · 心理学、认知科学与沟通方法](notes/08-Psychology-Cognition.md) | `notes/08-Psychology-Cognition.md` | 27 条 |
| [09 · 哲学、历史、军事与社会学](notes/09-Philosophy-History-Soc.md) | `notes/09-Philosophy-History-Soc.md` | 21 条 |
| [10 · 文艺、影像、游戏与亚文化](notes/10-Culture-Media-ACG.md) | `notes/10-Culture-Media-ACG.md` | 22 条 |
| [11 · 跨界缩写、词源与学术工具](notes/11-Lexicon-Academia.md) | `notes/11-Lexicon-Academia.md` | 9 条 |
| [专栏 · 个人系统与独立判断](notes/Personal-Systems.md) | `notes/Personal-Systems.md` | 9 条 |
| [日常思考与随感摘录](notes/Thinking.md) | `notes/Thinking.md` | 38 条 |

## 文章收录（`articles/`）

> 独立收录值得反复精读的经典原文、翻译与逐段解析，与概念词条分册解耦。

| 文章 | 文件 | 章节数 |
| --- | --- | --- |
| [《苦涩的教训》（The Bitter Lesson）原文翻译与解析](articles/The-Bitter-Lesson.md) | `articles/The-Bitter-Lesson.md` | 8 节 |

## Agent Skills（脱敏公开发布版）

- **说明**：详见 [skills/README.md](skills/README.md)，仅导出公开白名单 Skill 并经本地隐私门禁零泄漏校验后发布。

| Skill | 入口文件 | 说明 |
| --- | --- | --- |
| [异步协作与独立判断](skills/rfc-async-collab/SKILL.md) | `skills/rfc-async-collab/SKILL.md` | 何时写提案、如何保留异议、怎样退出重复流程 |
| [圆桌协作与票决边界](skills/roundtable-auto/SKILL.md) | `skills/roundtable-auto/SKILL.md` | 探索性讨论、独立证据与自动投票的授权条件 |
| [AI Code Animation（AI 代码驱动动画与动态图形）](skills/ai-code-animation/SKILL.md) | `skills/ai-code-animation/SKILL.md` | WebGL2 / Canvas / HyperFrames / Remotion / Manim 实战总纲、分切片增量 SOP、审片四招、省额度铁律与 5 本按需分册 |
| [Anti-Defensive Coding（反 AI 过度防御性编程）](skills/anti-defensive-coding/SKILL.md) | `skills/anti-defensive-coding/SKILL.md` | 消除静默 try-catch 吞错、过度兜底掩盖契约 Bug、假通过测试与内部冗余判空的通用编程守则 |
| [Web Motion Aesthetics（网页前端视觉与动效美学）](skills/web-motion-aesthetics/SKILL.md) | `skills/web-motion-aesthetics/SKILL.md` | 60fps 渲染管线红线、反默认蓝紫罐头审美、零构建原生 HTML/CSS/SVG/Canvas/Shader 配方与高星开源素材目录 |
| [LLM Security Defense（大模型与 Agent 蓝队安全防御）](skills/llm-security-defense/SKILL.md) | `skills/llm-security-defense/SKILL.md` | 数据与指令绝对隔离铁律、MCP/记忆/AGENTS.md 间接注入防护、Policy Puppetry/CoT 预填充/多轮升温机理与蓝队防御对照 |

## 作品集索引（Showcase）

> 轻量索引区：仅收录已完结或可公开预览的代表性作品卡片与外部链接（大体积视频与独立工程代码托管于各自仓库或 Release，不直接堆入本仓库）。后续随项目结项陆续补录。

---

## 声明与免责说明

### 1. 水平有限声明（示弱与非权威说明）
- 本仓库仅为一名在读本科生的**个人学习记录与草稿箱**，远非系统教材、学术综述或权威指南。
- 笔记中既有个人阅读与思考后的粗浅总结，也包含借助 AI 工具辅助解释、翻译、检索或延伸讨论形成的内容；**受限于个人当下认知与信息时效，必然存在理解偏差、疏漏、滞后乃至错误**，请务必批判性阅读并自行核验原始出处。
- 仓库内所有内容均**不构成**任何形式的技术背书、法律/金融/投资建议或学业/求职指导。

### 2. 立场与观点声明
- 为拓宽视野与进行思维训练，笔记（尤其是思考摘录类）中会收录不同立场的外部文章、访谈观点、行业讨论甚至反面案例。**收录或评注某一观点，并不代表作者本人认同或背书该立场**。
- 本仓库所有文字仅代表作者记录当时的个人学习状态，**不代表任何高校、院系、战队、社团、企业或其他组织的立场**。

### 3. 版权与合规声明（Notice & Takedown）
- 本仓库纯属非商业、公益性质的个人学习笔记整理。凡涉及引用公开论文、开源文档、媒体报道、视频或社区讨论的内容，均已尽量保留原始出处与链接；所有第三方内容的相关权利归各权利人所有。
- **如本仓库任何摘录、翻译或引用内容涉嫌侵犯您的合法权益，或存在不当引用，请提交 Issue（或通过 GitHub 主页私下联系）告知，作者核实后将第一时间修改或删除。**
- 凡涉及网络安全、AI 安全与攻防原理的相关笔记，**仅限个人防御研究、知识学习与合法合规教学用途**，严禁用于任何未经授权的渗透测试或违法违规行为。
