# Browser contract

Read the shared base contract first:
https://github.com/organization-oss/.github/blob/main/templates/base/AGENTS.md

Browser-specific rules:

- Keep the package pure and self-contained.
- Do not add application data, secrets, or personal data.
- Respect page CSP and browser permission limits.
- Prefer local-only processing; no network uploads.
