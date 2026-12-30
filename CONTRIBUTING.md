# Contributing

These guidelines apply across `moonbitstack` repositories unless a repository specifies otherwise.

## Before You Start

- Open an issue before creating a new package or making breaking API changes.
- Keep pull requests focused on one repository and one change; do not open identical PRs across repositories in bulk.
- Only edit code and tests relevant to your change; do not modify unrelated governance or workflow files.
- Report security issues privately as described in [SECURITY.md](SECURITY.md).
- Follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Commits and Pull Requests

- Use one commit per pull request (squash and force-push with `--force-with-lease` when updating).
- Sign every commit with `git commit -s -S` (DCO Sign-off and GPG signature) using your own Git identity.
- Follow Conventional Commits: `type(scope): summary.`
- Do not include AI tool, model, or agent attribution in commit messages, code comments, PR descriptions, or trailers.
- Do not commit lock files, build caches, or local editor/agent configuration files.
- Keep source files focused and concise, with short names matching their responsibility.
- Do not add generic host-language keywords (`moonbit`, `mbt`, `library`) to `moon.mod`.

## Local Verification

Run from a clean state before pushing:

```sh
moon clean
moon fmt
moon check --target all --deny-warn
moon build --target all
moon test --target all
moon info --target all
```

- When a repository defines formal proofs (`src/laws`), run `moon prove src/laws` with `z3` installed.
- Code blocks in `README.md` and `docs/skills/*/SKILL.md` must compile against the repository's source.

## Versioning

Public API compatibility is tracked via `*.mbti` files:

- Breaking changes (removing or changing `pub` declarations, adding variants to public enums) require bumping the minor version (`0.X.0`).
- Additive changes (new `pub` declarations, trailing optional parameters with defaults) bump the patch version (`0.x.Y`).
