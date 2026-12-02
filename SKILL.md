---
name: human-craft-ppt
description: >-
  Anti-AI-slop presentation authoring, copywriting, naming, and interactive animation discipline.
  Activate whenever creating, redesigning, tightening, or reviewing any PPT / PPTX / slide deck
  so deliverables sound genuinely human, never leak prompt constraints onto slides, avoid robotic
  file naming, break repetitive card templates, and use purposeful interactive transitions.
---

# Human-Craft PPT Discipline (Anti-AI-Slop Skill)

This skill enforces **human-first editorial judgment** across every presentation task—whether built with PPT Master, PptxGenJS, python-pptx, Keynote, or HTML slides. It exists to eliminate the five most obvious "AI-generated deck" tells.

---

## 1. Zero Prompt-Leakage Rule (禁止需求单上墙)

**Never print user constraints, internal production instructions, or meta-annotations onto the visible slide canvas.**

| User Prompt Constraint | Forbidden Slide Text (Prompt Leakage) | Natural Audience-Facing Equivalent |
|---|---|---|
| "改写到 5 分钟之内讲完" | `5 分钟精华` / `5 MINUTES · 4 STOPS` / `精简版` | Keep duration in **speaker notes** only; slide shows the real topic (`图层之城 · 2026` / `分享脉络`) |
| "给我做一份复盘总结" | `核心心法：` / `策略建议：` / `TAKEAWAY` | State the real insight directly, with no robotic prefix |
| "面向新生分享" | `新生必看指南` / `面向 24 级版` | Speak naturally to them in tone, not via a label |

**Test**: Ask *"Would a human speaker actually put this phrase on a stage screen, or is it just proof that I obeyed the prompt?"* If it is proof of obedience, delete it from the slide and move timing/meta cues to speaker notes.

---

## 2. Human File Naming & Clean Workspace Rule (拒绝机械版本号命名)

- **Final deliverables use clean, human scene names**: e.g., `学习经验分享.pptx`, `项目答辩.pptx`, `年度总结.pptx`.
- **Never ship engineering suffixes to the user's main folder**: forbid `_v1`, `_v2`, `_final`, `_精简版`, `_5分钟版`, `_new` in user-facing filenames unless explicitly requested.
- **Keep intermediate builds in scratch/temp directories** and clean up obsolete drafts once a new version is confirmed.
- If the target file is locked by PowerPoint/WPS, inform the user clearly instead of silently littering the folder with `_v2` / `_v3` copies.

---

## 3. Authentic Copy Before Layout (先人话文案，再做版式)

1. **Extract real material first**: Prioritize the user's own notes, reflections, logs, real numbers, and war stories over generic textbook summaries.
2. **Ban AI-cliché sentence structures**:
   - ❌ `不是「A」，而是「B」` (e.g., "GIS 不是会点按钮，而是……")
   - ❌ Empty label prefixes: `核心心法：`、`策略建议：`、`底层逻辑：`、`赋能`、`抓手`、`闭环`
   - ❌ Meaningless English uppercase padding (`TODAY / 4 STOPS`, `OUTRO / Q&A`, `TRACK 04`) when the talk is in Chinese and the English adds zero precision.
3. **One slide, one job**: For live talks (especially ≤10 min), target **16–22pt+ body text**, **35–45% whitespace**, and **1 core takeaway per slide**. Never glue an identical bottom summary bar onto every slide.

---

## 4. Visual Rhythm & Asset Integrity (破模板重复 + 真实素材优先)

- **Vary macro composition across consecutive slides**: alternate between asymmetric spotlight (1+4), clean data table, open horizontal rail, proportional timeline bar, split evidence + checklist, hero numeric rows, and interactive flip-cards. Never repeat the same 3-column card grid back-to-back.
- **Use real project assets**: if a poster, logo, emblem, or official screenshot exists in the workspace, crop/embed it cleanly rather than leaving empty placeholders.
- **Presenter metadata belongs on the cover only** (unless the user explicitly asks for running speaker footers).

---

## 5. Purposeful Transitions & Live Interactivity (交互与节奏服务于人)

- **Match transitions to narrative relationship** (never spam one transition across the whole deck):
  - Opening / Closing: `reveal` / `fade`
  - Same-concept zoom or continuity: `morph`
  - Layering a new topic: `cover` / `uncover`
  - Contrasting or quiz/pitfall reveals: `split`
  - Sequential steps: `push`
- **Design for live presenter control**:
  - Use **Click-to-Reveal (`trigger_shape`)** on Q&A / pitfall / case-study slides so the presenter can ask the audience first and click any card to reveal the answer on demand.
  - Use `on-click` beats on 2-part comparisons so the second half waits for the speaker's voice.

---

## Pre-Delivery Audit Checklist

Before declaring any deck done, run through [references/anti-slop-checklist.md](references/anti-slop-checklist.md) and visually inspect rendered PNGs of every slide.
