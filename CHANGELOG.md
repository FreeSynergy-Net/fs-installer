# Changelog

Version = tag.

## 0.0.6

Working version, only lightly tested, may change.

- The program description no longer says that installing from an offer does not work: choose an offer, press Install, it asks first, then the system asks for your password (seen as far as the question in 0.0.4; the password step itself is not yet seen by a person). It also says that the offers page is empty until a source has been read once. Texts in en and de.
- The list and the detail place of each page (offers, installed, sources) have their own `scope` name (`offers` / `offers-detail`, `installed` / `installed-detail`, `sources` / `sources-detail`). Before, all of them answered to `all` and shared one choice. This is a data-only try at the bold row that vanishes; not seen in a real window.
- Pins of the modules raised: packages 0.4.2 (fixes the installed page: the service now draws `rows@1.1.0`, so the rows show and Update/Remove can be chosen) and catalog 0.11.1 (the empty offers page carries `source.refresh` in `may`, so the window can draw the button "Read offers now"). The commands and `contract_version` 0.1.0 of both are unchanged; person stays 0.7.2. Not tried together in a real window.
- Not fixed here: the dialog of "Read offers now" still asks the optional "Kurzname" (see CHECKLIST.md); the draw of the button itself is not yet seen with catalog 0.11.1.
- Written with AI help, Claude Sonnet 5.5.

## 0.0.5

Working version, only lightly tested, may change.

- The empty Offered page (both windows) names the possible reasons in one text, keeps the button "Read offers now", and adds the two questions for reading by itself: "Read automatically every …" (`schedule.set`: a number and hours, days or months) and "Do not read automatically" (`schedule.off`). The same buttons stand on the list block, because that block speaks when the page has no row. Texts in en and de.
- The list of the three pages takes 60 % of the window and the detail 40 % (`sizes = "60 40"`), so the names and versions are readable at 1000 pixels (seen in a real window with the released starter 0.14.0; the offers page had no `sizes`, the two others 40/60). Written with AI help, Claude Sonnet 5.5.
- Pins of the modules raised to what is tagged: catalog 0.11.0 (default sources as data; new read form `declared`; the forms and commands this installer uses are unchanged) and packages 0.4.1 (adds the command `package.open`, which no form here binds; the job form `rows` is 1.1.0). person stays 0.7.2. Not tried together in a real window.
- The program description in the catalog now says "Working version, only lightly tested, may change." instead of "Not released yet.". It still says that installing straight from an offer does not work yet: nothing since 0.0.4 binds `package.install` here (see CHECKLIST.md).
- Not tried in a real window. The page cannot say which single reason holds (see CHECKLIST.md).
- Written with AI help, Claude Sonnet 5.5.

## 0.0.4

Working version, only lightly tested, may change.

- The menu line Source, Read again is no longer greyed without a chosen source: with none chosen it reads every enabled source (the Offered page has no source to choose). With a chosen source on the Sources page the context action still asks first.

## 0.0.3

Working version, only lightly tested, may change.

- The empty Offered page now has a button "Read offers now" that reads every enabled source, so the offers appear without the Sources page. Needs fs-starter 0.14.0 or newer.
- Not tried in a real window before release; if the button does not show, the Sources page route of 0.0.2 still works.
- Written with AI help, Claude Sonnet 5.5.

## 0.0.2

Working version, only lightly tested, may change.

- One window with the pages Offered, Installed and Sources (menu View). A second, simple frontend lists the offers by name.
- Needs fs-starter 0.11.0, the modules catalog 0.10.2, packages 0.3.0 and person 0.7.2 or newer. The main window package comes along on install; the simple one is a separate package.
- Removes the three old window packages (catalog, installed, sources) and the old fs-packages.
- Known limits: offers appear only after a source has been read, from the Sources page (select a source, then read it again); the empty offers page has no button for that yet. The first read is not asked or repeated automatically by this description, and there are no settings for it yet. Tried once in a container before the release, with these packages built locally: a source read, the offers listed, Data installed with what comes along, then Open showed its sample table. Update and Remove were not tried. In a narrow (half-screen) window the offer list and its detail wrap badly. A cancelled or refused password question shows no sentence. On Windows only the main package is built (no separate window packages) and nothing was tried there.
- Written with AI help, Claude Sonnet 5.5.

Working version, only lightly tested, may change.

- One window instead of three frontends: Offered, Installed and Sources are pages of the same window (`forms/installer.toml`); `--frontend installer-catalog|installer-installed|installer-sources` no longer exists. The menu View names the pages but cannot switch them yet (locked lines); use the list of pages.
- A second frontend `installer-simple` ("Installer: simple"): one page with the offers by name and the chosen one beside it.
- Written with AI help, Claude Sonnet 5.5.

## 0.0.1

Working version, only lightly tested, may change.

- Installing fs-installer REMOVES the old fs-packages (rpm Obsoletes fs-packages < 0.1.0; MSI upgrade row, the Windows removal is untested). Offers are NOT listed yet: that needs the Reference field `package` (L-1) and the module services catalog and packages.
- Honest limits: the window shows no offers until the module catalog gains the Reference field `package` (L-1) and the module services catalog and packages run next to fs-starter; on Windows it needs WIN-HOST (the host finds and starts a module service) and the module MSIs. It replaces the old fs-packages (rpm Obsoletes, MSI upgrade row; the Windows removal is untested).
- Written with AI help, Claude Sonnet 5.5.

- Blueprint check green (0 errors): capability `store`, no provided contract, `[ci] release`, module versions catalog 0.7.0 / packages 0.1.2, `catalog/settings.toml`, `texts/` (en, de), generated files (.gitattributes, packaging/, check and windows callers), release caller `release.yml` (kind data, Windows MSI), all pinned to fs-tool-release d987828f.
- First description: blueprint and three frontends (offered, installed, sources), texts de and en.
- `replaces = "fs-packages < 0.0.23"` and the icon name `system-software-install` in the blueprint; sample catalog; CHECKLIST.md; the offer page comment names the Reference field `package`.
