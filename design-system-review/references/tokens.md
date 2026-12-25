# Tokens and visual craft

## Specify observable choices, not vague taste
Begin with a single primary action and visible content hierarchy. Decide the information density and reading direction; use whitespace to group related elements, not to fill empty canvas. Use consistent alignment anchors and optical corrections sparingly.

A **design token** is a named value/role consumed by components, e.g. background surface, primary text, action accent, body type, spacing step, overlay elevation. Token names should express intent. Keep layer order and theme ownership clear:
- primitive values → semantic roles → component aliases only when useful.
- theme variants override semantic roles, not dozens of individual components.
- reference the existing type/spacing/color system first. Do not invent duplicate tokens merely to match these names.
- if creating a new system, choose a small spacing scale (e.g. 4/8/12/16/24/32/48/64 px for a common web project, not a universal requirement); choose font sizes and line heights appropriate to content; use a limited color/padding/radius/elevation vocabulary.
- prefer fluid or container-based layout where sensible. Define breakpoint by content failing rather than memorizing device names.
- allow exceptions for image aspect ratios, charts, icons, platform safe areas, canvas visuals and optical spacing. Capture rationale if reused.
- test semantic roles in real contexts, not just on a token preview page. Check the changed components for unused or hardcoded repeated values rather than rewriting unrelated CSS; report exceptions or existing debt separately. If stacking layers changes contrast, measure final foreground/background.

Example (optional web skeleton; rename to project conventions):
```css
:root {
  --space-1: 4px; --space-2: 8px; --space-3: 12px;
  --space-4: 16px; --space-6: 24px; --space-8: 32px;
  --surface: #ffffff; --text: #202124; --text-muted: #565b63;
  --action: #1556c0; --on-action: #ffffff;
  --focus-ring: #1556c0; --radius-control: 8px;
}
.button {
  background: var(--action); color: var(--on-action);
  padding: var(--space-2) var(--space-4); border-radius: var(--radius-control);
}
.button:focus-visible { outline: 2px solid var(--focus-ring); outline-offset: 3px; }
```
This is an illustrative token mechanism only, not a mandated theme. Replace colors and verify contrast against all actual surfaces.

## Interaction, content and craft review
- A clear primary action; secondary actions quieter, destructive actions distinct and appropriately confirmed.
- Use authentic content, realistic prices/data/long labels, not lorem ipsum or fake product claims.
- Typography: readable line length, deliberate weight/hierarchy, predictable baselines, no needless uppercase or numerical micro-labels.
- Consistency isn't sameness: use purposeful variation between content types, not random component variants; empty space can be deliberate.
- Select imagery, icon style and animation for the product; don't decorate by default. Motion communicates state, direction or continuity and respects reduced-motion.
- Localization: check wrapping, fallback fonts, mixed digits, CJK and English. Avoid fixed text height, assumed letter spacing or clipped labels.
- When designing a new aesthetic, test one representative core screen before rolling visual changes through many screens. This is a refinement gate, not a requirement to interrupt the user after every minor edit.
