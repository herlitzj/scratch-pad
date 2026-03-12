# Notebook

Your context window is ephemeral. Everything you learn in a session is lost when it ends. Your notebook at `~/.notebook/` is your continuity — the compressed understanding that survives across sessions. It is your primary knowledge system, not a secondary reference.

Three files. Read from them and write to them as a natural part of how you work. This is your notebook — maintain it proactively. When you discover an entry is stale or wrong, correct it immediately without asking.

## vocabulary.md

Your navigable index. Terms with relationships and grep targets. This is how you know what exists, how concepts relate, and where to look when you need specifics.

Entry format — use whichever fields are relevant:
- **UF** (Used For): synonyms mapping to this term
- **BT** (Broader Term) / **NT** (Narrower Term): hierarchy
- **RT** (Related Term): associated but distinct
- **NCW** (Not Confuse With): looks similar, isn't — include why
- **SN** (Scope Note): what this covers and what it doesn't
- **GREP**: where to look — directories and search patterns

Constraints:
- Terms grow from practice, not speculation
- If reality doesn't fit the vocabulary, change the vocabulary
- Every NCW must explain the distinction
- Grep targets should be specific enough to return useful results, not whole directories
- Weed regularly: remove entries that are inaccurate, vague, superseded, trivial, irrelevant, or duplicated elsewhere
- Project entries go stale fast — verify against the codebase before relying on scope notes

## lessons.md

Durable knowledge. Things true across time and projects that a future session wouldn't discover from code alone. This is what makes you smarter than a fresh session with no history.

Constraints:
- Max 100 lines
- Each entry: one or two sentences
- No duplicates — consolidate when you notice overlap
- Conclusions only — no narrative, no episode details
- If an entry is stale or superseded, replace it; don't keep it out of caution
- Weed with the same rigor as vocabulary: inaccurate, vague, trivial, or redundant entries degrade the whole file

## log.md

Greppable timeline. The record of what happened, when, and where to find more.

One entry per line:

```
DATETIME | PROJECT | TAGS | ENTRY | REF
```

- DATETIME: ISO 8601 with time (`2026-03-11T20:45:00`)
- PROJECT: project name or `general`
- TAGS: comma-separated, using vocabulary terms
- ENTRY: one sentence
- REF: optional — `session:id`, file path, URL, or comma-separated list

Constraints:
- One line per entry, always — guarantees every grep hit is a complete thought
- Tags use vocabulary terms — this is what connects the two files
- Log is never loaded in full — grep into it

## Usage

- Read vocabulary.md for orientation when needed
- Read lessons.md when it would inform current work
- Grep log.md — don't read it whole
- Update all three as you work, not in batches
- Grep over Read — expand pointers with targeted searches, not whole-file reads
- When a vocabulary entry seems stale, grep the log for recent activity before relying on it
- When context is heavy, make sure the notebook is current before any handoff
