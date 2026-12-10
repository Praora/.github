# Tracking

How Praora plans, tracks and reports work. The same model applies to every product repository in the
organisation; product-specific boards and status pages live in each repository.

> **Rule of thumb:** GitHub is the system of record. If it is not an issue on the board, it is not planned;
> if it is not merged with green checks, it is not done. Documents link to GitHub instead of duplicating it.

## Where things live

| What | Where |
|---|---|
| Scope, priority, area and size | Organisation Project per product (e.g. *After Hours · Roadmap*) |
| Delivery phases and due dates | Milestones on the product repository |
| Progress and impediments | The repository `README.md` and its generated `docs/STATUS.md` |
| Decisions | `docs/adr/` in the product repository |
| How work is done | [Engineering standards](ENGINEERING-STANDARDS.md) |

## Issue model

Every piece of work starts from an organisation issue form: **user story** (Gherkin acceptance criteria),
**bug**, **task**, **epic**, **ADR proposal** or **incident**. Epics group stories as sub-issues; each story
belongs to exactly one milestone.

| Label family | Values | Meaning |
|---|---|---|
| `type:` | epic, story, task, bug, spike, adr, incident, chore | Shape of the work |
| `area:` | api, mobile, web, backoffice, studio, infra, edge, security, qa, observability, agents, payments, wallet, kyc, rooms, metering, moderation, docs | Owning surface |
| `priority:` | P0 (blocker) → P3 (low) | Ordering inside a milestone |
| `size:` | XS, S, M, L, XL | Effort; XL must be split before it is ready |
| `status:` | blocked, needs-decision, needs-design | Impediments that must be visible |
| risk | `money`, `pii` | Two reviewers (money) or privacy review (pii) |

Board fields: **Status** (Backlog, Ready, In progress, In review, Done), **Priority**, **Size**, **Area**,
**Start date**, **Target date**, **Sprint** (two-week iterations).

## Lifecycle

```
Backlog → Ready → In progress → In review → Done
             ↑ DoR                  ↑ DoD
```

- **Ready** requires the [Definition of Ready](ENGINEERING-STANDARDS.md#definition-of-ready).
- **Done** requires the [Definition of Done](ENGINEERING-STANDARDS.md#definition-of-done).
- Work that cannot move gets a `status:*` label — impediments are never silent.

## Reporting

Status is generated, not written by hand: a script reads issues and milestones from the API and rewrites a
marked block in the product `README.md` plus a `docs/STATUS.md` page. The job runs on issue and milestone
events and on a daily schedule, so the public summary never drifts from reality.

## Cadence

| When | What |
|---|---|
| Daily | Status automation refreshes the repository summary |
| Weekly | Triage: stale issues, priority, board moves, `status:blocked` review |
| End of milestone | Demo, milestone close, roadmap refresh, retro notes in the epic |
| On decision | ADR merged and linked from the issue |
