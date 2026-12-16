# Checklist: fs-sound

Idea: sound = a program description (zero code: Forms + manifest + texts + sample data) over fs-module-sound. Slice S1 = list and one sound work, read only.

These are the open items for this repo.

- [ ] MB-7: fs-module-sound has a body (kind `SoundWork`, medium sound, Opus/FLAC, catalog with `sound.list`/`sound.get` and the forms `rows` and `single-record`): until then the blueprint names PLANNED keys and nothing runs; confirm or fix the keys and the contract range in `scaffold.toml` and `forms/S1-library.toml` against its catalog, then pin its tag
- [ ] Sample data: open-media sources with their licences, defined once in the module sound; then replace the `[sample]` block by a `[[sample.set]]` pointing to it (research notes: `.scratch/c6/area-sound.md`)
- [ ] Playing: a player component of the media chain (not built, no rev); this program shows works but plays nothing until it exists (owner: components)
- [ ] Check the forms against the real block catalog (blocks `list`, `detail-page`, `empty-state`, `partial-notice`) and run `fs-starter --sample-data --picture` (owner: forms)
- [ ] fs-blueprint catalog knows the module `sound` and the capability `sound` (owner: c1)
- [ ] The program opens as the command `fs-sound`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once the module contract has an id and the CI pin is chosen
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [x] licence files like the sibling repos (2026-12-15)

Prepared with the help of an AI assistant (Claude).
- [ ] The `[[message]]` rows at the end of forms/S1-library.toml copy texts/*.mf2 so the window shows words, not keys (16.12.2026); delete them when the host reads the text objects of `texts/` (owner: forms)
- [ ] The window opens on the real host with the list as `grid`, a generated sample (lorem ipsum) and the scope `urn:fs-sample:single-record@1.3.0:1` for the detail page. Take the module's own sample scope and rows once fs-module-sound ships a sample; the side column is narrow for the grid (a layout card for the frame, owner: components)
- [ ] No package yet (16.12.2026): the module repo fs-module-sound holds only README and CHECKLIST (no code, no tag), and the tool's blueprint catalog (fs-tool-release crates/fs-blueprint/catalog/fs.toml) has no module `sound`. First steps: (1) build the module (a library crate on the sound standard, then a service crate like fs-table-service), tag it with its release caller and metainfo.xml (as fs-module-table v0.0.3); (2) add the module `sound` to the catalog (repo, crate) and take its tag; (3) then here: `[contract]` and `[ci]` blocks (a file id and the tool sha of the callers), `starter_min` 0.7.0, a `release.yml` caller (copy fs-data's, `actions: read`), version bump, CHANGELOG, the dry run `fs-blueprint check --repo .` and `package rpm scaffold.toml` at the pinned tool sha (owner: c7)
- [ ] The capability `sound` is in interfaces 0.7.4 and in the tool catalog (branch catalog-sound); the program scaffold uses it already
- [ ] The empty view says why and offers its first step as an action: today text only; no create command fits yet (whiteboard: placing needs a card to place; marketplace and sound: the module is missing).
