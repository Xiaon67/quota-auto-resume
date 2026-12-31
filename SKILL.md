---
name: quota-auto-resume
description: Monitor Antigravity model quota warnings, alarm at <= 5% remaining, offload work to working free OpenCode v2.5.1 models, and schedule a one-shot wakeup timer for the next quota reset.
---

# Quota Guard & Auto-Resume Protocol

Follow these steps whenever a `[quota]` warning appears or when checking `swarm{action:"models"}`:

## 1. Thresholds
- **<= 16% remaining (Caution):**
  - Keep responses concise; avoid waking idle quota-backed swarm workers unnecessarily.
  - Prefer direct, batched tool calls and free `opencode v2.5.1` models for token-heavy tasks.
- **<= 5% remaining (ALARM — Hard Conservation):**
  1. Immediately alert the user with the exact `quota_remaining` and `quota_resets` timestamp.
  2. Stop waking/adding quota-backed workers (if a stall monitor exists, kill it to stop periodic wakeups).
  3. Checkpoint active state (completed deliverables, running background tasks, exact next command) in one short message or file.
  4. Route active work to currently working free models on `opencode v2.5.1` (probe availability first; avoid older `1.x` shims).
  5. Immediately arm the auto-resume timer (Section 2).
- **0% / Quota Exhausted:**
  - Do not retry the exhausted model in a loop.
  - Arm the auto-resume timer for `quota_resets + 30s` and end the turn.

## 2. Auto-Resume Timer Setup
1. Compute `delay_seconds = ceil((quota_resets_utc - now_utc).total_seconds()) + 30`.
   - Clamp minimum to `60` seconds.
   - Verify UTC vs local timezone carefully.
2. Call `schedule` with:
   - `DurationSeconds`: `delay_seconds`
   - `TimerCondition`: `"never"` (do not cancel on unrelated messages if you want a guaranteed post-reset wake)
   - `Prompt`: concise resume checklist naming the exact task, saved workspace path, running background tasks, and instruction to run `swarm{action:"models"}` first to confirm reset before continuing.
3. Inform the user of the exact local & UTC wakeup time.

## 3. On Wakeup After Reset
1. Run `swarm{action:"models"}` (or check current `[quota]` status) to confirm quota has refreshed.
2. Check live background tasks (`manage_task{Action:"list"}`) and swarm status (`swarm{action:"status"}`) if a swarm is active.
3. Resume directly from the checkpointed step without re-running completed work.