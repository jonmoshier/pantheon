# SQLite Migration Plan

## What moves to `~/.pantheon/pantheon.db`

| Currently | Format | Moves to DB |
|---|---|---|
| `~/.pantheon/history` | plaintext, one line per entry | `input_history` table |
| `~/.pantheon/settings.toml` | TOML | `settings` table (key/value) |
| `~/.pantheon/conversations/*.json` | JSON files | `conversations` + `messages` tables |

## What stays as files

| File | Reason |
|---|---|
| `~/.pantheon/models.toml` | Human-editable, users add endpoints |
| `~/.pantheon/credentials.json` | Credentials — fix `0600` permissions on write |

## Dependency

Add to `Cargo.toml`:
```toml
rusqlite = { version = "0.31", features = ["bundled"] }
```

`bundled` compiles SQLite in — no system SQLite required, no version mismatch.

---

## Schema

```sql
CREATE TABLE IF NOT EXISTS settings (
    key   TEXT PRIMARY KEY,
    value TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS input_history (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    entry      TEXT NOT NULL,
    created_at INTEGER NOT NULL  -- unix timestamp
);

CREATE TABLE IF NOT EXISTS conversations (
    id         INTEGER PRIMARY KEY AUTOINCREMENT,
    name       TEXT NOT NULL UNIQUE,
    model      TEXT NOT NULL,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS messages (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    conversation_id INTEGER NOT NULL REFERENCES conversations(id),
    role            TEXT NOT NULL,   -- "user" | "assistant" | "system"
    content         TEXT NOT NULL,
    model_label     TEXT,
    created_at      INTEGER NOT NULL
);
```

Settings keys (initially): `last_model`, `theme_idx`

---

## Implementation Steps

### 1. Add `src/db.rs`

New module wrapping all DB access. Owns the connection and exposes a clean API to the rest of the app. Handles schema creation on first open.

```rust
pub struct Db {
    conn: rusqlite::Connection,
}

impl Db {
    pub fn open() -> anyhow::Result<Self>         // opens ~/.pantheon/pantheon.db, runs migrations
    pub fn get_setting(&self, key: &str) -> Option<String>
    pub fn set_setting(&self, key: &str, value: &str) -> anyhow::Result<()>
    pub fn append_input_history(&self, entry: &str) -> anyhow::Result<()>
    pub fn load_input_history(&self) -> anyhow::Result<Vec<String>>
    pub fn save_conversation(&self, name: &str, model: &str, messages: &[ChatMessage]) -> anyhow::Result<()>
    pub fn load_conversation(&self, name: &str) -> anyhow::Result<(String, Vec<ChatMessage>)>
    pub fn list_conversations(&self) -> anyhow::Result<Vec<String>>
}
```

Schema creation runs inside `open()` using `CREATE TABLE IF NOT EXISTS` — safe to call on every startup, no separate migration step needed for v1.

### 2. Add `Db` to `App`

```rust
pub struct App {
    pub db: crate::db::Db,
    // ... existing fields
}
```

Initialize in `App::new()`:
```rust
let db = crate::db::Db::open().expect("failed to open database");
```

### 3. Replace `load_input_history` / `append_input_history`

- `App::new()`: `input_history: db.load_input_history().unwrap_or_default()`
- `App::submit()`: `self.db.append_input_history(&text)`
- Delete `fn load_input_history()` and `fn append_input_history()` in `app.rs`
- Delete `config::history_file()`

### 4. Replace `settings.toml`

- `config::load_last_model()` → `db.get_setting("last_model")`
- `config::save_last_model()` → `db.set_setting("last_model", id)`
- Theme persistence (currently not saved across sessions) → `db.set_setting("theme_idx", ...)`
- Delete `config::load_last_model()` and `config::save_last_model()`

### 5. Replace `conversations/*.json`

- `App::save_conversation()` → `db.save_conversation(name, model, &self.messages)`
- `App::load_conversation()` → `db.load_conversation(name)`
- `/load` with no args → `db.list_conversations()`
- Delete `config::conversations_dir()`

### 6. Fix credentials.json permissions

In `config::load_api_key()` or wherever credentials are written, ensure the file is created with `0600`:

```rust
use std::os::unix::fs::OpenOptionsExt;
std::fs::OpenOptions::new()
    .write(true)
    .create(true)
    .mode(0o600)
    .open(&path)?;
```

### 7. Cleanup

- Remove `src/config.rs`: `history_file()`, `conversations_dir()`, `load_last_model()`, `save_last_model()`
- The `conversations/` directory can be left in place (no need to migrate existing saves — they'll just become inaccessible via `/load` unless we add a one-time import)

---

## Migration of existing data (optional, low priority)

On first `Db::open()`, check if the old files exist and import them:

1. If `~/.pantheon/history` exists → insert each line into `input_history`, then delete the file
2. If `~/.pantheon/settings.toml` exists → read `last_model`, insert into `settings`, delete the file
3. Leave `conversations/*.json` in place — not worth auto-migrating, just let them age out

---

## Order of work

1. `src/db.rs` — schema + all DB methods
2. Wire `Db` into `App::new()`
3. Input history
4. Settings (last model + theme)
5. Conversations (save/load/list)
6. Credentials `0600` fix
7. Delete dead code from `config.rs` and `app.rs`
