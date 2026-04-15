# World Data API (Removed)

> **Deprecated in v7.0.0.** The REST push mechanism (`POST /update`, `POST /update-compendium`) has been removed. World data is now pulled on-demand via WebSocket commands.

## Replacement

Use these WebSocket commands to retrieve world data as needed:

- `get-world-info` — World metadata (system, version, etc.)
- `get-actors` / `get-actor` — Actor documents
- `get-journals` / `get-journal` — Journal entries and pages
- `get-items` / `get-item` — Item documents
- `get-compendiums` / `get-compendium` — Compendium packs and contents
- `get-scene` / `get-scenes-list` — Scene documents

See [[WebSocket API]] for full command reference.
