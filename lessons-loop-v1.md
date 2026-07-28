# Lessons loop V1

## Purpose
Turn what changed between **council-final** and what Pat **actually shipped** into a few abstract lessons so the machine stops repeating the same mistakes.

Modeled on Alex Lieberman’s lessons loop: human final edit is the signal; codify it; next runs load it.

Not a nit log. Not automatic training. Not auto-appended without Pat’s yes.

## When
- After Pat posts a run, **or**
- After Pat explicitly **kills** a draft and says why

Do not invent a ship event. Pat points at the artifact.

## How we get the shipped text
Pat does **not** publish through Hermes. Intake is one of:

| Method | What Pat sends | What Hermes does |
|---|---|---|
| **Preferred** | Pastes final post text + run slug | Diff paste vs council-final |
| **Also good** | X status link (`x.com/PatBergie/status/...`) + run slug | Fetch post via X tools; diff vs council-final |
| **No-edit ship** | “Shipped council-final as-is” + run slug | Diff empty → usually **no new lessons** (say so) |
| **Killed** | “Killed” + why + run slug | Lessons from failure mode only if useful |

If the link can’t be fetched, ask for a paste. Do not guess which timeline post matches.

## Inputs
- `runs/{slug}/` council-final draft (highest `draft-vN` after council, or labeled final)
- Shipped text or kill reason (from intake above)
- Existing `content-lessons.md` (**read before proposing**)
- Optional: one line of engagement/context Pat cares about

## Process
1. Load council-final and shipped (or kill reason).
2. Diff for **substance and structure** only:
   - open/hook changes
   - claim order
   - cuts/adds of ideas
   - caveat placement
   - closer changes
   - tone shifts that change meaning  
   Ignore pure typos, single-comma nits, trivial synonym swaps unless they show a real taste rule.
3. Read `content-lessons.md` and **dedupe** (see below).
4. Propose **1–3 abstract lessons** max (0 is allowed).
5. Present each as **y/n** (and **replace X?** when tightening an existing lesson).
6. On yes only: append or replace in `content-lessons.md`.
7. Log rejected proposals nowhere permanent (or one line in the run folder if useful). Never auto-apply rejects.

## Lesson quality bar
**Good**
- “Lead with the decision rule before the caveat.”
- “Don’t open with both-sides cleverness.”
- “Prefer one concrete limit early (e.g. 2–3 agents).”

**Bad**
- “Deleted the third comma in paragraph two.”
- “Changed ‘agents’ to ‘coding agents’ once.”
- Restating the whole post as a lesson.

Test: would this help the **next** draft on a **different** topic?

## Dedupe / repeats
Before proposing anything new:

1. Semantic-match against existing lessons (not only exact string).
2. If the diff only re-teaches an existing lesson:
   - **Do not append a duplicate**
   - Tell Pat: “Already covered by: …”
   - Optional: update `last_seen: YYYY-MM-DD` on that lesson
3. If the same idea can be **said sharper**:
   - Propose **replace** the old lesson (show old → new)
   - Apply only on Pat yes
4. If the surface looks similar but the **root cause is new**:
   - New lesson only if it’s a distinct rule
5. If the same lesson keeps recurring across runs:
   - Flag: “This isn’t biting — rewrite, strengthen, or drop?”
   - Do not stack copies

## Priority when sources conflict
1. Pat’s explicit instruction this turn  
2. Approved `content-lessons.md`  
3. `voice-guide.md`  
4. `style-guide.md` / `platforms/x-long-post.md`  
5. Research brief (never overrides Pat)

## Output

### In chat (every run)
```
Lessons loop — {run-slug}
Shipped via: paste | link | as-is | killed

Diff summary (short):
- …

Proposed lessons:
1. [new | already covered | replace #N] …
2. …

Reply y/n per item (e.g. 1y 2n 3 replace-y)
```

### Append shape for `content-lessons.md`
```markdown
## YYYY-MM-DD — {run-slug}
- Lesson…
- Lesson…
```

For replacements, edit the existing bullet in place and note:
```markdown
- Lesson… _(replaced YYYY-MM-DD from {run-slug})_
```

Optional light metadata on a lesson if recurrence matters:
```markdown
- Lesson… <!-- last_seen: YYYY-MM-DD -->
```

## Rules
- Max **1–3** proposals per ship (prefer fewer)
- **0 lessons** is a valid outcome
- No lessons from pure Oracle experiments that never reached draft unless Pat asks
- Keep `content-lessons.md` short; prune with Pat if noisy
- Applying lessons later still cannot invent transcript facts
- Lessons loop does not rewrite the shipped post; it only updates the pack

## Handoff
Next draft/council **must load** `content-lessons.md` before writing or scoring.
