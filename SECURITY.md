# Security Policy

## Scope

This repository hosts a **static, single-file HTML artifact** (a periodic-table visualization) with hand-written vanilla JavaScript and no backend, no server-side code, no CDN dependencies, and no bundled third-party libraries. There is no user data collection, no authentication, and no database.

## Reporting a vulnerability (responsible disclosure)

If you discover a security issue (for example: an XSS vector in the static page, a content-injection path, or a metadata/identifier inconsistency), please report it privately:

- **Email:** ehstand.schule@gmail.com
- Subject line: `SECURITY — augmanitai-periodic-table`

Please include: a description, reproduction steps, and the affected file/line. Do **not** open a public issue for security-sensitive reports until a fix is available.

## Disclosure process

- Acknowledgement target: within 7 days.
- We will assess, fix, and credit reporters (if desired) upon resolution.
- As a static page, most fixes are a single redeploy of `index.html`.

## Out of scope

- Volumetric / denial-of-service against GitHub Pages infrastructure.
- Issues in third-party services (GitHub Pages, Zenodo, ORCID) — report to those providers.

Thank you for helping keep the AUGMANITAI Research Programme outputs safe.
