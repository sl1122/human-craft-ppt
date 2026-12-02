# human-craft-ppt

> **Anti-AI-Slop Presentation Discipline Skill** — 让 AI 生成的 PPT 告别“需求单上墙”、机械版本号命名与八股模板感。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## 为什么做这个 Skill？

在用 AI 辅助制作演讲 PPT 的真实迭代中，最容易暴露“AI 味”的往往不是配色或工具链，而是五个极易被忽略的惯性毛病：

1. **需求单上墙（Prompt Leakage）**：用户要求“5 分钟讲完”，AI 就把 `5 分钟精华`、`5 MINUTES · 4 STOPS` 印在封面上，把后台约束当成了舞台文案。
2. **机械版本号命名**：把给人类看的最终交付件命名为 `xxx_v2.pptx`、`xxx_5分钟精简版.pptx`，甚至把中间草稿留在交付目录。
3. **AI 八股句式**：反复出现「不是 A，而是 B」「核心心法：」「策略建议：」以及每页底部千篇一律的蓝色总结条。
4. **模板复读机**：连续多页使用相同的三栏卡片结构，缺乏视觉节奏与真实素材（如院徽、原始截图、实战数据）的融入。
5. **单调切换与零交互**：通篇同一种切换动画，缺少面向现场演讲的点击翻牌（`trigger_shape`）或演讲拍点（`on-click`）。

`human-craft-ppt` 将这五条反思沉淀为一套可直接挂载到 **Antigravity / Claude Code / Cursor / Codex** 的通用 Agent Skill，在任何 PPT 工具链（PPT Master、PptxGenJS、python-pptx、HTML Slides）之上提供“人话文案 + 零泄露 + 干净交付 + 现场交互”的统一质检护栏。

---

## 目录结构

```text
human-craft-ppt/
├── SKILL.md                          # 核心 Skill 规范（Agent 自动发现与加载）
├── references/
│   └── anti-slop-checklist.md        # 交付前 60 秒自检清单
├── README.md
└── LICENSE
```

---

## 快速安装

### Antigravity（全局生效）
将本目录复制到全局 skills 目录：
```powershell
Copy-Item -Recurse .\human-craft-ppt "$HOME\.gemini\config\skills\human-craft-ppt"
```

### Claude Code / Cursor（项目级或全局）
```bash
# 全局安装
cp -r human-craft-ppt ~/.claude/skills/human-craft-ppt
# 或项目级安装
cp -r human-craft-ppt .agents/skills/human-craft-ppt
```

---

## 核心原则速览

- **Zero Prompt-Leakage**：时长、受众、改写要求只进演讲备注，绝不印在幻灯片正文里。
- **Clean Human Naming**：交付文件使用自然场景名（如 `学习经验分享.pptx`），严禁把 `_v2` / `_精简版` 留在交付文件夹。
- **Copy Before Layout**：优先吸收用户的真实笔记与实战案例，禁用“不是……而是……”和空洞标签前缀。
- **Editorial Variety**：相邻页面切换宏观构图，真实素材优先于占位框，讲解人默认仅在封面出现。
- **Live Interactivity**：按叙事关系搭配转场（`reveal` / `morph` / `cover` / `split` / `push`），并在互动页使用点击翻牌触发器。

## License

MIT
