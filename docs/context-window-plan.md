# Context Window Management — Fix Plan

## Problem

The conversation history is re-sent on every turn, so anything that lands in
`api_history` is paid for again on every subsequent request. Three compounding
causes:

1. **Large tool results are stored verbatim** — a single `read_file` on a big
   file poisons every subsequent turn, since the result lives in `api_history`
   forever at full size.
2. **Context files are re-read on every loop iteration** — `system_prompt()`
   reads `CLAUDE.md`, `README.md`, and `.pantheon/context.md` from disk on
   every call.
3. **The trimmer is too coarse** — `trim_to_context_limit` only drops whole
   messages from the front and ignores the system prompt entirely.

## What the "30k limit" actually is

Not a context-window error. It's the **per-minute input TPM rate limit** on
the Anthropic Console plan:

| Model           | RPM | Input TPM (excl. cache reads) | Output TPM |
|-----------------|-----|-------------------------------|------------|
| Claude Opus     | 50  | 500K                          | 80K        |
| Claude Sonnet   | 50  | **30K**                       | 8K         |
| Claude Haiku    | 50  | 50K                           | 10K        |

Because the full transcript is re-sent every turn, a session burns input TPM
roughly quadratically in the number of turns. Trimming and prompt-cache hits
(which are excluded from the limit) are the right levers — not just a bigger
context window.

---

## Fixes

### 1. Truncate tool results before storing in history ✅ DONE

**Files:** `src/api.rs`
**Status:** Implemented as `truncate_tool_output()` with
`MAX_TOOL_RESULT_CHARS = 8_000`, called in both `anthropic_loop` and
`openai_loop` after `run_tool`.

---

### 2. Cache the system prompt outside the tool loop ✅ DONE

**Files:** `src/api.rs`
**Status:** `system_prompt()` is called once per stream entry-point, outside
the `loop {}`. Still does a disk read per user message (one-shot,
non-recursive), which is fine — the per-iteration multiplier is gone.

---

### 3. Fix trimmer to measure Anthropic block-array content ✅ DONE

**Files:** `src/app.rs`
**Status:** Replaced `m["content"].as_str().unwrap_or("").len()` with
`message_content_len()`, which walks blocks for `text`, `tool_result.content`,
and `tool_use.input`.

**Why it mattered:** Anthropic tool-use and tool-result messages carry
`content` as a JSON array of blocks, not a string. `as_str()` returns `None`
on arrays, so the trimmer was reporting **0 bytes** for every tool-using turn
— the 8KB tool-result cap from #1 limited per-result growth, but the trimmer
never noticed them piling up. This was the immediate cause of the rate-limit
hits despite #1 being in place.

---

### 4. Include system prompt size in the context budget 🟡 Medium

**Files:** `src/app.rs`, `src/api.rs`

`trim_to_context_limit` only measures `messages` content. The system prompt
(with injected `CLAUDE.md` + project context) can itself be several thousand
tokens and is invisible to the trimmer.

```rust
fn trim_to_context_limit(
    msgs: Vec<Value>,
    max_chars: usize,
    system_prompt_chars: usize,
) -> (Vec<Value>, usize) {
    let effective_max = max_chars.saturating_sub(system_prompt_chars);
    // ... existing logic against effective_max
}
```

---

### 5. Bound `api_history` by message count 🔴 High — new

**Files:** `src/app.rs`

Even after #1 + #3, a long session with many small tool calls can still drift
upward. Add a hard cap on roundtrips kept in history (e.g. last 20
assistant+tool_result pairs). Simpler and more predictable than char-based
trimming alone, and it composes cleanly with the existing char limit.

Care needed on Anthropic: dropping must not orphan a `tool_use` from its
matching `tool_result` — the API rejects unpaired blocks. Drop in pairs from
the front, or keep dropping until the front message is a plain user/assistant
text turn.

---

### 6. Stale tool-result compression (two-phase trim) 🟡 Medium

**Files:** `src/app.rs`

Tool results from the current turn need full fidelity; results from 3+ turns
ago rarely do. Before dropping whole messages, walk old messages and shrink
`tool_result.content` blocks to ~300–500 chars + `… (N bytes elided)`.

```text
Phase 1 — compress: replace stale tool_result.content with a short stub
Phase 2 — drop: if still over budget, drop oldest pairs (see #5)
```

Preserves the structural pairing of `tool_use` ↔ `tool_result` (which #5 has
to be careful about) and avoids the abrupt "history disappears" UX.

---

### 7. Dedupe repeated tool calls 🟢 Low — new

**Files:** `src/app.rs`

When the model reads the same file twice or runs `ls` repeatedly, evict the
older `tool_use`/`tool_result` pair before sending. Key on tool name + input
hash. Often a few duplicates account for most of the bloat in a debugging
session. Keep only the most recent occurrence.

---

### 8. Anthropic prompt-cache breakpoints ✅ DONE

**Files:** `src/api.rs`
**Status:** System prompt is sent as a single text block with `cache_control:
ephemeral`, and the last tool definition carries a matching breakpoint. The
full system + tools prefix is cached for 5 minutes per session — cached input
is excluded from input TPM and billed at ~10% of normal.

Background and mental model: see `~/Documents/obsidian-personal/Notes/AI-Learning/Anthropic Prompt Caching.md`.

Follow-up (not done): add a third breakpoint on the last `tool_result` of the
prior turn, so the message history extends the cached prefix forward as the
conversation grows ("rolling history" pattern).

---

### 9. `/compact` command 🟢 Low

**Files:** `src/app.rs`

User-controlled escape hatch: ask the current model to summarise the
conversation, then replace `api_history` with a single synthetic user message
containing that summary.

```
/compact        — summarise and replace history
/compact N      — keep last N messages verbatim, summarise the rest
```

---

## Implementation Order

| # | Change | File | Effort | Impact | Status |
|---|--------|------|--------|--------|--------|
| 1 | Truncate tool results at 8 KB | `api.rs` | ~10 lines | 🔴 | ✅ |
| 2 | System prompt outside loop | `api.rs` | ~5 min | 🔴 | ✅ |
| 3 | Trimmer counts block-array content | `app.rs` | ~20 lines | 🔴 | ✅ |
| 8 | Anthropic prompt-cache breakpoints (system + tools) | `api.rs` | ~10 lines | 🔴 (TPM) | ✅ |
| 5 | Bound `api_history` by message count | `app.rs` | ~20 lines | 🔴 | ⏳ |
| 4 | System prompt size in trim budget | `app.rs`, `api.rs` | ~20 lines | 🟡 | ⏳ |
| 6 | Stale tool-result compression | `app.rs` | ~30 lines | 🟡 | ⏳ |
| 7 | Dedupe repeated tool calls | `app.rs` | ~20 lines | 🟢 | ⏳ |
| 9 | `/compact` command | `app.rs` | ~1 hour | 🟢 | ⏳ |

Next bets: **#5 (history count cap)** is the cheapest belt-and-braces against
unbounded growth now that #3 makes the trimmer functional. If cache hits look
healthy in practice but TPM still pinches on long sessions, the **rolling
message-level breakpoint** described in #8's follow-up is the next escalation.
