# Changelog

## 0.2.0 (unreleased)

- Added step 9, citation outreach, with `scripts/citations.py`: `overlap` ranks cited pages by how many questions cite them across repeated runs and gives every rejected page a reason; `outreach` writes a sheet with contact, section and draft pitch; `compare` reports what changed between two citation logs. It never fetches pages or sends anything.
- Added `references/citation-outreach.md`, `examples/citations.example.json`, 15 tests, 3 evals and 2 trigger cases. Idea from a post by CrowdReply (@CrowdReply_io).
- `aeo/ledger.json` and `loss_ledger.py` are unchanged.

## 0.1.0 (2026-12-05)

- Added (pre-release follow-up): search capture from Jam's "steal this little AEO hack" post. `references/search-capture.md`; `loss_ledger.py command` prints a read-only `claude -p` capture command, `probe` summarises 3 runs (first search, added brands, own and competitor presence, fetched pages). 18 tests pass.

- Initial release. Turns the loss-diagnosis method in "how to win in the age of AI search" by dawood (@notdwd, Jam) into a skill: pick the top lost buying questions, open every cited URL, classify each loss as one of six causes, propose one evidenced fix per loss, rank the actions.
- `scripts/loss_ledger.py`: `check` (evidence rules), `render` (aeo/losses.md), `queries` (search queries from Claude Code stream-json). 14 passing unit tests.
- Overlap check done against caffeinity-skills: partial overlap with `diagnose-search-visibility`, kept separate (question-level AI losses versus site-level Google and AI visibility). See README for boundaries.
- Tests: 18 script tests pass; check_skill.py 0 fail, 2 warn; 13 trigger cases reviewed by hand, not executed in a live session.
