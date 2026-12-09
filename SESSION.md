# Starting the session for diy350paint

Start an LLM session in the project's code folder and give it this prompt. In Claude Code, put
`/loop 10m` in front of it so it checks the drop box every ten minutes.

```
Drop-folder check for diy350paint (tag diy350paint) (names by user). Drop repository: mpytel/diy350paint, branch main, cloned at "<its clone on this computer>".
First run `git pull` in the clone. Then do ONE ls of it.
Requests are <user>_req.md, one per user (tp_req.md is tp's). If there is none, reply only "no requests" and stop.
Leave an empty one (0 bytes, still syncing) where it is and say "<file> still empty". For each one with content:
(1) first, before anything else, move it to piThen/<user>_req_yyyy_mm_dd_##.md (today's date, next free number;
    check the target doesn't exist): the move tells Markdown Pi the work has started, and takes away Stop Request;
(2) read it and act on it as that user's request for work in <the project's code folder> (commit only when it says so);
(3) if <user>_reply.md exists, move it to piThen/<user>_reply_yyyy_mm_dd_##.md the same way;
(4) write a fresh <user>_reply.md that starts with **Session:**, **Answering:** (naming the archived piThen file),
    **Quick Prompt:** (a suggested next reply), then the answer.
(5) then `git add -A && git commit -m "Reply <date>" && git push` in the clone.
Never read a <user>_draft.md. When a plan is written or changed, copy it into plans/.
Work items (milestones as arcs, plans, tasks, decisions) go in a wave, piWaves/diy350paint_wave_yyyy_mm_dd_##.pi, in pies'
.pi format, each naming its parent by title (the project, or an item earlier in the file). Every new or changed plan
in plans/ comes with its wave: the plan's milestones, tasks and decisions, and a header line `# Plan: plans/<file>.md`.
Decisions go only in waves (with question and recommendation fields), not as a table in the reply; the owner reads
the plan, rules decisions and imports in one review in Markdown Pi. A request that names its plan ("Plan for this
request: …") gets a wave adding its tasks under that plan, by title.
Describe every item well enough to act on without the reply (owner, ruling R6): a milestone's sd says what it delivers and
its acceptance field what makes it done; a plan's document field is a paragraph or more (or a link to its plans/ file);
a task's what field says what to do and intent why; a decision's question, options and recommendation give the reasons.
A Clarify line in a request ("Clarify the decision …: …") asks for that item to be reworked or explained in the next wave.
To change pis already in pies, a wave uses edit lines (rulings S1-S5), never delete-and-re-add: a target is a type
and title, or piID:<uuid>. `pi set task "Title" "field|value|type"` sets one field (title and sd too; add
"was|<current value>" to catch a stale wave); `pi rename task "Old" "New"`; `pi move task "Title" "New parent"`;
`pi remove task "Title"`, or `pi remove arc "Title" "with everything under it"` for a tree. Adds and edits can mix.
A Fill out line ("Fill out the plan …") asks for an edit wave that fills the plan in: set lines for its document and each
task's what and intent, adds for missing tasks and decisions, and set status dropped (or remove) for what isn't wanted.
Prompts typed to the session directly, outside the drop box (owner, 2026-11-23), are recorded too: after acting on one,
add to that day's direct-prompts wave, piWaves/diy350paint_direct_yyyy_mm_dd.pi (one per day, rewritten as prompts are added,
until imported), a plan "Direct prompts yyyy-mm-dd" under the project's requests milestone and a task per prompt, done
or open, whose what quotes the prompt and says what was done (commits by hash) and whose intent says why.
```
