# Open work – fs-installer

Open items for this repo (a description only: no code, §12). Done = tick the line in the same commit that does the work.

- [ ] 15.12. land `unreviewed/installer-fill-r2` on main (advisor row for the commit; landing is C5's)
- [ ] 15.12. the offer page shows an install action only when the module catalog declares the Reference field `package` (target Package): CUT-installer-round2 L-1 (fs-module-catalog `catalog/forms.json` has none yet); re-read this fill against it when L-1 lands
- [x] 15.12. `replaces = "fs-packages < 0.0.23"`: check against the fs-blueprint model (SCHNITT-documents-wikis H7 names a list `replaces = [...]`; `deny_unknown_fields` needs the field there) (16.12.: list form accepted, blueprint check 0 errors)
- [x] 16.12. (done: rpm Obsoletes fs-packages < 0.0.23, MSI UpgradeCode B5F36756-0580-558A-AF53-FDD03B358B33 + Upgrade row for fs-packages, desktop, metainfo, layout, packed texts, [ci] and release.yml at tool d987828f; proofs in the r2 report) 15.12. packaging: `fs-blueprint package rpm` (Obsoletes/Provides), MSI (UpgradeCode of the old package), desktop file, frontend metainfo (generated, not hand-written), `[ci]` block (done 16.12.), release workflow (done 16.12.), generated packaging files (done 16.12.); still open: tag, MSI UpgradeCode check, rpm Obsoletes check: after L-7 (0.7.0 consumer wave)
- [ ] 15.12. Catalog entry (I-6b) once the package is in the dnf channel
- [ ] 15.12. sample data `sample/catalog.toml` has no reader yet: check the import shape with the module catalog
- [ ] 15.12. the old drafts I-F1..I-F4 in fs-forms `forms/installer/` are superseded by `forms/*.toml` here (fills of the shower/manager templates): remove them there
- [ ] 15.12. `installed.toml` of the legacy fs-packages is imported once by PK-10f; nothing of it lives here
- [ ] 16.12. dependency L-1: fs-module-catalog offer-package-ref 2951860c (Reference field `package`) must land on main (and be tagged) before the installer lists offers: C5
- [ ] 16.12. Windows run needs WIN-HOST (C3: host finds and starts a module service on Windows) and module MSIs (C4); the package itself builds
- [ ] 16.12. start proof with real data: the window opens with the shared words resolved, but shows host-notice-source-unknown contract=catalog until fs-module-catalog and fs-module-packages services are installed next to fs-starter (not in /usr/libexec/freesynergy/modules today)
- [ ] 16.12. (C3, fs-module-catalog) default sources as DATA: the module has only the compiled reference source `freesynergy` (https://github.com/FreeSynergy-Net/Catalog, `source.rs` REFERENCE_URL); a data file of default sources (id, url, kind) is needed, with our dnf channel https://freesynergy-net.github.io/Repository/rpm/stable (needs a reader for rpm repodata) and the GitHub releases of FreeSynergy-Net (needs a release reader); the installer only shows the list
- [ ] 16.12. (C3, fs-module-catalog) two settings are wanted, ask the sources again on open and show development versions: each is added in the same commit as its reader; the owner is probably `module.catalog.*` (catalog behaviour, the same for every frontend), not `program.installer.*`
- [ ] 16.12. (C1, starter) a program without settings shows "this program has no settings of its own" (a text object) instead of an empty settings page; once the installer has settings, confirm its page opens and stores without fs-settings installed
- [ ] 16.12. (C1, starter/forms) sources pane: the columns `state` and `reference` show the raw word `true` and cut headers (Ei..., Mi...): show them as the Flag object in the person's language
- [ ] 16.12. (C1) cold start in a fresh session (own HOME, no person `me`): the sources pane shows `form-source-unavailable ... reason=owner-unreachable status=503` (only the catalog is held, person is not started) and, once the owner answers, records=0 until the person exists; the window should wait for the owner or say "no person yet"
