# Game UI and mobile-first contexts

Read when working on a game, touch input, embedded web mini-game, portrait layout or responsive HUD.

## Gameplay clarity first
Define the play loop and the player's most important next decision. Separate **game state** (health, turn, energy, timer), **action surfaces** (cards, skills, inventory), and **feedback** (targets, damage, cooldowns, rewards). Keep the critical action/feedback legible even while animations run. Build art direction independently of UI tokens; use a stable HUD vocabulary that matches the world.

For a deckbuilder/tower-climb, for example:
- Combat: keep party/enemy states visible; cards show cost, primary effect and target immediately. Expose detail without hiding the board. Distinguish unavailable cards via state and text/icons, not color alone.
- Progression: compare talent paths and synergistic builds on the same terms; make current resources and trade-offs clear. Keep important buff effects visible and understandable.
- Reward/encounter: avoid cluttered modal stacks, allow a distinct confirmation; don't redesign rules, balance or economy without scope.
- Match textures, portraits, iconography and cards to the chosen world; no generic SaaS dashboard unless intentionally requested.

## Touch and embedded screens
- Respect actual viewport and safe areas; use one handed controls if relevant. Test small width, portrait and landscape only if supported, plus keyboard or controller where needed.
- Choose target sizes based on platform and context; generous 44–48 CSS px equivalent touch regions are a sensible project target, not universal law. Prevent accidental activation; give non-drag alternatives when possible.
- Test touch on a real browser/device when available; no hover-only critical information. Ensure short/long text and UI scale stay usable; support reduced motion where practical.
- With canvas/WebGL/Phaser, screenshot actual canvas at target size; DOM alone may not represent gameplay. Verify hit regions and scale mapping after resize/device pixel ratio. Test any UI overlay and text reflow, plus loading and recovery states. Preserve game FPS where possible without inventing performance data.
- If embedded in a platform feed, verify that platform's actual SDK sizing/interaction/safe-area rules and test a real preview. Don't claim platform review or publishing success without evidence.

Use [Apple HIG layout](https://developer.apple.com/design/human-interface-guidelines/layout), [Material foundations](https://m3.material.io/foundations/) and [WCAG 2.2](https://www.w3.org/TR/WCAG22/) for relevant ergonomics and accessible UI, not for cloning visual identity.
