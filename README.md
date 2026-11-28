# bug-hunting-skills

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-0-black.svg)](#available-skills)

Operational skills for AI coding agents that assist with bug bounty hunting and offensive security research. Each skill is a focused runbook for one phase of the hunt or one vulnerability class, written to be executed directly by an agent inside an authorized program scope.

Compatible with the [skills CLI](https://github.com/vercel-labs/skills) and harnesses such as Claude Code, Cursor, Windsurf, Codex, and OpenCode.

## Installation

Install every skill in this repository:

```bash
npx skills add alfa-reza/bug-hunting-skills
```

Install a single skill, install globally, or target a specific agent:

```bash
# Install a single skill
npx skills add alfa-reza/bug-hunting-skills --skill subdomain-enum

# Install globally across projects
npx skills add alfa-reza/bug-hunting-skills -g

# Target a specific coding agent (e.g., claude-code, cursor, opencode, codex)
npx skills add alfa-reza/bug-hunting-skills --skill xss -a claude-code
```

## Scope and Safety

These skills assume the operator has confirmed the target is in scope for an authorized program.

- Confirm the program policy, allowed assets, excluded assets, and rate limits before active testing.
- Never test third-party systems or assets outside the listed scope.
- Stop at proof of impact. Do not exfiltrate real user data, alter production state, or run denial-of-service tests.
- A finding is not reportable until it has captured request and response evidence.

## Available Skills

<!-- Add one row per skill: | `skill-name` | One-line description of what it does. | -->

| Skill | Description |
| --- | --- |
| _None yet_ | Skills appear here as they are published. |

## License

[Apache License 2.0](LICENSE)
