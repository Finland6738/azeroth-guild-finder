# 0015. Automatic rules: CI, a docs rule and the wiki sync

- Status: Accepted
- Date: 2026-11-08 (same approach as azeroth-unspoken, ADR 0022 there)

## Context

Automated merges ([ADR 0013](0013-git-flow-and-automated-shipping.md)) are only safe if the rules are enforced by machines.

## Decision

1. **CI** (`ci.yml`, job `Tests`): documentation checks (`tools/check_docs.py`: relative links, wiki sidebar and links, ADR index, privacy scan for emails and personal paths, LF endings, the docs rule's own cases) and, from milestone M1, the offline addon tests.
2. **Docs rule** (`docs-check.yml`, job `Docs rule`): a pull request that changes `AzerothGuildFinder/` must also change `CHANGELOG.md` and a documentation file, unless it has the label `no-docs-needed`.
3. **Wiki sync** (`wiki-sync.yml`) as in [ADR 0014](0014-github-wiki-generated-from-docs-wiki.md).
4. **DCO** (`dco.yml`): an advisory warning for external commits without a sign-off.
5. **Branch protection on `main`**: `Tests` and `Docs rule` required, also for administrators; no required reviews; no force pushes; no deletion.
6. Actions are pinned to a commit and declare the least permissions they need.

## Consequences

- Positive: no merge with failing checks; docs and wiki travel with the code.
- Negative: a pull request that touches the addon needs a changelog entry and a doc (or the label).

**Amendment (2026-12-26).** The owner decided that no workflow runs tests on a push or a pull request: `ci.yml` (job `Tests`, point 1) is deleted and `Tests` is no longer a required check (point 5; `Docs rule` stays). The gate is now the run on the computer before the pull request: `tools/ship_step.py` ([ADR 0013](0013-git-flow-and-automated-shipping.md)) runs `tools/check_docs.py`, `tools/check_package.py` and `Tests/run_tests.py`, then waits for the checks of the pull request; a pull request not shipped with it needs the same three commands run by hand ([CONTRIBUTING.md](../../CONTRIBUTING.md), section 4). What is lost is the run on Linux, where file names are case-sensitive; `Tests/run_tests.py` still fails on a TOC line whose case differs from the file.
