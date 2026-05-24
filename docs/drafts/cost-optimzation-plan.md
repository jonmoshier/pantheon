## Implementation Plan: Cost Tracking & Display

### 1. Parse Token Usage from API Responses

*   **Goal:** Extract input and output token counts from streaming API responses.
*   **Where:** `src/api.rs` (specifically within the streaming response handling for each provider).
*   **How:**
    *   Identify the relevant fields in the API response JSON/structs for Anthropic and OpenAI (e.g., `usage` object with `input_tokens`, `output_tokens`).
    *   Modify the `stream_chat` or similar functions to capture and return these token counts alongside the message content.
    *   For providers that don't return token counts directly, explore if they can be estimated or if it needs to be a future enhancement. (Initially focus on providers that *do* provide this).

### 2. Add Per-Model Cost Rates to Configuration

*   **Goal:** Store the cost per 1,000 tokens (m-token) for each model.
*   **Where:** `src/config.rs` (likely within the `Model` struct or a new configuration structure).
*   **How:**
    *   Add two new fields to each `Model` definition: `input_cost_per_mtok` (float) and `output_cost_per_mtok` (float).
    *   Research current pricing for each supported model (Gemini Flash, Claude Haiku, Claude Sonnet, GPT-4o-mini, etc.). *Note: Prices can change, so this might need periodic updates.*
    *   Populate these fields with the researched costs. Use a reasonable default (like 0.0) if pricing is unavailable or the model is effectively free.

### 3. Track Running Cost Totals in Application State

*   **Goal:** Maintain the total cost for the current session and the cost of the most recent message.
*   **Where:** `src/app.rs` (within the `App` struct).
*   **How:**
    *   Add two new fields to the `App` struct: `session_total_cost: f64` and `last_message_cost: f64`.
    *   When a message is processed and token counts are received:
        *   Retrieve the `input_cost_per_mtok` and `output_cost_per_mtok` for the model used from the configuration.
        *   Calculate the cost for the current message: `(input_tokens / 1_000_000.0) * input_cost_per_mtok + (output_tokens / 1_000_000.0) * output_cost_per_mtok`.
        *   Update `last_message_cost` with this value.
        *   Add this value to `session_total_cost`.

### 4. Render Cost Information in the UI

*   **Goal:** Display the cost of the last message and the cumulative session cost to the user.
*   **Where:** `src/ui.rs` (within the status bar rendering logic).
*   **How:**
    *   Access the `last_message_cost` and `session_total_cost` from the `App` state.
    *   Format these floating-point numbers into a human-readable currency format (e.g., `$0.003`). Consider using a crate like `rust_decimal` for precise currency handling if intermediate precision becomes an issue, but simple f64 formatting might suffice initially.
    *   Add new elements to the status bar (or a dedicated cost display area) to show these values. Example: `[Last: $0.001 | Session: $0.045]`.

### 5. Error Handling and Edge Cases

*   **Token count unavailable:** If a provider doesn't return token counts, log a warning and don't include its cost in the totals. The UI should reflect this (e.g., display `-` or `N/A`).
*   **Invalid cost data:** Ensure that cost rates in `config.rs` are valid numbers.
*   **UI display:** Ensure cost figures don't overflow or cause layout issues in the terminal UI.

---

This plan outlines the steps needed to implement cost tracking and display in Pantheon. Let me know if you'd like any adjustments or want to proceed with this!
