# Design system selector
Choose a primary design system by interaction needs and platform, not by brand recognition. The links below point to official documentation checked on 2026-12-25; use current project versions and verify exact details when necessary.

| System | Best starting point | Borrow and adapt | Avoid |
|---|---|---|---|
| [Apple HIG](https://developer.apple.com/design/human-interface-guidelines/) / [Layout](https://developer.apple.com/design/human-interface-guidelines/layout) | Apple-native apps, quiet consumer tools | Clear hierarchy, content-first layouts, safe areas, adaptive navigation, platform-appropriate gestures and readable type | Applying iOS-specific navigation or native chrome to every web app |
| [Material Design 3](https://m3.material.io/foundations/) | Android/cross-device consumer apps | Semantic color roles, responsive composition, states, accessibility, systematic tokens | Defaulting every project to Material visuals or mixing arbitrary M2/M3 components |
| [Fluent 2](https://fluent2.microsoft.design/layout) | Desktop productivity, complex work tools | Consistent spacing, alignment, accessible navigation and predictable component states | Filling every screen with office-like UI chrome |
| [IBM Carbon](https://www.carbondesignsystem.com/building-blocks/foundations/spacing/overview) | Information-dense dashboards, enterprise/technical tools | Structured grid, dense but readable type, compact tables, spacing scale | Using a dense administrative layout for storytelling or consumer entertainment |
| [Atlassian Design](https://atlassian.design/foundations/spacing/) | Collaboration, issue tracking, multi-screen workflows | Role-based spacing, consistent state and patterns, reusable layouts | Navigation duplication or dashboard cards for every object |
| [Ant Design](https://ant.design/docs/spec/layout/) / [Grid](https://ant.design/components/grid/) | Administrative dashboards and SaaS CRUD, especially existing Ant projects | 24-column layout where appropriate, forms, data tables, filters, predictable feedback | Applying 24 columns to a mobile interaction or making a game look like a CRM |

## Project routing
- Existing app: reuse established tokens/components as primary source; use vendor guidance as an external sanity check, not a competing style.
- Native target: follow platform UI conventions. Desktop and mobile variants may use different layouts while sharing semantic tokens.
- Web marketing/editorial: use a product-specific type and composition system; vendor systems are only supporting references (accessible controls and responsiveness).
- Web app/console: choose according to density, primary tasks and existing framework. One main system; mix only explicitly named principles with no token conflict.
- Game: create a bespoke art direction, character/card hierarchy and HUD. Borrow platform ergonomics and accessible controls, not corporate component styling.

Document primary source, exact secondary gap, chosen token definitions, and explicit exceptions in DESIGN.md. Vendor documents are public references; this skill does not imply rights to copy brand assets, icon libraries or proprietary typefaces. Respect each license.
