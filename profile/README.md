<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/lockup-dark.svg">
  <img alt="urzua" src="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/lockup-light.svg" width="300">
</picture>

### Routine agent changes pass; risky ones get people.

**Agent changes, held to decisions your team wrote down.**

Agents open more pull requests than people can read. urzuahq decides how much review each change needs, so routine changes can merge on green checks while risky ones go to people, and holds every change to the decisions your team wrote down.

**Our mission is to make agent work something you can rely on without reading all of it.**

Agents now write the code, the decisions behind it, and the message saying it is finished. Each of those is a claim, and nothing makes a claim true. People cannot read everything agents produce, so trust has to come from checks a machine can run. How far agent work scales depends on how fast it can be verified.

The site is [urzuahq.github.io](https://urzuahq.github.io/). For the idea behind it, read [Before System 1 and System 2, there is System 0](https://urzuahq.github.io/blog/system-0/).

## How the tools fit

- **podio** runs a swarm, many agents working on one goal at the same time, each on its own part, and puts every decision that needs you on one page.
- **garita** decides how much review each change needs, so people only review what is risky.
- **urzua** keeps your decisions and their evidence as files in the repository, and fails a change that lacks what your rules require.

```text
  agents (run by podio)
        │  open a pull request
        ▼
  garita: how much review does this change need?
        │  runs the checks: urzua, linters, tests
        ├── routine ──▶ merges on green checks
        └── risky ────▶ a person approves, on podio's page
                         (GitHub's branch protection and CODEOWNERS still enforce it)
```

## The ladder

System 0 is the rules every change must pass; System 1 is a fast risk check built on them; System 2 is a person or a deep review, for the changes that need one. System 1 is what Anthropic calls a [classifier](https://code.claude.com/docs/en/approvals): a model that answers one question about a change, such as how risky it is. The essay, [Before System 1 and System 2, there is System 0](https://urzuahq.github.io/blog/system-0/), explains why they come in that order.

## Start

Paste this into your coding agent:

```text
Read https://urzuahq.github.io/start/start.md and follow it to set this repository up on urzua.
```

The prompt is readable at [urzuahq.github.io/start](https://urzuahq.github.io/start/). It asks you a few questions first and finishes with a pull request.

Or install urzua yourself:

```sh
tag=$(gh release view --repo urzuahq/urzua --json tagName --jq .tagName)
curl -fsSL --proto '=https' --tlsv1.2 -o urzua-install.sh "https://raw.githubusercontent.com/urzuahq/urzua/$tag/scripts/install.sh" && sh urzua-install.sh --version "$tag"
```

## Projects

| Project | What it is | State |
|---|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/podio/mark-dark.svg"><img alt="" src="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/podio/mark-light.svg" height="21"></picture> [podio](https://github.com/urzuahq/podio) | An opinionated swarm orchestrator: your own agents or an open market do the work, and you decide on one page. | In development, no release yet. Full support for Claude Code today |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/garita/mark-dark.svg"><img alt="" src="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/garita/mark-light.svg" height="21"></picture> [garita](https://github.com/urzuahq/garita) | Risk-based policy control layer for agent-authored change. | `v0.7.1` |
| <img alt="" src="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/mark.svg" height="14"> [urzua](https://github.com/urzuahq/urzua) | Decision records plus a policy gate, for any record type. Agent PRs fail CI when the decision or evidence they need is missing. It checks that evidence exists and is linked, not that the work is right. | `v0.5.5`, before 1.0 |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/decision-agent-kit/mark-dark.svg"><img alt="" src="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/decision-agent-kit/mark-light.svg" height="21"></picture> [decision-agent-kit](https://github.com/urzuahq/decision-agent-kit) | Lets a coding agent's harness ask a decision model about the session, starting with whether a turn is really done. | Works in Claude Code and Codex with SubQ Snap, in shadow mode by default. `v0.3.1` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/agent-cli-kit/mark-dark.svg"><img alt="" src="https://raw.githubusercontent.com/urzuahq/.github/main/profile/assets/agent-cli-kit/mark-light.svg" height="21"></picture> [agent-cli-kit](https://github.com/urzuahq/agent-cli-kit) | The output contract for the urzuahq tools: JSON Schemas for what a command prints and returns, so an agent or garita can read any tool without a parser for each. | Tagged `v1.3.0`; the receipt schema is still a draft |

## What we hold to

- **Evidence over assertion.** "Done" has to point at something that exists.
- **People own decisions.** Agents draft; a named person accepts.
- **Built for machines to read.** Every result is data an agent or CI can act on.
- **Honest about limits.** A check says what it was measured to catch and what it misses.
