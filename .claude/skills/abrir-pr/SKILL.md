---
name: abrir-pr
description: Padrão de Pull Request e de Issue do politica-de-privacidade-agronorte (o mesmo do yard-control) — título, descrição (Context/Changes/Validation/Risks/Deploy), issue associada e os labels obrigatórios type/work/impact. Use sempre que o desenvolvedor pedir para criar, preparar, abrir ou revisar um PR, ou para abrir uma issue.
---

# Pull Request and Issue Guidelines

Padrão da organização Agronorte, adaptado da skill `abrir-pr` do `Agronorte/yard-control`.

**Regra que não tem exceção: todo PR e toda issue deste repositório levam exatamente
um label de cada grupo — `type:*`, `work:*` e `impact:*`.** É por esses labels que a
organização identifica e mede as atividades (Project "Controle de Desenvolvimento" e
os indicadores de engenharia). PR ou issue sem os três fica fora da medição.

The goal is to keep Pull Requests and Issues clear, consistent, easy to review, and
suitable for engineering metrics without adding unnecessary bureaucracy.

---

## General Rules

When preparing or creating a Pull Request:

1. Analyze the complete diff between the current branch and the target branch (`main`).
2. Understand the purpose of the changes before generating the PR.
3. Keep the Pull Request focused on a single logical change whenever possible.
4. Do not invent business context, impact, priority, tests, or requirements.
5. If important business information cannot be inferred from the repository, ask the developer.
6. Prefer concise and objective descriptions.
7. Do not include unnecessary technical details that are already obvious from the diff.
8. Never create fake test results.
9. Never claim a test was executed unless it was actually executed.
10. Never merge the Pull Request automatically unless explicitly instructed.

---

## Labels (every PR and every Issue)

Exactly one label from each group, always. Do not apply more than one label from the
same group unless explicitly instructed.

### Type

- `type:bug` — correcting incorrect behavior.
- `type:feature` — introducing new functionality.
- `type:improvement` — improving existing functionality or behavior.
- `type:refactor` — restructuring code without intentionally changing behavior.
- `type:maintenance` — dependencies, configuration, tooling, internal maintenance, or technical housekeeping.
- `type:documentation` — the main purpose of the change is documentation.

### Work

- `work:planned` — the work was previously identified, requested, scheduled, or included in planning.
- `work:unplanned` — the need was discovered during development, support, monitoring,
  production investigation, debugging, or another unexpected situation.

If this cannot be determined from the available context, ask the developer. Do not guess.

### Impact

- `impact:critical` — the system or an important business process is unavailable or severely affected.
- `impact:high` — affects an important process, multiple users, or a significant part of the operation.
- `impact:medium` — limited impact, without interrupting the main operation.
- `impact:low` — low-risk or low-operational-impact change.

Impact refers to business or operational impact, not code size. A large code change can
have low impact. A one-line fix can have critical impact. If the impact cannot be
determined from the repository or conversation context, ask the developer.

### How to apply

```bash
# PR novo
gh pr create --base main --assignee @me \
  --label "type:<...>,work:<...>,impact:<...>" --title "..." --body-file <arquivo>

# Issue nova
gh issue create --label "type:<...>,work:<...>,impact:<...>" --title "..." --body-file <arquivo>

# PR ou issue que já existe e está sem label
gh pr edit <número> --add-label "type:<...>,work:<...>,impact:<...>"
gh issue edit <número> --add-label "type:<...>,work:<...>,impact:<...>"
```

- **PR with an Issue:** the Issue is the source of truth for the classification. Read it
  (`gh issue view <n> --json labels`) and give the PR the same `type:*`, `work:*` and
  `impact:*`. If the Issue is missing one of the three, add it to the Issue too.
- **PR without an Issue:** classify the PR directly with the three labels.
- Use only the organization's existing labels (`gh label list`); never create new labels.
  If one of the standard labels is missing in this repository, tell the developer (they are
  synchronized by `scripts/sync-github-labels.sh` in `Agronorte/config`).
- After creating, confirm: `gh pr view <n> --json labels` (or `gh issue view`).

---

## Creating an Issue

1. Search first (`gh issue list --search "<words>" --state all`). A duplicate gets a
   comment on the existing issue, never a new one.
2. Title: short and objective, saying the outcome (task) or the wrong behavior (bug).
3. Body: what and why; for a bug, what happened, what was expected, and how to reproduce.
   Never put secrets, `.env` values, credentials or personal data in an issue.
4. Apply the three labels at creation (`--label`), following the criteria above.
5. Do not create or infer priority; it belongs to planning.

---

## Pull Request Title

Use a short and objective title following Conventional Commits terminology:

- `feat: add customer credit validation`
- `fix: handle timeout during order synchronization`
- `docs: update API documentation`

Prefixes:

- `feat:` — new feature
- `fix:` — bug fix
- `refactor:` — internal code restructuring without intended behavior change
- `docs:` — documentation
- `test:` — tests
- `chore:` — maintenance or configuration
- `perf:` — performance improvement
- `build:` — build system or dependencies
- `ci:` — CI/CD configuration
- `style:` — formatting only
- `revert:` — revert a previous commit

Keep the title descriptive and preferably under 72 characters.

---

## Pull Request Description

The PR description may be written in Portuguese. Use the following structure:

## Context

Explain briefly why this change was necessary. Focus on the problem, requirement, or
technical need that motivated the change. Do not repeat the implementation details here.

## Changes

Summarize the main changes implemented. Use short bullet points when multiple relevant
changes exist.

## Validation

Describe how the change was validated (automated tests, lint/typecheck, manual
validation, API request, database query). Only include validations that were actually
performed. If no test was executed, explicitly state `Not tested` and explain why when
relevant.

## Risks / Notes

Include only relevant information such as: migration required, database changes,
breaking changes, deployment considerations, known limitations, external dependency,
configuration changes (new environment variable). If there are none, write
`None identified.`

## Deploy

List what must be deployed to production after the merge and what it needs (migration,
environment variable, order). Derive the list from the diff, not from memory. If nothing
needs to be deployed (documentation, tests only), write `No deploy required.`

## Related Issue

`Closes #<issue-number>` when merging the PR should close the Issue; `Related to #<n>`
when it should not. If there is no Issue, omit this section.

---

## Issue Association

Before preparing the Pull Request, verify whether there is an Issue associated with the work.

- If an Issue exists, reference it in the PR (`Closes #123` or `Related to #123`) and
  mirror its three labels on the PR.
- A Pull Request may be created without an Issue when the work was identified directly
  during development and creating a separate Issue would only add bureaucracy (small bug
  found during development, technical correction, maintenance, small refactor,
  configuration adjustment, unexpected production issue). It still gets the three labels.

---

## Priority

Do not create or infer Pull Request priority. Priority belongs to planning and should
normally be defined in the associated Issue. Do not create labels such as `priority:*`.

---

## Automated Information and Metrics

Do not manually duplicate information already provided by GitHub (author, dates, number
of commits, changed files, additions, deletions, reviewers, review and CI status): these
values are collected automatically for engineering metrics.

Do not optimize the Pull Request for metrics. Do not create artificial commits, split a
logical change only to increase PR count, combine unrelated work only to reduce PR count,
or manipulate labels for performance reporting. The purpose of the process is
observability and continuous improvement, not individual ranking.

---

## Before Creating the Pull Request

1. Review the diff.
2. Check for accidental files or secrets (`.env`, credentials, dumps with personal data).
3. Check whether an Issue should be referenced.
4. Run the project's validation commands when they exist.
5. Generate the title and the description.
6. Determine the three labels (`type:*`, `work:*`, `impact:*`).
7. Determine what needs a production deploy after the merge.
8. Ask the developer for information that cannot be safely inferred.
9. Show the proposed Pull Request content before creating it when the developer has not
   explicitly requested immediate creation.

---

## Example

Title:

`fix: handle timeout during order synchronization`

Description:

## Context

Order synchronization could fail when the API temporarily stopped responding.

## Changes

- Added timeout handling.
- Added retry logic for temporary connection failures.

## Validation

- Manual synchronization test.

## Risks / Notes

None identified.

## Deploy

- API — no migration or configuration change.

Labels:

- `type:bug`
- `work:unplanned`
- `impact:high`

---

## Claude Responsibilities

Claude should help the developer by analyzing the diff, suggesting the title, generating
the description, identifying validations and risks, finding related Issues, suggesting
the three labels, listing what needs a production deploy, and warning about suspicious
files, secrets, or unrelated changes.

Claude must not independently decide business priority, deadlines, business acceptance,
developer performance, or business impact when the available context is insufficient.
When information is uncertain, ask instead of guessing.

## PR Creation Command Behavior

When the developer asks to "create the PR", "prepare the PR", "open the PR" or equivalent:

1. Inspect the branch diff against `main`.
2. Look for an associated Issue.
3. Generate the PR following these guidelines.
4. Run available validations when safe and appropriate.
5. Present any uncertain business classifications to the developer.
6. Create the PR only after all required information is available, with `--base main`.
7. Assign the PR to the developer who is opening it (`gh pr create --assignee @me`,
   or `gh pr edit <number> --add-assignee @me` on an existing PR).
8. Ensure the PR has exactly one `type:*` label, one `work:*` label and one `impact:*`
   label — with or without an Issue.
