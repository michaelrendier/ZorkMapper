# Contributing to ZorkMapper

Contributions are judged on whether they keep the work *checkable*: every claim tied to code that produces it, a failure recorded with its diagnosis, and no number chosen because it makes the output look right.

## Licence of contributions

The project is under the GNU GPL v3.0 only (`LICENSE`). By submitting a contribution you agree it is licensed under the same terms. Third-party software and its licences go in `NOTICE` before they enter the code.

## Set up and check

Follow the installation instructions in the README, then run `python3 -m pytest -q`; it must pass before and after your change. Never use the system Python; use the repository's `.venv`.

## House rules

No fitted parameters; failures stay with their diagnosis; no target in the inputs; chase every anomaly to its source (`ContextPlease/AI_CONSTRUCTION_ARTEFACTS.md`). Label results `ESTABLISHED`, `OURS`, `THEORETICAL` or `OPEN`, with `:CALCULATED` where this repository's code produced them. Superseding wording is dated; nothing is silently deleted.

## Reporting

Open an issue with the command you ran and the output. A wrong result is the most useful kind of issue.
