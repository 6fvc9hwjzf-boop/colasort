# Project memory

## Product intent & audience

- **Cola Sort**: bottle-color sorting puzzle game
- Casual/mobile-friendly audience; levels unlock progressively

## Brand personality & voice

- German-language UI and communications
- Playful, concise, instructional tone

## Visual design & UX direction

- Interaction model: tap source bottle → tap target bottle to pour colors
- Bottle shape: iconic curvy cola bottle (waist, belly, neck lip, fine ridges)
- Bottle states: empty, partially filled, fully filled single-color (gets cap + label)
- Label text on full bottles: **„RPP"** (not „COLA")
- Pouring animation: stream originates at source-bottle opening, lands at target-bottle opening; source liquid visibly decreases while target liquid increases proportionally during pour
- Highlight on selected bottle: soft shadow + subtle steady contour; avoid pulsing bright-blue glow
- Cap animation plays once on first completion of a bottle; no re-trigger on subsequent actions
- Sound: glug tones spaced with small pauses between each blub
- Win condition per level: all bottles sorted (single-color, full)
- Bottom control bar: Undo, Restart, Level selection
- Progress persisted on-device (unlocked levels, sound setting) — use localStorage

## Decisions, constraints & rationale

- Gameplay logic stable; recent work focused on visual fidelity and animation polish
- Bottle silhouette redone to match iconic cola contour
- Pour stream reworked to anchor at openings and animate liquid levels live
- Highlight softened to reduce glare; cap animation gated to fire only on fresh completion
- No gameplay/logic changes this turn

## Open questions & assumptions

- Assumes single-player, local-only persistence (no backend)
- Level count/difficulty progression not yet specified
- No explicit color palette, typography, or background theme confirmed beyond bottle visuals