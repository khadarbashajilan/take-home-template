# Take-home assessment workflow

Read this file, docs/plan.md and docs/progress.md at the start of each session. The user's brief and submission rules govern this project. The plan status determines where to resume.

## Intake

1. If the status is Intake, inspect the supplied brief and starter files. If the brief is missing, ask for it first. Treat confidential brief material according to the user's sharing instructions.
2. Summarize the required outcomes, acceptance criteria, deliverables, deadline and time budget. Identify any prescribed stack, starter repo, testing expectations, AI-use or disclosure rules, and demo or submission format. Distinguish employer requirements from user preferences and your own assumptions.
3. Ask a short batch of questions about gaps that affect scope or implementation. Use answers to update the assessment decisions below and docs/plan.md. Ask follow-ups only where an answer changes the work. Offer a concrete default for choices the user can delegate.
4. When ready, mark the plan Awaiting approval. Show the agreed scope, assumptions, ordered features, checks and deferred work. Ask “Shall I start with the first feature and continue through this plan?” Wait for an explicit go-ahead before implementing. If the user requests revisions, update the plan and present it again.

## Build and resume

- On approval, mark the plan Approved and record the approval in docs/progress.md. Commit the assessment instructions and plan together before starting the first feature.
- Implement the first unfinished item through its normal entry point. Run its acceptance check and relevant project checks. Inspect the staged diff, then make a local commit for that single coherent change. Include the progress entry and any tests that belong with the change. For a report, design, or other deliverable, use a check appropriate to its format. Use the project's configured Git identity.
- Prefer small scoped subjects, for example `feat(import): reject duplicate rows`. Give each independently reviewable change its own commit. A large feature can span several working increments.
- Record actual commands and outcomes, including failures or blocked checks. Check off a feature only after verifying it. Continue in order under the approved plan. Return to the user for a material scope change, conflicting requirement, or a review checkpoint they requested.
- After an interruption, compare the plan and progress log with git status and recent commits. Preserve existing work. Verify the first unfinished item before continuing.
- At handoff, run the documented setup and acceptance checks, update the README for the reviewer, and record any limitations or required AI disclosure. Follow the brief for demo and submission. Pushing, publishing and sending the submission require user authorization.

## Assessment decisions

During intake, replace this paragraph with the assignment-specific stack, conventions, constraints, verification commands when known, and agreed review checkpoints. Keep this workflow available for the rest of the assessment.
