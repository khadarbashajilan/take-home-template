# Take-home assessment template

If the brief supplies a starter repository, start there. Merge the intake and planning instructions into its existing agent guidance, and add the plan and progress templates where they fit its conventions. For a blank project, start in a fresh copy of this template. When this scaffold is hosted as a GitHub template, select **Use this template → Create a new repository** and clone the new repository. For a local copy, run this from the directory containing the scaffold:

```sh
git clone --no-local take-home-template my-assessment
cd my-assessment
git remote remove origin
```

Start your coding agent in the new repository and send this message:

> Read AGENTS.md and start intake. I’ll share the assessment brief. Ask me about missing requirements, update the project instructions and plan, and get my approval before implementation. Then work through the approved features one at a time, verify each increment, and commit it.

The agent keeps assignment rules in [AGENTS.md](AGENTS.md), acceptance criteria in the [plan](docs/plan.md), and verification results in the [progress log](docs/progress.md). To resume later, ask it to read those files and continue the approved plan from the first unfinished item.

## Demo recording prompt

Use this when a browser demo is part of the agreed deliverables:

> Pick one flow from the assessment criteria and show its observable result. Use demo data. Rehearse with Playwright CLI, then record and edit the walkthrough with OpenScreen. Follow the brief’s duration and format, review the export for readability and exposed credentials, and prepare the README demo section. Ask before uploading the recording.

At handoff, replace this starter README with the assessment’s setup, run and verification commands, design decisions, and requested deliverables.
