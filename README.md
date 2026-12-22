# Do Agents Rewrite Their Own Rules? An Empirical Study of Skill-File Revisions on GitHub

This repository contains the replication package for the paper titled **"Do Agents Rewrite Their Own Rules? An Empirical Study of Skill-File Revisions on GitHub."**

## Abstract

AI coding agents rely on skill files (`SKILL.md`) that tell them when to act, which steps to follow, and which tools they may use. The same agents can also commit changes to these files, which raises a question: who writes the rules that govern agent behavior, and do agents rewrite their own?

We study this question on the GitSkills dataset. Across 458,137 skill files with tracked history, about a third of revisions credit an AI tool, but almost all of them are committed from a developer's account; agent accounts made the latest revision of only 0.3% of revised skills. To understand these cases, we manually analyze 100 commits made by agent accounts, tracing each one to the request behind it and to the change it made.

A person started the work in about 70% of the commits, yet in about half the agent decided the content of the edit, either by elaborating the request or by updating a skill that nobody had mentioned. Edits that change the rules tighten them three times as often as they loosen them, and unrequested changes to an agent's own rules are rare. Our results show that skill maintenance today is human-directed but often agent-written, and that the question of who decides what an agent's instructions say deserves as much attention as who commits them.

## Research Questions

- **RQ1.** How prevalent is AI involvement in the creation and revision of skill files?
- **RQ2.** Who performs AI-credited revisions of skill files: autonomous agent accounts or developers working with AI tools?
- **RQ3.** When an agent account revises a skill file, who decided on the edit, and how does the edit change the constraints that the skill places on the agent?

## Dataset

This study uses version 1.0.0 of the GitSkills dataset, which contains 3,797,117 skill files collected from public GitHub repositories. Our analysis focuses on the 458,137 skill files with tracked commit histories.

The dataset is publicly available at:

- [Complete GitSkills dataset (Zenodo)](https://zenodo.org/records/21875637)
- [GitSkills sample dataset (GitHub)](https://github.com/giuseppedestefanis/gitskills-sample)

## Repository Contents

| File | Description |
| --- | --- |
| [My Gitskills bot agent analysis.ipynb](My%20Gitskills%20bot%20agent%20analysis.ipynb) | Quantitative analysis of AI involvement in skill-file creation and revision, commit classification, and identification of AI-agent bot contributions. |
| [show_row_evidence.ipynb](show_row_evidence.ipynb) | Retrieval of GitHub evidence associated with individual commits in the manually analyzed sample. |
| [skill_commit_sample_100.xlsx](skill_commit_sample_100.xlsx) | Sample of 100 AI-agent bot commits and their manual annotations used to address RQ3. |

## Commit Classification Patterns

The following patterns are used to classify the first and most recent commits of each skill file (Section II-A.1 of the paper). All regular-expression matching is case-insensitive.

### Bot Accounts

An account is treated as a bot when the dataset's author type is `Bot`, or when its login matches a bot naming pattern, such as:

- `[bot]`
- A standalone `bot` segment
- `dependabot`
- `renovate`
- `greenkeeper`
- `github-actions`
- `copilot-swe-agent`
- `snyk-bot`
- `mergify`
- `imgbot`

The classifier also supports email-based bot detection, although author emails are redacted in the GitSkills dataset.

### AI Tool Names

The following AI tool names are matched:

`claude`, `copilot`, `cursor`, `codex`, `gemini`, `cline`, `windsurf`, `aider`, `devin`.

### AI Credit

A commit credits an AI tool when its full commit message matches one of the following patterns and the captured group contains an AI tool name. The patterns are evaluated in the order presented below.

**Co-Authored-By trailer**

```regex
co-authored-by:\s*([^\n<]*?)\s*(?:<|$)
```

**Authored-By trailer**

```regex
(?<!co-)authored-by:\s*([^\n<]*?)\s*(?:<|$)
```

**Free-text footer**

```regex
(?:written|created|generated|authored)\s+(?:by|with)\s*[:\-]?\s*\[?([A-Za-z0-9 .\-]+?)\]?(?:\]|\(|<|\.|\n|$)
```

### Bot Classes

A bot account is an *AI-agent bot* when its login or email contains an AI tool name, or when its commit message credits one; otherwise it is an *autonomous bot*.
