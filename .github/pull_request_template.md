## Linked issue

<!-- Required — use a GitHub closing keyword so merging auto-closes the issue.
     See docs/github-source-of-truth.md, section 6 ("PR linking"). -->

Closes #<issue-number>

## Summary

- What changed and why?
- Where is the new or changed behavior?

## Test plan

<!-- Write this for the human who will validate the PR. Do not only list CI commands. -->

### Setup

- Environment, account/role, feature flag, or test data required:

### Steps and expected results

1. Go to the exact page, route, API endpoint, package API, or workflow.
   - **Expected:** Describe the observable result.
2. Exercise an important alternate or error path.
   - **Expected:** Describe the observable result.

## Feedback focus

- Which behavior, API contract, or design decision should the human
  comment on?
- If there is no user-facing behavior, state that here and identify the files
  or automation output to inspect instead.

## Automated checks

- `command` — result

<!-- Fill every field: keep one value per field and replace each <…>. Keep the marker line. -->
<!-- session-attribution:v1 -->
### Session Attribution
- **session_id:** `<CLAUDE_CODE_SESSION_ID | cursor-bc-id | manual>`
- **agent_tool:** `claude-cloud` | `cursor` | `grok-bot`
- **model_tier:** `claude-frontier` | `flash-haiku`
- **project:** `Tenancy` | `Flags` | `LeaseMate` | `Custom Fields` | `InkAds` | `Platform`
- **area_lock:** `area:<name>`
- **closed_issues:** `#A (<ptsA>pt), #B (<ptsB>pt)`
- **total_points:** `<sum>`
- **merge_conflicts_resolved:** `<0 | integer count of conflict/rebase resolutions>`
- **conflict_turns_est:** `<0 | integer agent turns spent resolving conflicts>`
- **rework_label:** `none` | `rework:decision-change` | `rework:spec-gap` | `rework:ai-defect`
