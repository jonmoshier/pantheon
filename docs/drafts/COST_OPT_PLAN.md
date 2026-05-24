# Cost Optimization Implementation Plan

## Provider Tier Configuration
1. Categorize providers into:
   * Free tier: Gemini Flash, Groq Llama 3
   * Cheap tier: Claude Haiku, GPT-4o-mini
   * Full tier: Claude Sonnet
   * Speed tier: Groq for latency-critical tasks

## Skill Profiling
2. Define explicit skill matrices:
```markdown
| Provider        | Skills                          |
|-----------------|---------------------------------|
| Gemini Flash    | speed, simple_qa                |
| Claude Haiku    | code, summarization             |
| Claude Sonnet   | reasoning, creative             |
| Groq Llama      | structured_output, fast_inference |
```

## Classification Logic
3. Create keyword patterns for routing:
```rust
// Simple classifier
fn classify(prompt: &str) -> Skill {
    if contains_code_keywords(prompt) { return Code; }
    if prompt.contains("explain") { return Reasoning; }
    // Add pattern matching for each skill
}
```

## Cost Optimization
4. Dynamic tier balancing:
   * Track cost per 1k tokens for each provider
   * Maintain a sliding cost threshold
   * Gracefully degrade when reaching quotas

## Implementation Steps
5. Phase 1 (Static Rules):
   - Implement skill mapping in config.rs
   - Add model selection in api.rs
   - Build tier-aware rate limits

6. Phase 2 (Dynamic Rules):
   - Train routing model on 500k labeled requests
   - Add adaptive budgeting in app.rs
   - Implement cost-accuracy tradeoff metrics

## Monitoring
7. Metrics dashboard:
   * $/query histogram by skill
   * Success rate vs. provider tier
   * Latency percentiles per provider
