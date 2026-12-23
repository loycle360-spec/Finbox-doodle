# Finbox-doodle — Proactive Satisfaction Spec (SHORT: placeholder repo)

- Repo: `loycle360-spec/Finbox-doodle` · Date: 2026-12-23 · Status: DRAFT — placeholder; scores are placeholders, unvalidated.
- Product: UNKNOWN - needs input. `README.md` contains only the title "# Finbox-doodle" (with BOM). Tracked files (verified via `git ls-files`): `.idea/.gitignore`, `README.md`, and `mcduck` — a gitlink/submodule entry (mode 160000) with NO `.gitmodules`, so its target cannot be resolved from this repo alone. No description on GitHub profile listing.
- User: UNKNOWN - needs input. Stack: UNKNOWN - needs input ("Finbox" hints finance; "doodle" hints sketch/prototype — hints are not evidence). Data model: UNKNOWN. State: placeholder/scratch repo.

## 1. Purpose

Target user and core job: UNKNOWN - needs input. Do not infer a finance product from the name.
Decisions needed: (1) What is Finbox-doodle — app, sketch/doodle, or experiment? (2) Who for? (3) What was `mcduck` meant to point to (URL/commit) — restore `.gitmodules` or remove the gitlink? (4) Keep, archive, or delete this repo?

## 2. Outcome table (placeholders — do not score yet)

| ID | Desired outcome | Imp. | Sat. today | Opportunity | In v1? |
|---|---|---|---|---|---|
| O1 | UNKNOWN - needs product definition | UNKNOWN | UNKNOWN | — | No |
| O2 | UNKNOWN - needs product definition | UNKNOWN | UNKNOWN | — | No |

Numeric scoring now would fabricate user needs. Replace after section-1 decisions + user interviews.

## 3. Scope

In v1: resolve `mcduck` gitlink (document target or remove), decide keep/archive/delete, then — only if a product is defined — prototype one core loop. Out of scope: any finance handling, payments, or data collection until a real spec exists (finance = regulated-adjacent; never scaffold payments from a name).

## 4. Acceptance criteria (template)

None testable until product defined. Draft shape for later: Given/When/Then per outcome incl. one error/recovery case each. First testable criterion available today: Given a fresh clone, when `git submodule status` runs, then no dangling-gitlink error occurs (after `mcduck` resolution).

## 5. Data model

UNKNOWN - needs input. Default until defined: collect nothing, store nothing, no accounts, no network calls.

## 6. Non-functional requirements (defaults)

No secrets in code (env-only) once code exists; add `.gitignore` (repo has none — only `.idea/.gitignore` for IDE files). Validation/auth/RLS/HTTPS: N/A pre-code; mandatory design topics IF finance/accounts ever scope in (per-user isolation, audit trail, POPIA review). Performance/mobile/accessibility: set measurable budgets at prototype. Errors: plain-language recovery paths. AI cost cap: required before any paid-API feature. Observability: none until product exists.

## 7. Build rules for AI agents

Do not invent a product from the repo name. First task = `mcduck` resolution + decision record. Thereafter: one outcome at a time, test first, minimum to pass, list changes/assumptions/unverified, no features without spec update.

## 8. Verification gates

Today: fresh-clone check passes (no dangling submodule). Future: tests + secret/dependency scans + manual auth/data review before any real data; separate test/live if networked; reversible releases.

## 9. Definition of Done

- [ ] `mcduck` resolved or removed; clone verified clean.
- [ ] Product/user/stack decisions recorded (or repo archived by owner).
- [ ] If proceeding: README describes real product; prototype passes agreed criteria.
- [ ] Satisfaction measurement planned with real target users (section 10).

## 10. Satisfaction measurement

Not runnable until a product/user exists. Template for later: 5+ target users, per-outcome 1–10 + verbatim; weighted index Σ(Imp×Sat)/ΣImp; PMF ≥40% "very disappointed" target; pre-set go/no-go (e.g. index ≥7 to continue). Keep dated history; ESTIMATE flags removed only with user data.

## 11. Current gaps (audit, read-only)

Verified: only 3 tracked entries (`.idea/.gitignore`, `README.md`, `mcduck` gitlink); no code/tests/CI/`.gitignore`/licence.
Gaps: dangling gitlink `mcduck` without `.gitmodules` (breaks clean submodule init); product/user/stack/data UNKNOWN; no hygiene files. Nothing fixed by this spec.
