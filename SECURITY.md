# Security Policy

## Reporting a Vulnerability

Do not open a public issue or pull request for security vulnerabilities.

Report vulnerabilities privately through GitHub Security Advisories in the affected repository, or through the organization fallback form:

- https://github.com/moonbitstack/.github/security/advisories/new

Include:

- Affected package and version (`moon.mod`).
- Target backend (`native`, `wasm-gc`, `wasm`, or `js`) and `moon version --all` output.
- Minimal reproduction steps and impact assessment.

## Supported Versions

Security fixes target the latest published release of each module. Older minor versions do not receive backports unless explicitly noted in that repository.

## Disclosure Process

Maintainers acknowledge reports and coordinate a fix before public disclosure. Avoid disclosing exploit details publicly until a patched version is published on mooncakes.
