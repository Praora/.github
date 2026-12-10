## What and why

<!-- Short description in English. Link the issue: Closes #123 -->

## Acceptance criteria covered

| Criterion (from the issue) | Test |
|---|---|
| | |

## Risk

- [ ] Touches money (`money` label, 2 reviewers, property + integration tests)
- [ ] Touches personal data (`pii` label, privacy review)
- [ ] Database migration (expand/contract, backward compatible)
- [ ] API contract change (`openapi.yaml` updated, no breaking change or version bumped)

## Checklist

- [ ] Identifiers, comments and commits in English; UI copy only in i18n (pt-BR)
- [ ] Tests added and green locally
- [ ] Observability added (metrics/logs/traces), no PII in logs
- [ ] Docs / ADR / runbook updated
- [ ] Screenshots or recordings for UI changes (abstract test data only)
