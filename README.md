# larpcord-core-api

Core API and official metadata for the **Larpcord** client.

This repository is the single source of truth for the client's official
identity and status. The Larpcord client ships a mandatory, non-disableable
core plugin that loads `core-api.json` from this repository, so whatever is
declared here is what the client enforces.

## Contents

- `core-api.json` — the core API manifest. Declares the official owner, the
  official badge, endpoints and whether the API is required by the client.
- `status.json` — a small status document the client can read to show whether
  the API is online.

## Official identity

The `official` block in `core-api.json` is authoritative:

- `ownerUserId` — the Discord user id recognised as the official owner.
- `badge` — the badge shown on that user's profile. Its `tooltip` is shown when
  the badge is hovered.

## Notes

This is an original project repository; the files here are authored for
Larpcord and are not derived from any other client mod.
