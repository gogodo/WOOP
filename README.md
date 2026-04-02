# WOOP — Claude Code 心理策略引导 Skill

一个基于 WOOP（Wish-Outcome-Obstacle-Plan）心理策略的 Claude Code skill，帮助你在迷茫、焦虑、拖延时，用系统化的方式设定目标、克服障碍、制定可执行计划。

## 什么是 WOOP？

WOOP 是心理学家 Gabriele Oettingen 提出的四步心智策略：

| 步骤 | 含义 | 做什么 |
|------|------|--------|
| **W**ish | 愿望 | 明确你想要达成什么 |
| **O**utcome | 结果 | 想象达成后的具体感受和画面 |
| **O**bstacle | 障碍 | 识别阻碍你的**内在**反应模式 |
| **P**lan | 计划 | 制定 If-Then 格式的可执行计划 |

核心理念：**先幻想好结果，再直视现实障碍**，然后把"遇到障碍怎么办"写成自动触发的 If-Then 计划。

> 简单一句话：我想要 X；我最怕 Y；如果 Y 出现，我就做 Z。

## 为什么需要这个 Skill？

- 你忙了一整天，晚上躺下却想不起来到底干了什么
- 你有想做的事，但总是"不着急"地推掉
- 你不知道自己想要什么，感到迷茫和焦虑
- 你定了目标但总是拖延，觉得是"意志力不够"

WOOP 不依赖意志力。它通过直面内在障碍来设计绕过它们的策略。

## 功能特性

- **迷茫探索流程** — 不知道自己想要什么时，通过五步引导（接纳→不想要→高光时刻→嫉妒线索→最小化实验）帮你找到方向
- **WOOP 四步引导** — 有目标但行动力不足时，通过 Wish → Outcome → Obstacle → Plan 系统化推进
- **三级难度曲线** — 从日常微目标（Level 1）到短期目标（Level 2）到人生议题（Level 3），循序渐进
- **四种 If-Then 模板** — 情境锚定式、情绪应对式、思想中断式、极简启动式
- **温暖陪伴语调** — 非说教、非评判，像一位安静坐在旁边的陪伴者

## 安装

```bash
# 克隆到任意目录
git clone https://github.com/gogodo/WOOP.git
cd WOOP

# 将 skill 安装到当前项目的 Claude Code 配置中
mkdir -p .claude/skills
cp -r .claude/skills/woop .claude/skills/woop
```

或者直接将 skill 安装到全局配置，让所有项目都能使用：

```bash
git clone https://github.com/gogodo/WOOP.git /tmp/woop-skill
cp -r /tmp/woop-skill/.claude/skills/woop ~/.claude/skills/woop
```

## 使用方法

安装后，在 Claude Code 中用以下任何方式触发：

- 直接说 **"帮我做个 WOOP"** 或 **"我想用 WOOP"**
- 表达迷茫、焦虑、拖延等状态
- 说想要设定目标、制定计划、克服拖延

### 示例对话

```
你：最近感觉很迷茫，每天忙忙碌碌但不知道自己想要什么
→ 触发迷茫探索流程

你：我想学吉他，买了三个月了但一直没开始
→ 触发 WOOP 四步引导

你：每次开会发言就心跳加速脑子空白
→ 触发情绪应对式 If-Then 计划
```

## 项目结构

```
.
├── .claude/skills/woop/
│   └── SKILL.md              # Skill 核心文件（约 400 行）
├── WOOP方法.md                # WOOP 方法的原始参考文章
├── woop-design.md             # 引导流程设计文档
├── tests/
│   ├── test-cases.md          # 测试用例
│   └── test-results.md        # 测试结果
├── evals/
│   └── evals.json             # 评估用例与标准
├── CLAUDE.md                  # Claude Code 项目指引
└── README.md
```

## 核心设计原则

- **障碍必须是内在的** — "工作太忙"是外部归因，"我总是优先处理紧急但不重要的事"才是内在障碍
- **计划必须小到不可能失败** — "只做 2 分钟"比"每天练 1 小时"有效
- **不追求完美执行** — 每次障碍出现时有回应方式就够了，不管用就回来调整
- **语调自查** — 不说教、不预设正确答案、不用"必须/一定"等强硬词

## 参考资料

- [WOOP My Life](https://woopmylife.org/) — Gabriele Oettingen 的官方网站
- Oettingen, G. (2014). *Rethinking Positive Thinking*
- Gollwitzer, P. M. (1999). "Implementation Intentions: Strong Effects of Simple Plans." *American Psychologist*

## License

MIT
