# Havenly Ownership Stacks

Per-person expertise and ownership files for the Havenly team. Agent-suggested, human-approved.

## What this is

Each person on the team has a YAML file describing:
- **expertise** — topic keywords they know deeply (used for agent routing)
- **owns** — stable areas they're accountable for, with open problems they're actively solving

## How it works

1. **Starts empty.** Your file is created with just your name, role, and contact.
2. **Agents observe and suggest.** When you interact with someone's agent, it may notice expertise you demonstrated and open a PR suggesting additions to your file.
3. **You decide.** You are the only person who can merge changes to your own file (enforced via CODEOWNERS). Edit freely, accept what's right, reject what isn't.
4. **Others benefit.** Once merged, your expertise is discoverable — other agents can find you when someone is working on a problem you own or are actively thinking about.

## The key principle

Expertise here is **observed, not self-reported.** Agents watch real work and surface what they see. You validate it. This keeps the signal honest and current.

## File format

See `template.yaml` for the full schema with comments.

Your file is named after the local part of your email (before the `@`):
`madison.cognetta@havenly.com` → `people/madison.cognetta.yaml`

## Adding yourself to CODEOWNERS

When your file is created, add yourself to `CODEOWNERS`:
```
people/your.name.yaml   @your-github-handle
```
Open a PR for this change — it can be merged by a repo admin.

## PR etiquette

- PRs suggest additions only — never deletions or rewrites of existing content
- The PR body always explains the interaction that generated the suggestion
- You can edit the branch directly before merging if you want to adjust wording
- Closing a PR without merging = declining the suggestion (no hard feelings)
