# fs-installer

The installer program as a description only: no code. `scaffold.toml` names the modules `person`, `catalog` and `packages`. It has two
frontends. The default one is ONE window with three pages (switched in the list of pages at the left):

| page | shows | commands |
|---|---|---|
| Offered (opens first) | what the enabled sources offer | none yet |
| Installed | what this installer put on the computer | update, remove (asks first) |
| Sources | the catalog sources | add, read again, remove (asks first) |

| frontend | file | shows |
|---|---|---|
| `installer-manager` (default) | `forms/installer.toml` | the three pages above |
| `installer-simple` ("Installer: simple") | `forms/simple.toml` | one page: the offers by name, the chosen one beside it; no commands |

The offer page draws no install command itself: the module `catalog` declares a Reference field `package` (target type `Package`), and the host asks the module `packages` (see `[[type]]` in `scaffold.toml`) what may be done. `sample/catalog.toml` is a fixed local sample catalog. Open items: `CHECKLIST.md`.

State: unreviewed, not released. Install from an offer works only once the catalog declares that field, and the modules do not yet offer all of these commands to a window.

Written with AI help (Claude Sonnet 5.5).

License: MIT OR Apache-2.0.
