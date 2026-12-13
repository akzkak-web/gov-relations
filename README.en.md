# gov-relations · A practical playbook for working with Chinese government agencies

> An operational skill for SME founders, BD and government-affairs leads: how to find the right office, understand decision and budget cycles, write the right document type, negotiate in tiers, and get paid — without crossing compliance lines.

**It does not teach you how to "build relationships". It teaches you how to get things done.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## What it is

An [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills): one `SKILL.md` entry point plus `references/` loaded on demand. Chinese content; this file is an English overview.

Compatible with DeepSeek Harness, Claude Code, and any tool that follows the `SKILL.md` + `references/` convention.

## The two failure modes it targets

1. **Asking the wrong person.** You assume you need the top official; the decision actually sits with a division chief or a section officer.
2. **Writing the wrong document.** A `报告` (report) that contains a request is not just impolite — under Chinese official-document rules a request embedded in a report is invalid; you need a separate `请示` (request for instructions).

Two more, specific to 2024 onward:

3. **Promising what cannot be promised.** Tax rebates, zero-price land and "refund after collection" arrangements are high-risk items after the *Fair Competition Review Regulation* (State Council Order No. 783, effective 2024-08-01).
4. **Not getting paid.** Budgets, acceptance sign-offs, audits and leadership turnover each can stall payment. There are legal tools; most SMEs don't know them.

## Three principles

1. Government relations is not "winning over one person" — it is *the right person, the right door, the right ask*.
2. An official answers first to their own KPIs and risk exposure. Help them hit the target and reduce risk, then raise your request.
3. **Clean and close** (亲清) is the floor, not a slogan. The only legitimate "benefit" you offer is political material and delivery capability — never money.

## What's inside

```
SKILL.md                       entry: principles, five-step method, output contract, hard constraints
references/
  playbook.md                  full five-step method; where to look things up; two-track model; post-meeting 24h
  documents.md                 document-type table (函/请示/报告/意见/方案), templates, official-document rules
  government-needs.md          two-axis model (risk appetite × time horizon) — for shaping materials only
  compliance.md                red lines, fair-competition review, bribery-response SOP, gift/hospitality limits
  payment.md                   four payment traps, contract clauses, legal remedies
  negotiation.md               tiered negotiation (full / partial / minimum) + walk-away criteria
  procurement.md               five common tender violations, challenge & complaint remedies, pre-bid checklist
  templates.md                 scripts: switchboard, division call, WeChat, 3+2 minutes, follow-up
  checklists.md                pre-visit, materials, decision chain, compliance, risk, project stages
  district-example.md          anonymised local example ("who to ask + how to look it up"), no phone numbers
examples/
  before-after.md              rewrite walkthrough: spoken request → one-pager → 请示
  evals.md                     6 regression tests: visit / 请示 / report / bribery / late payment / refusal
```

## Installation

```bash
# DeepSeek Harness
git clone https://github.com/akzkak-web/gov-relations.git ~/.dsh/skills/gov-relations

# Claude Code
git clone https://github.com/akzkak-web/gov-relations.git ~/.claude/skills/gov-relations
```

Copy the whole folder — `references/` is part of the skill.

## What it deliberately does not do

- **No contact details.** No phone numbers, no officials' names, no policy document numbers anywhere. Facts go into a "to verify" checklist for you to confirm on official channels.
- **Not legal advice.** Administrative reconsideration, litigation and criminal exposure require a lawyer.
- **No "relationship tricks".** It does not describe or judge individual officials.
- **No workaround for bribery.** Cash, gift cards, "consulting fees", third parties, relatives — none. Asked to "show some appreciation", the skill refuses and offers compliant alternatives.

## License

[MIT](LICENSE) © 2026 gov-relations contributors

See [README.md](README.md) for the full Chinese documentation and [CHANGELOG.md](CHANGELOG.md) for version history.
