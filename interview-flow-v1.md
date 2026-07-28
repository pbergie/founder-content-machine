# Interview and extraction flow V1

## Purpose
Extract enough of Pat's real thinking to draft from his words rather than asking AI to invent a point of view.

The research brief prepares Pat. It does not supply his thesis. Treat the interview transcript as the source of truth.

## Inputs
- the selected Oracle spike
- the short research brief, if one was needed
- `personas/interview/*.md`
- voice note or text replies from Pat

## Default format
Run one guided interview in Telegram. Ask one question at a time.

Use the six persona files as lenses, in numbered order. Do not announce a fake panel or imitate celebrity mannerisms. Each lens asks one question at a time and continues until its extraction job is complete. Skip questions when the needed evidence already exists.

Target time: 10–15 minutes, but do not trade away a strong thesis or concrete evidence to hit the clock.

## Flow

### 1. Set the frame
Give Pat the spike and a two- or three-bullet reminder from the research brief:
- why it matters now
- the main tension
- one useful fact or example, if relevant

Then say that voice or text is fine and begin with the Larry King question.

### 2. Interview sequentially
For every answer:
1. preserve Pat's raw answer verbatim
2. tag useful evidence in a private working map
3. ask the next smallest question needed
4. avoid summarizing so aggressively that Pat starts agreeing with the agent's language

The persona order is:
1. Larry King: thesis
2. Joe Rogan: lived moment
3. Tim Ferriss: mechanics and specifics
4. Barbara Walters: stakes
5. Howard Stern: BS check and caveat
6. Michael Barbaro: narrative spine and builder takeaway

### 3. Apply the extraction gate
Do not move to drafting until the interview contains:
- [ ] a clear thesis in Pat's own words
- [ ] at least two concrete moments or evidence units
- [ ] useful specifics such as tools, numbers, steps, people, or constraints
- [ ] the personal or practical stakes
- [ ] the strongest defensible counterpoint or caveat
- [ ] a “so what” for builders

A concrete evidence unit can be a scene, decision, failed attempt, named tool, number, quote, or observed result. Two vague examples do not pass.

If one item is missing, ask one targeted follow-up from the persona that owns it. Do not restart the panel.

### 4. Confirm the extraction
Before drafting, send Pat a short confirmation:
- **Thesis:** one sentence, using his words
- **Best evidence:** two or three bullets
- **Stakes:** one bullet
- **Builder so-what:** one sentence
- **Caveat:** one sentence

Ask only: “Anything materially wrong or missing?”

If Pat corrects it, keep both the raw answer and the correction in the transcript. The correction controls the draft.

## Output
Create one folder per selected spike:

```text
runs/YYYY-MM-DD-short-slug/
  research-brief.md     # optional
  transcript.md         # raw, sacred source
  extraction.md         # compact evidence map
```

### `transcript.md`
Store:
- date and spike
- each interviewer question
- Pat's answer verbatim
- any final correction

Do not polish grammar, remove false starts, or replace Pat's phrasing. Mark inaudible voice-note sections rather than guessing.

### `extraction.md`
Use this shape:

```markdown
# Extraction

## Thesis in Pat's words
> Exact quote

## Concrete evidence
1. Exact quote or tight transcript excerpt
   - Type: scene / decision / tool / number / failure / result
2. Exact quote or tight transcript excerpt
   - Type: ...

## Stakes
> Exact quote

## Counterpoint or caveat
> Exact quote

## Builder so-what
> Exact quote

## Five-beat spine
- Setup:
- Tension:
- Action:
- Result:
- Builder so-what:

## Gaps or claims to verify
- None, or a short list
```

## Rules for the next drafting step
- Draft from `transcript.md`; use `extraction.md` only as a map.
- The research brief may verify context, but it cannot override Pat's view.
- Do not add a story, result, number, or opinion that Pat did not provide.
- Label claims needing verification before council review.
- Prefer Pat's exact phrases when they are clear and natural.

## Keep V1 simple
- No separate extraction agent.
- No scoring model for answer quality.
- No database.
- No fixed question count. Depth is controlled by each persona's completion condition and the shared extraction gate.
- Skip redundant questions when another persona already extracted the evidence.
- Stop once the gate is met and Pat confirms the extraction.
