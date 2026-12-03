# Interactive Visual Interface Specification

## Purpose

The visual interface helps clients make design decisions without needing professional design vocabulary. It is a presentation and interaction layer; the AI and project state remain the source of truth.

## Phase-specific interface

| Phase | Recommended interface |
|---|---|
| Discovery | Focused questions, personality cards, preference selectors |
| Nouns | Visual noun cards with meaning and relevance |
| Ideation | Sketch galleries grouped by creative family |
| Concepts | Numbered black-and-white logo board, favorites, compare view |
| Identity | Palette and typography comparisons, logo lockups, mockups |
| Refinement | Focused feedback, version comparison, real geometry controls if available |
| Delivery | Final asset preview, guideline pages, export checklist |

## Data contract

Each visual item should have:
- Stable ID.
- Display name.
- Short explanation.
- Image reference or asset URL, if available.
- Current status.
- Related brand nouns or concept IDs.
- Optional design rationale.

The UI should return:
- Selected IDs.
- Rejected IDs.
- Comparison requests.
- Client comments.
- Explicit approval state, when the client has approved.

Do not infer an approval from a click that only means "favorite".

## HTML implementation guidance

When custom HTML is supported:
- Use semantic elements and accessible labels.
- Make layouts responsive.
- Provide keyboard-operable controls.
- Use visible focus states.
- Include text labels alongside visual state indicators.
- Keep JavaScript focused on interaction and rendering.
- Do not embed API keys or secrets in client-side code.
- Validate and sanitize data before rendering user-provided text.
- Keep generated image assets associated with their correct IDs.
- Use stable IDs; do not identify concepts by array position alone.

## Honest controls

A slider is only a real design control if it changes editable logo geometry or a faithful design representation. If it merely records a preference for the next image-generation prompt, label it as a refinement preference.

A mockup is not the master logo. Always show the actual mark separately.

## Fallback

If HTML is not supported, use native cards, galleries, buttons, or conversational numbered options. Never let the lack of HTML interrupt the design methodology.
