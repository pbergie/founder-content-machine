# Draft flow V1

## Purpose
Turn a confirmed interview (+ research pack) into **one long X post** in Pat’s voice.

## Inputs (required)
- `runs/.../transcript.md` (sacred for judgment / lived experience)
- `runs/.../extraction.md`
- `runs/.../research-brief.md` (deep pack by default)
- `style-guide.md`
- `voice-guide.md`
- `content-lessons.md`
- `platforms/x-long-post.md` for X long posts
- run README constraints

## Preconditions
- Extraction gate passed
- Pat confirmed extraction (or corrections applied)
- No drafting if thesis still missing
- Research depth: Deep unless Light was explicit

---

## Ownership model (critical)

| Content | Source rule |
|---|---|
| Thesis, recommendations, “I do X,” personal stories, lived results | **Interview only** |
| Supporting data, mechanisms, external examples, industry numbers | **Research OK** if inclusion test passes |
| Anything that implies Pat lived/measured it | **Interview only** — never borrow research into fake personal proof |

**Conflict:** Interview judgment wins unless Pat explicitly updates his take.

---

## Research in the draft (allowed)

Pat does **not** need to have spoken a research fact in the interview for it to appear — **if** it makes the post stronger.

### Inclusion test (must pass **2 of 3**)
1. Makes the claim clearer or more concrete  
2. Increases credibility for a skeptical builder  
3. Creates punch (surprise, contrast, stakes)  

If it’s only “related” or “interesting,” cut.

### Density cap
- Default **2–4 external proof units** per post  
- More only if interview is light on specifics and the post still needs ballast  
- **One job per fact** — each supports a specific beat in Pat’s argument  
- **Deletion test:** remove it; if nothing meaningful changes, it doesn’t belong  

### Confidence
- From research brief: `high` / `medium` / `low`
- **Low:** never ship  
- **Medium:** soften, attribute, or get Pat okay at final read  
- **High:** may ship as normal context if inclusion test passes  

### Voice / authority guards
- **Spine first from interview:** thesis → rule → caveat → closer; research only slots under those beats  
- **Substance ratio:** majority of beats = Pat judgment/experience/rules; research is rebar, not the building  
- **No false first person** on external facts  
- Prefer concrete attribution when load-bearing (“a sleep study…”, “public box office figures…”) — ban “studies show”  
- Working notes tag every unit: `lived` | `judgment` | `external` | `inferred` (`inferred` = prefer cut)  

### Final veto
Pat can cut any research line at final read for any reason.

---

## Process
1. Re-read extraction + full transcript + research brief.  
2. Load `voice-guide.md` + **`content-lessons.md` (full checklist L06–L15)**.  
3. Load `style-guide.md` + `platforms/x-long-post.md`.  
4. Build **spine from interview only**. Note **usual default** (how Pat actually works), not only a max rule.  
5. Slot up to 2–4 external proofs that pass inclusion test; tag ownership; write research in **builder voice**.  
6. Draft **one continuous long X post** (X chassis):
   - Open: social prompt people already feel → Pat’s stance (not bait)
   - Body: I-voice findings; one beat per idea; unfinished/timed concretes; blunt human-job lines where needed
   - Builder lexicon + spoken roughness OK
   - Calm counter if reacting to hype
   - Close: do-this + sticky line (no recap)
7. Prefer Pat’s phrases; allow mouthfeel; don’t sand into essay voice.  
8. **Length pass:** cut encore grafs / loops (bias shorter if restating).  
9. List at bottom: ownership map + external sources + confidence.  
10. Self-check against `content-lessons.md` pre-draft checklist.  
11. Run **no-ai-slop detect** (must be 0 findings before council treats Gate S clean).  
12. Save `runs/.../draft-v1.md`.  
13. **Hand off to council before Pat reads** (Gate S then Gate W).

## Output shape
```markdown
# Draft vN — {slug}

**Status:** draft / in council / council-final
**Sources:** interview spine + research support (tagged)

---

{post body}

---

## Ownership map
- lived: …
- judgment: …
- external: … | source | confidence | inclusion reason

## Ungrounded check
- None (or list cuts)

## Notes for council
- thin? essay-drift? false authority?
```

## Rules
- Do not invent lived stories, numbers, or results for Pat  
- Do not turn the research brief into the post  
- Do not use thread chrome  
- Do not soft-pitch Rovo  
- If interview is thin on take, ask follow-up — do not wallpaper with research  

## Handoff
→ Writers council **before** Pat reads  
→ Pat sees council-final only (or stuck report)  
→ Optional reply-guy memo after pass  
→ After ship: lessons loop  
