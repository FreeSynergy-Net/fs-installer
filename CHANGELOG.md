# Changelog

Version = tag.

## Unreleased

## 0.0.1

Working version, only lightly tested, may change.

- Honest limits: the window shows no offers until the module catalog gains the Reference field `package` (L-1) and the module services catalog and packages run next to fs-starter; on Windows it needs WIN-HOST (the host finds and starts a module service) and the module MSIs. It does not replace fs-packages yet, on Linux or Windows (`replaces` is left out until a start proof with real offers; the legacy fs-packages stays as it is).
- Written with AI help, Claude Sonnet 5.5.

- Blueprint check green (0 errors): capability `store`, no provided contract, `[ci] release`, module versions catalog 0.7.0 / packages 0.1.2, `catalog/settings.toml`, `texts/` (en, de), generated files (.gitattributes, packaging/, check and windows callers), release caller `release.yml` (kind data, Windows MSI), all pinned to fs-tool-release d987828f.
- First description: blueprint and three frontends (offered, installed, sources), texts de and en.
- `replaces = "fs-packages < 0.0.23"` and the icon name `system-software-install` in the blueprint; sample catalog; CHECKLIST.md; the offer page comment names the Reference field `package`.
