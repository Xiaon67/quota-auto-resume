# quota-auto-resume

An Antigravity agent skill that monitors model quota warnings, triggers hard conservation at `<= 5%`, offloads token-heavy tasks to working free OpenCode `v2.5.1` models, and schedules a one-shot wakeup timer (`quota_resets + 30s`) to automatically resume once quota refreshes.

## Features

- **`<= 16%` Caution:** Shortens replies, avoids waking idle quota-backed swarm workers, prefers batched tool calls and free OpenCode models.
- **`<= 5%` Alarm:** Alerts immediately with exact remaining % and reset timestamp, stops periodic stall-monitor wakeups, checkpoints active state, offloads work to probed free `opencode v2.5.1` models, and arms the reset timer.
- **Auto-Resume (`schedule`):** Computes `ceil(quota_resets_utc - now_utc) + 30s` and arms a one-shot timer (`TimerCondition: "never"`) with a concise resume checklist.
- **Clean Wakeup:** Verifies refreshed quota (`swarm{action:"models"}`), checks live background tasks, and resumes from the checkpoint without redoing completed work.

## Install

Copy `SKILL.md` into your Antigravity global skills directory:

- **Windows:** `%USERPROFILE%\.agents\skills\quota-auto-resume\SKILL.md`
- **macOS / Linux:** `~/.agents/skills/quota-auto-resume/SKILL.md`

```bash
git clone https://github.com/Xiaon67/quota-auto-resume.git ~/.agents/skills/quota-auto-resume
```

*(Note: The `schedule` wakeup timer stays active while the CLI/app session remains open.)*

## License

MIT