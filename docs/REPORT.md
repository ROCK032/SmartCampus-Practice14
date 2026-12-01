# Smart Campus collaboration report

## Change and traceability

The React form now displays **Enter 120 minutes or less.** when a whole-number duration exceeds 120 minutes. Booking decisions, fictional fixtures and existing bookings are preserved.

| Item | Evidence |
| --- | --- |
| Repository | [SmartCampus-Practice14](https://github.com/ROCK032/SmartCampus-Practice14) |
| Baseline commit | [`47f88f4`](https://github.com/ROCK032/SmartCampus-Practice14/commit/47f88f4c3c37b7589b872733871a3239bff331e0) |
| Issues and owner | [#1 Feedback](https://github.com/ROCK032/SmartCampus-Practice14/issues/1), [#2 Regression test](https://github.com/ROCK032/SmartCampus-Practice14/issues/2), both assigned to `ROCK032` |
| Feature branch | `fix/duration-feedback` |
| Code commit | [`f3e41a4`](https://github.com/ROCK032/SmartCampus-Practice14/commit/f3e41a4099551aa31464a5f1a3771cef6d0fbcdc) |
| Pull request | [#3](https://github.com/ROCK032/SmartCampus-Practice14/pull/3) |
| Human review | [Approved by `diyorbek-khisabiddinov`](https://github.com/ROCK032/SmartCampus-Practice14/pull/3#pullrequestreview-6130811816). Both review threads resolved. |
| Final merge | [`2044c2e`](https://github.com/ROCK032/SmartCampus-Practice14/commit/2044c2eb6badafaf8abc891f30e0ead216eb360f) merged into `main`. Issues #1 and #2 closed as completed. |
| Deliverables | [Published demo](https://rock032.github.io/SmartCampus-Practice14/) and [standalone HTML export](https://github.com/ROCK032/SmartCampus-Practice14/blob/5ea158d6b12352bbbc9be43ed1c41f4075c24715/SmartCampus_Practice14_Demo.html) |

[Screenshot of the two open Issues](evidence/github-issues.jpg).

## Author verification

The unmodified baseline and proposed branch each passed `npm run verify` with 103 tests, plus lint, type checking and build. The focused 121-minute assertion was run against the unchanged parser first. It failed because the baseline returned the generic message, then passed with the correction.

Reproduce the browser cases with current time set to 09:00. A101 has a fictional booking from 10:00 to 11:00.

| Room and request | Expected result | Observed after change |
| --- | --- | --- |
| A101, 11:00 + 0 min | Unavailable with whole-number feedback | Unavailable. Duration must be a whole number from 1 to 120 minutes. |
| A101, 11:00 + 120 min | Available | Available from 11:00 to 13:00. |
| A101, 11:00 + 121 min | Unavailable with the new message | Unavailable. Enter 120 minutes or less. |
| A101, 10:30 + 30 min | Unavailable because of overlap | Unavailable. Overlaps Calculus 201. |
| B202, 11:00 + 30 min | Unavailable because the room is blocked | Unavailable. Room B202 is blocked. |
| A101, 11:00 + 30 min | Available because intervals only touch | Available from 11:00 to 11:30. |
| A101 booking list | Same before and after checks | Calculus 201 stayed at 10:00–11:00. |

[Before screenshot](evidence/duration-121-before.png) and [after screenshot](evidence/duration-121-after.png). Test output includes the [baseline](evidence/baseline-verify.txt), [expected regression failure](evidence/regression-before.txt), [updated checks](evidence/updated-verify.txt) and [Chromium checks](evidence/browser-checks.txt).

## Human review and merge

On 1 December 2026, `diyorbek-khisabiddinov` reviewed the validation change and regression test, ran `npm run verify` and confirmed all seven scenarios in the table above.

| Reviewer question | Author response |
| --- | --- |
| [What happens with a leading zero?](https://github.com/ROCK032/SmartCampus-Practice14/pull/3#discussion_r4753732988) | [`0121` parses as 121 and receives the same instruction to shorten the booking.](https://github.com/ROCK032/SmartCampus-Practice14/pull/3#discussion_r4753810865) |
| [Should the test cover spaces or a larger number?](https://github.com/ROCK032/SmartCampus-Practice14/pull/3#discussion_r4753732997) | [The regression focuses on 120 and 121. The parser already trims whitespace and applies the same cap to larger numbers.](https://github.com/ROCK032/SmartCampus-Practice14/pull/3#discussion_r4753812614) |

Both discussions were resolved. The approved commit passed lint, type checking, all 103 tests and the production build before merge. The [PR conversation screenshot](evidence/github-pr-review.png) records the approval and merge.

## Published demo

The approved build is live on GitHub Pages. On the published site with room C303 and a 10:30 start, 120 minutes returned **Available** until 12:30. Entering 121 minutes returned **Unavailable** with **Enter 120 minutes or less.**

[Open the published site](https://rock032.github.io/SmartCampus-Practice14/) or [download the standalone HTML](https://github.com/ROCK032/SmartCampus-Practice14/blob/5ea158d6b12352bbbc9be43ed1c41f4075c24715/SmartCampus_Practice14_Demo.html).

## AI-assisted review log

Codex using GPT-6 reviewed the source diff in read-only mode. The exact model revision was unavailable. Conclusions were verified against source and check outputs.

| Perspective | Evidence and verification | Severity | Status |
| --- | --- | --- | --- |
| Security | [`timeInput.ts`, lines 39–48](../src/timeInput.ts#L39-L48). The digit validation still applies. The new feedback uses only the numeric limit. Invalid-format tests passed. | Informational | Confirmed |
| Performance | [`timeInput.ts`, lines 40–48](../src/timeInput.ts#L40-L48). The numeric comparison is evaluated at most once for a valid whole-number input. The code diff adds no I/O. | Informational | Confirmed |
| Tests | [`timeInput.test.ts`, lines 119–147](../src/timeInput.test.ts#L119-L147). The 121-minute check reproduces the old feedback and verifies the new message. Zero, malformed values and exactly 120 remain covered. | Informational | Confirmed |

## Proposed background-agent task for Issue #2

- Use Node.js 24 and preinstalled dependencies from the lockfile in an isolated, offline workspace. Use fictional data only and stop after five minutes.
- Inspect `src/timeInput.ts`, `src/availability.ts` and `src/timeInput.test.ts`. Edit only `src/timeInput.test.ts` on a branch named `test/duration-121`.
- Run `git status --short`, `git diff --check`, `npm test -- src/timeInput.test.ts` and `npm run verify`. Preserve any expected red test output if the feedback fix has yet to land.
- Deliver the branch, diff, exit codes, test logs and a PR proposal referencing Issue #2. A human opens the PR if publishing it requires remote access.
- Keep the sandbox offline. Secrets, production credentials, deployment and direct merges into `main` are out of scope.
- A teammate reviews and approves the PR before merge. If checks fail, leave it open with the failure documented. Before merge the branch can be closed. After merge a human can submit a revert PR if needed.

## Reflection

The focused test made the difference between generic feedback and a concrete correction visible before the implementation changed. Reproducing the same cases let the reviewer confirm the fix and the existing booking behavior. The review clarified how the form handles leading zeros, whitespace and durations beyond the limit.
