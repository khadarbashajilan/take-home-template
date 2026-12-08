# Take-home assessment template

A stack-neutral workflow for building a take-home assessment in small, verified commits.

## Prerequisites

- **For every assessment:** Install Git, configure your commit name and email, and set up a coding agent that can read and edit a local repository, such as Codex CLI or Claude Code.
- **For GitHub:** Sign in to GitHub to use the template. Install GitHub CLI (`gh`) if you want to create or manage repositories from the terminal.
- **For a browser demo:** Use [Playwright CLI](https://github.com/microsoft/playwright-cli) with a supported browser to drive the walkthrough. Connect [OpenScreen](https://github.com/getopenscreen/openscreen) to your agent for recording and editing.
- **For the assessment itself:** Install the runtime, package manager, or database specified by the brief once the stack is agreed.

## Quick start

1. Create a repo from this template, or merge its [agent instructions](AGENTS.md) and planning docs into the supplied starter repo.
2. Start your coding agent and say **“Read AGENTS.md, list the tools I’ll need, then start intake.”** Share the brief when prompted.
3. Review the [plan](docs/plan.md). Once you approve it, the agent builds, checks, and commits one feature at a time.

The [progress log](docs/progress.md) tracks completed work. An optional [demo prompt](docs/demo.md) covers browser walkthroughs.
