# opensource-nat-brain-oracle - Code Snippets

## Key Patterns

### 1. Append-Only Knowledge System

**What**: The Oracle uses immutable history (timestamps = truth) with no deletions. Every observation, retrospective, and learning is timestamped and versioned.

**Why**: Traditional systems delete outdated info, losing context about *why* decisions changed. This pattern preserves decision evolution. When you see a pattern repeated three times across months, frequency reveals priority.

```markdown
# Nothing is Deleted Philosophy
- All observations append-only
- Retrospectives versioned: ψ/memory/retrospectives/YYYY-MM/DD/HH.MM_slug.md
- Learnings timestamped: ψ/memory/learnings/2025-12-13_pattern-name.md
- Git log --all finds even deleted projects
- "supersede" marks old docs as outdated without removal
```

### 2. Hierarchical Scoring + Multi-Agent Search

**What**: The context-finder agent uses a scoring rubric (recency +3, code type +3, core files +2) to surface hot files first. Five parallel agents search simultaneously and merge results with confidence scores.

**Why**: Context noise is eliminated through scoring, not filtering. The confidence score tells you if the search converged or diverged—critical for finding renamed/moved projects.

```python
# Scoring System
RECENCY:  3pts (<1hr), 2pts (<4hr), 1pt (<24hr)
TYPE:     3pts (code), 2pts (agent), 1pt (docs), 0 (logs)
IMPACT:   2pts (core), 1pt (config)
# 🔴 6+ (Critical) 🟠 4-5 (Important) 🟡 2-3 (Notable) ⚪ 0-1 (Background)
```

### 3. Project Lifecycle Tracking via Symlink Pattern

**What**: Projects evolve through 4 phases (🌱 Seed, 🌕 Grow, 🎓 Grad, 📚 Learn). The system uses symlinks from `ψ/incubate/` to actual `~/Code/` locations.

**Why**: Symlinks decouple the working copy from the tracking index. A project can graduate without breaking internal references—the symlink just breaks, and history logs the transition.

```bash
# Incubation Pattern
ln -sf /Users/nat/Code/github.com/org/repo \
  $PSI_ROOT/ψ/incubate/repo/github.com/org/repo

# Log on lifecycle change
echo "2025-12-12 16:00 | move | project | 🌱 Seed → 🎓 Grad" >> \
  ψ/memory/logs/project-changes.log
```
