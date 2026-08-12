# Skill 01 · Storyline Review（主线逻辑审查）

## 一句话定位

判断**一页**是否服务于整份 deck 的主线，以及前后页之间的逻辑是否连贯推进——而不是只看单页“讲不讲得通”。

## Purpose

Assess whether a page supports the overall storyline of the deck and whether the logic flows coherently from prior pages to subsequent pages.

## When to run

- Full review：所有页面（基础层）。
- Delta review：变更页及其上下游相邻页。

## Inputs

- current page content
- previous and next pages
- executive summary page(s)
- deck objective or inferred project goal

## Checklist

- Does the page have a clear takeaway or conclusion?
- Is the title message-led rather than topic-led?
- Does the page logically support the deck's main argument?
- Is this page necessary in the current sequence?
- Does it introduce a contradiction with prior pages?
- Does it overclaim relative to the evidence on the page?
- If removed, would the deck lose a critical logical step or become clearer?

## Common failure modes

- Topic title without conclusion
- Analysis that does not lead to implication
- A recommendation that appears before the evidence base
- A page that duplicates another page without advancing the logic
- A page that is internally coherent but misaligned with the overall storyline

## 评分锚点（0–5）

| 分数 | 含义 |
|---|---|
| 0–1 | 页面明确支撑主线，takeaway 清晰，缺它主线断链 |
| 2–3 | 存在局部逻辑缺口：顺序可优化、结论与证据基本一致但连接弱 |
| 4–5 | 页面与主线冲突、是孤立页、或结论远超本页证据 |

## Output

- storyline risk score (0–5) + 一句 rationale
- issue list（每条：quote + location + evidence）
- whether the page strengthens / weakens / does not affect the deck logic
- recommendation: keep / rewrite / reposition / escalate

## 边界（不负责什么）

- 单页措辞是否精炼 → `message_clarity`
- 数字是否可溯源、结论是否超过证据 → `evidence_check`
- 本 skill 只看“逻辑位置与主线关系”，不判断事实真伪

## 审计要求

每条 issue 必须给出：页码 + 原文引用 + 与主线的关系说明。
