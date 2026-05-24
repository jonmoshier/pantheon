# Pantheon — LLM Workflow Improvement Ideas

## 1. Context Management — Blunt & Lossy

**Current:** `trim_to_context_limit` drops oldest messages from the front until under the per-model char limit. For OpenAI-compat providers, it rebuilds history from display messages only, so tool call turns are lost entirely between requests.

**Problems:**
- OpenAI-compat models lose all tool-use context on every message. The model can't refer back to what it previously did.
- Dropping full messages is crude — a long single message can block trimming. Smart trimming would summarize or truncate individual message content rather than nuking whole turns.

**Improvements:**
- For OpenAI-compat, maintain a parallel `api_history` like Anthropic does
- Summarize dropped turns instead of silently removing them (or at least note them in the system prompt)

---

## 2. System Prompt — Caching & Truncation

**Current:** System prompt is rebuilt on every API call from disk. Context files (`CLAUDE.md`, `README.md`) are truncated at 8K chars.

**Problems:**
- System prompt is rebuilt on every API call from disk — minor but wasteful
- The 8K truncation of context files can cut mid-sentence

**Improvements:**
- Cache the system prompt across turns in a session
- Truncate context files at paragraph/section boundaries, not byte count

---

## 3. Tool Loop — No Parallelism, Hard Cap

**Current:** Tools are executed sequentially, one at a time. Loop hard-caps at 10 iterations.

**Problems:**
- Anthropic's API supports parallel tool calls (multiple `tool_use` blocks in one response), but the code executes them sequentially — fine for safety with confirmation prompts, but the user sees a slow drip
- 10-iteration cap has no warning until it hits. A complex coding task can legitimately need 15+ tool calls
- When the cap hits, the model just gets an error with no partial result saved

**Improvements:**
- Show the user a running iteration counter in the status bar (`tool 3/10`)
- Make the iteration limit configurable in `models.toml` or as a `/set` command
- On cap hit, send the current partial result as the API history before aborting, so context isn't lost

---

## 4. Tool Definitions — OpenAI vs. Anthropic Duplication

**Current:** Tool definitions are duplicated — `anthropic_tool_defs()` and `openai_tool_defs()` maintain the same 8 tools in two places.

**Problems:**
- Adding a new tool requires updating two functions
- The OpenAI versions have stripped descriptions (e.g., `append_file` loses "creating it if it doesn't exist")

**Improvements:**
- Define tools once in a shared struct, then serialize to each format
- This also makes it easy to conditionally exclude tools per-model (e.g., disable `run_shell` for cloud models)

---

## 5. Model Config — Capability Flags

**Current:** `models.toml` now has context_window and pricing. Still missing capability flags.

**Problems:**
- No way to disable tools per-model (Groq Llama tool support is flaky)
- No `supports_tools` flag or cost `tier` label for routing decisions

**Improvements:**
```toml
supports_tools = true
tier = "free"
```
- These flags could be used for automatic routing decisions and shown in the model picker

---

## 6. UI/UX — Tool Calls Are Noisy and Opaque

**Current:** Tool calls stream inline as `→ **tool_name** \`arg\`` mixed into the message body.

**Problems:**
- There's no way to distinguish the model's prose response from tool activity at a glance
- During streaming, the full model label + spinner appears in both the message area *and* the status bar — duplicated
- The `← _read 2048 bytes_` annotations are markdown italic syntax rendered inline inconsistently

**Improvements:**
- Separate tool activity into a collapsible "tool trace" section visually distinct from prose
- Remove the duplicate model+spinner from the message area; keep it only in the status bar
- Show a live token/cost estimate in the status bar during streaming

---

## 7. History — No Persistence of API State

**Current:** `save_conversation` saves only display messages (role + content string). On `/load`, `api_history` is cleared. For Anthropic, loaded conversations can't continue tool-use threads properly.

**Improvements:**
- Save and restore `api_history` (as JSON) alongside display messages in the DB
- This is a one-column addition to the SQLite conversations table

---

## 8. Streaming Feel — No Token Speed Indicator

**Current:** The spinner ticks on every `Delta` event. That's all.

**Improvements:**
- Track tokens-per-second during streaming and show it in the status bar: `Claude Sonnet ⠙  142 tok/s`
- Show approximate cost of the current response as it streams (even a rough estimate based on char count is useful)
- A "time to first token" display would help users feel what latency they're getting per model

---

## Summary Table

| Area | Severity | Effort |
|---|---|---|
| OpenAI-compat loses tool history | High | Medium |
| Tool defs duplicated | Medium | Low |
| Tool trace mixed into prose | Medium | Medium |
| Conversation save doesn't persist api_history | Medium | Low |
| Capability flags in models.toml | Low | Low |
| System prompt caching | Low | Low |
| No token speed / cost display | Low | Low |
| Iteration cap not configurable | Low | Low |

## Next Up

1. Persist `api_history` on save/load (#7) — one DB column, high payoff
2. OpenAI-compat `api_history` (#1) — fixes tool context loss for Gemini/Groq
3. Unify tool definitions (#4) — cleanup before adding new tools
