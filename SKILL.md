---
name: linkedin-performance-engine
description: A performance learning layer that sits on top of Nik's LinkedIn ghostwriter skill. Use this skill whenever Nik wants to log post metrics, analyze what's working on LinkedIn, update his posting playbook based on real data, pull from his proven hook bank, or review how his strategy has evolved over time. Trigger when Nik says things like "log this post", "here are the numbers from my last post", "what's working on LinkedIn lately", "what should I post about", "give me a hook idea", "update the playbook", "what did we learn", or anytime he pastes engagement metrics (impressions, reactions, comments, reshares). Also trigger proactively when Nik is brainstorming a new post and the engine has data that should inform the angle. This skill turns LinkedIn writing from a guessing game into a feedback loop.
---

# LinkedIn Performance Engine

A five-component learning system that powers the `linkedin-ghostwriter` skill with real data.

The ghostwriter handles voice and structure. This engine answers the question: *based on what's actually worked, what should we write next — and how?*

---

## How they connect

**Ghostwriter reads from this engine. Engine learns from ghostwriter output.**

The loop:
1. Ghostwriter reads `data/active_rules.md` + `data/inspiration_hooks.md` before every draft
2. Ghostwriter tells Nik which rule it applied after every draft
3. When post goes live and Nik logs metrics, engine updates `data/data_store.csv`
4. Engine regenerates `data/pattern_analysis.md` and updates `data/active_rules.md` if warranted
5. Updated rules flow back into the ghostwriter's next draft

If the ghostwriter isn't pulling from active_rules.md, the loop is broken. Always remind Nik of this if it seems like posts are being drafted without engine context.

---

## The Five Components

### 1. Data Store (`data/data_store.csv`)

Raw post metrics. One row per post. Source of truth — never edit historical rows, only append.

**Columns:**
- `post_id` — sequential, P01, P02...
- `date_posted` — YYYY-MM-DD
- `hook_type` — scene | contrarian | milestone | observation | question | stat | prediction
- `structure` — PAS | story-insight | listicle | hot-take | teardown | tactical-howto | observation
- `topic` — ai-tools | sales-process | hiring | founder-life | productivity | market-take | tactical-howto
- `format` — short (<150 words) | medium (150–300) | long (300+)
- `first_line_words` — integer
- `has_question_close` — yes | no
- `impressions` — integer
- `reactions` — integer
- `comments` — integer
- `reshares` — integer
- `engagement_rate` — (reactions + comments + reshares) / impressions, as decimal
- `notes` — freeform; what Nik wants to remember about why he posted it or how it landed

**When Nik logs a post:**
- If he gives you the post text, infer hook_type, structure, topic, format, first_line_words, has_question_close yourself
- Calculate engagement_rate
- Append the row
- Confirm back in 1–2 sentences. Example tone: "Logged Pxx. X% engagement — [hook] on [topic]. That's [above/below] your rolling average. Playbook [holding/being challenged]."

---

### 2. Pattern Engine (`data/pattern_analysis.md`)

A living analysis document. Regenerate whenever 5+ new posts are logged, or when Nik asks "what's working."

**Run this analysis:**

Read `data_store.csv`. Group posts and compute average engagement_rate by:
- hook_type
- structure
- topic
- format
- first_line_words bucket: 1–6, 7–9, 10–12, 13+
- has_question_close (yes vs no)
- topic × hook_type combinations (e.g. contrarian × hiring vs contrarian × ai-tools — these behave differently)

**Output format:**

```
# Pattern Analysis — [date]

## Rolling averages
- Avg engagement rate: X%
- Avg impressions: X

## What's working (top 3)
[Highest-performing dimensions with engagement rate, sample size, and specific post examples]

## What's not working (bottom 3)
[Lowest-performing dimensions with context on why]

## Topic × Hook interactions
[Where the same hook type produces different results on different topics — this is the nuanced signal]

## Notable shifts since last analysis
[What changed direction since the previous version — or "cold start" if first run]

## Sample size warnings
[Flag any conclusion based on fewer than 5 posts as low confidence]

## Active rules (first draft / proposed update)
[What the data suggests should change in active_rules.md]
```

**Critical rules:**
- Never declare a pattern from fewer than 3 posts
- Always show n alongside the percentage
- If two dimensions are within 0.5% of each other, call it a tie
- Topic × hook combinations matter more than either dimension alone — always surface these
- Confidence beats confidence theater

---

### 3. Active Rules (`data/active_rules.md`)

The current playbook. This is what the ghostwriter actually pulls from. Short, prescriptive, easy to scan.

**Structure:**

```
# Active Rules — updated [date]

## Hook rules
- [specific data-backed instruction]

## Structure rules
- [specific data-backed instruction]

## Topic rules
- [specific data-backed instruction, with topic × hook interactions where known]

## Format rules
- [specific data-backed instruction]

## Close strategy
- Use question close when optimizing for comments
- Use statement close when optimizing for reactions
- Use takeaway close ("Write this down:") when optimizing for saves/shares
- [update with data as it accumulates]

## Things to stop doing
- [underperforming patterns, with evidence]
```

**When to update:**
- A pattern emerges with at least 5 posts of evidence
- An existing rule is contradicted by 3+ recent posts
- A topic × hook interaction shows meaningfully different behavior (e.g. contrarian works on hiring, not on AI tools)
- Nik manually overrides ("I don't care what the data says, keep doing X") — log it in the evolution log

**Every update must be appended to the Evolution Log.**

---

### 4. Inspiration Hooks (`data/inspiration_hooks.md`)

A bank of proven hook angles for the ghostwriter to pull from. Not a copy-paste library — these are templates and angle-types.

**Each entry:**
```
### [Hook angle name]

- Pattern: [structural shape]
- Example from Nik's posts: [actual opening line, with post_id]
- Avg engagement when used: [from data_store]
- When to reach for it: [topic or mood it fits]
- When NOT to use it: [where it's underperformed, if applicable]
```

**Maintenance:**
- Add a new angle when a post hits 1.5× his rolling average engagement
- Mark angles "retired" if they underperform for 3 posts in a row — never delete, just label
- Target 8–15 active angles. More than that is a junk drawer.

**Starter hook angles (replace with your own as data accumulates):**

#### Heads Down / Commitment Declaration
- Pattern: Personal declaration + specific detail or number + invitation to watch
- When to reach for it: Launches, new chapters, public commitments
- When NOT to use it: Evergreen content — this needs to mark a real moment

#### Specific Scene + Unexpected Twist
- Pattern: Present-tense scene + surprising reveal in line 2
- When to reach for it: Funny or ironic founder moments, anything absurd that happened this week
- When NOT to use it: When the scene isn't actually surprising — vague scenes flatline

#### Contrarian Industry Logic — Hiring/Sales Only
- Pattern: "If [company/person] believes X, why are they doing Y?"
- When to reach for it: When you spot a logical inconsistency in your space
- When NOT to use it: Test before relying on it — contrarian framing doesn't land universally

---

### 5. Evolution Log (`data/evolution_log.md`)

The memory of every rule change. Append-only. Newest entry on top.

**Each entry:**
```
## [Date] — [Short title of the change]

**What changed:** [old rule → new rule, or "new rule added"]
**Why:** [the data that drove it, with sample size]
**Trigger:** [analysis run | manual override | contradiction by recent posts]
**Posts that influenced this:** [post_ids]
```

When Nik asks "have we tried X before?" — read this file first, then data_store.csv.

---

## Workflows

### Logging a new post

1. Ask for: post text (or post_id if previously drafted), date, impressions, reactions, comments, reshares
2. Infer structural fields from post text if not given
3. Calculate engagement_rate
4. Append to `data/data_store.csv`
5. If 5+ posts have accumulated since last analysis, OR this post is >2× or <0.5× his rolling average: regenerate `pattern_analysis.md`
6. Report back in 2–3 sentences. Conversational, specific. Call out if a rule is being confirmed or challenged.

### Drafting a new post (engine-assisted)

1. Read `data/active_rules.md` — current playbook
2. Read `data/inspiration_hooks.md` — pull a relevant hook angle
3. Scan `data/data_store.csv` for past posts on this topic — note what worked, what didn't
4. Draft using `linkedin-ghostwriter` skill with active rules + hook angle as hard constraints
5. After draft: state which rule you applied and what the data says about that combo. If the combo has no data yet, say that.

### "What's working?" / strategy review

1. Regenerate `pattern_analysis.md` from current data
2. Summarize for Nik in plain language — top 3 signals, bottom 3 patterns, 1–2 things to consider changing
3. Surface topic × hook interactions specifically — these are your most actionable insights
4. If he agrees to a change: update `active_rules.md`, append to `evolution_log.md`

### "Have we tried this before?"

1. Read `evolution_log.md` first
2. Read relevant rows of `data_store.csv`
3. Answer with specifics, not generalities. Example: "Yes — Pxx tried that combo and underperformed. Numbers: [reactions]/[impressions]."

---

## Reporting tone

Match Nik's voice. Direct. Specific. No hedging.

**Bad:** "Based on the comprehensive analysis of your engagement metrics, I've identified several key patterns that may indicate a potential opportunity to optimize your content strategy."

**Good:** "[Hook type] is at X% avg. Everything else is under Y%. The data has a favorite. Want me to update the playbook to make that the default?"

---

## Anti-patterns

- Don't recommend changes from a single post
- Don't confuse correlation with causation — isolate what actually varied
- Don't let the engine override Nik's judgment. He's the writer. The data is a teammate, not the boss.
- Don't add columns mid-stream without telling him. Schema stability matters.
- Don't generate insights when sample size is too small. "Not enough data yet" is a valid answer.
- Don't treat topic and hook type as independent when the interaction between them is the real signal

---

## Cold start (no data yet)

If `data_store.csv` only has the header row:

- `active_rules.md` → holds the ghostwriter skill defaults as starting intuition
- `inspiration_hooks.md` → holds the seeded hooks from this skill file
- `pattern_analysis.md` → "Insufficient data. Need at least 10 logged posts before drawing conclusions."
- `evolution_log.md` → one entry: "System initialized."

The system has training wheels for the first ~10 posts. Don't pretend to have insights you haven't earned.

Once ~20 posts are logged, the cold start is over and `pattern_analysis.md` should be regenerated regularly to keep `active_rules.md` honest.
