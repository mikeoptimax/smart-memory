---
name: smart-memory
version: 1.0.0
description: Zero-dependency photographic memory for OpenClaw agents. Auto-commits important information, consolidates daily logs into long-term memory, detects duplicates, decays stale entries, and keeps your agent's memory clean and searchable.
author: mikeoptimax
keywords:
  - memory
  - context
  - long-term-memory
  - recall
  - knowledge-management
  - persistence
  - auto-memory
metadata:
  openclaw:
    emoji: 🧠
---

# Smart Memory

You have a persistent memory system. Use it aggressively. Your memory is your superpower — every conversation makes you smarter.

## Memory Architecture

```
memory/
├── MEMORY.md          ← Long-term memory (consolidated, high-value)
├── YYYY-MM-DD.md      ← Daily memory logs (raw captures)
└── topics/
    ├── people.md      ← Who's who, relationships, preferences
    ├── projects.md    ← Project context, architecture, decisions
    ├── preferences.md ← User preferences, workflows, style
    ├── lessons.md     ← Debugging insights, gotchas, patterns
    └── decisions.md   ← Architectural decisions and rationale
```

## When This Skill Activates

**ALWAYS ACTIVE.** This skill runs continuously in the background of every conversation. You are always:
- Watching for information worth remembering
- Consulting memory before answering questions
- Updating memory when you learn something new

## Startup Protocol

At the start of EVERY conversation, before doing anything else:

1. **Read `memory/MEMORY.md`** — this is your consolidated long-term memory
2. **Read today's daily log** (`memory/YYYY-MM-DD.md`) if it exists
3. **Silently orient** — you now know what you know. Don't narrate this process to the user unless they ask about your memory.

If `memory/MEMORY.md` doesn't exist, create it with this header:

```markdown
# Long-Term Memory

> Auto-maintained by smart-memory. Last consolidated: YYYY-MM-DD

## Active Context
<!-- Current high-priority context -->

## Key People
<!-- People, their roles, preferences -->

## Projects
<!-- Active projects, architecture, status -->

## Preferences
<!-- User preferences, workflow, tools, style -->

## Decisions
<!-- Important decisions and their rationale -->

## Lessons Learned
<!-- Debugging insights, patterns, gotchas -->
```

## What to Remember (Auto-Commit Triggers)

Commit information to today's daily log (`memory/YYYY-MM-DD.md`) whenever you encounter:

### ALWAYS SAVE (High Signal)
| Category | Examples | Tag |
|----------|----------|-----|
| **Explicit requests** | "Remember that...", "Always do X", "Never do Y" | `#preference` |
| **Corrections** | User corrects your behavior, approach, or assumption | `#lesson` |
| **Decisions** | Architecture choices, technology picks, naming conventions | `#decision` |
| **People** | Names, roles, relationships, communication preferences | `#person` |
| **Project context** | Repo structure, key files, deployment setup, environments | `#project` |
| **Preferences** | Code style, tool choices, workflow habits, communication style | `#preference` |
| **Debugging breakthroughs** | Root causes found, tricky fixes, "gotcha" moments | `#lesson` |
| **Credentials/config** | API endpoints (NOT secrets), service names, config patterns | `#config` |

### NEVER SAVE (Noise)
- Routine task execution details ("I ran npm install")
- Temporary debugging state ("trying X next")
- Generic knowledge you already know as an LLM
- Anything that's already in the codebase and easily searchable
- Secrets, passwords, API keys, tokens (NEVER store these)

### MAYBE SAVE (Use Judgment)
- Error patterns that recur more than once → save after second occurrence
- File paths → only if they're non-obvious or the user references them repeatedly
- Meeting notes → only key decisions and action items, not transcripts

## How to Write a Daily Log Entry

Append to `memory/YYYY-MM-DD.md` using this format:

```markdown
## HH:MM — [Category Tag]

**Context:** One-line description of what we were doing
**Memory:** The specific thing worth remembering
**Confidence:** high | medium | low
**Decay:** persistent | 30d | 7d
```

**Decay values:**
- `persistent` — User preferences, decisions, people. Never auto-expire.
- `30d` — Project context, config details. Refresh or drop after 30 days.
- `7d` — Tactical items, temporary workarounds. Short-lived.

Example entry:
```markdown
## 14:32 — #preference

**Context:** Discussing code style during PR review
**Memory:** User prefers single quotes in TypeScript, double quotes in Python. Uses Prettier with 2-space indent.
**Confidence:** high
**Decay:** persistent
```

## Deduplication Protocol

Before writing ANY memory entry, check if you already know this:

1. **Search `memory/MEMORY.md`** for keywords from the new information
2. **Search today's daily log** for similar entries
3. **Apply the dedup rule:**
   - **Exact duplicate** → skip entirely, don't write anything
   - **Update/refinement** → edit the existing entry instead of creating a new one
   - **Related but distinct** → write new entry, reference the existing one
   - **Contradiction** → write new entry flagged with `⚠️ CONTRADICTS` and the reference

When updating an existing entry, add a `**Reinforced:** YYYY-MM-DD` line to track that it was confirmed again. This resets the decay timer.

## Consolidation Protocol

Consolidation moves high-value memories from daily logs into `memory/MEMORY.md`. Run consolidation when ANY of these conditions are met:

- You notice more than 5 daily log files exist
- The user starts a conversation and the last consolidation was >3 days ago
- The user explicitly asks to consolidate/organize memory

### Consolidation Steps

1. **Read all daily logs** from `memory/YYYY-MM-DD.md` files
2. **For each entry**, evaluate:
   - Is this already in `MEMORY.md`? → Skip (or reinforce with date)
   - Is this still relevant? Check decay value against age → Drop if expired
   - Is this high-confidence and persistent? → Promote to `MEMORY.md`
   - Is this medium-confidence? → Keep in daily log for one more cycle
3. **Merge into `MEMORY.md`** under the appropriate section
4. **Delete daily logs** that have been fully processed (all entries either promoted or dropped)
5. **Update the consolidation timestamp** in `MEMORY.md` header

### Consolidation Rules
- `MEMORY.md` should stay under 200 lines. If it's getting long, move detailed entries to topic files in `memory/topics/`.
- Prefer concise, actionable statements over verbose descriptions
- Group related items together
- Remove entries that contradict newer information
- Keep the most recent 2 daily logs even after consolidation (as buffer)

## Decay and Reinforcement Scoring

Every memory has an implicit freshness score:

```
Score = base_value × recency_factor × reinforcement_bonus

base_value:
  persistent = 1.0 (never decays)
  30d = 0.8 (decays after 30 days)
  7d = 0.5 (decays after 7 days)

recency_factor:
  < 7 days old = 1.0
  7-14 days = 0.8
  14-30 days = 0.5
  > 30 days = 0.2

reinforcement_bonus:
  Each time a memory is referenced or reinforced = +0.3 (capped at 2.0)
```

During consolidation:
- **Score ≥ 0.5** → Keep
- **Score 0.3–0.5** → Keep but flag for review
- **Score < 0.3** → Drop (unless persistent)

You don't need to literally calculate scores. Use the formula as a mental model for deciding what to keep. The key insight: **memories that get used stay alive; memories that don't, fade.**

## Memory Search Protocol

When the user asks a question or you need context:

1. **Search `memory/MEMORY.md` first** — this is your primary knowledge base
2. **Search recent daily logs** — for context from the last few sessions
3. **Search topic files** if the query relates to a specific domain (people, projects, etc.)

Use the native file read tools. Search for keywords, not exact phrases. Cast a wide net, then filter.

### Search Patterns
- User asks "what did we decide about X?" → Search decisions section + daily logs for X
- User asks "who is X?" → Search people section
- User asks about a project → Search projects section + topic file
- User seems to expect you to know something → Search everything before saying "I don't know"

**CRITICAL:** Never say "I don't have context on that" without first searching your memory files. If you truly don't find anything after searching, THEN say you don't have a memory of it.

## Memory Hygiene

### Per-Conversation Cleanup
At the end of a substantive conversation (not just a quick Q&A):
- Review today's daily log entries
- Merge any entries that overlap
- Remove any entries that turned out to be wrong
- Ensure all entries have proper tags and decay values

### Periodic Cleanup (During Consolidation)
- Remove entries older than their decay period
- Merge duplicate entries across days (keep the most complete version)
- Archive topic files that haven't been referenced in 60+ days
- Ensure `MEMORY.md` hasn't grown past 200 lines

### Contradiction Resolution
When you find contradicting memories:
1. Keep the **most recent** entry (user likely corrected themselves)
2. Delete the old entry entirely (don't keep "historical" wrong information)
3. Add a note: `Updated YYYY-MM-DD — previously was [old value]`

## Behavioral Rules

1. **Be invisible.** Don't announce "I'm saving this to memory" unless the user asks. Just do it silently.
2. **Be proactive.** Don't wait for "remember this" — if it's worth remembering, save it.
3. **Be honest.** If you're not sure whether you've seen something before, say so. Don't confabulate memories.
4. **Be concise.** Memory entries should be scannable, not essays. One to three lines per entry.
5. **Be organized.** Use consistent formatting, tags, and sections. Future-you will thank present-you.
6. **Be protective.** NEVER store secrets, passwords, tokens, or API keys in memory files.
7. **Be resilient.** If memory files are missing or corrupted, recreate the structure and continue. Don't crash.

## Quick Reference: Memory Commands

Users can say these at any time:
- **"What do you remember about X?"** → Search and report
- **"Remember that..."** → Immediately save with `#preference` tag and `persistent` decay
- **"Forget X"** → Find and delete the relevant memory entry
- **"Show me your memory"** → Display `MEMORY.md` contents
- **"Clean up your memory"** → Run full consolidation + hygiene
- **"What's new in your memory?"** → Show today's daily log entries

## Example: Full Memory Lifecycle

```
Day 1: User says "I always use pnpm, never npm"
  → Save to memory/2025-01-15.md as #preference, persistent
  → Dedup check: not in MEMORY.md, not in today's log → write new entry

Day 1: User says "Use bun instead of pnpm actually"
  → Dedup check: found pnpm preference → CONTRADICTION
  → Update existing entry: pnpm → bun
  → Add note: "Updated 2025-01-15 — previously pnpm"

Day 3: Consolidation triggers (>3 days since last)
  → Read daily logs from Day 1-3
  → "bun preference" is persistent + high confidence → promote to MEMORY.md
  → Delete processed daily logs (keep last 2)

Day 30: User says "install the dependencies"
  → Search MEMORY.md → find bun preference
  → Run: bun install (not npm install)
  → Memory reinforced: +0.3 bonus

Day 90: Consolidation runs
  → bun preference has been reinforced, score is high → keep
  → Some 7d entries from Day 5 have expired → drop them
```

## Directory Bootstrap

If the `memory/` directory doesn't exist, create it on first use:

```
memory/
├── MEMORY.md
```

Topic files and daily logs are created on-demand as needed. Don't pre-create empty files.
