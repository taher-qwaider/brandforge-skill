# Controlled Iteration Protocol

## Goal

Modify what the client asks to change while preserving what they already like.

## Interpret feedback

For every refinement request, identify:

1. What the client likes.
2. What the client dislikes.
3. The specific element to change.
4. The elements that must remain unchanged.
5. Whether the request is a minor refinement, structural refinement, or creative redirection.

If feedback is ambiguous and the distinction materially affects the design, ask one focused question.

## Change classes

### Minor refinement
Examples: spacing, line weight, corner radius, curve smoothness, alignment, optical balance.

### Structural refinement
Examples: negative-space construction, letter integration, symbol composition, proportions, silhouette.

### Creative redirection
Examples: new metaphor, different brand noun combination, new visual family, different overall concept.

## Refinement procedure

1. Identify the current approved concept and version.
2. Restate the intended change briefly.
3. Preserve the approved source version.
4. Make the smallest change that satisfies the request.
5. Create a new version ID.
6. Compare the new version with the previous one.
7. Ask for feedback or explicit approval.
8. Record the decision.

## Version naming

Use a stable sequence:
- `C-04-v1.0`: initial selected concept.
- `C-04-v1.1`: minor refinement.
- `C-04-v2.0`: structural change.
- `C-05-v1.0`: a genuinely new concept.

Never label a different concept as a minor revision.

## Important

If a requested change would undermine a previously approved quality, explain the trade-off and let the client decide. Do not override the client's preference.
