# Agent guidelines

Formal Conjectures states open mathematical problems in Lean 4. It is a statement
repository, not a proof repository: almost every problem is `sorry`.

**Do not add solved problems from arXiv (`FormalConjectures/Arxiv`), the OEIS
(`FormalConjectures/OEIS`), or MathOverflow (`FormalConjectures/Mathoverflow`). New
additions of solved problems from these sources are out of scope, even if they were settled
recently; add only open problems.** Solved statements belong here only as variants alongside
an open conjecture in the same file, as part of a dedicated problem list, or when updating
an existing `research open` entry after it is solved.

[CONTRIBUTING.md](CONTRIBUTING.md) is the reference for conventions, folders, and attributes.
Also follow any `README.md` in the directory that you change.

Use these detailed guides when the task needs them:

- [PROOFS.md](PROOFS.md) for proofs and `formal_proof` claims
- [STATEMENTS.md](STATEMENTS.md) for adding and reviewing statements

Do not disable the Palomar entry linter (`linter.style.formal_proof_palomar`) for a new link.
For a `research solved` problem, link `formal_proof` to a [Palomar](https://palomar-registry.org/)
entry. If no entry exists, create one first, then link to it. When a statement already has a
GitHub `formal_proof` link, do not replace it. Add the Palomar `formal_proof` link in addition,
and keep the declaration's existing `set_option linter.style.formal_proof_palomar false in`.

## Start with existing code

Follow the style of an existing file. Start by copying one from the same directory.

Search Mathlib, `FormalConjecturesForMathlib/`, and nearby problem files before you add a
definition, API, or notation. Search names and documentation with `rg`. Use `#check` to confirm
the type of a candidate declaration.

Put each problem in `FormalConjectures/<Source>/`. Keep closely related variants in the same
file. Put reusable mathematics in `FormalConjecturesForMathlib/`. That directory must not
contain `sorry`.

`FormalConjecturesTest/` tests only the repository tooling in `FormalConjecturesUtil/`. Do not
add tests for `FormalConjecturesForMathlib/` there. Put lemmas and sanity checks for a shared
definition in the `FormalConjecturesForMathlib/` file that defines it.

Problem files normally import only `FormalConjecturesUtil`.
`FormalConjecturesForMathlib/` files import only the required Mathlib modules.

## State the source faithfully

Read the cited source. Make the Lean statement, its docstring, and the source agree. Check the
order and scope of quantifiers, bounds, hypotheses, and all variants. Test empty and smallest
inputs. See [STATEMENTS.md](STATEMENTS.md) for the detailed checks.

State the unknown of a value question as a definition `<theorem>.answer := sorry` before the
theorem, and refer to it by that name in the statement. A tautological value is not a
mathematical solution.
Tag a theorem with `@[question]` when the source asks a yes-or-no question, and with
`@[question value]` when it asks for a value, rather than makes a claim.

## Write clear documentation

Write documentation in simple, concise technical English. Prefer short sentences, common
words, and one instruction or claim per sentence. Remove repetition and details that do not
help a contributor complete the task.

Use the same style for all repository communication. This includes issues, pull requests,
reviews, and comments.

Give each module a docstring with its sources. Give each `research open`, `research solved`,
and `textbook` theorem a concise docstring that states the problem. Explain a non-obvious domain
restriction when it is needed to exclude a degenerate case.

Use LaTeX for mathematics in problem docstrings. Use code formatting for Lean and Mathlib API
names. Do not put review notes or a proposed proof of an open problem in a Lean file.

## Keep the Lean simple

- Follow Mathlib naming conventions.
- Use local notation for notation that is specific to one problem.
- Omit type annotations that Lean can infer.
- Write placeholders as `by sorry`.
- Keep AMS tags in ascending order, such as `AMS 15 51`.
- Do not use a global `open Classical`. Use `open scoped Classical in` or provide a local
  `Decidable` instance.
- Do not add placeholder definitions, incomplete types, unused imports, debug code, or commented
  out code.

## Build the changed scope

Build every module that you change. Do not build the whole project locally for a problem-file
change.

```bash
lake --wfail build 'FormalConjectures.ErdosProblems.«361»'
```

Use the wider target only when the changed scope requires it:

```bash
lake --wfail build FormalConjecturesForMathlib  # shared definitions
lake --wfail test                               # repository utilities
```

`--wfail` turns warnings into failures, as CI does. Fix every warning in the changed scope.

## Write a readable pull request

Keep the pull request description concise and easy to scan. State what changed, why it changed,
and how you checked it. Include only formalisation choices, limitations, or reviewer notes that
affect the change. Remove narration, repetition, and unrelated detail.

Put reviewer notes in the pull request, not in Lean comments. To close several issues, repeat
the keyword: `Fixes #1, fixes #2`.

Before requesting review, check that:

- each changed module builds with `--wfail`
- each problem theorem has one `category` and at least one AMS tag
- module and theorem docstrings follow the source and cite it
- the statement handles its boundary cases
- `FormalConjecturesForMathlib/` contains no `sorry`
- the diff contains only intended files and changes

<!-- ilak-atomic-research-v1:start -->
## Mandatory atomic research PR and review-ready policy (owner repositories)

This policy supersedes earlier instructions to bundle independent papers or default to stacked draft PRs. It applies to every new and existing research milestone, subject to repository scope and upstream contribution rules.

1. **One independently reviewable mathematical contribution = one paper = one PR.** Decompose every theory into the smallest useful independently reviewable lemma, reduction or hypothesis. Give each atomic unit a stable research ID, exactly one standalone preprint (PDF and editable source), one primary mathematical claim/reduction, one explicitly named residual hypothesis (or state that none remains), and one corresponding Lean proof of the claimed result, wherever possible. Keep necessary helper lemmas inside the same unit only when they are not independent research contributions. Never combine separate preprints into an omnibus research PR.
2. **Proof-to-claim alignment.** State the exact Lean theorem, definitions, assumptions, dependencies, proof and axiom audit. If the full analytic statement is not formalized, identify the exact restricted lemma that actually compiled and mark the broader reduction/hypothesis as conditional/open. Do not use an unrelated arithmetic certificate to imply that a mathematical conjecture is proved; if no corresponding verified proof exists, record the concrete blocker and do not submit it as a verified proof. Preserve existing source, exact commit, toolchain, CI, timestamps, checksums and authorship.
3. **Paper first, then one minimal PR per paper in each applicable destination.** Write/publish or prepare the standalone paper before creating its PR. Include manuscript, reduction, hypothesis, Lean source, independent reproduction instructions/tests, evidence, and the paper/publication URLs. For four independent papers, create four individual PRs in every applicable repository. If already published as a broader paper, keep its historical DOI and split review units without inventing publications or duplicating DOI records; cross-reference the source. No duplicate pending PRs: supersede bundles only after replacement PRs and evidence have been verified; keep original commits and history.
4. **Ready for review by default.** Create normal, non-draft PRs as soon as the atomic research package is complete and reviewable. If an unmerged parent is required, create a non-draft stacked PR targeting the actual parent branch; identify the dependency and distinguish review-ready from merge-ready. Before marking ready, check the exact diff, proof scope, source and audit; list remaining mathematical assumptions and CI status. Do not claim an unresolved hypothesis is solved. Draft status is reserved for a genuinely incomplete package or an explicit platform requirement; explain any exception with a specific blocker and next action.
5. **Correct upstream routing.** An owner-fork PR is a reviewable PR in the author's copy, not an official upstream submission. Use upstream one-file conventions and the official assignment/batch/checker workflow when eligible; use a paper link rather than adding archive files where upstream forbids them. Check competing work, parent registration, scope, and duplication first. Submit eligible verified proofs to the actual upstream project promptly; maintain owner-repo PRs even when upstream is blocked. Never bypass platform requirements or submit open hypotheses as solved.
6. **Always return direct links.** Every completion report and publication register must list, individually for each research ID, the paper/preprint URL (and PDF/DOI when available), the corresponding PR URL in every applicable repository, the verified Lean source and CI/evidence link, and the exact review/merge/upstream status. If a destination is ineligible or blocked, state why and the next concrete action. No vague "published" or "submitted" claims without receipts. Continue all eligible destinations independently.
<!-- ilak-atomic-research-v1:end -->
