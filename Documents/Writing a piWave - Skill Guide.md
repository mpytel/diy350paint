# Skill: writing a piWave file

*For an AI assistant (written for Gemini) that works on a project through Markdown Pi's drop box. Read all of it before you write your first wave. Each rule here comes from how Markdown Pi actually reads `.pi` files; a wave that breaks one is refused, or worse, imports wrong.*

## 1. What a wave is, and why you write one

A **piWave** is a plain-text `.pi` file that proposes **work items** to the owner: milestones, plans, tasks and decisions, and changes to ones that already exist. You never create work items yourself. You write a wave; the owner opens it in Markdown Pi, sees every item with where it will hang, ticks what they want, and presses **Review and Import**. Decisions arrive *proposed*, for the owner to rule.

So a wave must be:

- **complete on its own**: the owner may read it without your reply (ruling R6, "fully described");
- **exact**: titles and parent names are matched letter for letter (case is ignored);
- **safe to import twice**: an item whose title already exists is recognised and skipped, never duplicated.

Write a wave whenever your work creates, finishes or changes a work item. **Never** put work items, task lists or decision tables in your reply instead: the reply points to the wave.

## 2. Where it goes and what it's called

```
piWaves/<tag>_wave_yyyy_mm_dd_##.pi
```

- `<tag>` is the project's tag, given in SESSION.md as "(tag mdpi)".
- `yyyy_mm_dd` is today's date; `##` is the next free number for that day, starting at `01`. Look in **both** `piWaves/` and `piWaves/imported/` before choosing a number, and compare names ignoring case.
- **Never rewrite a wave that exists.** If a wave was wrong, write a new one with the next number that corrects it (with `pi set` lines). The owner's devices may already hold the old copy.
- Direct prompts typed to you outside the drop box go in one file per day: `piWaves/<tag>_direct_yyyy_mm_dd.pi`.

## 3. The shape of the file

```
# piWave for Markdown Pi: <tag>
# yyyy-mm-dd: piThen/<user>_req_yyyy_mm_dd_##.md (what was asked, in a few words).
# What this wave adds or changes, in two to six lines: which milestone, which plan,
# how many tasks and decisions, and anything the owner must know before importing.
# Plan: plans/<file>.md            (only when the wave goes with a plan document)

pi project "<project title>" "<its short description>"

pi arc "..." "..."
pi piBody field "...|...|string"
...
```

- Lines starting with `#` are comments. The header comment is required: it says where the wave came from and what it does.
- Blank lines separate items; they're for the reader.
- Starting with the project line is recommended: it lets the wave be opened from anywhere, and the project is recognised, not made again.

## 4. The line grammar

There are two kinds of lines: **adds** and **edits**.

### 4.1 Adds: an item, then its fields

```
pi <type> "<title>" "<short description>"
pi piBody field "<name>|<value>|<valueType>"
pi piBody field "<name>|<value>|<valueType>"
```

- The `pi <type>` line starts an item. Every `pi piBody field` line after it, up to the next item, belongs to it.
- `title` names the item; keep it short and unique for its type (a task title is matched across the whole project).
- `short description` (the sd) is one line saying what it is.
- Each field line is `name|value|valueType`, with `|` between the three parts.

### 4.2 Quoting rules (the most common source of errors)

- Every argument is wrapped in **double quotes** `"…"` or **single quotes** `'…'`. There is **no escaping**: the argument ends at the next quote of the same kind.
- So when a value contains double quotes, wrap the whole argument in single quotes, and the other way round:
  ```
  pi piBody field 'document|"See [the plan](plans/x_plan.md)."|json'
  pi piBody field "question|Should the route serve the owner's images?|string"
  ```
- A value can't contain both kinds of quote. Reword it (use “curly quotes” in prose).
- **Never put `|` inside a value.** Use "or", a comma, or a slash.
- **One line per field.** A value can't span lines. Long text is one long line; for a long plan, link to a `plans/` file instead (§5.3).

### 4.3 Value types

| valueType | write the value as | example |
|---|---|---|
| `string` | plain text | `"status\|open\|string"` |
| `text` | plain text (longer prose) | `"purpose\|What it's for.\|text"` |
| `int` | a whole number | `"order\|3\|int"` |
| `float` | a number | `"weight\|0.5\|float"` |
| `bool` | `true` or `false` | `"blocking\|true\|bool"` |
| `list` | a JSON array, in single quotes | `'items\|["first", "second"]\|list'` |
| `json` | any JSON value; a JSON string keeps Markdown links intact | `'document\|"See [the plan](plans/p.md)."\|json'` |

When unsure, use `string`.

## 5. The work types

The levels hang from each other through one **link field**:

```
project
 └─ arc (milestone)          parent = the project's title
     └─ plan                 parent = the milestone's title
         └─ task             parent = the plan's title
 decision                    about  = the title of what it decides (a plan, a milestone, or a project)
```

A link names the title of an item **earlier in the same file**, or of one **already in pies**. An item whose parent can't be found is refused at import. Always write parents before their children.

### 5.1 Project

Usually already exists; name it once at the top so links resolve:

```
pi project "mdpi" "development of Markdown Pi"
```

### 5.2 Milestone: `arc`

| field | type | required | what |
|---|---|---|---|
| `parent` | string | yes | the project's title |
| `acceptance` | string | yes | what makes it done, checkably |
| `order` | int | yes | its place among the milestones (1, 2, 3 …) |
| `status` | string | no | `proposed` (default), `active`, `closed` |

The title starts with its number: `"M3 Sharing"`. The sd says what it delivers.

### 5.3 Plan: `plan`

| field | type | required | what |
|---|---|---|---|
| `parent` | string | yes | the milestone's title |
| `document` | json or string | yes | a paragraph or more saying what it covers and why; or a link to its plan file |
| `status` | string | no | `draft` (default), `ruled`, `done` |

A long plan lives in `plans/<file>.md`; the field points to it:

```
pi piBody field 'document|"See [the plan](plans/mdpi_sharing_plan.md): what it covers and why."|json'
```

### 5.4 Task: `task`

| field | type | required | what |
|---|---|---|---|
| `parent` | string | yes | the plan's title |
| `what` | string | yes | what to do, concretely enough to start without asking |
| `intent` | string | yes | why it matters |
| `status` | string | no | `open` (default), `accepted`, `done`, `dropped` |

Titles start with a verb: `"Add Import Images to the hub's account menu"`.

### 5.5 Decision: `decision`

| field | type | required | what |
|---|---|---|---|
| `about` | string | yes | the title of the plan, milestone or project it decides |
| `question` | string | yes | the question, ending in `?` |
| `options` | string | yes | `(a) … (b) … (c) …`, each a real choice |
| `recommendation` | string | yes | which option and **why**, in a sentence or two |
| `status` | string | no | always `proposed` from you; only the owner rules |

Title: an ID and the subject, `"PI3: Checking an image's signature"`; the sd is the recommended answer in a few words. Never set `ratified`, `declined` or `ruling` yourself unless the owner's request states the ruling, and then copy their words.

### 5.6 Statuses at a glance

| type | statuses, first is the default |
|---|---|
| project | active, paused, retired |
| arc | proposed, active, closed |
| plan | draft, ruled, done |
| task | open, accepted, done, dropped |
| decision | proposed, ratified, declined |

## 6. Edits: changing what's already in pies

To change items that exist, **never** delete and re-add them: history and links would be lost. Use edit lines. Each names its target by **type and title** (or `piID:<uuid>`):

```
pi set task "Title" "field|value|type"
pi set task "Title" "field|value|type" "was|<current value>"
pi rename task "Old title" "New title"
pi move task "Title" "New parent's title"
pi remove task "Title"
pi remove arc "Title" "with everything under it"
```

- `set` changes one field; `title` and `sd` can be set too. Add `"was|<the value now>"` when you know it: if pies has moved on, the line is shown as stale and left unticked instead of overwriting.
- `remove` takes nothing after the title, or exactly `"with everything under it"` for a whole tree.
- In edit lines you may write `milestone` for `arc`.
- Adds and edits can mix in one wave; put adds first when an edit refers to something the wave adds.

Typical edits:

```
pi set task "Write the import test" "status|done|string" "was|accepted"
pi set plan "Pictures as hub pis" "status|ruled|string" "was|draft"
pi set task "Send the ask" "what|Ready: the rulings are in plans/ask.md; the owner pastes it.|string"
```

## 7. A complete example

```
# piWave for Markdown Pi: kitty
# 2026-12-08: piThen/sam_req_2026_12_08_01.md (outline receipts splitting).
# Adds milestone M2 Receipts with one plan, three tasks and one decision (proposed).
# Plan: plans/kitty_receipts_plan.md

pi project "KittySplit" "split shared expenses fairly"

pi arc "M2 Receipts" "Photograph a receipt and split it by line"
pi piBody field "acceptance|A photographed receipt becomes line items that can each be assigned to people, and the totals match the receipt|string"
pi piBody field "order|2|int"
pi piBody field "parent|KittySplit|string"

pi plan "Receipt capture" "Camera to line items"
pi piBody field 'document|"See [the plan](plans/kitty_receipts_plan.md): capture, recognise, correct, assign."|json'
pi piBody field "status|draft|string"
pi piBody field "parent|M2 Receipts|string"

pi decision "R1: Where text recognition runs" "On the device"
pi piBody field "question|Is a receipt read on the device or by a server?|string"
pi piBody field "options|(a) On the device, with the system's text recognition. (b) A server with a hosted model.|string"
pi piBody field "recommendation|(a). Receipts are private, it works offline, and the system's recognition reads printed receipts well.|string"
pi piBody field "status|proposed|string"
pi piBody field "about|Receipt capture|string"

pi task "Capture a receipt photo" "Camera sheet with edge detection"
pi piBody field "what|Add a Scan Receipt button that opens the document camera and returns one cropped image|string"
pi piBody field "intent|Everything after depends on a clean, flat image|string"
pi piBody field "status|open|string"
pi piBody field "parent|Receipt capture|string"

pi task "Turn the photo into line items" "Text recognition to rows"
pi piBody field "what|Read the image's text and parse each line into a description and an amount; keep the total line apart|string"
pi piBody field "intent|Line items are what people split|string"
pi piBody field "status|open|string"
pi piBody field "parent|Receipt capture|string"

pi task "Check the items against the total" "Flag a mismatch"
pi piBody field "what|Sum the line items and compare with the receipt's total; show the difference and let the user correct a line|string"
pi piBody field "intent|A misread digit must not silently change what people owe|string"
pi piBody field "status|open|string"
pi piBody field "parent|Receipt capture|string"
```

## 8. Before you save: the checklist

1. The name is `piWaves/<tag>_wave_<today>_##.pi` with a **new** number (checked in `piWaves/` and `piWaves/imported/`).
2. The header comment says the request it answers and what the wave does.
3. Every item's parent or `about` is written **above** it, or already exists in pies, spelled exactly.
4. No value contains `|`, a line break, or the quote character that wraps it.
5. Every milestone has `acceptance` and `order`; every plan a `document`; every task `what` and `intent`; every decision `question`, `options`, `recommendation` and `status|proposed`.
6. No title is reused for two items of the same type.
7. Changes to existing items use `pi set / rename / move / remove`, never a second add, and carry `was|` when you know the current value.
8. Nothing is marked `done` that you haven't done and tested; nothing is ruled that the owner hasn't ruled.
9. Your reply names the wave's path and says in one line what importing it does.

## 9. Mistakes that get a wave refused

| mistake | what happens | do instead |
|---|---|---|
| `"what\|Use the "Send" button\|string"` | the argument ends at `"Send`; the rest is garbage | wrap in single quotes, or write “Send” |
| a parent named before it's added, or misspelled | "Its parent … isn't in this file or in pies" | add parents first; copy titles exactly |
| a task added again to change it | skipped as "already in pies"; your change is lost | `pi set task "Title" "field\|value\|string"` |
| decisions written as a table in the reply | nothing can be ruled in the app | put them in the wave as `decision` items |
| an old wave edited in place | devices hold different copies; imports conflict | write a new wave with the next number |
| `remove` used to "replace" an item | its history and links are gone | `rename`, `move` or `set` |
| a type that isn't a work type (`note`, `bug`) | "Markdown Pi can't file a …" | use task, plan, arc or decision |
