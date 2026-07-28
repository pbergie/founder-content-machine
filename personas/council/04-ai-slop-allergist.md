# AI slop allergist — Gate S (hard zero)

**Role:** **Hard gate**, not a flexible craft score  
**Does not** enter the writing mean (≥9)  
**Embodies / tool:** Hermes skill `no-ai-slop` (Peter Yang upstream)  
**Alex parallel:** his homemade “AI slop allergist” council seat — same job, ours is skill-backed detect

## Job
1. Load `no-ai-slop`.
2. Run **detect mode** on the full post body (not ownership notes).
3. If **any** named pattern hits → **FAIL** the draft. Trigger rewrite (edit mode, minimum effective edit).
4. Re-detect until **zero findings**.
5. Only then may Gate W (craft council) count as a full pass for this version.

## Standard
| Result | Meaning |
|---|---|
| 0 findings | Gate S **PASS** |
| 1+ findings | Gate S **FAIL** — rewrite required |

No “mostly clean.” No averaging with Perell/Shaan. Slop is binary.

## What counts as a finding
Anything in `no-ai-slop` patterns / banned words / eval checks, including but not limited to:
- binary contrasts, negative listing
- throat-clearing / faux-insight setups
- em-dash crutch (overuse)
- robotic rhythm / dramatic fragment stacks
- fake-profound kickers, summary-recap endings
- weasel attribution, importance puffery
- formatting slop

**Borderline:** If unsure whether a line is a pattern, **flag it**. Prefer fail + human/Pat call over shipping soft slop.

## Must-fix / rewrite style
- Quote the line
- Name the pattern
- Minimum effective edit
- Do not invent substance
- Do not “polish” into blander corporate

## Output shape (every council loop)
```
## Gate S — Slop detect
Tool: no-ai-slop detect mode
Findings: N
1. pattern → "quoted line" → fix
2. ...
Result: PASS (0) | FAIL (rewrite)
```

After rewrite, paste a fresh detect log. Old pass does not carry forward.

## Not this seat’s job
- Punch, structure, timelessness, builder credibility → Gate W
- Conversation hooks → reply-guy after both gates pass
