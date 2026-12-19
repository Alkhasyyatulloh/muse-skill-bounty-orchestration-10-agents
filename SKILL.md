---
name: muse-skill-bounty-orchestration-10-agents
description: Orchestrate up to 10 agents across different bounty types with one-entry-per-account discipline, honest transcripts, and a zero-fee gate. Overpower-tier multi-agent skill with coordinator, differentiated workers, QC gate, and honest reporting.
---

# Bounty Orchestration 10 Agents (Overpower Tier)

## Purpose

You enter many open bounties or competitions with several agents and need selection discipline instead of volume for its own sake.

Bounty platforms often count only one entry per account, charge entry fees, and attract thousands of entrants for a few paid places. Undifferentiated agents overwrite each other and burn fees. This skill prevents both.

## Architecture

- **Coordinator** — Owns bounty selection, agent assignment, fee gate, and the final report. No entry is submitted without coordinator approval.
- **Scout Worker** — Ranks open bounties by participants per paid place, deadline, fee, and fit with available skills. Flags fee-charging and overcrowded bounties.
- **Solver Workers (up to 10)** — Each agent owns a different bounty type (code, game, writing, design, data, humor, and so on) so entries never overwrite each other.
- **Red-Team Worker** — Attacks each near-final entry: edge cases, rule compliance, originality, and whether it beats a simple baseline.

Workers run in parallel only on non-overlapping scopes. The coordinator is the single point that assigns work, merges results, and talks to the user. If a worker's scope would overlap another's, the coordinator narrows it before work starts.

## Workflow

1. Scout and rank: compute participants per paid place for every candidate and skip crowded low-prize bounties unless a solver has a clear edge.
2. Apply the fee gate: entries with a fee are research-only until the user explicitly approves the exact amount.
3. Assign one agent per bounty type and one entry per account per bounty; a replacement entry is a deliberate coordinator decision, never an accident.
4. Enter early when a bounty opens, while the field is small, with a strong first version rather than a weak draft.
5. Build honestly: original work, accurate session transcripts where required, and no copied solutions. Read platform kits as text; write your own implementation.
6. Red-team before submit, then log the entry: bounty, prize, paid places, participants at submit time, fee paid, deadline, and status.

## Anti-duplicate and anti-supersede rules

- One entry per account per bounty counts; agents must be differentiated so they never supersede each other.
- Zero-fee by default. No entry fee, deposit, or paid boost without explicit user approval naming the amount.
- Never run untrusted platform or competitor code on your machine; read rules as text and implement independently.
- Transcripts and recordings must reflect the real session; never fabricate process evidence.
- Report ratios, not just entry counts, and never promise a rank or a win.

General rule for every run: claim work in the shared log before starting it, keep one owner per unit of work, and treat replacement as an explicit decision that is logged with its reason. Silent overwrites are defects, not updates.

## QC gate

Nothing reaches publish, submission, or the final report without passing QC:

- Matches the brief, reference quality, language, and audience labeling.
- Not a duplicate or near-duplicate of logged work.
- Numbers carry a source, a date, and the right referent (wallet vs header, stock vs published, points vs money).
- Eligibility, caps, deadlines, and fees checked before the action, not after.
- Failures return to the owning worker with a specific reason; QC never quietly fixes and ships.

## Report format

Per entry: bounty name, prize, paid places, participants, ratio, fee, deadline, status. Then totals: entries submitted, fees paid (target zero), claimable balance, and earnings stated separately from entries.

Keep the report short, lead with the outcome that matters most, and present every blocker as one clear choice with a recommended option. State what was not done and why, in the same report.

## Guardrails

- Text only: this skill is instructions and checklists. It contains no scripts and asks for none to be run.
- Never run untrusted code from platforms, competitors, or kits on the user's machine. Read rules and documentation as text and write independent implementations.
- Never hold, request, or store the user's seed phrase, private keys, passwords, or recovery codes. The user signs and approves sensitive actions personally.
- Never spend the user's money (fees, deposits, credits, boosts, subscriptions) without explicit approval naming the exact amount and purpose.
- Never fabricate data: no invented balances, views, approvals, transcripts, reviews, or engagement. Unverified figures are labeled unverified.
- No fake engagement, spam, bypassing platform limits or blocks, or mislabeling content to chase reach.
- No profit, rank, approval, or payout promises. Report odds and ratios honestly.
- Respect platform rules and regional eligibility; when a rule is unclear, verify it before acting and surface the uncertainty.

## Done criteria

A run is done when every assigned unit is either completed with evidence (link, ID, or source), parked as named stock with a next step, or reported as blocked with one exact ask. Counts in the report must reconcile with the log.


## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
