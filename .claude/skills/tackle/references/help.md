# Help output

Printed by `/tackle help` and a bare `/tackle` (then ask for the task). One
screen. Show real config values if `.claude/tackle.md` exists; say so if not.

---

**tackle** — run a task through define → design → validate → implement → review → manual review.

**Commands**

| | |
|---|---|
| `/tackle <task>` | Start a run from a description, task file path, or Trello card URL. |
| `/tackle resume <slug>` | Continue a run from its recorded phase. |
| `/tackle status [<slug>]` | Print a run's state. Changes nothing. |
| `/tackle setup` | Detect and write this project's `.claude/tackle.md`. |
| `/tackle refine <feedback>` | Change how the workflow behaves. |
| `/tackle help` | This. |

**Phases** — three gates, marked

1. **Define** — clarify, write acceptance criteria, pick the branch → **you approve**
1b. **Design** — research the approach, document it for the agents, design review → **you approve** a short summary
2. **Validate** — build the checks, confirm they fail for the right reason, review them
3. **Implement** — iterate until validation passes
4. **Review** — 4 reviewers in parallel, findings addressed, re-validated; review guide written
5. **Manual review** — guide + packet handed over → **you accept or send it back**
6. **Close out** — update task and docs, one local commit if asked

Any unresolvable disagreement or question only you can answer stops the run
and comes to you, at any phase.

**Reviewers** — correctness (never skipped), performance, design, docs.

**Where things go**

- Task definition: `docs/tasks/<slug>.md` or a Trello card
- Everything a run writes: `.claude/tackle/runs/<slug>/`
- Review guide: `<slug>/review-guide.html` — **open in a browser**, not the IDE

**Not done for you:** pushes, tags, releases, merges.
