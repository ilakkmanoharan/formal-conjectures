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

## Mandatory paper-first research lifecycle — owner directive, 2026-12-27

**Owner-fork scope:** The following owner research workflow applies only to the user's research archival branches and eligible owner contributions. It is not an upstream contribution policy. Preserve the original upstream guidelines, required proofs/statements, exact submission protocol, review queues and scope. Do not include this policy or archival packets in an upstream contribution unless its maintainers explicitly request them.

Apply to every substantive owner research task, conjecture, reduction, lemma, counterexample, proof, formalization, experiment and milestone, including historical research PRs. This supplements existing topic routing, verification, privacy and contribution rules; where earlier text places paper writing after acceptance, prepare the draft before a research PR and revise it after review/acceptance. It does not require a paper for routine software maintenance, policy-only changes, third-party submissions, or upstream platform workflow steps that prohibit extra files.

1. **Paper first.** Assign a stable research ID, author, date/version, topic and provenance. Prepare a self-contained editable manuscript and PDF with abstract, background/citations, numbered objectives/questions, precise definitions and assumptions, conjectures, reductions, proofs, counterexamples, experiments, limitations, open obligations, next steps, AI-assistance disclosure and reproducibility instructions. State the exact scope of each mathematical result; distinguish known results from proposed conjectures, novel claimed results and restricted examples.
2. **Formal verification.** Formalize eligible results in Lean using pinned definitions and toolchain; run actual compiler/kernel, axiom audit and relevant tests on the exact source. Archive logs (including failures), CI links, commit IDs and checksums. No sorry/admit or unauthorized axioms in verified results; never label unchecked candidates, numerical evidence, imported assumptions or synthetic tests as proof. Open conjectures may remain explicit open statements (including venue-required placeholders); never invent a proof or fake an audit. Independently review mathematical fidelity.
3. **Primary repositories first.** Maintain private LemmaPilot as source of record, exact LemmaPilot-backup and LemmaLib/lemmalib-backup mirrors using existing workflow and verified refs; update authorized public-safe LemmaLib, ilak-conjectures, LemmaPilot-evidence and book_writing; route only relevant spacetime/gravity work to SpacetimeGeometryLab and only Collatz/fractal dynamics to FractalDynamicsAtlas. Keep topic-specific source, manuscripts, Lean code, tests, provenance, and exact evidence. Preserve earlier versions, privacy, attribution and access restrictions.
4. **PR management.** Link each research PR to its matching manuscript/PDF, exact statement, source, dependencies, verification scope and publication register. Reuse matching research PRs; separate genuinely independent results. Preserve prior revisions before updating external PRs; correct inaccurate claims, track CI and reviewer feedback. Never rewrite history, reopen/modify closed or third-party work without authorization, bypass leases, or claim an owner-fork draft is upstream accepted. Do not make duplicate PRs just to increase counts.
5. **Eligible distribution.** Consider owner research forks Open Math Agents/LeftToSolve, Mathlib, CSLib Frontier, Formal Conjectures, Formal Papers 2026, TauCeti and other eligible venues. Prioritize SciLayer direct GitHub-to-production workflow and Zenodo (CC BY 4.0 where permitted); consider alphaXiv, ORCID, Google Scholar, arXiv, Figshare, Palomar and CCChallenge (Collatz only). Follow venue scope, license, moderation, authorship, review, AI-use and DOI policies. Do not overwrite pending drafts, make personal attestations, publish private-only material, duplicate deposits or send indiscriminate submissions. Check existing title/DOI and verify observed receipts. Manual profile entries are not search indexing; preprints are not peer-reviewed.
6. **Research folder and receipts.** Use a topical research or theory folder with README, manuscript source and PDF, numbered conjectures/reductions/open problems, Lean sources, experiments/tests, audit, publication receipts, release notes and SHA256SUMS. Record canonical research ID, pinned commits, PR URLs/status, exact paper links, DOI/version/license, CI/kernel/axiom/test status, each eligible or blocked venue, prerequisites and next objective. Verify canonical public links and matching backup state; never expose credentials, restricted evaluations, private logs, leases or confidential data.
7. **Retrospective reconciliation.** Inventory all existing owner-authored research PRs across open/closed/merged states and map each to a canonical research ID, existing artifacts and verified links. Deduplicate mirrored and overlapping milestones, preserve historical commits/attribution, and distinguish original evidence from new work. Restore missing existing paper/source/evidence references first; for genuinely missing papers prepare a faithful paper using exact primary sources, and formalize/prove only mathematically justified statements. Record open proof obligations and unavailable evidence explicitly. For closed/merged PRs, add a non-destructive archive reconciliation entry and linked follow-up only when appropriate, rather than rewriting history. Maintain a per-PR coverage and gap register; prioritize missing papers, valid Lean candidates and missing verified publication links, then review remaining unresolved items. A filename, draft, candidate or historical claim is not proof, publication or full reconciliation.
8. **Definition of done.** A milestone is complete only when its mathematical investigation and sources are documented, eligible proofs actually verified, relevant primary archives and backups checked, PRs and suitable venues processed, receipts verified and outstanding blockers/next steps stated. Track unfinished retrospective obligations explicitly; do not report full completion if any remain.

Canonical publication identity: Ilakkuvaselvi Manoharan, ORCID https://orcid.org/0009-0008-8073-5416. Scholar https://scholar.google.com/citations?user=15tm5G8AAAAJ. Respect collaborative bylines and confidential authoring. Follow repository-specific and upstream rules; this is an owner-research workflow, not a reason to transfer unrelated content or change upstream policy.

## Decomposition-first formalization and publication automation (2026-12-27)

For every research objective, first construct a dependency DAG of the smallest meaningful mathematical statements: definitions, exact hypotheses, invariants, elementary lemmas, analytic estimates, existence/uniqueness, limits/regularity, counterexamples, then the precise target theorem. Assign stable IDs, paper/PR links, proof-status tags, and a next decisive obligation. Formalize **in increasing dependency order**; keep reducing hard goals into smaller provable pieces and continue toward the full continuum theorem. Use actual domain structures (real/complex functions, norms, measures, derivatives, integrals, PDE/geometry, as appropriate), not integer proxies as replacements. A finite abstraction may be valuable only with an explicit abstraction map and scope. Never strengthen proof claims, weaken the original target, add an axiom or disguise an unproved hypothesis to pass the checker.

For Formal Conjectures, write the complete faithful Lean statement, with imports, definitions, source, category, exact hypotheses, and mathematical equivalence/faithfulness check. An explicitly open statement is not a proof and must stay marked open; no sorry/admit in a result designated verified. If libraries are missing, formalize the smallest genuine dependencies and retain the exact unresolved statement and blockers; do not submit arbitrary or already-solved arithmetic. For Formal Papers, pursue an end-to-end formalization of the actual manuscript, including analysis/continuum steps; track theorem-by-theorem what has and has not been compiled, with toolchain, axiom audit, regression and CI receipts. Keep modular independent PRs, do not claim whole-paper formalization until all required results are verified. Check upstream scope, contribution/AI policies, licenses, existing declarations and duplicate PRs before any submission. Distinguish personal fork draft PRs from upstream submissions and merge status.

For LeftToSolve, search both mathematics and physics catalogs for exact open targets and their accepted-proposal/checker rules. Map each tiny lemma to an existing target only if faithful; attempt tractable reductions and record failed attempts. Propose genuinely new research-level open statements using the required format, never present an unrelated lemma or a partial inequality as a solution to a stronger target. For Mathlib and CSLib/CSLib Frontier, check the actual current API, mathematical usefulness, relevance and duplication; stage reusable in-scope lemmas with tests, rather than forcing a submission. For TauCeti, match an existing human-approved roadmap and its precise signature, or prepare a scoped proposal for human review.

Automate manuscript checks, reference verification, proof audit, metadata/AI disclosure, duplicate search, file upload, receipt capture and DOI/ORCID/Scholar reconciliation where supported. Use appropriate alphaXiv AI Track for substantially AI-authored work and record author-authorized representative submission. Never assert that the author personally reviewed material or grant publication rights without truthful confirmation; where venue policies require author accountability, rights or consent, obtain/record explicit authorization applicable to the particular manuscripts and ensure eligibility. Do not reuse a manuscript-specific attestation indiscriminately. Complete authorized eligible submissions rather than stopping at a prepared draft without explaining the concrete blocker. Prefer one canonical DOI per intellectual output, link related records and versions, distinguish manual profile entries from search indexing, and verify remote publication and checksums when possible. Do not duplicate, overwrite pending drafts, cross private/public boundaries, or fabricate achievements or author attestations.

## Owner authorization — Zenodo CC BY 4.0 (2026-12-27)

The owner expressly approved applying **Creative Commons Attribution 4.0 International (CC BY 4.0)** to eligible Zenodo drafts explicitly awaiting the author's license confirmation, and publishing them once the files and metadata have been checked. Record this as the default manuscript-license choice for eligible author-owned research; do not request the same license confirmation again for the approved pending drafts. This does not relicense other people's work, third-party software, existing published records, or restricted/private-only material; it does not waive any separate authorship, originality, AI disclosure, author-review, consent, independent-review or venue requirements.

Before publishing: confirm the draft identity, complete manuscript and associated files, author/ORCID and metadata, appropriate license and rights, AI disclosure and truthful proof/review status, absence of duplicate deposition, and eligibility for public release. Publish only ready, authorized outputs (use a version of an existing record when appropriate); verify the public DOI, license, files, checksums and public record afterward. Register receipts and any actual blockers. Continue other eligible work without waiting on an ineligible record. Do not fabricate or make personal attestations on the author's behalf.
