# Proving Ground

Three verification-first [skills](https://docs.claude.com/en/docs/claude-code/skills) for Claude Code.

A *proving ground* is where something is tested hard before it's trusted in the real world. These skills do that for software work. They share one conviction:

> **The repo can't certify itself.** Docs, comments, tests, changelogs, and status trackers describe what someone *believed* — not what's *true now*. Readiness and correctness come from evidence and from external ground truth, not from the artifacts agreeing with each other.

## The skills

| Skill | Reach for it when | What it enforces |
|---|---|---|
| **ground-truth-audit** | "is this ready to ship", "what's blocking launch", "audit this repo", "what's the *real* state of X" | Every finding tagged by evidence (verified / claimed / unverifiable). Doc claims aren't repeated as facts. A separate "needs live check" bucket. Severity by rubric. Blockers are self-disproved before they're reported. |
| **preflight-gate** | About to flip to live keys, cut over to prod, or otherwise start charging real money / sending real email / writing real user data | A fail-closed GO/NO-GO. Secrets verified **value-blind** — never printed. Live facts read from live systems, never from repo files. Anything unverified is NO-GO. |
| **adversarial-domain-review** | Reviewing tax, financial, legal/regulatory, pricing, unit, or date logic where a subtle error has real consequences | Correctness is measured against the **external authority**, not the repo's own spec. Assumes a bug exists and tries to prove it. Worked examples at the edges. Distinguishes a code bug from a *spec* bug. |

Each skill is self-contained in `skills/<name>/SKILL.md` and triggers on its own — you don't have to name it.

## Install

### As a plugin

```
/plugin marketplace add AidenHiew/proving-ground
/plugin install proving-ground@proving-ground
```

### Manually

Copy any individual skill into your skills directory:

```
cp -r skills/ground-truth-audit ~/.claude/skills/
```

Skills are portable across agent tools that follow the [SKILL.md format](https://agentskills.io/specification); the install step differs per tool.

## How these were built

Each skill was written test-first, following a RED → GREEN → REFACTOR loop:

1. **RED** — run a capable agent on a real task *without* the skill, and document exactly what it gets wrong.
2. **GREEN** — write the skill to fix those specific failures, and confirm the agent's behavior changes *with* it.
3. **REFACTOR** — close the loopholes the green run exposes.

For example, the baseline `preflight-gate` run pasted live-looking secret values into its report and trusted a repo file for production database state; the skill exists to stop exactly those behaviors. Skill descriptions were then tuned with an automated triggering optimizer to fire on the right requests and stay quiet on near-misses.

## License

[MIT](LICENSE) © Aiden Hiew
