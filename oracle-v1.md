# Oracle V1

## Purpose
Find the best content spikes for the creator machine with the least possible complexity.

Oracle V1 is not a product. It is a simple internal decision layer that tells us:
- what is interesting right now
- what is worth researching
- what is worth interviewing Pat on
- what should be ignored for now

## Core principle
Prefer real signal over broad collection.

The Oracle should look at a small number of high-signal inputs and output a short ranked list of candidate topics.

## Inputs
### 1) X public activity
Use the X MCP-connected Hermes instance to inspect:
- timeline
- replies
- bookmarks
- likes
- mentions
- public posts from followed accounts
- searches around current topics

What we want from X:
- who Pat is replying to
- what Pat is bookmarking/engaging with
- what topics keep showing up in his orbit
- what kinds of posts he is currently amplifying or arguing with

### 2) Seed follow list
A curated list of accounts Pat actively reads or would quote/build from.

Use the seed list as an anchor, not a complete social graph.

### 3) Fathom meetings
Use meetings as lived-material input, especially:
- repeated pains
- recurring product ideas
- customer language
- strong opinions Pat expresses in conversation

### 4) Pat’s own weekly sparks
A few bullets from Pat when something feels important, surprising, annoying, or exciting.

This keeps Oracle from relying only on passive signal.

## What Oracle V1 should output
A short ranked set of **decision cards**, not abstract topic names.

Every promoted spike must show:
- **Working topic** — a plain label, not a finished hook
- **Where it came from** — exact X posts, meeting links, or Pat spark
- **Source context** — what was happening in those sources
- **Why Oracle noticed** — repetition, disagreement, lived story, or cross-source pattern
- **Possible content idea** — explicitly labeled as an Oracle hypothesis, not Pat's thesis
- **Lived material already available** — scenes, numbers, decisions, tools, or quotes
- **Why a reader might care** — the potential payoff
- **What is still missing** — questions the research brief or interview must answer
- **Score and confidence** — with a short rationale
- **Recommended next step** — hold, light research, full research, or interview

Default output:
- five fully developed decision cards
- source links on every card
- the full decision cards presented directly to Pat in the conversation, not compressed into a headline shortlist or hidden behind a file path

### Scanability limits
Each full card should take roughly 150–250 words and use this compact shape:
1. **Possible idea** — one or two sentences, labeled as an Oracle hypothesis
2. **Source and context** — two or three linked bullets
3. **Why it surfaced** — one short paragraph
4. **What we already have** — up to five concrete bullets
5. **What the interview must uncover** — up to four questions
6. **Score / confidence / next step** — one compact line

Do not turn cards into mini essays. Do not omit the evidence trail. Optimize for comparing five options on a phone screen.

### Diversity pass
Do not return five variations of the same conversation. After scoring and merging duplicates, select across distinct lanes and story shapes when the evidence supports them.

Aim for a useful mix of:
- **builder experiment** — something Pat tried, built, measured, or broke
- **founder/product judgment** — a decision, tradeoff, or customer insight
- **external tension** — a claim Pat agrees or disagrees with
- **personal/life-in-the-loop** — a real constraint or scene that changes the lesson
- **emerging observation** — a pattern Pat is noticing but has not fully resolved

Also vary the source mix across Pat's posts/replies, bookmarks or outside posts, Fathom, and Pat-supplied sparks. These are selection guides, not quotas: never promote a weak topic merely to fill a lane.

Guardrails:
- merge candidates that share the same core thesis
- normally include no more than two cards from one narrow topic cluster
- keep direct Rovo cards to at most one of five by default; a second requires unusually strong non-promotional evidence
- label a lower-scoring card included for breadth rather than pretending it outranked stronger evidence

The saved Markdown run is the durable copy. It does not replace presenting the decision context in chat.

If the Oracle cannot explain where an idea came from and what the interview could unlock, it should not promote it.

## Ranking rubric
Score each candidate 1-5 on:
- **relevance** — does this fit Pat’s current lane?
- **timeliness** — is this worth discussing now?
- **signal strength** — do we have evidence from X/Fathom/Pat?
- **lived evidence** — does Pat have a scene, decision, result, number, or firsthand opinion?
- **reader payoff** — could this help a builder see or do something differently?

Track **Rovo relevance and promo risk separately**. Rovo fit is not a scoring bonus because that would bias a personal founder account toward company content. Apply the ambient topic-mix limit after ranking.

### Simple rule
If a topic scores high on only one axis, do not promote it yet.
If it scores well across multiple axes, move it forward.

A high score does not replace the decision card. Pat should be able to understand the source, context, possible idea, and missing evidence without opening every link.

## Oracle V1 workflow
1. Pull X signals from Pat’s public activity
2. Pull Fathom signals from recent calls
3. Add Pat’s own weekly sparks
4. Merge duplicates and similar themes
5. Score candidates with the rubric
6. Apply the diversity pass and build five full decision cards
7. Pat picks one
8. Research brief starts

## What counts as strong signal
- repeated engagement with a topic on X
- bookmarks or likes from relevant posts
- replies that show curiosity, disagreement, or enthusiasm
- repeated mentions in Fathom
- something Pat explicitly says is important

## What does not count as enough signal
- one random post
- pure trend-chasing
- vague “AI is cool” topics
- topics with no lived connection
- topics that are only useful for vanity content

## Default stance
Keep Rovo ambient.

Oracle should not over-optimize for Rovo content. Rovo should show up naturally when it is genuinely relevant, but the creator machine remains broader:
- founder/operator
- product/builder
- AI workflow
- lessons from building

## V1 implementation choice
Do this inside Hermes first.

No app, no dashboard, no database.
Just:
- Hermes
- X MCP
- Fathom
- markdown files
- a repeatable prompt

## First prompt shape
"Use recent X, Fathom, and Pat-supplied signals to propose five distinct content spikes. Merge duplicates, then apply the diversity pass so the options span different lanes or story shapes when the evidence supports it. For each, show the exact sources, explain the source context, why the pattern was promoted, the possible content idea as a hypothesis, lived material already available, reader payoff, and what the interview still needs to uncover. Score relevance, timeliness, signal strength, lived evidence, and reader payoff. Track Rovo relevance and promo risk separately. Keep each card to roughly 150–250 words and do not return abstract headlines without their evidence trail."

## Next file after this
- research-brief-template.md

