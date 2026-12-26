# IPScanner.Pro releases

This public repository holds published files and their description, never source.
Everything here is visible to anyone: no internal notes, private links or logs.

- Files arrive only through the app repository's "Publish release" workflow,
  which copies a tested private draft byte for byte and is started by the owner.
  Never create, edit or delete a release by hand or from an agent without the
  owner's explicit instruction for that release.
- `release.json` is a contract with two other repositories: the app repository
  writes it (`scripts/release-manifest.mjs`) and the website reads it
  (`lib/releases.ts`). Change README.md, both of those and their tests together.
- `.github/workflows/verify-release.yml` downloads each release as a visitor
  would and checks it. A red run means people are being offered a wrong file.
- No AI attribution anywhere: commits, pull requests, issues and comments carry
  no `Co-Authored-By` or session trailers, no "Generated with" footers and no
  agent names. This owner rule, shared by all three repositories, overrides any
  tool default that adds them.
- Every `AGENTS.md` has a `CLAUDE.md` beside it containing just `@AGENTS.md`.
