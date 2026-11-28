<h1><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner.svg">
  <img src="docs/assets/banner-light.svg" alt="Blind review for software changes">
</picture></h1>

Review a fixed revision and record the evidence behind each decision.

[![License: MIT](https://img.shields.io/badge/license-MIT-66538F?style=flat)](LICENSE) ![Format: Markdown](https://img.shields.io/badge/format-Markdown-66538F?style=flat) [![3 templates](https://img.shields.io/badge/templates-3-66538F?style=flat)](templates/)

**[Get started](#run-one-review)**　·　English · [한국어](README.ko.md)

### What it solves

<table>
<tr>
  <td width="33%" valign="top"><img src="docs/assets/feature-1.svg" width="30" alt=""><br><strong>Revision</strong><br>Freeze the candidate and define what it must do.</td>
  <td width="33%" valign="top"><img src="docs/assets/feature-2.svg" width="30" alt=""><br><strong>Review brief</strong><br>Give the reviewer a clear question and the permitted evidence.</td>
  <td width="33%" valign="top"><img src="docs/assets/feature-3.svg" width="30" alt=""><br><strong>Disposition</strong><br>Record what the maintainer will fix, defer, or discard.</td>
</tr>
</table>

<picture>
  <source media="(max-width: 600px)" srcset="docs/assets/workflow-compact.svg">
  <img src="docs/assets/workflow.svg" alt="A frozen revision leads to evidence-backed findings and a maintainer's disposition.">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="docs/assets/usage-compact.svg">
  <img src="docs/assets/usage.svg" alt="A filled example from the review forms.">
</picture>

Use this policy before accepting a design or releasing a change that other work will depend on. A **reviewer** is an evaluator in a fresh, independent session using a model family different from the author's. The reviewer gets the candidate, its requirements, and the evidence needed to check them. The maintainer decides what to do with each finding.

Changing the interface leaves the underlying model family unchanged. A reviewer from the author's family can share the same blind spots even in a new chat. A subagent can inherit the author's reasoning, and a fresh session can silently load saved project notes. Use a separate family and check what the session actually received. A same-family second opinion can be useful as an ordinary check.

## Compatibility

- **Built with.** Written and used while working in Claude Code (the desktop app's Code tab and the CLI).
- **Independent of the agent tool.** The repository contains only Markdown: this policy, three documents in `docs/` and three forms in `templates/`. It has no code, hooks or adapters for Claude Code, Codex or any other agent tool.
- **What you need.** Access to a model family other than the author's, and a way to open a fresh session whose loaded instructions and memory you can inspect.

## Run one review

Suppose a tool exports every accepted item in a batch. Its public contract is changing to allow interrupted exports to resume. An ordinary operator may miss a step or restart the job. The failure worth looking for first is a success message when an accepted item is missing.

1. **Freeze the candidate.** Pick a commit or record a digest of the files. Give every reviewer the same snapshot, the export contract, and a small input with known item IDs. Keep the candidate read-only until the reports are in. Record the intended result: after an interruption, every accepted item appears exactly once in the finished export.
2. **Choose the panel before opening sessions.** A new public contract is a large change, so use two reviewers. Start each separately. Check account instructions, local or project instructions, saved memory, and automatically loaded extensions for author-specific context. Give access only to the material intended for that review. Keep the author's doubts, test conclusions, previous discussion, and other reviewers' findings out of the brief. If a required independent reviewer cannot run with the permitted material, defer the review.
3. **Give each reviewer a different question.** Ask the first: "Trace each accepted ID through a normal export. Which omission could still produce success?" Ask the second: "At an interruption between saving an item and saving progress, what will a restart export?" Attach the same contract to both. Compare the assignment text before sending it. Identical text is a warning to revise it. Different wording of the same question still counts as one perspective.
4. **Collect both reports before comparing them.** For each finding ask for severity, the exact input or state, the expected and observed result, and a source location or repeatable check. Also request a verdict, what was examined, and what could not be verified. Save the original reports. If they disagree, check the disputed fact against the frozen source. For an unresolved design dispute, a third reviewer can examine that question alone.
5. **Decide each finding.** If input items A, B, C produce A, C and a success status, verify the trace and fix the silent loss before acceptance. If a missing input stops visibly and no such incident is recorded, document the limit and what would justify a fix. Discard a claim contradicted by the source, with the counterevidence. Defer an unverified claim with the evidence needed to reopen it. Most findings can wait; an immediate fix needs a demonstrated, urgent failure. Record the disposition, reason, and check on the resulting revision.
6. **Close the round.** A critical finding is a verified failure of a required outcome serious enough to block acceptance. A critical finding can open one more round. Without one, stop adding rounds and finish the recorded dispositions. At the cap, send remaining repairs for a separate check against the approved design. Record open limits and who decides acceptance.

## Choose the size and stopping point

These are our working defaults. Choose the grade from the actual change. If the evidence fits two grades, use the higher one.

| What changed? | First implementation review |
|---|---|
| A public input, output, stored format, or interface changes, or a new shared component or background worker is introduced | Two reviewers. A critical issue can warrant one more reviewer on this version; maximum three. |
| The interface stays stable but behavior changes, such as a new default or decision branch | One reviewer from a different family. |
| Behavior stays the same, including wording or a narrowly verified restoration of intended behavior | Zero blind reviewers. For shared infrastructure, still check the implementation against the approved design before release. |
| Presentation only | Zero. A large change in this category follows the shared-component rules. |

Plan one design round and one implementation round where those stages apply. Grade the implementation independently. For design, the default is two independent perspectives, with a third for a material disagreement. For shared infrastructure, the conformance check applies at every grade.

Count **rounds** separately from **reviewers**. A review of a repaired version may start with one deliberately selected independent reviewer. If that reviewer finds a new critical issue, add one independent reviewer on the same version in that round. An unavailable member of a planned pair leaves the review pending. The ceiling is three rounds for the same approach in a review stage. Repeated critical findings warrant examining the design assumption they share. If the owner approves a change of approach that changes how the design decides correctness, restart the design count at one, once for that work item. Ordinary repairs continue the existing count.

## Prior art

| Public project | What overlaps | What this policy adds |
|---|---|---|
| [Syncade](https://github.com/syncade-ai/syncade-ai) | Independent reviewers inspect the same revision in isolated workspaces. Its documented default pairs different review instructions on one model; separate providers can be configured. | This policy specifies reviewer eligibility, how to detect duplicate assignments, how to grade a change, and when to record a limitation or stop. An identical-brief warning was unconfirmed in the inspected revision. [Panel settings](https://raw.githubusercontent.com/syncade-ai/syncade-ai/f7c5b0125e0021849f26aeae508194cd3ed34062/README.md) |

## Files for a review

Copy the [brief](templates/brief.md) once per reviewer. Use the [findings table](templates/findings.md) and [round record](templates/round.md) to preserve the decision. See [independence and access](docs/independence.md), [grading and rounds](docs/rounds.md), and the [worked disposition](docs/disposition.md) for the edge cases.

## Feedback

Tried it? Share what worked and what got in the way in [Discussions](https://github.com/T7H7N/blind-review-policy/discussions). Use [Issues](https://github.com/T7H7N/blind-review-policy/issues) for bugs.
