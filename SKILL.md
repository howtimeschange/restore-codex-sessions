---
name: restore-codex-sessions
description: Use when the user asks to find, recover, restore, unarchive, pin, or make visible Codex Desktop thread/session history, especially when left-sidebar records are missing but ~/.codex session JSONL files still exist.
---

# Restore Codex Sessions

## Overview

Recover Codex Desktop thread history from the local source of truth before assuming it is lost. Treat JSONL session files as the transcript source, `~/.codex/sqlite/state_5.sqlite` as the active sidebar/index source, and Codex thread tools as the safest UI-facing controls.

## Workflow

1. Identify the target scope.
   - If the user gives a project, use its absolute cwd.
   - If they give a thread id, start from that id.
   - If they say "this project", use the current workspace root.

2. Find raw session files.
   - Search `~/.codex/session_index.jsonl` for names and timestamps.
   - Scan both `~/.codex/sessions/**/*.jsonl` and `~/.codex/archived_sessions/*.jsonl`.
   - Parse JSONL structurally. Do not rely only on `rg <project>` because current prompts and environment context can create false matches.
   - A real project match should usually come from `session_meta.payload.cwd`.

3. Cross-check the active sidebar index.
   - Prefer `~/.codex/sqlite/state_5.sqlite`.
   - The older `~/.codex/state_5.sqlite` may be stale; inspect it only as a compatibility mirror.
   - Use `threads.rollout_path`, `cwd`, `title`, `archived`, `archived_at`, `model_provider`, and `preview`.

4. Restore hidden or archived records carefully.
   - Back up SQLite first with `.backup`, not a plain copy while the app may be running:

```bash
sqlite3 ~/.codex/sqlite/state_5.sqlite ".backup '$HOME/.codex/sqlite/state_5.sqlite.bak-$(date +%Y%m%d-%H%M%S)-before-session-restore'"
```

   - Only update rows that you have positively identified:

```sql
update threads
set archived = 0, archived_at = NULL
where id = '<thread-id>';
```

5. Make the restored threads visible in the app.
   - Use `read_thread` to confirm the transcript is readable. `status.type = "notLoaded"` means the thread exists but is not active in memory.
   - Use `set_thread_archived(... archived=false)` when it works. It may fail for unloaded threads with `requires hostId`.
   - Use `set_thread_pinned(... pinned=true)` for important recovered threads; this works for unloaded threads and is safer than falsifying `updated_at`.
   - If `list_threads` still does not show old records immediately, tell the user to refresh or restart Codex Desktop. The database can be correct while the UI list is cached.

6. Report exact results.
   - Include restored thread ids, titles, cwd, and whether they were unarchived or pinned.
   - Mention backup paths.
   - Be explicit when a "related" session started from another cwd but materially created or modified the target project.

## Useful Queries

List project threads from the active index:

```bash
sqlite3 -header -csv ~/.codex/sqlite/state_5.sqlite \
  "select id,title,cwd,archived,rollout_path from threads where cwd='<absolute-cwd>' order by created_at;"
```

Count providers before/after provider repair:

```bash
sqlite3 -header -csv ~/.codex/sqlite/state_5.sqlite \
  "select model_provider, count(*) as n from threads group by model_provider order by n desc;"
```

Find raw session files by structural metadata:

```bash
python3 - <<'PY'
import json
from pathlib import Path
project = '<absolute-cwd>'
for root in [Path.home()/'.codex/sessions', Path.home()/'.codex/archived_sessions']:
    for p in root.glob('**/*.jsonl'):
        try:
            with p.open(encoding='utf-8', errors='ignore') as f:
                for line in f:
                    o = json.loads(line)
                    if o.get('type') == 'session_meta' and (o.get('payload') or {}).get('cwd') == project:
                        print((o['payload'].get('id') or p.stem), p)
                        break
        except Exception:
            pass
PY
```

## Optional Provider Repair

Only do this when the user explicitly asks to move old threads to another provider. First confirm `~/.codex/config.toml` already defines and selects the target provider, then back up both active and compatibility state databases.

```bash
sqlite3 ~/.codex/sqlite/state_5.sqlite ".backup '$HOME/.codex/sqlite/state_5.sqlite.bak-$(date +%Y%m%d-%H%M%S)-before-provider-normalize'"
sqlite3 ~/.codex/sqlite/state_5.sqlite \
  "update threads set model_provider='chatgpt_http' where model_provider <> 'chatgpt_http';"
```

If the compatibility database exists and contains older rows, repeat the same backup/update for `~/.codex/state_5.sqlite`.

## Safety Rules

- Never delete session JSONL files.
- Never rewrite `updated_at` just to force visibility; pin instead.
- Never bulk-update SQLite without a timestamped backup.
- Never treat `session_index.jsonl` as complete; it is a name index, not the transcript.
- Never trust `rg` content matches alone; system prompts, memory, and current environment text can match unrelated sessions.
- If Codex tools and SQLite disagree, verify by reading the JSONL and `read_thread` before editing state.
