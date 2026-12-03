# Design Decision History

Record significant decisions chronologically.

## Required fields

- `decision_id`: stable identifier, e.g. `D-001`.
- `date`: ISO date/time if available; otherwise null.
- `phase`: phase in which the decision occurred.
- `related_ids`: concept, noun, palette, or version IDs.
- `previous_state`: concise description.
- `new_state`: concise description.
- `client_feedback`: client's actual feedback, summarized faithfully.
- `reason`: design rationale.
- `status`: proposed, pending, approved, rejected, superseded.
- `dependencies`: downstream decisions that may be affected.

## Rules

- Record meaningful choices, approvals, rejections, and direction changes.
- Do not invent client feedback.
- Keep the original wording when it materially clarifies the request.
- Mark old decisions as superseded rather than deleting them.
- Record explicit approval separately from preference or selection.

## Example

Decision `D-004`
- Phase: `CONCEPT_DEVELOPMENT`
- Related concept: `C-04`
- Previous state: Symbol used a generic standalone circle.
- New state: Explore a custom letterform integrated into the circle.
- Client feedback: "I like the circular structure, but the C should feel more unique."
- Reason: Preserve the liked composition while improving distinctiveness.
- Status: `approved`
- Dependencies: Final geometry and wordmark alignment.
