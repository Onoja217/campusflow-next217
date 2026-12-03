# CampusFlow audit evidence register

**Updated:** 3 December 2026  
**Repository:** [Onoja217/campusflow-next217](https://github.com/Onoja217/campusflow-next217)

This register separates automated verification, practical demonstration, learning evidence, and independent review. A passing test suite is important, but it does not prove that every audit requirement is complete.

## 1. Automated verification

| Item | Evidence | What it establishes | Boundary |
| --- | --- | --- | --- |
| Issue #47 merged implementation | [PR #51](https://github.com/Onoja217/campusflow-next217/pull/51) | Follow-up-note API, validation, persistence, and regression tests were merged. | Does not establish the status of Issue #48. |
| Issue #47 integrated-main CI | [Actions run #139](https://github.com/Onoja217/campusflow-next217/actions/runs/38589183338) | 100 tests passed on main commit [`7d42c129ad9710592651d85e6bcae024df4639d7`](https://github.com/Onoja217/campusflow-next217/commit/7d42c129ad9710592651d85e6bcae024df4639d7). | Historical remote GitHub Actions evidence, not a current local run. |
| Issue #48 merged implementation | [PR #50](https://github.com/Onoja217/campusflow-next217/pull/50) | Merged on 15 October 2026. Merge commit: [`7d9034dfa94e1b447428b602a4c3f5ec51680884`](https://github.com/Onoja217/campusflow-next217/commit/7d9034dfa94e1b447428b602a4c3f5ec51680884). The PR records 117 tests passing on its feature branch. | The 117-test count belongs to the PR branch at that time; it is not the current main-branch test count. |
| Latest recorded main CI | [Actions run #158](https://github.com/Onoja217/campusflow-next217/actions/runs/39277351114) | Successful `unittest` job on main commit [`2582a3154ac4a490e12c7a42aaf7791728f6756c`](https://github.com/Onoja217/campusflow-next217/commit/2582a3154ac4a490e12c7a42aaf7791728f6756c), created 19 October 2026. | Latest run returned by the repository's Actions run listing during this review. It is not a fresh run for this documentation change; rerun CI after code changes. |
| Historical Issue #47 baseline | [Baseline audit](baseline-check.md) | Records the earlier 86-test baseline and later implementation verification separately. | Historical test counts must not be presented as the current test count. |

## 2. Practical demonstration

The project owner has reported an interactive CLI demonstration using sample ticket IDs T001–T005. Reported checks included assigning T002 to Onoja, checking malformed/invalid input, and observing the pause behavior for menu output so list, queue, and report results remain visible.

This is recorded as **owner-reported demonstration evidence**, not an independently witnessed audit. No transcript, screenshot, recording, or reviewer sign-off is attached to this register.

### Evidence to attach for a reproducible audit

- [ ] Record the date, operating system, Python version, branch, and commit SHA used for the demonstration.
- [ ] Capture the CLI startup and menu, without exposing personal or sensitive data.
- [ ] Demonstrate a valid ticket and its calculated priority.
- [ ] Demonstrate an invalid input being rejected without creating or corrupting a ticket.
- [ ] Demonstrate assignment and the permitted status lifecycle.
- [ ] Demonstrate the unresolved queue and report staying visible until Enter is pressed.
- [ ] Demonstrate title search, each individual filter, combined AND filters, report totals, adding/viewing a note, and note persistence after restart.
- [ ] Have a peer or mentor observe the demonstration and record their name, date, feedback, and any follow-up action.

Do not mark these boxes complete unless the evidence is actually captured. The checklist is a plan for collecting evidence, not a claim that all steps have been independently verified.

## 3. Learning and review evidence

PR #50's review history contains an initial review marked dismissed, a substantive review comment, and a final approval. All three were submitted by `@Onoja217`, the repository owner. The final approval therefore documents the owner's review action; it is **not independent peer/mentor approval**. The substantive comment raised two points: keeping search output visible in the interactive CLI and clarifying whether the Issue #48 acceptance scope included the follow-up-note CLI workflow. The merged implementation and PR description record those features, but the review history does not establish independent validation.

Automated tests and authored code do not by themselves establish authentic learning reflections, critical evaluation of AI assistance, or partner/mentor review. These records must be written by the people who performed the work; this document does not invent prompts, personal reflections, feedback, or review outcomes.

- [ ] Each fellow records their own actual AI-assisted interactions, including the task, the suggestion received, what they checked, and what they accepted, changed, or rejected.
- [ ] Each fellow records a concrete correction or improvement they made after checking a suggestion, with a link to the relevant commit/PR or test where possible.
- [ ] Each fellow writes a short personal reflection in their own words: what they learned, what they still do not understand, and how they verified the result.
- [ ] Obtain and link an actual independent peer/mentor review; record the reviewer's identity, date, feedback, and the change made in response. Do not describe an owner-authored approval as independent review.
- [ ] Confirm any assignment-specific minimum interaction count against the official rubric and link each real interaction. Do not fill missing entries with reconstructed or hypothetical conversations.

If a learning log exists in another branch or submission folder, link the actual file here after confirming its location and contents.

## 4. Documentation accuracy checks

- [x] README clone instructions point to `Onoja217/campusflow-next217`.
- [x] README describes the CLI options through 12, including follow-up notes.
- [x] PR #50's merged state and merge commit are confirmed from GitHub metadata.
- [x] Main-branch CI run #158 and its commit are linked; historical PR-branch test counts are clearly distinguished.
- [x] README and this register distinguish owner-reported practical checks from independently captured evidence.
- [x] PR #50's owner-authored approval is not presented as independent peer/mentor approval.
- [ ] Add dated practical-demo artifacts and genuine learning/review records when available.
- [ ] Obtain independent peer/mentor review evidence if required by the assignment rubric.

## Audit conclusion

The repository has substantial automated verification evidence, and Issues #47 and #48 are merged. The latest recorded main-branch CI run returned during this review passed. The remaining audit gap is evidence quality, not an unmerged Issue #48 implementation: the practical demonstration is owner-reported, PR #50's approval was owner-authored, and authentic learning reflections and independent reviewer feedback must be supplied by the people involved. Keep the audit **in progress** until the applicable practical-demo, learning, and independent-review evidence is attached or explicitly marked not applicable by the official rubric.
