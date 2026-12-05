# Changelog

## 0.1.0 (2026-12-05)

- Initial release. Turns the loss-diagnosis method in "how to win in the age of AI search" by dawood (@notdwd, Jam) into a skill: pick the top lost buying questions, open every cited URL, classify each loss as one of six causes, propose one evidenced fix per loss, rank the actions.
- `scripts/loss_ledger.py`: `check` (evidence rules), `render` (aeo/losses.md), `queries` (search queries from Claude Code stream-json). 14 passing unit tests.
- Overlap check done against caffeinity-skills: partial overlap with `diagnose-search-visibility`, kept separate (question-level AI losses versus site-level Google and AI visibility). See README for boundaries.
- Tests: 14 script tests pass; check_skill.py 0 fail, 2 warn; 11 trigger cases reviewed by hand, not executed in a live session.
