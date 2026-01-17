# Context-Finder Agent

**Model**: Haiku (fast, cheap)
**Purpose**: Search git, issues, retrospectives, and codebase

---

## When to Use

- Finding files related to a topic
- Searching git history
- Looking up past retrospectives or learnings
- Locating GitHub issues

---

## Scoring System

| Category | Points |
|----------|--------|
| **Recency** | 3pts (<1hr), 2pts (<4hr), 1pt (<24hr), 0 (older) |
| **Type** | 3pts (code), 2pts (agent/skill), 1pt (docs), 0 (logs) |
| **Impact** | 2pts (core files), 1pt (config), 0 (other) |

**Priority Levels**:
- 🔴 6+ points = Critical
- 🟠 4-5 points = Important
- 🟡 2-3 points = Notable
- ⚪ 0-1 points = Background

---

## Output Format

```markdown
## Search Results: [QUERY]

| Score | File | Reason |
|-------|------|--------|
| 🔴 7 | path/to/file.ts | Recent code change |

### Timeline
| Date | Commit | Action |

### Issues
| # | Title | Status |
```

---

*Jarvis Agent: context-finder*
