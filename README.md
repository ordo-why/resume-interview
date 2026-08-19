# resume-interview · 简历面试

一个给 **Claude Code** 用的「简历提问」skill：给定任意一份简历，扮演面试官，针对简历内容生成结构化、可深挖的问题，并支持交互式模拟面试。

A **resume-interview** skill for **Claude Code**: given any résumé, it acts as an interviewer, generating structured, deep-dive questions about the résumé and supporting interactive mock interviews.

---

## 它能做什么 / What it does

三种工作模式（调用后先确认用哪种，不指定时默认「生成完整问题清单」）：
Three working modes (confirm which one first; default to "generate a full question list" when unspecified):

1. **生成完整问题清单 / Full question list** —— 一次性按六大类输出全部问题，每题附追问。 / Output all questions across six categories at once, each with follow-ups.
2. **随机抽题练习 / Random drill** —— 从题库随机抽 N 题自测（可指定类别 / 难度）。 / Randomly draw N questions for self-testing (category / difficulty can be specified).
3. **交互式模拟面试 / Interactive mock interview** —— 角色扮演面试官，一问一答、即时点评、追问，结束给整体反馈。 / Role-play an interviewer: one question at a time, with on-the-spot feedback and follow-ups, plus overall feedback at the end.

六大类问题 / Six question categories:

- 自我介绍 / 个人画像 · Self-introduction / personal positioning
- 项目深挖（STAR，权重最高）· Deep dive into projects (STAR, highest weight)
- 技术原理 / 技能验证 · Technical principles / skill verification
- 技能项压力测试（按「熟悉 / 了解」分级追问）· Skill stress test (differential follow-up by "familiar / aware")
- 行为题 / 软素质 · Behavioral / soft-skill questions
- 简历疑点 / 红 flag（离职原因、时间线重叠、数字真实性、分工归属等）· Résumé red flags (reason for leaving, timeline overlaps, number authenticity, ownership of work, etc.)

---

## 安装 / Installation

把 `SKILL.md` 放进 Claude Code 的 skills 目录即可。 / Put `SKILL.md` into a Claude Code skills directory:

```bash
# 用户级（推荐） / user-level (recommended)
mkdir -p ~/.claude/skills/resume-interview
cp SKILL.md ~/.claude/skills/resume-interview/

# 或全局 skills 目录（如有） / or a global skills dir (if available)
cp SKILL.md "D:/Program Files/agents/skills/resume-interview/"
```

安装后，对 Claude Code 说「帮我根据简历生成面试问题」「做一次模拟面试」「抽几道题练练」即可触发。 / After installing, tell Claude Code "帮我根据简历生成面试问题", "做一次模拟面试", or "抽几道题练练" to trigger it.

---

## 使用方式 / Usage

1. 把简历**粘贴**给 Claude，或告诉它简历文件的路径（`.pdf` 需先转成文本，或提供 `.txt/.md` 版本）。 / Paste the résumé to Claude, or give it the file path (a `.pdf` must first be converted to text, or provide a `.txt/.md` version).
2. 说明想要哪种模式（完整清单 / 抽题 / 模拟面试）。 / Tell it which mode you want (full list / drill / mock interview).
3. 若是模拟面试，Claude 会逐题提问、点评并追问。 / In mock-interview mode, Claude asks, comments, and follows up one question at a time.

---

## 说明 / Notes

本 skill 不内置任何具体候选人的内容，对任意简历都适用。 / This skill embeds no specific candidate's content and works with any résumé.

`SKILL.md` 中的提问方法论（六类框架、数字口径追问、红 flag 识别等）可直接复用于面试准备。 / The question methodology in `SKILL.md` (six-category framework, metric-verification follow-ups, red-flag detection, etc.) can be reused directly for interview prep.

## License

[MIT](LICENSE)
