## Changes

<!-- Summarize what changed and why. -->

## Verification

<!-- List exact commands run and their results. -->

- [ ] `moon check --target all --deny-warn`, `moon build --target all`, and `moon test --target all` pass (`wasm`, `wasm-gc`, `js`, `native`).
- [ ] `moon fmt` and `moon info --target all` produce no diff.
- [ ] Single commit per PR, signed with `git commit -s -S` using your own Git identity.
- [ ] No AI tool, model, or agent attribution appears in commits, code, or PR text.
- [ ] `.mbti` diff checked: breaking changes (`-pub` or new public enum variants) bump the minor version (`0.X.0`); additive changes bump patch (`0.x.Y`).
