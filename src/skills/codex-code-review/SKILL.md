---
name: codex-code-review
description: Independent review of a diff by Codex running GPT 6.3 Astra (read-only), on the same Standards, Spec and Correctness axes the Claude reviewers cover. Called by /code-review; starts the run in the background and returns.
---

Have the Codex review worker review the same diff as the Claude reviewers, independently. Its findings are input for the calling skill to merge and verify, not instructions.

## Process

1. Create a fresh task directory `.scratch/codex/<YYYYMMDD-HHMMSS>-code-review-<slug>/` following Cleanup rule 1 below, then save these files there:
   - `diff.patch`: the output of `git diff <fixed-point>...HEAD`;
   - `spec.md`: the spec contents, if there is a spec. The worker's sandbox has no network, so it can't fetch issues;
   - `prompt.md`: the template below.

2. Fill the template with the axis briefs and smell baseline exactly as the calling skill gives them to its Claude reviewers. Don't add hints or anything the Claude reviewers found: the review must stay independent.

3. Start the worker in the background (Bash with `run_in_background: true`):

   ```
   node "${CLAUDE_SKILL_DIR}/scripts/codex-run.mjs" critic --prompt-file <task-dir>/prompt.md
   ```

4. Return to the calling skill without waiting, handing it the task directory path. When the notification arrives, read `<task-dir>/result.md`.

The calling skill owns this task directory: it removes it after aggregating the findings, or, if the run failed, once the user says so, following Cleanup rules 2 to 5 below. This skill only creates it.

If the run fails (non-zero exit, empty result), keep the task directory, report "Codex review unavailable" to the calling skill with the tail of `<task-dir>/result.md.log` and the task directory path, and let it continue with the Claude findings alone.

## Cleanup

1. Create `.scratch/codex/` first if it is missing; it may already exist, so that create need not be exclusive. Then create each task directory inside it with an exclusive create that fails if the directory already exists. On collision, retry with another name (for example, a later timestamp). An error because `.scratch/codex/` is missing is not a collision. Write files only after the task directory's creation succeeds.
2. Remove only the task directories you created for this task, each addressed by its exact path. Verify that each path is a direct child of `.scratch/codex/`.
3. Use your shell's recursive delete. Never use wildcards; never remove `.scratch/codex/` or `.scratch/` themselves.
4. If removal fails (for example, a locked file or permission error), leave the delegation's outcome unchanged and report the path left behind so the user can delete it by hand.
5. Keep a failed delegation's task directory until the user has chosen how to proceed and you no longer need it, then remove it. A retry that refers to it keeps it until the task ends.

<prompt-template>

# Code review

Review the diff at `<task-dir>/diff.patch`: the changes between `<fixed-point>` and `HEAD`.

Commits:

<commit list>

Read the code around each hunk as needed. Do not modify any files.

## Inputs

- Spec: `<task-dir>/spec.md` <or: "none; skip the Spec axis">
- Standards sources: <list of files>

Smell baseline:

<smell baseline, verbatim>

## Axes

Review each axis separately.

### Standards

<Standards brief, verbatim>

### Spec

<Spec brief, verbatim>

### Correctness

<Correctness brief, verbatim>

## Output

Return one section per axis, headed `## Standards`, `## Spec` and `## Correctness`. List findings most severe first; for each, give the file and hunk, the problem, and the evidence. Write "No findings" for an axis with none.

</prompt-template>
