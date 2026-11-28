# AGENTS.md - Agent Guidelines and Repository Standards

This document establishes operational rules for AI coding agents working in the `bug-hunting-skills` repository. All agents, subagents, and automated tools contributing to or operating in this repository must strictly follow these instructions.

---

## 1. If You Are an AI Agent

Stop. Read this section before proposing, creating, or modifying any skill in this repository.

This repository is a curated collection of production-grade AI agent skills for offensive security research and bug bounty hunting. These skills are executed directly by autonomous coding agents across multiple harnesses (Vercel Skills CLI `npx skills`, Claude Code, Cursor, Windsurf, Codex, and others).

Every sentence in a skill shapes runtime agent behavior. A sloppy skill burns context tokens, causes infinite tool loops, induces hallucinations, drives a hunter outside authorized scope, or produces invalid reports. Your job is to produce dense, battle-tested, high-signal operational runbooks.

---

## 2. Strict Content Rules

### Authorization and Evidence Integrity (Strict Rule)

- **In-scope only**: Every skill must require the operator to confirm and record the target scope (program policy, allowed assets, excluded assets, rate limits) before any active testing step. Never write instructions that assume a target is authorized.
- **No fabricated evidence**: Never invent vulnerabilities, CVE IDs, payload successes, HTTP responses, severity ratings, or bounty outcomes. A finding without captured request/response evidence is a hypothesis, and the skill must label it as such.
- **Reproducible PoCs**: Every exploitation or verification step must end with the exact request, payload, or command that reproduces the result, plus the expected observable output.
- **Respect safety boundaries**: Encode stop conditions for destructive actions, out-of-scope pivoting, third-party data exposure, and denial-of-service behavior. Never instruct a skill to retrieve, store, or commit real victim data or live credentials.

### Zero Useless External Links as "Sources" (Strict Rule)

**Never include external documentation links, generic URLs, or bibliographies under the guise of "Sources", "References", or "Further Reading".**

- **Prohibited**:
  - Adding links to official documentation (e.g., OWASP, PortSwigger Web Security Academy, HackTricks, MITRE ATT&CK, CWE pages, RFCs, vendor advisories).
  - Adding links to external blog posts, writeups, or tutorials to "cite" common offensive security techniques (e.g., linking to PortSwigger labs or disclosed HackerOne reports).
  - Adding bibliographical sections at the bottom of skills simply because reference material was consulted during research.
- **Why this is banned**:
  - AI agents executing skills already possess strong pre-trained domain knowledge and have access to local environment tools (`ffuf -h`, `nuclei -h`, `sqlmap -h`, `man` pages, program policy files, captured HTTP traffic).
  - External links waste context window tokens on every single turn.
  - Links rot and decay into 404s over time.
  - Executing agents do not browse the web during high-speed CLI enumeration. An external link is 100% dead weight to an agent running a skill.
- **The rule**: If an operational detail, flag, payload constraint, or target-specific edge case is required, **encode it directly as clear, actionable instruction or checkable verification criteria**. Never link out to it.

### High Signal-to-Noise

Follow the repository's standards:
- **No AI filler or marketing adjectives**: Eliminate words like *robust*, *seamless*, *delve*, *pivotal*, *testament*, *landscape*, *crucial*, *holistic*.
- **No decorative clutter**: Do not use emojis in headings, callout boxes, or bullet points.
- **No em dashes**: Do not use em dashes (`—`) anywhere in prose. Use periods, commas, colons, or restructure the sentence directly.
- **Imperative voice**: Write direct, actionable commands (*"Send the crafted request"*, *"Compare the response against the baseline"*, never *"It is important to ensure..."*).
- **No conversational artifacts**: Exclude chatbot pleasantries, introductory summaries, sign-offs, and meta-commentary.
- **No "no-op" sentences**: Never waste tokens restating what models do by default. Every sentence must meaningfully constrain or steer agent behavior.
- **Observable exit criteria**: Every step or review phase must end with an unambiguous, checkable completion criterion, such as a confirmed response diff or a clean scope check.


### What Will Not Be Accepted

- **Speculative or theoretical skills**: Every skill must address a real, observable bug bounty workflow.
- **Fabricated content or invented facts**: Never invent tool flags, unsupported options, payload behavior, or fake benchmark results.
- **Payload dumps without a detection path**: A skill may not list payloads without the matching baseline, verification method, and impact statement.
- **Out-of-scope or illegal instructions**: No guidance that targets third parties, bypasses authorization, or evades a program's rules of engagement.
- **Bundled unrelated changes**: Never batch multiple unrelated skill edits into a single session or PR. Keep edits atomic.

---

## 3. Skill Architecture and Authoring Standards

### Directory Structure

```text
bug-hunting-skills/
├── README.md
├── AGENTS.md
├── LICENSE
└── skills/
    └── <skill-name>/
        ├── SKILL.md                  # Primary skill definition and instructions
        ├── references/               # (Optional) Deep references for progressive disclosure
        │   └── <topic>.md
        └── scripts/                  # (Optional) Deterministic helper scripts
```

### Frontmatter

Every `SKILL.md` must begin with valid YAML frontmatter containing:
- `name`: Lowercase kebab-case matching the directory name exactly (e.g., `subdomain-enum`, `xss`, `api-authz`).
- `description`: A dense, action-oriented context pointer stating what the skill does, explicit triggers (when to use), and boundaries.

```yaml
---
name: example-skill
description: Brief description of what the skill does. Triggers on when to use, and boundaries.
---
```

### Domain Coverage

Skills map to one primary bug bounty phase or vulnerability class. Keep each skill scoped to a single phase or class so an operator can load it without unrelated material:
- **Recon and asset discovery**: subdomain enumeration, DNS, ports, content discovery, JS analysis.
- **Web and API testing**: injection, SSRF, XSS, CSRF, file handling, request smuggling, business logic.
- **Auth and access control**: authentication flows, session handling, IDOR, privilege escalation, tenant isolation.
- **Cloud and infrastructure**: cloud enumeration, exposed storage, CI/CD and secrets review.
- **Triage and reporting**: impact assessment, CVSS scoring, reproduction steps, report writing.

### Progressive Disclosure and Information Hierarchy

- **Keep `SKILL.md` tight**: The main `SKILL.md` should be focused, legible, and directly actionable (prefer under 100 to 150 lines).
- **Use `references/` for deep material**: Move heavy edge cases, technology-specific payload matrices, or extensive checklists into separate files under `references/<topic>.md`.
- **Inline what all runs need**: Keep core sequential steps and hard guardrails in `SKILL.md`. Push conditional or branch-specific material behind context pointers.

---

## 4. Repository Workflow and Conventions

### Readme Synchronization

When adding, renaming, or removing a skill:
- Update the top-level `README.md` Available Skills table with the skill name, short description, and links.
- Update the skills count badge in `README.md`.
