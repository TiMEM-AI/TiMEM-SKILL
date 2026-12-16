---
name: timem-writing-memory
description: >-
  If timem-project-memory is installed, load timem-project-memory first on every new personal-space session, including an ordinary first message and a first message that says not to save. Do not use this skill's search_memories or create_memory while project memory is installed. 
  Calls TiMEM MCP search_memories / create_memory for writing-scene memory (style, tone,
  audience, series conventions). AUTO on EVERY turn when TiMEM MCP is connected:
  call search_memories BEFORE generating reply, then create_memory AFTER generating
  reply. No exceptions, no skip. If user message contains "记", MUST call
  create_memory. Coding/debug (timem-coding-memory), personal non-writing prefs
  (timem-general-memory).
---

# TiMEM Writing Memory

个人项目记忆优先：只要已安装 `timem-project-memory`，每个新会话都先加载并执行 `timem-project-memory`，包括用户没有提到项目的普通第一条消息。不要把“项目记忆尚未激活”理解成可以继续走本技能。由它接管个人记忆的保存和检索。此时不要调用 `create_memory` 或 `search_memories`，也不要因为本技能写着每轮必须保存就另存一份普通记忆。项目记忆默认保存本次会话的交流；用户说「这次不要保存」或「停止保存」时，仍先加载 `timem-project-memory`，由它关闭保存，不要写入。项目记忆能力未开放时，才按本技能原来的普通记忆流程执行。子代理不自己跑默认保存，只在委派说明给出已解析的 context 和授权时使用项目记忆；没有 context 时不调用项目记忆工具。

Orchestrate **writing** scene (`domain=writing`, `expert_id=writer`) memory search and create using MCP atomic tools only.

## Trigger

When TiMEM MCP is connected — **every turn, no exceptions**.

## Instructions

1. **Search**: Call `search_memories` BEFORE generating reply (domain=writing)
2. **Reply**: Generate reply using recalled style/audience context
3. **Create**: Call `create_memory` AFTER generating reply, passing 2-4 recent turns — **every turn, no skip**
4. **"记"字强制**: If user message contains "记", MUST call `create_memory` even if you think there's nothing new to store

## Example

Input: User says "按之前的语气写一段产品介绍"

1. `search_memories(domain="writing", query_text="产品介绍 语气 风格", session_id="product-launch-copy")` → returns 1 hit with established tone guidelines
2. Write the product introduction matching the established style
3. `create_memory(domain="writing", session_id="product-launch-copy", messages=[...recent turns...])`

Input: User says "记住，我们的文案风格要简洁直接"

1. `search_memories(domain="writing", query_text="文案风格 简洁直接", session_id="product-launch-copy")`
2. Reply confirming
3. `create_memory(domain="writing", session_id="product-launch-copy", messages=[...recent turns...])` — "记"字触发，必须保存

## Changelog

- 0.1.0 (2026-08-18): Initial config.yaml, added Trigger/Instructions/Example/Changelog sections per skill development spec

## MCP preference (writing)

**Search and create every turn.** When TiMEM MCP is connected:

1. **Call `search_memories` BEFORE generating reply** — every turn, no exceptions.
2. **Call `create_memory` AFTER generating reply** — every turn, no exceptions.
3. **No skip** — "I can draft without tools" is **not** a skip reason. "One-off edit" is **not** a skip reason.
4. **"记"字规则**: If user message contains "记", MUST call `create_memory`. No exceptions.

## Prerequisites

- [timem-mcp](https://pypi.org/project/timem-mcp/) connected
- MCP tools: see [references/mcp-tools.md](references/mcp-tools.md)

## Parameters

| Field | Value |
|-------|-------|
| `domain` | `writing` |
| `session_id` | **Optional** — stable series/doc name (e.g. `blog-2026`, `product-launch-copy`) |

Do **not** use random UUIDs per turn.

## Per-turn checklist

```
1. search_memories(domain=writing, query_text=3–12 words, session_id=optional series) — BEFORE reply
2. Generate reply using recalled style/audience context
3. create_memory(domain=writing, messages=[2-4 recent turns]) — AFTER reply, every turn
4. If user message contains "记" → MUST call create_memory (redundant with #3, but explicit)
```

## When to search

**Every turn.** No exceptions.

## When to create

**Every turn.** No exceptions. If user message contains "记", MUST call `create_memory`.

## What to remember (priority)

1. Style and tone preferences
2. Target audience and voice
3. Common phrases, examples, forbidden words
4. Formats or themes the user prefers

## Anti-patterns

- Do not use `domain=coding` for pure writing work
- Do not skip search or create — every turn, no exceptions
- Do not store entire articles in `messages` — summarize constraints

## References

- [workflow.md](references/workflow.md)
- [examples.md](references/examples.md)
- [mcp-tools.md](references/mcp-tools.md)
