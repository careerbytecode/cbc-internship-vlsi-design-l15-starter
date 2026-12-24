# Changelog

## v2.8 (Level 14 Mentor)
### Added
- docs/START_HERE.md: 5 steps for a new student
- tools/mentor.py: find beginner mistakes, 3-level hints, plain error words
- project/QUIZ.json and project/ISSUES.md: a quiz and 5 good first issues
- tests/test_mentor.py: 6 tests for the mentoring tools

## v2.7 (Level 13 Architect)
### Added
- project/DESIGN.md: requirements, capacity, architecture, data model, failure modes, SLO
- docs/adr: 3 decision records
- app/jobs.py: slow work in a queue with retries and idempotency keys
- openapi.json matches every route (tests/test_jobs.py)

## v2.6 (Level 12 Reviewer)
### Added
- Saved searches (app/saved.py), merged after 3 reviewed pull requests
- tests/test_saved.py: 12 tests, every mutant caught
- review.yml: the rubric runs on every pull request
- A pull request template with the review checklist

## v2.5 (Level 11 Guardian)
### Safer
- A bad Content-Length gets 400, never a crash (found by the fuzz test)
- Security headers on every answer (app/secure.py)
- 10 wrong API keys from one address = that address waits a minute
- Strangers never see what people typed
- 8 security checks in CI (tools/sec_check.py, .github/workflows/security.yml)

## v2.4 (Level 10 Optimizer)
### Faster
- Search by label uses an index (idx_answers_label)
- /api/stats counted by the database: 0 answers parsed in Python
- A cache for repeated questions (app/cache.py)
- gzip for answers over 1 KB (app/compress.py)
- A benchmark with budgets in CI (tools/bench.py, .github/workflows/perf.yml)

## v2.3 (Level 8 Deployer)
### Added
- CI on every push: lint, secret scan, tests on 3 Python versions (.github/workflows/ci.yml)
- CD on a v* tag: build, deploy hook, live /ready check (.github/workflows/deploy.yml)
- tools/build.py (SHA-256 manifest), tools/migrate.py, tools/deploy.py (health gate), tools/rollback.py
- deploy/dev, staging, prod .env.example (names only)
### Settings
- GitHub secret DEPLOY_HOOK_URL, variable LIVE_URL

## v2.2 (Level 7 Integrator)
### Added
- Partner client (app/partner.py): timeout, retries with backoff, 429 waits, Idempotency-Key, ETag cache
- POST /hooks/partner: signed webhooks, each event once
- GET /ready: database + settings check
- openapi.json, Dockerfile, render.yaml
### Settings
- PARTNER_URL, PARTNER_TOKEN, WEBHOOK_SECRET from the environment

## v2.1 (Level 6 Team Player)
- GET /api/range and GET /api/version, 4 team tests, CI, every change reviewed in a PR.

## v2.0 (Level 5 Builder)
- 6 customer features (export, search, stats, batch, answer, docs), each accepted.

## v1.1 (Level 4 Problem Solver)
- 8 bugs from user reports fixed, each proven by its report.

## v1.0
- The Level 3 mini app.
