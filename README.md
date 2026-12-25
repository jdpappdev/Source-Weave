# Source Weave

**Research and evidence checks for coding agents.**

Source Weave helps you decide whether a repository, tutorial, or technical claim belongs in your project. Give your agent a question and it can trace the claims that matter back to their sources, explain the tradeoffs, and hand you a recommendation you can check. For an idea you choose to pursue, it can turn those findings into a project brief with prerequisites and completion checks.

[Quick start](#quick-start) · [Research example](#source-weave-in-practice) · [Research templates](#research-templates)

## What you can do with it

- **Choose a tool for a real project.** Compare repositories using their docs, source code, licenses, dependencies, and maintenance records. See which tradeoffs matter for your use case.
- **Verify a claim.** Check documentation, papers, tutorials, and supplied files against the strongest available evidence. Distinguish direct observations and source claims from inferences and open questions. Check the live registry before recommending a package version.
- **Review a skill catalog.** Shortlist what solves a recurring problem, inspect the original skill and its permissions, then decide what to adapt, install, defer, or skip.
- **Carry research into a project.** Get a handoff with the objective, relevant evidence, prerequisites, open decisions, and a check for whether the implementation works.

## Source Weave in practice

We evaluated Chrome DevTools MCP for Studio Forge. The question was whether it supported the browser checks we needed and whether there was evidence of a speed advantage over Playwright.

| Question | What the research established |
| --- | --- |
| Can it inspect console messages and network requests? | The repository documentation listed both capabilities. The source log points to the exact lines at the inspected commit. |
| What did the demo add? | The narration mentioned performance trace capture at 0:29.2. The log records the timestamp and identifies the evidence as narration. |
| Is it faster than Playwright? | The reviewed sources offered no matched speed comparison, so the question remained open. |

The recommendation was to use it for the documented browser checks. The [full research review](docs/reviews/2026-12-04-claim-locator-pilot.md) shows how each conclusion was traced back to its evidence.

## Quick start

Add the [research-workflow skill directory](.agents/skills/research-workflow/) to the skills location used by your coding agent. For Codex, copy the entire folder to `.agents/skills/research-workflow/` in the project you want to research from. Keep its reference files together so the agent can open the templates when it needs them. The skill uses the browser, repository, and file tools available in that agent.

Open your project and start with a request like this.

> $research-workflow Compare these two libraries for the dashboard I’m building. Inspect the original documentation, source, licenses, and maintenance. Show me the evidence behind your recommendation, flag what you couldn’t verify, and keep this to research and recommendations.

## Research templates

For repository comparisons, use the [technical evidence review](.agents/skills/research-workflow/references/technical-evidence-review.md) to trace findings to code and tests. The [editorial check](.agents/skills/research-workflow/references/editorial-check.md) helps polish a brief while preserving its evidence and uncertainty.

For AI-workflow advice, the research skill also provides a [workflow experiment guide](.agents/skills/research-workflow/references/workflow-experiments.md) and an optional [regression review guide](.agents/skills/research-workflow/references/workflow-regression.md). These help define comparisons and assess evidence without requiring separate companion skills.

| Template | Use it when |
| --- | --- |
| [Research brief](.agents/skills/research-workflow/references/research-brief-template.md) | You need a recommendation with findings, tradeoffs, open questions, and an actionable handoff. |
| [Source log](.agents/skills/research-workflow/references/source-log-template.md) | A reader needs to revisit the exact evidence behind a claim. Record the source version and a locator such as a section, commit and line, page, or timestamp. |
| [Skill repository review](.agents/skills/research-workflow/references/skill-repository-review.md) | You’re comparing reusable skills and need to check their fit, dependencies, permissions, and license. |

## Research from video

Use Video Digest for timestamped captions and relevant frames when a tutorial is the source. Bring Source Weave in when you also need to verify the tutorial’s claims, compare them with other sources, or prepare an implementation handoff. Companion skills are optional. Findings explain which evidence was available and where coverage was incomplete. [How the tools fit together](ARCHITECTURE.md)

Source Weave is a jdpappdev project released under the [MIT license](LICENSE).

[Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Source credits](SOURCES.md)
