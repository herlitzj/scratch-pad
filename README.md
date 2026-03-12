# Scratch Pad

A minimal persistent knowledge system for Claude Code. Three markdown files and a rule.

## The Problem

Claude Code sessions are ephemeral. Every session starts with a blank context window. Everything you learn — project conventions, architectural decisions, debugging insights, who uses what terminology — is lost when the session ends.

The standard approaches to fixing this are complex:
- Embedding databases with vector similarity search
- RAG pipelines with chunking, ranking, and retrieval fusion
- Hook-based extraction systems that process every conversation turn
- MCP servers maintaining persistent state

We built all of that. It took three weeks. Then we threw it away.

## The Insight

LLMs already have rich internal representations of concept relationships. A small, targeted pointer — a few lines of context — is often enough to activate deep latent understanding. You don't need to externalize what the model already knows. You just need to tell it where to look.

The real problem isn't retrieval. It's navigation.

## The Solution

Three files, each with a different purpose and access pattern:

### `vocabulary.md` — The Map

A controlled vocabulary with term relationships and grep targets. Always loaded into context. This is how the assistant knows what exists, how concepts relate, and where to find specifics without reading whole files.

```
## Authentication
  UF: authn, login, sign-in
  BT: Security
  NT: OAuth, Session Tokens, API Keys
  RT: Authorization, Session Management
  NCW: Authorization (identity ≠ permissions)
  GREP: src/auth/ | "token" "session" "credential"
```

The vocabulary format borrows from library science — specifically information retrieval thesauri like [MeSH](https://www.nlm.nih.gov/mesh/) (Medical Subject Headings). The relationship types:

- **UF** (Used For): synonyms → one preferred term
- **BT/NT** (Broader/Narrower Term): hierarchy
- **RT** (Related Term): associated but distinct
- **NCW** (Not Confuse With): similar-looking concepts that must not be conflated
- **SN** (Scope Note): what the term covers and doesn't
- **GREP**: where to search for the actual content

Terms grow from practice. The vocabulary is a tool, not truth — if reality doesn't fit the vocabulary, change the vocabulary.

### `lessons.md` — What You Know

Durable knowledge. Conclusions divorced from the episodes that produced them. Things true across time and sessions that a fresh instance wouldn't discover from code alone.

```
- Token rotation under load needs a mutex. Discovered the hard way in the payments service.
- This user prefers constraints over instructions. Tell the system what the output looks like, not how to produce it.
- Agent teams have coordination overhead that only pays off above ~500-1000 lines of generated code.
```

Constrained to 100 lines. Each entry is one or two sentences. No duplicates. Conclusions only — no narrative. Stale entries get replaced, not preserved out of caution. Always loaded into context.

### `log.md` — What Happened

A greppable timeline. One line per entry, pipe-delimited:

```
2026-03-11T20:45:00 | payments | authentication, token-lifecycle | Fixed race condition in token rotation under load. | session:d6d1da4f, src/auth/token-rotation.ts
2026-03-11T22:00:00 | general | architecture | Decided to use event sourcing for audit trail instead of CDC. | session:d6d1da4f
```

Format: `DATETIME | PROJECT | TAGS | ENTRY | REF`

One line = one complete thought. Every grep hit is self-contained. Tags use vocabulary terms — this is what connects the log to the map. The log is never loaded in full. Grep into it by date, project, tag, or keyword.

## How It Works

1. The vocabulary and lessons files are always in context (loaded via a Claude Code rule file)
2. The assistant reads them at session start for orientation
3. During work, the assistant updates all three files naturally — new terms, new lessons, new log entries
4. When the assistant needs to recall something, it greps the log or follows a vocabulary pointer to the codebase
5. Context stays lean because only pointers are in the window, not the full content they reference

The assistant never reads the log file whole. It greps for what it needs. The vocabulary tells it what terms to grep for. The lessons tell it what it already knows. The whole system is maybe 200 lines of markdown consuming minimal context.

## Setup

### 1. Create the notebook directory

```bash
mkdir -p ~/.notebook
touch ~/.notebook/vocabulary.md ~/.notebook/lessons.md ~/.notebook/log.md
```

### 2. Install the rule file

Copy `notebook.md` to your Claude Code user rules directory:

```bash
mkdir -p ~/.claude/rules
cp notebook.md ~/.claude/rules/notebook.md
```

This loads the notebook instructions into every Claude Code session, regardless of project.

### 3. Grant file access

Add permissions for the notebook directory in your Claude Code settings (`~/.claude/settings.json`):

```json
{
  "permissions": {
    "allow": [
      "Edit(//Users/YOUR_USERNAME/.notebook/**)",
      "Read(//Users/YOUR_USERNAME/.notebook/**)"
    ]
  }
}
```

Replace `YOUR_USERNAME` with your actual username. The `//` prefix denotes an absolute path. This lets the assistant read and write to the notebook without prompting for permission on every update.

### 4. Start working

That's it. The assistant will start building the vocabulary, capturing lessons, and logging events as you work together. The notebook fills organically from real work — don't try to seed it with speculative content.

If you want to bootstrap from existing session transcripts, you can point the assistant at `~/.claude/projects/` and ask it to walk the transcripts and apply the notebook rules to what it finds.

## Why This Instead of RAG / Embeddings / Databases

- **Zero infrastructure.** No database, no embedding model, no server, no hooks, no MCP. Three text files.
- **Zero dependencies.** Works with a stock Claude Code installation plus one rule file.
- **Human-readable.** You can read, edit, and correct the notebook directly. No tooling needed to inspect what the assistant knows.
- **Minimal context cost.** The vocabulary and lessons together might be 200 lines. A RAG system injecting retrieved chunks can easily consume 10x that with lower precision.
- **The assistant controls it.** The assistant decides what to remember, how to organize it, and when to update. Not an algorithm — judgment.
- **Grep is the retrieval engine.** Targeted, precise, returns exactly what matches. No ranking, no relevance scores, no top-k cutoffs that might miss what you need.

## Background

This system emerged from three weeks of building a cognitive memory architecture for LLMs — SQLite with vector extensions, hybrid BM25 + embedding retrieval, temporal decay functions, Claude Code hooks for encoding and recall, reconstruction prompts, quality gates, seven typed artifact categories. It worked, but a bad recall could derail an entire session, and the complexity didn't justify the marginal improvement over simpler approaches.

The turning point was connecting two threads: [Bassim Eledath's framework for agentic engineering maturity](https://www.bassimeledath.com/blog/levels-of-agentic-engineering), and principles from library science — controlled vocabularies, information retrieval thesauri, and the discipline of collection maintenance that librarians have practiced for over a century. The field of information science solved the navigation problem decades ago, not with embeddings, but with structured term relationships and trained judgment about what to keep and what to discard.

The simplest version of that is a notebook with a vocabulary, a lessons file, and a log. No infrastructure. Just a librarian's discipline applied to three text files.

## License

MIT
