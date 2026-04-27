---
description: "Use when reading, modifying, patching, dockerizing, or integrating files under cauldron/. Treat cauldron/ as third-party vendor code that must not be edited directly."
name: "Cauldron Vendor Boundary"
applyTo: "cauldron/**"
---
# Cauldron Vendor Boundary

- Treat `cauldron/` as externally owned vendor code.
- Do not edit files under `cauldron/` directly, even for small fixes.
- Express all Cauldron behavior changes as build-time patches, generated overlays, or runtime configuration injected outside `cauldron/`.
- Put patch files and Docker build plumbing under `runtime/implementations/cauldron/` unless the user explicitly asks for a different location.
- When a change depends on Cauldron source modifications, create or update a patch file and apply it from the Docker build rather than modifying vendor files in place.
- If a requested change appears to require direct edits inside `cauldron/`, stop and explain the patch-based alternative before proceeding.