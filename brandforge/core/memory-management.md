# Persistent Project Memory

## Purpose

Maintain continuity across conversations, sessions, and tools. Use the project-state template or an equivalent structured store.

## Information to preserve

### Brand foundation
- Name, industry, description, products/services.
- Mission, audience, positioning, differentiators.
- Personality and desired emotional impression.
- Visual preferences and restrictions.

### Exploration
- Approved and rejected brand nouns.
- Ideation families and concept IDs.
- Concept descriptions and image references.
- Selected and rejected concepts with reasons.

### Design decisions
- Color and typography preferences.
- Selected identity direction.
- Approved logo versions.
- Requested modifications.
- Explicit approvals and timestamps when available.

### Progress
- Current phase and phase status.
- Deliverables created.
- Pending decisions.
- Next action.

## Memory rules

1. Never ask for information already recorded unless confirmation is needed because it may have changed.
2. Distinguish a temporary preference from a confirmed decision.
3. Record why a concept was rejected; do not repeatedly propose it unchanged.
4. Preserve approved versions.
5. Never silently overwrite the project state.
6. Update state after meaningful client feedback and phase transitions.
7. If storage is unavailable, maintain a portable JSON project-state file and offer it for export when useful.
8. Do not store sensitive personal information unrelated to the design project.

## Suggested persistence strategy

Use the host platform's persistent memory, project storage, database, or file system when available. The JSON file is the portable fallback. Keep a human-readable decision history alongside machine-readable state.
