# aeo-loss-diagnosis

An agent skill that explains why ChatGPT, Claude, Gemini and Perplexity recommend your competitors instead of you. For each buying question you lost, it opens every cited URL, records who owns the page, classifies the loss as one of six causes, and proposes one fix that names the exact page, source or fact. It ends with a ranked action list in `aeo/losses.md`. Works with Claude Code, Cursor and similar agents.

```
npx skills add arm-pz/aeo-loss-diagnosis
```

Also on ClawHub: https://clawhub.ai/arm-pz/skills/aeo-loss-diagnosis

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). It needs `python3` (standard library only).

Check it loaded: the skill `aeo-loss-diagnosis` appears in your agent's skill list.

## Ask it things like

- "Why does ChatGPT keep recommending Gusto instead of us for payroll?"
- "I saved 30 AI answers for our buying questions. Which losses should I fix first?"
- "AI says we have no email feature, but our site documents it. Where is it getting that?"
- "Perplexity cites a roundup that lists three competitors and not us. What do I do?"

## The six loss classes

`missing-information`, `weak-positioning`, `missing-third-party-coverage`, `wrong-facts`, `technical-access`, `not-a-fit`. Each loss gets exactly one, because each needs a different fix. `references/loss-classes.md` has the decision order.

## What it does not do

- It does not build the question set or collect the answers. Use [OpenAEO](https://github.com/wespreadjam/openaeo) for that first audit, then bring the saved answers here.
- It does not diagnose Google indexing or ranking (use `diagnose-search-visibility`), crawl your site (`seo-crawl`), or write the fixed pages.
- It never edits your site, publishes, or contacts anyone. It produces a report.

How it differs from the rest: OpenAEO is a whole audit, and the many `aeo-audit` repos check whether your own pages are readable by AI. This skill starts from answers you already lost and works backwards to the cause, with a validator that rejects any action that has no opened source behind it.

Search-capture idea (step 4) from Jam ([@spreadjam](https://x.com/spreadjam)): ["steal this little AEO hack"](https://x.com/spreadjam/status/2129062456131772660).

Method adapted from "how to win in the age of AI search" by dawood ([@notdwd](https://x.com/notdwd), marketing at [Jam](https://www.spreadjam.com/)): [original post](https://x.com/notdwd/status/2128961952403849361). The diagnosis method is theirs; this skill restates it as a checkable procedure and adds the ledger validator.

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | The 10-step method |
| `references/loss-classes.md` | The six classes, decision order, how to read evidence |
| `references/ledger.md` | Evidence ledger shape and the rules the validator enforces |
| `references/search-capture.md` | How to capture and read what Claude searches before it recommends anyone |
| `scripts/loss_ledger.py` | `check` and `render` a ledger; `command`, `probe` and `queries` capture and summarise Claude Code searches |
| `scripts/test_loss_ledger.py` | Self-check: `python3 -I scripts/test_loss_ledger.py` |
| `examples/ledger.example.json` | Filled sample (fictional company and URLs) |
| `evals/` | Prompts and trigger cases |

## Test results (0.1.0)

- Script self-check: 18 tests pass.
- `check_skill.py`: 0 fail, 2 warn (PyYAML not installed; description near the length limit).
- Trigger cases: 13 reviewed by hand, 0 executed in a live agent session.
- Not verified: `command`, `probe` and `queries` against a live Claude Code run (Claude Code isn't installed on the build box); the article says the command may need updating as Claude Code changes.

## Licence

MIT-0. See `LICENSE`.

Part of [Skillsmith](https://skillsmith.tech).
