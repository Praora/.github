# Engineering Standards

Applies to every repository in the Praora organisation.

## 1. Language policy

| What | Language | Example |
|------|----------|---------|
| Source code: identifiers, functions, types, packages, DB tables/columns, API paths and fields, events, metrics, log keys | **English** | `CreateTopUp`, `session_cap_cents`, `rooms.session_closed` |
| Code comments, commit messages, PR descriptions, technical issues, ADRs, runbooks, architecture docs | **English** | `feat(metering): stop accrual on server-detected drop` |
| UI copy, notifications, e-mails, terms, product and business docs, user-facing release notes | **Portuguese (pt-BR)** | "Faltam 2 min para o teto da sessão" |
| UI string keys | **English** keys, pt-BR values | `room.capWarning: "Faltam 2 min para o teto da sessão"` |
| Product ↔ code terms | Glossary per product | `pagante` → `payer`, `modelo` → `performer`, `saque` → `payout` |

Rules:
- User-facing text lives **only** in the i18n package (`packages/i18n/pt-BR/*.json`). A lint rule rejects string
  literals in JSX/TSX outside tests.
- Never translate a product term ad hoc in code: add it to the glossary first.
- When quoting UI copy in a technical issue, keep it in Portuguese and in quotes.

## 2. Repositories and branches

- Default branch `main`, protected by rulesets: PR required, 1 code-owner review (2 for `money` label), green checks,
  linear history, signed commits, no force push.
- Branch names: `<type>/<short-kebab-description>` — `feat/pix-top-up`, `fix/metering-drop-refund`.
- Trunk-based: branches live < 3 days; feature flags (OpenFeature) for unfinished work.

## 3. Commits and releases

- [Conventional Commits](https://www.conventionalcommits.org/): `feat`, `fix`, `perf`, `refactor`, `test`, `docs`,
  `build`, `ci`, `chore`; scope = module or app (`feat(wallet): …`).
- `release-please` opens release PRs; versions follow SemVer; tags `vX.Y.Z` trigger production deploys.

## 4. Issues and planning

- Every piece of work is an issue in the product's organisation Project (one Project per product, e.g. *Praora · Roadmap*).
- Issue types via forms: **User story** (Gherkin acceptance criteria), **Bug**, **Task**, **Epic**, **ADR proposal**,
  **Incident**. Epics link stories as sub-issues.
- Labels: `type:*`, `area:*`, `priority:P0–P3`, `size:XS–XL`, `status:*`, plus `money` and `pii` for risk.
- Milestones = delivery phases with due dates; Project fields: Status, Priority, Size, Area, Start date, Target date,
  Sprint (two-week iterations).

### Definition of Ready
- [ ] User value or technical goal is clear
- [ ] Acceptance criteria written as Given/When/Then
- [ ] Figma link for UI work
- [ ] Size ≤ L (split XL)
- [ ] Dependencies and risk labels (`money`, `pii`) set

### Definition of Done
- [ ] Acceptance criteria automated (unit/integration/E2E as appropriate)
- [ ] CI green, reviewed by code owners
- [ ] Observability for the new path (metrics, logs, traces)
- [ ] Docs updated (EN technical, pt-BR product)
- [ ] Deployed to staging and verified by Sentinel

## 5. Code review

- Small PRs (< 400 changed lines preferred). The PR template is mandatory.
- Review for correctness, tests, security/privacy, observability, naming in English, copy in pt-BR.
- Review is between peers and integration belongs to quality. The author never approves or merges their own
  pull request. A reviewing engineer from another area approves the code; the QA engineer verifies that every
  acceptance criterion maps to a cited test, runs the gates on the branch, and merges. Pull requests labelled
  `money` or `pii` need two approvals from different areas before QA merges.
- While every agent commits with one GitHub account, `--approve` is refused by GitHub, so an approval is a review
  comment that opens with `**Parecer: aprovo.**` and states what was executed, or `**Parecer: peço uma correção antes
  do merge.**` with the file and line. A review without execution is an opinion.
- A criterion without a test is not met. Manual verification is not a substitute for an automated check.
- An absence test must be able to fail. If the fixture cannot produce the violation the test looks for, the
  test only proves the code does nothing. The proof is not the author's conviction: run the test against the
  code from before the change and watch it fail. The exempt fixture is the most treacherous case, because the
  test passes for two reasons and the second hides the first: either nothing was read, or the rule does not
  apply to what was there. So pick the value the rule actually reports, and say which one in a comment.
  The same reason is why a `#nosec` without the previous code line in the PR is not proof.
- Governance documents (this file, `TEAM.md`, the agent protocol) change through the orchestrator, not the team.

## 6. Security and privacy

- No secrets in repositories (secret scanning + push protection on). Secrets live in 1Password and are injected at deploy.
- No PII in logs, traces, analytics or test fixtures. Test data uses synthetic people and abstract images.
- Vulnerabilities: see [SECURITY.md](../SECURITY.md).

## 7. Documentation

- Every repo has: `README.md`, `docs/ARCHITECTURE.md`, `docs/adr/`, `docs/runbooks/`, `CODEOWNERS`.
- Diagrams in Mermaid inside Markdown so they render on GitHub and stay reviewable.
