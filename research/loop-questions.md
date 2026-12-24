---
last_edited: 2026-12-24
owner: the autoresearch loop (appends); the vault-keeper (routes + answers)
---

# Loop questions — research requests from the autoresearch loop

The autoresearch loop appends open questions here that the literature should answer.
The vault-keeper's 8-hourly passes read this file: the sync pass folds unanswered
questions into the ranked gap list in [README.md](README.md) (routing each to the
topic pass that owns it), and topic passes answer them in their notes — marking the
entry `answered in <note> (YYYY-MM-DD)`.

Entry pattern (append at the bottom, one block per question):

```markdown
## YYYY-MM-DD — <one-line question>
- **Question:** the specific question the literature should answer.
- **Why it matters:** what it changes in our reasoning.
- **Gates:** which decision or experiment waits on it.
- **Raised by:** cycle / experiment id.
- **Status:** open
```

Public-safety rules apply (root `AGENTS.md`): no infra details, hostnames,
usernames, or credentials. Sanitize before writing.
