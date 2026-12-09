# diy350paint: drop folder

This folder is how you, Markdown Pi and an LLM session work on **diy350paint** together.

| File | Who writes it | What it is |
|---|---|---|
| `<user>_req.md` | You, or Markdown Pi's New Request… / `request …` (one per user, e.g. `tp_req.md`) | A request |
| `<user>_reply.md` | The session | Its reply to that user: **Session:**, **Answering:**, **Quick Prompt:**, then the answer |
| `<user>_draft.md` | You | Your draft; the session never reads it |
| `piThen/` | The session | Every request and reply, archived by date; earlier months in `yyyy_mm/<user>/`, earlier years in `yyyy/` |
| `plans/` | The session | The current copy of each plan |
| `piWaves/` | The session | Waves (`diy350paint_wave_yyyy_mm_dd_##.pi`): a plan's milestones, tasks and decisions, to review, rule and import |
| `testPi/` | Markdown Pi's Export | Pis exported for the session to read |
| `SESSION.md` | Markdown Pi or tools/new-drop-folder.sh | The prompt that starts the session |
