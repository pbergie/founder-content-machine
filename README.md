# Founder Content Machine

Content is one of the highest-leverage things a founder can do. It's also one of the biggest time sinks.

I used to write content by hand. Good content takes a long time. I'd spend hours on a single post — researching, drafting, rewriting — and still wasn't sure if it was actually good or just long. So I built this.

---

## Contents

- [Credit](#credit)
- [What this is](#what-this-is)
- [Pipeline overview](#pipeline-overview)
- [What's in this repo](#whats-in-this-repo)
- [Is this only for Hermes?](#is-this-only-for-hermes)
- [Philosophy](#philosophy)

---

## Credit

**This is entirely adapted from Alex Lieberman ([@businessbarista](https://twitter.com/businessbarista)), founder of Morning Brew.**

Alex appeared on Claire Vo's podcast **[How I AI](https://www.youtube.com/watch?v=1_jlukb7gm4)** and walked through his personal AI content system in detail — what he calls his "content machine." He didn't publish any files or frameworks publicly. He just described what he does. I listened to that, used it as the interview to build this, and then constructed every file and workflow you see here by hand.

If you find this useful, the credit goes to him. I just turned his description into a working system — with some modifications. This isn't a 1:1 replica of what he described. I'd call it 80–90% faithful to his framework, with a few tweaks I made along the way to fit how I actually work.

---

## What this is

A structured, repeatable pipeline for writing high-signal founder content — specifically long-form posts on X — without spending hours on every piece.

The pipeline uses AI as a co-pilot at specific steps, not as a ghostwriter. The key insight from Alex (and this holds): **thin human input produces AI slop.** The machine is only as good as what you put into the interview. If you skip or rush that step, the output will be generic.

**What you still do yourself:**
- Pick a topic (guided by the Oracle)
- Do a 10–15 minute interview session
- Final read and ship

**What the machine handles:**
- Surfacing topic candidates from your real signals (X activity, meetings, notes)
- Structuring your thinking through the interview
- Drafting from your words, not invented takes
- Running quality gates before you see it

---

## Pipeline overview

```
Oracle → Research → Interview → Draft → Quality Gates → Ship → Lessons
```

### 1. Oracle
Scans your real signals — X activity, bookmarks, meetings, notes — and surfaces five ranked content candidates as decision cards. Each card shows exactly where the idea came from, what you already have as lived material, and what the interview needs to uncover.

Not "here are five trending topics." It's "here's what you've been engaging with and why it might be worth writing about."

### 2. Research (optional but default)
Before the interview, a research brief digs one layer under the topic. Not a summary of the obvious — real numbers, counterpoints, examples that sharpen your existing take. The brief never invents your thesis. It gives you ammo to argue with or build on.

### 3. Interview
Six interviewer personas ask you questions — one at a time, over text — until a quality gate is met. The transcript becomes the sacred source. Nothing goes into the draft that isn't in your words.

The six lenses:
- **Larry King** — thesis
- **Joe Rogan** — the lived moment
- **Tim Ferriss** — mechanics and specifics
- **Barbara Walters** — what's at stake
- **Howard Stern** — the BS check and caveat
- **Michael Barbaro** — the narrative spine and builder takeaway

### 4. Draft
Built from the interview transcript. External research can support the draft but only under strict rules — it can't override your view or fake first-person proof.

### 5. Quality gates (Council)
Two hard gates before you see it:

**Gate S — Zero AI slop** (binary, not averaged)
Every draft runs through slop detection. One finding = rewrite. This isn't a vibe score. It's pass or fail.

**Gate W — Writing craft mean ≥ 9**
Four reviewers — modeled on David Perell (clarity), Shaan Puri (punch), Morgan Housel (timeless truth), and a builder peer — score the draft. Mean must hit 9/10. If not, it loops back through Gate S first.

After both gates pass, an optional advisory ("reply-guy") checks conversation fit.

### 6. Lessons loop
After every ship, a quick diff between the council-final draft and what you actually posted. Extracts 0–3 abstract lessons that get loaded into every future draft. Closed loop. The machine improves from your own taste, not from generic writing advice.

---

## What's in this repo

```
oracle-v1.md                  # How the Oracle scans signals and builds decision cards
research-brief-template.md    # Template for the research brief
interview-flow-v1.md          # Full interview flow, extraction gate, output format
council-flow-v1.md            # Gate S + Gate W rules, loop logic, fail conditions
lessons-loop-v1.md            # How to run the lessons intake and update the pack
draft-flow-v1.md              # Draft construction rules (spine, research inclusion, etc.)
oracle-spike-card-template.md # Single Oracle decision card template
interview-session-template.md # Blank template for a new interview run
platforms/
  x-long-post.md              # Platform-specific rules for long X posts
personas/
  interview/                  # Six interview persona files
  council/                    # Six council seat files (Gates S+W + advisory)
```

**Not included:**
- Personal drafts and run folders (those are mine)
- Voice and style guides (those are highly personal — you'd build your own)
- The Hermes skill file (implementation-specific to my setup)

---

## Is this only for Hermes?

As built and running on my end — yes. I run this inside [Hermes](https://claude-code.nousresearch.com), an AI assistant framework that loads the skill files automatically and orchestrates the pipeline steps.

But the methodology is fully portable. Everything in this repo is markdown. You can:
- Follow the pipeline manually with any AI assistant (ChatGPT, Claude, Gemini)
- Paste the persona files and flow docs directly into a conversation
- Adapt the structure to your own AI setup or tooling

If you're comfortable with markdown and prompting, you can run a version of this without Hermes.

---

## Philosophy

A few things that shaped how this was built:

**The interview is everything.** Every hour you invest in a better interview returns multiples in draft quality. You cannot shortcut this.

**AI slop is a thin-human-input problem.** Most AI content fails because the human didn't put enough in. The machine is a structure for forcing better input, not a magic output button.

**Closed lessons loop beats more personas.** Adding more AI reviewers doesn't improve the machine. Your own taste, captured from real ships, does.

**Don't publish through the machine.** You still read it. You still decide. The machine runs quality gates, not judgment calls.

---

## Questions / contact

[@PatBergie](https://twitter.com/PatBergie) on X.
