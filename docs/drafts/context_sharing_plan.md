# Context Sharing Across Model Switches

## Problem

History is split-brained between providers:

- `api_history` is only updated when Anthropic is active. If you send messages through Groq or Gemini, those turns are never added to `api_history`.
- When you switch back to Anthropic, it only sees its own prior turns — OpenAI-compat turns are invisible.
- The reverse works by accident: OpenAI-compat rebuilds from `self.messages` (display messages) on every request, so it always has the full conversation.

## Fix

Make Anthropic rebuild its message history from `self.messages` the same way OpenAI-compat does, rather than maintaining `api_history` as a long-term store.

`api_history` becomes ephemeral — used only within a single `anthropic_loop` invocation to track the tool-use back-and-forth. It is no longer the source of truth for conversation history across turns.

## Tradeoff

Tool-use turns from prior Anthropic messages will be simplified to plain text (the assistant's final response only — tool call/result JSON is dropped). This is acceptable: the conversation context is preserved, just not the internal tool mechanics.

## Changes

### `src/app.rs`

**1. Change how Anthropic builds its message list on submit:**

Replace:
```rust
Provider::Anthropic => {
    self.api_history.push(json!({"role": "user", "content": text}));
    self.api_history.clone()
}
```

With the same rebuild-from-messages pattern OpenAI-compat uses:
```rust
Provider::Anthropic => {
    let mut msgs: Vec<Value> = self
        .messages
        .iter()
        .filter(|m| matches!(m.role, Role::User | Role::Assistant))
        .map(|m| {
            json!({
                "role": if matches!(m.role, Role::User) { "user" } else { "assistant" },
                "content": m.content,
            })
        })
        .collect();
    msgs.push(json!({"role": "user", "content": text}));
    msgs
}
```

Note: the user message is pushed into the local `msgs` vec, not into `api_history`, since history is now rebuilt fresh each request.

**2. Remove `api_history` updates in `poll_stream`:**

`StreamEvent::ApiHistory` currently extends `self.api_history`. This can be removed — the event is only needed inside `anthropic_loop` to track tool-use within a single turn, and that's already handled internally there.

**3. Optionally remove `api_history` from the `App` struct entirely** once it has no other uses.

### `src/api.rs`

No changes needed. `anthropic_loop` already manages its own `all_messages` vec internally for the tool-use loop — that stays as-is.

## What stays the same

- Tool use within a single turn works exactly as before (`anthropic_loop` manages its own internal history)
- OpenAI-compat path is unchanged
- Display messages (`self.messages`) remain the canonical record of the conversation

## Testing

- Start a conversation on Anthropic, switch to Groq, send a message, switch back to Anthropic — prior context from both providers should be visible
- Start on Groq, switch to Anthropic — Anthropic should see the Groq turns
- Tool use on Anthropic should still work (read/write file, shell commands)
- `/clear` should still reset everything
