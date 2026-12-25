# Dashboard contract

Read the shared base contract first:
https://github.com/organization-oss/.github/blob/main/templates/base/AGENTS.md

Dashboard-specific rules:

- The site is static. No server and no runtime database call.
- Read data from the local data directory at build time only.
- Keep public data only; never add secrets or personal data.
- Keep the build deterministic.
- Do not edit data outside a pull request.
