# Project memory

## Product intent & audience

- **Cola Sort**: bottle-color sorting puzzle game
- Casual/mobile-friendly audience; levels unlock progressively

## Brand personality & voice

- German-language UI and communications
- Playful, concise, instructional tone

## Visual design & UX direction

- Interaction model: tap source bottle → tap target bottle to pour colors
- Bottle states: empty, partially filled, fully filled single-color (gets cap + label)
- Win condition per level: all bottles sorted (single-color, full)
- Bottom control bar: Undo, Restart, Level selection
- Progress persisted on-device (unlocked levels, sound setting) — use localStorage

## Decisions, constraints & rationale

- Game logic already implemented; work focused on enabling live preview
- Added missing preview-server project config so the dev preview can launch
- No gameplay changes were needed this turn

## Open questions & assumptions

- Assumes single-player, local-only persistence (no backend)
- Level count/difficulty progression not yet specified
- No explicit visual theme/typography/asset details confirmed beyond bottle-cap-label motif