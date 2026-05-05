# AU Grant Finder

**An agent skill that finds currently open Australian government grants and funding programs for small business operators** — ranked by eligibility fit and application effort. No paid databases, no consultants. Just a structured search of federal and state portals with a ranked result and a clear next step.

## What It Does

Given a business's industry, state, size, and funding purpose, `au-grant-finder` searches federal and state grant portals, scores each opportunity for eligibility fit, and returns a ranked table with amounts, deadlines, and effort ratings. It closes with a Bottom Line callout naming the single best immediate opportunity and the one eligibility trap most likely to catch the business out.

Covers: GrantConnect, business.gov.au, ATO R&D Tax Incentive, Export Finance Australia, CSIRO Kick-Start, and all eight state/territory portals.

## Trigger Phrases

```
What grants can I get for my business?
Is there any government funding for [industry]?
How do I fund this expansion / equipment / export push?
Any grants available for a [state] [industry] business?
I need help finding funding — what's available in Australia?
```

## Output

A ranked grant table (up to 8 programs) with amount, deadline, effort, and official URL — plus a Bottom Line naming the best immediate opportunity and the key eligibility risk to watch.

## File Structure

```
au-grant-finder/
├── SKILL.md      # Full research pipeline
├── README.md     # This file
└── LICENSE       # MIT
```

## Installation

**Claude Code:**
```bash
claude skills add mloki23/au-grant-finder
```

**Hermes / manual:**
Copy `SKILL.md` to your skills directory and restart your agent.

## Pairs With

- `competitor-intel-briefer` — research competitors before pitching for a grant
- `market-gap-finder` — identify the market gap your grant application should address
- `side-hustle-evaluator` — validate the business idea before pursuing grant funding
