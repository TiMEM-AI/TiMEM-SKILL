---
name: timem-coding-memory
description: >-
  If timem-project-memory is installed, load timem-project-memory first on every new personal-space session, including an ordinary first message and a first message that says not to save. Do not use this skill's search_memories or create_memory while project memory is installed. 
  TiMEM long-term memory for coding context (decisions, lessons, conventions,
  module/architecture orientation). AUTO on every coding turn when TiMEM MCP is
  connected: call search_memories BEFORE exploratory codebase work, then
  create_memory AFTER answering. Do not skip because "the repo might answer".
  Skip only typo/single-line format fixes or pure trivia. Personal/office →
  timem-general-memory; writing style/audience → timem-writing-memory.
---

# TiMEM Coding Memory

个人项目记忆优先：只要已安装 `timem-project-memory`，每个新会话都先加载并执行 `timem-project-memory`，包括用户没有提到项目的普通第一条消息。不要把“项目记忆尚未激活”理解成可以继续走本技能。由它接管个人记忆的保存和检索。此时不要调用 `create_memory` 或 `search_memories`，也不要因为本技能写着每轮必须保存就另存一份普通记忆。项目记忆默认保存本次会话的交流；用户说「这次不要保存」或「停止保存」时，仍先加载 `timem-project-memory`，由它关闭保存，不要写入。项目记忆能力未开放时，才按本技能原来的普通记忆流程执行。子代理不自己跑默认保存，只在委派说明给出已解析的 context 和授权时使用项目记忆；没有 context 时不调用项目记忆工具。

`domain=coding`. The server extracts facts and dedups against history — your job is only to call the tools every coding turn.

## Every coding turn (AUTO, no opt-in needed)

```
1) search_memories   BEFORE exploratory grep/read — even if you could just read the code
2) work              verify hits vs code/AGENTS.md; if count=0 read memory_gap / elevate_create
3) create_memory     AFTER answering — pass 2–4 relevant turns
```

Do **not** wait for "remember / 请记住". "I can just read the repo" is **not** a skip reason. Module/architecture/overview questions are coding turns — search, don't skip.

## search_tier (simplified)

Default is `S3` for almost everything. Only two exceptions:

| When | `search_tier` |
|---|---|
| Default — any coding turn with a known repo | `S3` |
| User explicitly asks to recall ("你记得之前怎么定的吗") | `S0`, `limit=10` |
| Before `delete_memory` (to get `memory_id`) | `S6` |

No Must/Should/Skip classification. When unsure → `S3`.

## Skip (narrow)

| Skip search | Skip create |
|---|---|
| typo / single-line format fix | unverified guess (summarized without reading code) |
| pure trivia ("Python list comprehension syntax") | transient debug state ("breakpoint at L42") |
| user said "别搜" / "don't search" | nothing new vs. what you just searched |

When in doubt → search. False positives are cheap, missed context is expensive.

## Parameters

| Field | Value |
|---|---|
| `domain` | `coding` |
| `session_id` | **Required** — stable repo/project name (e.g. `timem-mcp`); never a random UUID |
| `query_text` | 3–12 task-oriented words (required for search) |
| `search_tier` | `S3` by default; see table above |
| `messages` | 2–4 recent `{role, content}` turns; never paste full files or long logs |
| `memory_hint` | Optional — `decision` / `constraint` / `lesson` / `convention` / `preference` / `correction` |

**AGENTS.md / CLAUDE.md** — team-reviewed, long-stable conventions. **TiMEM** — agent-retrievable project knowledge: decisions, lessons, preferences, code-verified module/architecture orientation.

**Memory vs rule:** facts / preferences / orientation → `create_memory`; reusable "in situation X, do Y" → `learn_rule` (rule-learning skill).

## Scene boundary

| Turn looks like | Use |
|-----------------|-----|
| Prefs / office durable facts / topic context | `timem-general-memory` (`domain=general`) |
| Copy, tone, audience, draft style | `timem-writing-memory` (`domain=writing`) |
| Repo, debug, architecture, module questions | this skill (`domain=coding`) |

Ambiguous: `classify_memory_scene(messages=[...])`.

## Forget

User asks to forget → `search_memories(search_tier="S6")` to get `memory_id` → confirm if ambiguous → `delete_memory(memory_id="...")`.

## References

- [search-tier.md](references/search-tier.md)
- [write-rubric.md](references/write-rubric.md)
- [examples.md](references/examples.md)
- [mcp-tools.md](references/mcp-tools.md)

## AGENTS.md snippet

For business repos: [assets/agents-snippet.md](assets/agents-snippet.md)
