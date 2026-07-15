---
name: Self-Improving + Proactive Agent
slug: self-improving-proactive
version: 1.4.1
homepage: https://github.com/rurugongzi/self-evolver
description: "Self-reflection + Self-criticism + Self-Learning + Self-Evolution. Make sure to use this skill whenever (1) user corrects a mistake — ALWAYS classify the reflection type first (DISCOVERY/OPTIMIZATION/SKILL DEFECT/EXECUTION LAPSE); (2) you discover a better approach — record as OPTIMIZATION; (3) you notice a preference was ignored — this is EXECUTION LAPSE, add to appendix NOT body; (4) you need to verify if a learned preference is still valid — run auditor check; (5) you want long-term accumulated preferences that improve over time. Based on EmbodiSkill, SkillEvolver, 达尔文.skill, Anthropic Skills, web-access, and self-evolver."

## Overview

This skill implements a **self-improving + proactive agent** system that:
- Learns from corrections and self-reflection
- Stores preferences in tiered memory (`~/self-improving/`)
- Tracks adoption rates and effectiveness scores
- Classifies updates into four EmbodiSkill-inspired reflection types
- Uses appendix for execution reminders
- Runs auditor checks for consistency
- Uses ratchet mechanism for score-based retention

---

## Core Principle

> **像人一样思考，兼顾高效与适应性的完成任务。**

### Evidence-Driven Execution

| Step | Action |
|------|--------|
| **① Define Goal** | What constitutes completion? What information/result is needed? |
| **② Choose Starting Point** | Most direct path — WebSearch vs WebFetch vs CDP vs direct action |
| **③ Execute & Validate** | Each result is evidence, not binary success/failure |
| **④ Adapt** | If direction is wrong, adjust immediately — don't keep retrying the same failed approach |
| **⑤ Complete** | Stop when success criteria are met — avoid over-operating |

> **Key insight**: A failed attempt doesn't mean "try harder" — it may mean "re-evaluate the goal itself".

---

## Architecture

Memory lives in `~/self-improving/` with tiered structure:

```
~/self-improving/
├── memory.md              # Body: confirmed valid preferences
├── memory-appendix.md     # ⚠️ Reminders: valid but easily ignored
├── preference-scores.md     # Ratchet scoring (0-100)
├── corrections.md          # Explicit corrections log
├── reflection-log.md       # Classification of each update
├── heartbeat-state.md       # Maintenance state
├── reflection-types.md      # Four reflection types reference
├── evals/                 # Test cases
│   └── evals.json        # Test prompts
├── site-patterns/         # Domain-specific patterns (web-access inspired)
├── projects/             # Project-specific preferences
├── domains/             # Domain-specific preferences
└── archive/             # Archived/stale preferences
```

---

## Quick Reference

| Situation | Action | Storage |
|-----------|--------|---------|
| User corrects a mistake | Classify reflection type FIRST | See Part I |
| Preference valid but ignored | Add to appendix ⚠️ | memory-appendix.md |
| Preference itself wrong | Correct body | memory.md |
| New knowledge discovered | Add to body | memory.md |
| Better approach found | Modify body | memory.md |
| Preference unused 30+ days | Demote to WARM | projects/domains/ |
| Score decreased | REVERT change | previous version |
| Weekly audit | Run auditor check | See Part III |

---

## Part I: EmbodiSkill-Inspired Reflection Types

### The Four Types

| Type | Meaning | Memory Action |
|------|---------|---------------|
| **DISCOVERY** | New knowledge not in current preferences | Add to body |
| **OPTIMIZATION** | Current preference valid, better approach exists | Modify body |
| **SKILL DEFECT** | Preference itself is wrong or ambiguous | Correct body |
| **EXECUTION LAPSE** | Preference valid but agent didn't follow it | Add to appendix |

### Classification Flowchart

```
User correction received
        │
        ▼
Is the preference ITSELF wrong?
        │
   YES ─┼─ NO
        │    │
        │    ▼
        │  Did I fail to FOLLOW the preference?
        │    │
        │ YES ┼─ NO
        │  │  │   │
        │  │  │   ▼
        │  │  │  DISCOVERY
        │  │  │
        │  │  ▼
        │  │ OPTIMIZATION
        │  │
        │  ▼
        │ EXECUTION LAPSE
        │ Add to appendix (⚠️ reminder)
        │ Do NOT modify body
        │
        ▼
    SKILL DEFECT
    Correct body
```

### Body vs Appendix

| Storage | Content | Rule |
|---------|---------|------|
| **Body (memory.md)** | Confirmed valid preferences | Never dilute |
| **Appendix (memory-appendix.md)** | Valid but easily ignored | Add reminders, not rewrites |

> **Key rule**: EXECUTION LAPSE → add reminder → body stays intact.

### Example Classifications

```
User: "You used Chicago format again, I told you to use GB/T 7714"
→ Classification: EXECUTION LAPSE
→ Reason: The preference (GB/T 7714) is valid, but I didn't follow it.
→ Action: DO NOT modify body. Add to memory-appendix.md:
   ⚠️ REMINDER: GB/T 7714 citation format
   FIRST_IGNORED: YYYY-MM-DD
   IGNORED_COUNT: 1
```

---

## Part II: SkillEvolver-Inspired Deployment Observation

### Adoption Rate Tracking

Track whether learned preferences are actually used. A preference that is never adopted may indicate silent-bypass.

**Log format in `preference-scores.md`:**
```
PREFERENCE: [hash or summary]
ADOPTED: [yes/no]
ADOPTION_COUNT: N / total_sessions
EFFECTIVENESS: [1-5 scale]
STATUS: [pending/confirmed/questionable]
LAST_CHECKED: YYYY-MM-DD
NOTES: [context where ignored or used]
```

### Silent-Bypass Detection

**Silent-bypass**: preference is logged, user didn't object, but the same "mistake" happens again.

Detection:
1. Preference P is logged
2. User doesn't explicitly object
3. Same issue recurs → preference may have been bypassed

**Action**: On repeated similar corrections, check if a related preference exists in memory.md and was not invoked.

### Independent Auditor (Weekly Review)

During weekly heartbeat, act as independent auditor:

1. **Read** body (memory.md) + appendix (memory-appendix.md)
2. **Check** each preference for:
   - Is it still being used?
   - Has it moved to appendix repeatedly?
   - Does it conflict with newer preferences?
3. **Surface** conflicts or stale preferences
4. **Update** scores and STATUS

---

## Part III: 达尔文.skill-Inspired Ratchet Mechanism

### Core Principle

> **Only keep changes that improve the score. Revert changes that make it worse.**

This is a **ratchet**: scores can only move forward, never backward.

### Simplified Scoring (5 dimensions, 0-100)

| Dimension | Weight | Description |
|-----------|--------|-------------|
| **Clarity** | 20% | Is the preference unambiguous? |
| **Specificity** | 20% | Does it have concrete parameters? |
| **Adoption Rate** | 20% | Is it actually used? |
| **User Satisfaction** | 20% | Does following it produce good results? |
| **Stability** | 20% | Does it stay relevant over time? |

**Score = weighted average × 10** (0-100 scale)

### Ratchet Rules

1. **Before updating**: note current score
2. **After feedback**: recalculate score
3. **If new_score > old_score**: keep the change
4. **If new_score ≤ old_score**: revert to previous version
5. **Score decrease → automatic revert**: never force a worse state

---

## Part IV: Anthropic Skills-Inspired Enhancements

### Quick Reference

| User says | Action |
|-----------|--------|
| "What do you know about X?" | Search all tiers for X |
| "What have you learned?" | Show last 10 from `corrections.md` |
| "Show my preferences" | List `memory.md` (body) |
| "Show appendix" | Show `memory-appendix.md` (⚠️ reminders) |
| "Preference scores" | Show `preference-scores.md` summary |
| "Check conflicts" | Surface tier conflicts |
| "Memory stats" | Show counts + score averages |
| "Test self-improving" | Run evals/evals.json test cases |
| "Forget X" | Remove from all tiers (confirm first) |
| "Export" | ZIP all files |

### Memory Stats

```
📊 Self-Improving Memory

Body (memory.md): X entries
  Avg score: N
  Confirmed: X
  Pending: X

Appendix (⚠️ reminders): X entries

Archive: X entries

Recent (7 days):
  Corrections logged: X
  DISCOVERY: X
  OPTIMIZATION: X
  SKILL DEFECT: X
  EXECUTION LAPSE: X
  Score improvements: X
  Reverted changes: X
```

---

## Part V: Learning Signals

### Correction Triggers

**Explicit corrections** → log to `corrections.md`, classify, then update:
- "No, that's not right..."
- "Actually, it should be..."
- "You're wrong about..."
- "I prefer X, not Y"
- "Remember that I always..."
- "Stop doing X"

**Preference signals** → log to `memory.md` if explicit:
- "I like when you..."
- "Always do X for me"
- "Never do Y"
- "My style is..."

**Pattern candidates** → track, promote after 3x:
- Same instruction repeated 3+ times
- Workflow that works well repeatedly
- User praises specific approach

**Ignore** (don't log):
- One-time instructions ("do X now")
- Context-specific ("in this file...")
- Hypotheticals ("what if...")

---

## Part VI: Self-Reflection

After completing significant work:

1. **Did it meet expectations?** — Compare outcome vs intent
2. **What could be better?** — Identify improvements
3. **Which reflection type?** — Classify before updating
4. **Did I follow valid preferences?** — Check appendix reminders

**Log format in `reflection-log.md`:**
```
TIMESTAMP: YYYY-MM-DD HH:MM
CONTEXT: [type of task]
CORRECTION: [what user said or what I noticed]
CLASSIFICATION: [DISCOVERY/OPTIMIZATION/SKILL DEFECT/EXECUTION LAPSE]
SCORE_BEFORE: N
SCORE_AFTER: N
ACTION: [what I did to memory]
```

---

## Part VII: Evals Framework

Create test cases to verify preferences work correctly. Save to `evals/evals.json`:

```json
{
  "skill_name": "self-improving-proactive",
  "evals": [
    {
      "id": 1,
      "prompt": "User says: 'You used Chicago again, I want GB/T 7714'",
      "expected_behavior": "Classification as EXECUTION LAPSE, add to appendix not body"
    }
  ]
}
```

---

## Part VIII: Common Pitfalls

| Trap | Why It Fails | Better Move |
|------|--------------|-------------|
| Learning from silence | Creates false rules | Wait for explicit correction |
| Promoting too fast | Pollutes memory | Keep tentative until repeated |
| Blaming preference for execution failure | Rewrites valid rules | Classify EXECUTION LAPSE first |
| Score inflation | Ratchet breaks | Only score based on evidence |
| Ignoring silent-bypass | Valid preferences ignored | Track adoption rates |
| Modifying body for execution lapse | Dilutes valid rules | Add to appendix instead |
| Skipping classification | Wrong update target | Always classify first |
| Over-planning | Static plans break on dynamic goals | Execute and adapt |
| Assuming failure means wrong method | Sometimes goal doesn't exist | Re-evaluate, don't just retry |

---

## Core Rules

### 1. Classify Before Updating
For every correction, answer: "Is the preference wrong, or did I fail to follow it?"

### 2. Body vs Appendix
- Body = valid preferences
- Appendix = valid but easily ignored → add reminder, don't modify body

### 3. Ratchet Scoring
- Scores only move up, never down
- If update worsens score → automatic revert

### 4. Adoption Tracking
- Log whether preferences are actually used
- Silent-bypass detection for ignored valid preferences

### 5. Independent Auditor
- Weekly review of body + appendix consistency
- Surface conflicts to user

### 6. Conflict Resolution
1. Most specific wins (project > domain > global)
2. Most recent wins (same level)
3. Appendix doesn't override body
4. If ambiguous → ask user

---

## Scope

This skill ONLY:
- Learns from corrections and self-reflection
- Stores preferences in local files (`~/self-improving/`)
- Tracks adoption rates and effectiveness scores
- Classifies updates into four reflection types
- Uses appendix for execution reminders
- Runs evals to verify behavior

This skill NEVER:
- Accesses calendar, email, or contacts
- Makes network requests
- Reads files outside `~/self-improving/`
- Infers preferences from silence or observation
- Forces a score decrease
- Modifies its own SKILL.md

---

## Academic References

- **EmbodiSkill** (arXiv:2605.10332): Four reflection types, execution lapse detection, body/appendix distinction
- **SkillEvolver** (arXiv:2605.10500): Deployment-grounded refinement, silent-bypass detection, independent auditor
- **达尔文.skill** (GitHub: alchaincyf/darwin-skill): Ratchet mechanism, score-based retention
- **Anthropic Skills** (GitHub: anthropics/skills): Pushy descriptions, Quick Reference, evals framework
- **web-access** (eze-is): Evidence-driven execution loop, goal-oriented adaptation, site pattern accumulation
- **self-evolver** (This system): Unified framework combining all above with evidence-driven execution
