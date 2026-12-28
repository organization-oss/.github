# Front-end contract

Read the shared base contract first:
https://github.com/organization-oss/.github/blob/main/templates/base/AGENTS.md

Front-end rules:

- Public websites, not installable apps: ordinary static sites served from GitHub Pages, with no custom domain, server, or TLS certificate to manage.
- Keep public data only; never add secrets or personal data.
- Keep the build deterministic.
- Do not edit data outside a pull request.
