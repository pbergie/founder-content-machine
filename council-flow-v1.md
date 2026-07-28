# Council flow V1

## Purpose
Pressure-test and revise the draft until it is sharp, grounded, and **zero AI slop** — without inventing lived facts. Then give Pat an optional conversation-fit memo.

## Inputs
- `runs/.../draft-vN.md` (with ownership map)
- `runs/.../transcript.md` + `extraction.md` + `research-brief.md`
- `personas/council/*.md`
- `style-guide.md`, `voice-guide.md`, `platforms/x-long-post.md`, `content-lessons.md`
- **`no-ai-slop` skill** (required for Gate S)

## Two gates (different standards)

| Gate | Who | Standard | Flexible? |
|---|---|---|---|
| **Gate S — Slop** | AI slop allergist only | **Zero** named slop findings | **No. Binary.** |
| **Gate W — Writing** | Perell, Shaan, Housel, Builder peer | Mean **≥ 9** | Yes — craft judgment |

**Pass council only if both gates pass.**  
Slop is not averaged into the writing mean. A beautiful 9.5 with one slop pattern still fails.

## Seats

### Gate S (hard gate — run first every loop)
| File | Tool | Job |
|---|---|---|
| `04-ai-slop-allergist.md` | `no-ai-slop` **detect mode** | List every pattern hit; if any → fail + rewrite |

### Gate W (craft scorers — mean ≥ 9)
| # | File | Embodies | Job |
|---|---|---|---|
| 1 | `01-david-perell.md` | David Perell | Clarity / structure |
| 2 | `02-shaan-puri.md` | Shaan Puri | Punch / first screen |
| 3 | `03-morgan-housel.md` | Morgan Housel | Timeless truth |
| 4 | `05-builder-peer.md` | @swyx (fallback @patio11) | Operator credibility |

### Advisory only (after both gates pass)
| File | Embodies | Job |
|---|---|---|
| `06-reply-guy.md` | @paulg | Conversation fit memo — does not affect gates |

## Extra fail conditions (Gate W watches)
- **Thin:** attitude without concrete
- **Essay-drift:** research explainer ate Pat’s spine
- **False authority:** external fact as lived proof
- **Stuffing:** external facts that fail inclusion/deletion test
- **Low-confidence external:** must cut

## Process

### Loop (max 3 full cycles)
1. **Gate S — detect**  
   Load `no-ai-slop`. Run **detect mode** (not vibe score).  
   Output: numbered findings = pattern name → quoted line → short fix.  
   - Findings **≥ 1** → **FAIL**. Rewrite with minimum effective edits (edit mode). Save new draft version. Return to step 1.  
   - Findings **= 0** → Gate S pass. Continue.
2. **Gate W — score**  
   Four craft seats only. Each: 1–10 + must-fix.  
   Mean = average of four.  
   - Mean **&lt; 9** → revise from must-fixes (without introducing slop). Back to step 1 (re-run Gate S after every rewrite).  
   - Mean **≥ 9** and Gate S still clean → **PASS**.
3. After 3 cycles still failing either gate → escalate to Pat with stuck report (slop list and/or craft blockers).
4. Save `draft-vN.md` + `council-report.md` including full Gate S detect log.

### After pass
1. Reply-guy advisory memo only.  
2. Pat final read (veto anything).  
3. Ship → lessons loop.

## Hard rules
- Gate S never “scores 8/10 slop.” It’s **zero or rewrite**.
- Cannot add **lived** claims absent from transcript
- External support only if already justified in draft/brief
- Prefer cutting over decorating
- You still final-read before post

## Handoff
→ Pat final read (+ optional reply-guy layers) → post → lessons loop
