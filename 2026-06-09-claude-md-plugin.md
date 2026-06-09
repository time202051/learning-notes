---
date: 2026-06-09
category: cli-tool
tags: [claude-code, skill, claude-md, memory]
---

# Claude MD Management 插件

**What:** 两个互补技能，自动维护项目的 CLAUDE.md，让 AI 始终理解你的项目。

**Why useful:** 不用手动维护项目文档。换电脑、换会话、团队成员打开项目，AI 都能读取 CLAUDE.md 快速理解项目结构、约定和坑。

## 两个技能对比

| | `/revise-claude-md` | `/claude-md-improver` |
|---|---|---|
| **触发** | 会话结束 | 任何需要时 |
| **做什么** | 分析本次会话，提取新学到的经验/决策，追加到 CLAUDE.md | 扫描所有 CLAUDE.md，按模板评分（A-F），报告缺失项，自动修复 |
| **什么时候用** | 开发完一个功能后 | 项目初始化、觉得 AI 不懂项目了、定期维护 |
| **类比** | 随手记笔记 | 大扫除 + 体检 |

## 另一种快速记录方式

开发中随时按键盘上的 `#` 键，Claude Code 会自动把当前学到的关键信息写进 CLAUDE.md。比 `/revise-claude-md` 更轻量，适合临时想到的点。

## 什么时候用哪个

```
新项目 → /claude-md-improver（创建初始 CLAUDE.md）
日常开发 → 按 # 随手记
功能完成 → /revise-claude-md（系统性地记录）
AI 犯错了 → /claude-md-improver（检查 CLAUDE.md 是否过时）
```
