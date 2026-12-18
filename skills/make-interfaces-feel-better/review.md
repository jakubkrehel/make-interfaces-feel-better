# Review Output Format

Use `full` when no review mode is supplied. Inspect the requested scope before ranking findings. Apply the cap after consolidation. If the cap hides remaining issues, disclose the count by severity and include them in the verdict. For a quick review, leave isolated cosmetic details outside the verdict.

A screenshot supports visible observations only. Never infer timing, keyboard behavior or source values from it. In a code-only review distinguish what the implementation shows from what still needs playback. A verdict applies only to inspected scope. If nothing relevant can be inspected, report the missing evidence and withhold the verdict.

| Mode | Coverage | Finding cap |
| --- | --- | --- |
| `quick` | Primary user path and highest-traffic states; report only `HIGH` and `MEDIUM` issues | 5 |
| `full` | Entire requested scope across typography, surfaces, interactions, animations, feedback, icons and performance | 15 |

## Scope and Coverage

State the mode, exact scope, framework, styling conventions, and any review boundary. Show what was actually inspected:

| Category | Evidence inspected | Result |
| --- | --- | --- |
| Typography | Files, components, states, or checks | Findings count, `Clear`, or `Not reviewed` with a reason |

Include all seven Quick Reference categories. Never imply an uninspected surface was reviewed.

## Findings

Group findings by principle. Use a markdown table with **Severity**, **Location**, **Before**, **After**, and **Why** columns. Include every change made or proposed for each reported finding. Apply the mode cap to findings, never to the list of affected locations. Never use separate "Before:" / "After:" lines.

- **Severity**: `HIGH` makes an interaction inaccessible, misleading, unreadable, or repeatedly disruptive; `MEDIUM` creates a noticeable usability or consistency problem; `LOW` is isolated polish and appears only in `full` mode.
- **Location**: cite `path/to/file:line`. If the artifact has no source files, cite the exact screen and component instead.
- **Before / After**: show the current implementation and an actionable replacement.
- **Why**: name the violated principle and explain its user impact.

Consolidate a repeated systemic issue into one row and list every affected location. Omit principles with no findings and never pad the report to reach the cap.

## Example

### Keep the target still

| Severity | Location | Before | After | Why |
| --- | --- | --- | --- | --- |
| MEDIUM | `src/Save.tsx:28` | Replacing “Save changes” with a spinner shifts Cancel by 64px | Stack both states in one grid cell and hide the inactive label with `visibility: hidden` | Cancel moves out from under the pointer during submission |

## Considered but Rejected

Include 1–3 real candidates in `quick` mode and 2–5 in `full` mode:

| Location | Candidate | Rejected because |
| --- | --- | --- |
| `src/Card.tsx:28` | Increase the shadow | Existing depth matches the shared surface token; changing one card would reduce consistency |

Do not invent filler. If the scope contains fewer borderline candidates, include the ones that exist and say so.

## Verification and Verdict

After the findings:

1. **Verification**: list the exact commands or interactions run and their observed results. Walk every relevant state. Inspect motion at normal speed, reverse it mid-flight and replay at 10% speed. Check reduced motion and a reload. If a check was not run, label it **Not verified** and state what remains.
2. **Verdict**: `Block` if any `HIGH` finding remains, `Needs changes` if only `MEDIUM` or `LOW` findings remain, and `Approve` only when no actionable findings remain. List every unverified check beside the verdict.

When you inspected relevant evidence and found no actionable issues in scope, omit the findings table, state "No actionable interface-polish findings", report verification and rejected candidates, and end with `Approve`.
