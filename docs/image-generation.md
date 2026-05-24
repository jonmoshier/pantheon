# Image generation

Pantheon does **not** have a first-class image-generation provider. The chat
models in `~/.pantheon/models.toml` are wired to `/chat/completions`-style
endpoints only, and the built-in `fetch_url` tool is HTTP GET, so it cannot
POST to an image API.

The supported workaround is to let the chat model call `run_shell` to invoke
an external image generator (OpenAI `gpt-image-1`/DALL·E, Replicate, Together
AI / SDXL, a local Automatic1111, etc.) and write the result into the current
working directory. Every `run_shell` call prompts you for confirmation in the
TUI before it runs, so the model can never silently spend money or pull bytes
to disk.

## How to trigger it

There is no dedicated command or keybinding. You ask for an image in any chat
session inside `pan` and the model issues a `run_shell` tool call. Pantheon
then surfaces a confirmation prompt in the TUI footer (`y` / `n`) showing the
exact command. Approve it and the file lands in the cwd; deny it and the
model is told the action was refused.

Examples:

- `pan` → "Generate a 1024x1024 image of a brass astrolabe on a velvet
  cushion and save it as `astrolabe.png`."
- `pan` → "Make three variations of the logo in `assets/logo.png` and put
  them in `assets/variations/`."

The model picks a provider based on what your system prompt tells it is
configured. Without that hint it will guess, so the configuration step below
matters.

## Configuring an image provider

Image-API credentials live alongside the chat-API credentials. Pantheon reads
them from either an env var or `~/.pantheon/credentials.json` (mode 0600,
enforced by `src/config.rs`). Pick whichever fits your workflow.

### Option A: environment variable

```bash
export OPENAI_API_KEY=sk-...
export REPLICATE_API_TOKEN=r8_...
export TOGETHER_API_KEY=...
```

### Option B: `~/.pantheon/credentials.json`

```json
{
  "OPENAI_API_KEY": "sk-...",
  "REPLICATE_API_TOKEN": "r8_...",
  "TOGETHER_API_KEY": "..."
}
```

The keys are arbitrary strings — they only need to match what the shell
command you ask the model to run will read from the environment. Pantheon
itself does not parse these for image use; the chat model does, when you ask
it to generate an image.

> Note on `models.toml`: there is no need to add an entry there for an image
> provider. `models.toml` only describes chat models. An image provider is
> just a credential plus a curl recipe the chat model knows how to invoke.

## Telling the model which provider to use

Add a section to `~/.pantheon/system_prompt.md` (global) or
`./.pantheon/system_prompt.md` (per-project) so any model you switch to
already knows the recipe. Without this the model will improvise and may pick
a flag-incompatible provider.

Example snippet:

```markdown
## Image generation

When I ask for an image, use `run_shell` to call the OpenAI Images API and
save the result inside the current working directory. Use this exact recipe;
do not invent your own:

  curl -sS https://api.openai.com/v1/images/generations \
    -H "Authorization: Bearer $OPENAI_API_KEY" \
    -H "Content-Type: application/json" \
    -d '{"model":"gpt-image-1","prompt":"<PROMPT>","size":"1024x1024","n":1}' \
  | jq -r '.data[0].b64_json' \
  | base64 -d > <FILENAME>.png

Rules:
- Always pick a filename ending in `.png` inside the cwd.
- Never leave `<PROMPT>` or `<FILENAME>` placeholders unfilled.
- After the file is written, tell me the path and the prompt you used.
- If `$OPENAI_API_KEY` is not set, ask me to set it instead of running curl.
```

Swap the recipe for whichever provider you actually want. A few alternatives:

**Replicate (SDXL, async API):**

```bash
curl -sS https://api.replicate.com/v1/predictions \
  -H "Authorization: Token $REPLICATE_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"version":"<sdxl-version-hash>","input":{"prompt":"<PROMPT>"}}'
# poll the returned `urls.get` until status==succeeded, then curl the output URL.
```

**Together AI (FLUX, sync):**

```bash
curl -sS https://api.together.xyz/v1/images/generations \
  -H "Authorization: Bearer $TOGETHER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"black-forest-labs/FLUX.1-schnell-Free","prompt":"<PROMPT>","n":1,"width":1024,"height":1024,"response_format":"b64_json"}' \
| jq -r '.data[0].b64_json' | base64 -d > <FILENAME>.png
```

**Local Automatic1111 (no auth, on `localhost:7860`):**

`fetch_url` blocks loopback addresses (see `is_blocked_ipv4` in
`src/api.rs`), and so does `run_shell`'s curl in spirit — but `run_shell` is
not subject to the SSRF check, so this works:

```bash
curl -sS http://127.0.0.1:7860/sdapi/v1/txt2img \
  -H "Content-Type: application/json" \
  -d '{"prompt":"<PROMPT>","steps":25,"width":1024,"height":1024}' \
| jq -r '.images[0]' | base64 -d > <FILENAME>.png
```

## Sample prompts to test the workflow

Once your system prompt has a recipe, these should each result in one
`run_shell` confirmation:

- "Generate a watercolor of a heron landing on a koi pond and save it as
  `heron.png`."
- "Make a 1024x1024 logo concept for a CLI tool called *Pantheon* —
  minimal, monochrome, line-art. Save as `assets/logo-concept.png`."
- "Three quick mood-board thumbnails for a noir detective game. Save as
  `mood/01.png`, `mood/02.png`, `mood/03.png`."

## Safety properties you get for free

- **Confirmation per call.** `run_shell` always prompts. Refusing tells the
  model the action was denied; it will not silently retry.
- **Sandboxed write paths.** If the model tries `write_file` or `read_file`
  outside the cwd, `sandbox_path` rejects it. The shell command itself is
  not sandboxed, so prefer recipes that pipe into a relative path.
- **No background spend.** Pantheon never starts an image job on its own —
  every generation is initiated by your chat message and approved by you.

## What would change if Pantheon added native support

A native provider would need: a new `provider = "image"` variant in
`models.toml` (with `base_url`, `env_key`, `output_dir`), a
`generate_image` tool in `src/api.rs` next to the existing eight, and a TUI
affordance to inline the resulting PNG (or, more realistically, just print
the path). Until that exists, the `run_shell` recipe above is the
recommended path.
