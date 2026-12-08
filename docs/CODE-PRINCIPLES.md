# Code principles

These principles are guidelines, and none of them is binding. They guide how a change is written.
They don't decide whether a change is made, they aren't a review gate, and
they are never on their own a reason to refactor. A reviewer may point to a
principle, but a principle alone is never a blocking finding, and a reviewer
doesn't ask for refactoring outside the change's scope.

They are a working-model convention set by the operator, so no RFC was
needed. For how work is tracked and reviewed, see
[WORKING-MODEL.md](WORKING-MODEL.md).

## The principles

The operator's text, as given:

<!-- vale off -->
- Single responsibility
- Reviewability (functions under 30 to 40 lines and files under 300 lines where practical; guidelines, not limits)
- Low complexity
- Cohesion
- Explicit contracts
- Minimal dependencies
- Operational safety
- Testability
- Consistency
- Documentation
- Continuous simplification
- The closing check: could a competent engineer unfamiliar with the code understand, test and safely modify it without excessive investigation?
- The limit: these are persistent objectives, not a reason for large unsolicited refactoring. Prefer small, independently reviewable changes with clear verification.
<!-- vale on -->

## The whole feature

The sections above judge one change at a time. These guidelines judge the feature as a whole, and they add no CI check or review gate.

1. **Standard part first.** Before own code does a job that an established library, protocol feature or platform part does, the plan or pull request names the part it considered and why it doesn't fit. A small dependency beats an own parser, verifier, server, retry or wait. "Minimal dependencies" is no reason to write our own.
2. **One current-design page for each feature,** at most about 300 lines, changed in the same pull request that changes behavior. A plan is scaffolding: closed decisions move to the archive, and a plan stays readable in one sitting.
3. **Code and comments stand alone:** no decision, case or row numbers.
4. **The riskiest part first:** build the thinnest slice that runs end to end, with the part of highest authority in it, before anything gets wider.
5. **A size budget for each feature, set at the start.** When source, tests or plan pass twice the budget, work stops for a maintainer's decision.
6. **Every pull request body says what it simplified.** A round of work says what it removed, and a round that only adds says why.

## How a change uses them

- A codex review brief asks one extra question: could an engineer new to the
  code understand, test and safely change it?
- A PR body says what the change simplified and how it was verified.
- A PR body says how the change fits the size guidelines.

### What CI checks for size and structure

- No CI check fails a PR on a line count. When a PR changes a text file (not a
  symlink or a binary file) of more than 400 lines, CI shows a warning on that
  file. A file's length never fails the PR.
- In Python (the files that ruff reads: `*.py` and `*.pyi` files and notebooks,
  plus any script that a repo names in ruff's `extend-include`), CI fails a
  function that breaks one of four ruff rules at ruff's default limits: `C901`
  (complexity), `PLR0912` (branches), `PLR0913` (arguments) and `PLR0915`
  (statements).
- A function that broke a rule when the check was switched on carries a
  `# noqa` mark with the rule code. A PR may remove a mark, and must remove it
  when the function no longer breaks the rule.
- A required check fails a PR whose code breaks those rules more often than its
  base. The check uses ruff to count the breaches in both, with every
  suppression comment ignored, so a mark or a file-level `noqa` doesn't hide a
  new breach. Review still checks a PR that fixes one breach and adds another,
  a change to ruff's settings that hides a breach, and Python files that ruff
  doesn't read with the repo's settings, such as `*.pyw` files.
- When a rule doesn't fit a case, say why in the PR. A maintainer can then
  change that repo's ruff settings, and the change shows in the diff.
- To run the check locally, use `ruff check .` (in dmf-promsd,
  `scripts/check.sh`). The breach count runs only in CI. Each repo's
  CONTRIBUTING file says where to run it.
