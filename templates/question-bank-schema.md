# 题库 JSON Schema + 示例

> 私人题库整库不随包分发；本文件给 schema、合并/审计方法和 3 道真实示例题，接收方可按此自建题库。

## 文件结构

```json
{
  "ok": true,
  "bank": {
    "id": "bank-id",
    "title": "题库标题",
    "questions": [ /* Question[] */ ]
  }
}
```

## Question 字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `id` | string | ✅ | 全局唯一，如 `test_205_wood-1`（来源_主题-序号） |
| `question` | string | ✅ | 英文题干；组合题把编号陈述写进题干（`\n1. ...\n2. ...`） |
| `choices` | string[3] | ✅ | 恰好 3 个选项（FAA 式） |
| `answer` | int | ✅ | 正确选项的 0 基索引 |
| `source` | string[] | ✅ | 出处列表，如 `["CourseX – Test – Topic A"]`；多来源合并时累积 |
| `image` | string | 可选 | 配图路径/URL（带图题） |
| `figure` | string | 可选 | 图号引用 |
| `explanation` | string | 可选 | 解析（默认不出长解析，可空） |
| `fix_note` | string | 可选 | 审计更正记录（改过答案时留痕） |

## 出题风格

英文 FAA 式单选、3 选项，两种形式：
1. **直接提问**：题干一句话，选项补全或作答（示例 1、2）。
2. **编号陈述组合**：题干含 1–4 条编号陈述，选项为组合（示例 3；也常见 `3 and 4.` / `1, 2, 3, and 4.` 形态）。

题目取自课程 quiz/作业真题并带 source；一次一题、做完再交，不附长解析。

## 示例（3 道真实题）

```json
[
  {
    "id": "test_205_wood-1",
    "question": "The I beam wooden spar is routed to",
    "choices": ["increase strength.", "reduce weight.", "obtain uniform strength."],
    "answer": 1,
    "source": ["CourseX – Test – Topic A"]
  },
  {
    "id": "test_205_wood-2",
    "question": "The strength of a well designed and properly prepared wood splice joint is provided by the",
    "choices": ["bearing surface of the wood fibers.", "reinforcement plates.", "glue."],
    "answer": 2,
    "source": ["CourseX – Test – Topic A", "CourseY – Final – Topic B"]
  },
  {
    "id": "test_205_fabric-18",
    "question": "Which statement is true?\n1. Statement one.\n2. Statement two.\n3. Both statements.",
    "choices": ["3", "1", "2"],
    "answer": 2,
    "source": ["CourseX – Test – Topic C", "CourseY – Final – Topic B"]
  }
]
```

## 合并方法

- 多来源（各课 quiz/test、官方模拟卷、final 真题）按 `id` 去重合并；同一题多来源时 `source` 数组累积（见示例 2、3）。
- 合并后题量以去重计数为准并写进文件名/标题（如 `private-bank-merged-1068.json` = 1068 道）；旧合并文件作废时明确标注，不再引用旧数。
- 新真题并入前先查是否已在库中，避免重复计数。

## 审计方法

- 逐题核对 `answer` 与官方/教材依据；抽查集与全量集分开报告，结论只覆盖实际查过的集合。
- 发现错答案：更正并写 `fix_note` 留痕，不静默改；受影响的 S 判断暂停、必要时重测。
- 答案分布/长短规律只作参考，不当作答题技巧灌输。

## 使用纪律

- 题面展示即 shown；披露答案要点即 leaked，永久不能证明独立通过（见 SYSTEM_OVERVIEW §2.4）。
- 未完成的正式 quiz：不点击、不打开、不猜题；已完成的才可只读收割进库。
- 错题按主题分组（如座舱/电气/结冰防雨/防火）排复习优先级，喂给缺口清单。
