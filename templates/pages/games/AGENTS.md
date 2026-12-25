# Game contract

Read the shared base contract first:
https://github.com/organization-oss/.github/blob/main/templates/base/AGENTS.md

Game-specific rules:

- The site is static and play-and-forget: no accounts, no progress storage, and
  no runtime network calls.
- Keep public data only; never add secrets or personal data.
- Keep generated or shared game contracts deterministic.
