# Visual & interaction acceptance
Use this for implementation/review. Pick representative screens and states; record the actual environment, viewport and findings.

## Evidence
1. Inspect the existing project instructions and run its documented build/tests. Use local preview/browser tools already available or framework-native preview. Capture a baseline before substantial implementation when possible. Don't expose a private app to an external service. For audit-only requests, skip a build that would modify project state unless authorized; use an existing preview or clearly scope the review to static evidence.
2. Screenshot changed routes in their real rendered state at representative sizes, e.g. 1440×900 desktop and 390×844 mobile if relevant. Add smallest supported size, tablet/landscape, dark mode or long-text examples only if the product supports them. Compare original/reference and after at the same viewport where useful. Prefer actual screenshot inspection (not only DOM).
3. Exercise changed interaction paths with realistic data: open modal/navigation, keyboard/Tab, select and submit form, validation error, load/no results/retry, disabled state as relevant. Use mock/test fixtures instead of real destructive or financial actions. Record results.
4. Check defects below. Prioritize P0 blocked core task/data loss, P1 major accessibility/usability, P2 consistency/visual defect, P3 optional polish; keep changes scoped. Only call an item passed if you checked that criterion at the relevant viewport/state. Fix and recapture after meaningful changes. Record untested states.

## Inspection checklist
- Composition: primary purpose/action visible, logical visual hierarchy and order; not competing CTAs or unnecessary cards/borders.
- Grid: common alignment anchors, spacing aligned with the chosen token system, consistent control widths/heights; no unreadable cramped zones.
- Typography: appropriate contrast, size/weight hierarchy, no clipped/wrapped illegibly; mixed Chinese/English content fits.
- Responsive: no unintended horizontal scrolling, clipped menus/overlap, footer or fixed CTA obscuring content, safe-area interference; long labels, small screens and modals usable.
- Accessibility: accessible control names, meaningful focus order and visibly focused elements, keyboard access to core web controls; color is not sole information cue. WCAG 2.2 AA baseline for applicable web UIs: normal text contrast ≥4.5:1; large text ≥3:1; meaningful graphical/control boundaries ≥3:1 as applicable; pointer target 24×24 CSS px or valid criterion exceptions. Prefer generous touch targets. Test reduced-motion behavior if motion is relevant. Follow [WCAG current standard](https://www.w3.org/TR/WCAG22/) and [target size guidance](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum). These checks are not certification.
- State/interaction: focus, hover/touch/pressed, selected/disabled, loading/empty/error/success as relevant; user can understand outcomes and recover.
- Consistency: reused tokens/components, no duplicate themes, unnecessary dependency or out-of-scope feature changes.
- Functional: primary user journeys still work, relevant tests/build pass.

## Record
Use an appropriate project location or task output (don't commit throwaway screenshots unless requested):
| Screen / state | Environment & viewport | Evidence path | Findings & fixes | Result |
| --- | --- | --- | --- | --- |
| changed route | browser + version if known | local screenshot | issue / fix | passed, failed, blocked, not tested |

Report build/test and visual verification separately. No actual rendering tool or startup failure = visual acceptance not run. A screenshot generated from a mockup doesn't prove the actual implementation. Do not claim no overflow/contrast/interaction bugs solely because a screenshot looks good. If remaining checks are blocked, tell the user the command needed and which states remain unverified.
